# Viabilidade Técnica — Pipeline RAG para NovaTech

**Autor:** Rafael Moura  
**Papel:** Desenvolvedor  
**Data:** 2026-07-28

---

## 1. Análise por Tipo de Fonte

A viabilidade de qualquer sistema RAG começa na qualidade dos dados que chegam ao pipeline. Antes de falar de embeddings ou modelos, preciso entender o que vou indexar.

### PDFs com Tabelas Complexas (SharePoint — maioria dos 800 documentos)

O PROC-042 tem tabelas de multiplicadores de frete com região nas linhas e valores nas colunas. Extractores padrão como PyPDF2 linearizam esse conteúdo: `Sul 1.2 Sudeste 1.0 Norte 1.6` vira uma sequência plana que perde a relação linha/coluna. Um chunk extraído assim pode responder "qual o multiplicador do Sul?" com "1.0" porque o parser misturou os valores.

O problema é composto pelo fato de existirem duas versões do PROC-042 com multiplicadores diferentes (v1: Norte = 1.6, v2: Norte = 1.8). Se ambas forem indexadas sem hierarquia, o retriever pode retornar a versão errada baseado apenas em similaridade semântica — e o atendente não tem como saber.

**Estratégia:** Usar Camelot ou pdfplumber com detecção de bordas para tabelas estruturadas. Converter cada linha de tabela para formato textual explícito com cabeçalho: `[PROC-042-v2] Multiplicador regional Norte: 1.8`. Incluir campo de metadado `vigencia: ativa|deprecada` e `versao: v1|v2`. Nunca indexar as duas versões sem esse metadado.

### PDFs Escaneados (estimativa: 10-20% da base)

Documentos digitalizados geram texto via OCR com taxa de erro variável. Um "l" virado "1" num SLA ou um "0" virado "O" num prazo geram respostas factualmente erradas. O detalhe crítico: o modelo responde com a mesma confiança, independente de o texto vir de OCR com 70% de acurácia ou de PDF nativo.

**Estratégia:** Tesseract com dicionário de domínio logístico (termos como "CT-e", "ANTT", "SLA", "NF-e" são distintivos e podem corrigir erros de OCR). Adicionar score de confiança OCR como metadado. Chunks com confiança < 75% entram no índice com flag `qualidade: baixa` — o pipeline consulta esse flag e, quando ativa, inclui aviso na resposta ao atendente.

### Confluence Wiki com Links Internos (400 páginas)

A FAQ-Atendimento faz referências cruzadas como "ver SLA-2024 para detalhes de prazo" sem incorporar o conteúdo. Se o chunk recuperado for apenas o FAQ sem o SLA referenciado, o LLM recebe um ponteiro sem destino — ou alucina o conteúdo do destino.

O segundo problema são macros customizadas do Confluence: tabelas de status, roadmaps, e aprovações que renderizam em HTML mas aparecem como espaços em branco em exports de texto. Uma seção de política pode ter 40% do conteúdo em macros invisíveis para o extrator.

**Estratégia:** Exportar via API do Confluence (não export de PDF) para preservar HTML estruturado. Resolver referências cruzadas no momento da ingestão: quando uma página menciona outro documento pelo nome, incluir um resumo do documento referenciado como chunk adjacente com penalidade de relevância. Macros não interpretáveis: substituir por placeholder `[MACRO NÃO RENDERIZADA — verificar Confluence]`.

### Planilhas com Fórmulas Interdependentes (~50 arquivos)

Fórmulas `=VLOOKUP(A2,'Frete Base'!$A:$C,3,FALSE)` são semanticamente opacas — extrair `=VLOOKUP(...)` como texto não informa nada. O resultado calculado da fórmula é o que tem valor. O problema: esse valor muda conforme os dados de referência são atualizados, sem que o arquivo "principal" seja salvo.

**Estratégia:** Indexar apenas valores calculados, capturados no momento da extração com timestamp. Dados dinâmicos (tarifas mensais, capacidades de rota) não devem ser indexados — devem ser consultados via API do sistema transacional em tempo real. Tabelas estáticas (referências de ANTT, classificação de cargas perigosas) podem ser indexadas com re-indexação mensal.

---

## 2. Estimativa de Volume em Tokens

### Cálculo Base

| Fonte | Qtde | Cálculo de palavras | Palavras | Tokens (÷ 0,75) |
|-------|------|---------------------|----------|-----------------|
| PDFs texto nativo | 680 docs × 10 pág | 680 × 10 × 200 palavras/pág | 1.360.000 | ~1.813.000 |
| PDFs escaneados | 120 docs × 10 pág | 120 × 10 × 150 palavras/pág (OCR menor densidade) | 180.000 | ~240.000 |
| Confluence | 400 páginas | 400 × 1.500 palavras | 600.000 | ~800.000 |
| Planilhas | 50 arquivos | 50 × 150 células × 4 palavras/célula | 30.000 | ~40.000 |
| **Total** | | | **2.170.000** | **~2.893.000** |

*Nota sobre a diferença do exemplo de referência: usei 200 palavras/pág para PDFs de logística (mais tabelas, menos texto corrido) e 150 células/planilha (conservador para planilhas operacionais). A diferença de ~200K tokens em relação a estimativas mais generosas não muda a conclusão: a base cabe em um índice único sem sharding.*

### Implicações

A base de ~2,9M tokens é **22x** maior que a janela do GPT-4o (128K tokens). Isso confirma que RAG seletivo não é opcional — é a única abordagem viável. Mesmo com Claude Sonnet 4.6 (200K tokens), a base inteira não cabe numa query.

Custo de indexação com text-embedding-3-small (OpenAI): ~$0,12 para toda a base. Com re-indexação mensal: ~$1,44/ano. Custo não é o gargalo.

---

## 3. Orçamento de Contexto por Query

### Decomposição de Tokens Disponíveis

```
Janela do GPT-4o:                     128.000 tokens
(-) System prompt + guardrails:          -2.500
(-) Metadados do cliente (tier, id):       -300
(-) Histórico de conversa (3 turnos):    -1.200
(-) Pergunta do atendente:                 -150
(-) Buffer para geração da resposta:     -2.000
─────────────────────────────────────────────────
Disponível para chunks:              121.850 tokens
Chunks de 500 tokens cabem:              ~243
```

### O Paradoxo dos 243 Chunks

Matematicamente cabem 243 chunks. Na prática, usar mais de 8-10 é contraproducente:

1. **Lost in the middle:** Testes publicados da equipe do paper original mostram que LLMs processam informação no início e no fim do contexto com muito mais atenção que no meio. Com 243 chunks, os chunks na posição 100-140 têm atenção efetiva próxima a zero.

2. **Ruído de recuperação:** O retriever não é perfeito. Entre 243 chunks recuperados, muitos têm baixa relevância real — e eles competem com os relevantes pela atenção do modelo.

3. **Latência:** Cada token adicional no contexto aumenta o tempo de geração.

**Recomendação prática:** 4-6 chunks por query, re-ranqueados por relevância antes de montar o contexto. Os 2 mais relevantes vão no início, os próximos 2-3 no final, e qualquer chunk de "contexto de segurança" fica no meio (menos crítico).

---

## 4. Estratégia de Chunking

A decisão de como dividir os documentos não pode ser separada do tipo de pergunta que o atendente vai fazer. Chunks de 512 tokens fixos é a decisão mais comum — e a que mais desperdiça qualidade.

### Tipo de pergunta → Tamanho ideal de chunk

**Perguntas de lookup direto** ("Qual o multiplicador do Nordeste?", "Qual o SLA do cliente Silver?")

Precisam de chunks pequenos e densos: 100-200 tokens. Uma linha de tabela com cabeçalho contextualizado. Chunks maiores diluem o dado específico com texto ao redor que reduz a similaridade da query.

Exemplo de chunk ideal: `[PROC-042-v2] Tabela multiplicadores regionais: Nordeste = 1.5`

**Perguntas de procedimento** ("Como abrir um chamado de devolução?", "Quais passos para calcular frete especial?")

Precisam de chunks médios: 300-500 tokens. Uma seção completa com todos os passos numerados. Se o procedimento for cortado no passo 3 de 5, o LLM pode omitir os passos finais ou inventar a conclusão.

**Perguntas de exceção/regra** ("Existe alguma restrição para devolução?", "Cargas perigosas têm tratamento especial?")

Precisam de chunks com contexto completo: 200-400 tokens incluindo a regra geral E as exceções num mesmo chunk. Separar regra de exceção é a origem do erro mais crítico que vi em prompts de RAG logístico: o retriever traz a regra geral mas não a exceção, e o modelo responde como se a exceção não existisse.

### Abordagem híbrida (o que vou implementar)

1. Quebrar por delimitador semântico (seção, subseção, parágrafo) — não por tamanho fixo.
2. Preservar tabelas completas num único chunk, independente do tamanho.
3. Overlap de 10% entre chunks adjacentes para não perder contexto em fronteiras de seção.
4. Chunks de tabela: cada linha como chunk individual + chunk-sumário com toda a tabela.

---

## 5. Viabilidade: Sim, com 3 Pré-condições Não Negociáveis

| # | Pré-condição | Por quê não negociável |
|---|--------------|------------------------|
| 1 | Resolver conflito PROC-042 v1 vs v2 ANTES da ingestão | Com ambas indexadas, o pipeline pode retornar o multiplicador errado em 50% das queries sobre frete Norte — impacto direto em cobrança |
| 2 | Auditoria de PDFs escaneados na semana 0 | Se OCR for necessário em >20% dos docs, o pipeline de ingestão muda completamente — não descobrir isso na sprint 3 |
| 3 | Definir política de atualização antes do go-live | Sem re-indexação automática, o assistente responde com documentos de 6 meses atrás silenciosamente |

---

## 6. Histórico de Iteração com Claude

**Prompt inicial:**
> "Analise a viabilidade técnica de um RAG para base documental com 800 PDFs (alguns com tabelas, alguns escaneados), 400 páginas Confluence e 50 planilhas. Quais os principais desafios e como estimar o volume em tokens?"

O Claude retornou uma análise correta mas genérica — mencionou OCR e tabelas mas sem conectar ao impacto específico de ter duas versões do PROC-042 coexistindo.

**Refinamento 1 — forçar o caso PROC-042:**
> "E especificamente, o que acontece quando dois documentos têm o mesmo número (PROC-042) mas multiplicadores diferentes e nenhum indica qual é o vigente? Como isso se manifesta em respostas erradas?"

O Claude elaborou o mecanismo: retriever baseado em similaridade semântica não distingue versões — ambas têm o mesmo vocabulário e contexto. A versão retornada é estatisticamente aleatória, dependendo de qual foi indexada por último ou de pequenas diferenças na formulação da query.

**Refinamento 2 — challenger sobre o tamanho dos chunks:**
> "Minha estimativa original foi de 500 tokens por chunk. Você consegue identificar cenários onde esse tamanho é explicitamente errado para a base da NovaTech?"

O Claude identificou dois cenários que eu havia subestimado: (1) tabelas de frete com 15 colunas quebradas em 500 tokens perdem contexto de cabeçalho — o chunk da linha 5 não sabe mais que a coluna 3 é "Sul"; (2) a exceção de carga perigosa no POL-001 está na mesma frase que a regra geral — chunks de 500 tokens podem separar regra de exceção se o parágrafo for longo.

**Mudança incorporada:** Adicionei a estratégia de chunk-sumário para tabelas e o requisito de manter regra + exceção no mesmo chunk.
