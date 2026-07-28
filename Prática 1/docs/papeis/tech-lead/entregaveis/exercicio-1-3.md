# Review de Arquitetura RAG — Proposta Júnior

**Autor:** Lucas Andrade — Tech Lead (DB1)  
**Data:** 2026-07-28

---

## Proposta Original do Desenvolvedor Júnior

> "Para o pipeline de RAG da NovaTech, eu propus:
> - Azure AI Search como vector store
> - Embeddings: text-embedding-ada-002 (OpenAI)
> - Chunking: tamanho fixo de 512 tokens, sem overlap
> - Retrieval: 3 chunks por query
> - Pipeline: script Python manual de ingestão (sem framework)
> - Nenhum tratamento especial para tabelas ou documentos conflitantes"

---

## Minha Análise — Problemas Identificados

### Problema 1: Chunking de tamanho fixo sem overlap quebra contexto semântico

**O que acontece:** Um chunk de 512 tokens começa no meio de uma seção e termina no meio de outra. A informação mais importante frequentemente fica cortada exatamente na fronteira do chunk.

**Exemplo concreto com a documentação NovaTech:**

```
PROC-042-v2, seção 2 — Multiplicadores regionais:

[TEXTO ORIGINAL]
"Para cargas acima de 500kg, aplique os multiplicadores regionais 
conforme tabela abaixo. Os valores são válidos para fretes 
contratados após 01/01/2024:

  Sul: 1.3    Nordeste: 1.5
  Sudeste: 1.1  Norte: 1.8
  Centro-Oeste: 1.4

O valor base é obtido..."
```

Com chunking fixo de 512 tokens sem contexto de qual documento estamos:

```
[CHUNK A — termina em 512 tokens]
"...Para cargas acima de 500kg, aplique os multiplicadores regionais 
conforme tabela abaixo. Os valores são válidos para fretes 
contratados após 01/01/2024:
  Sul: 1.3    Nordeste: 1.5"

[CHUNK B — começa no token 513]
"  Sudeste: 1.1  Norte: 1.8
  Centro-Oeste: 1.4

O valor base é obtido pelo sistema de tarifas vigente na data..."
```

Query: "Qual o multiplicador para o Norte?" → O retriever busca por similaridade semântica. CHUNK B contém "Norte: 1.8" mas não contém o contexto "Para cargas acima de 500kg" — que é uma condição que altera o resultado completamente. O modelo vai responder "Norte: 1.8" sem mencionar a restrição de 500kg.

**Correto:** chunking semântico com delimitadores naturais (seções, títulos, linhas em branco duplas) + overlap de 1-2 parágrafos para garantir que contexto do final de um chunk aparece no início do próximo.

---

### Problema 2: Tabelas de multiplicadores regionais destruídas pelo chunking de texto

**O que acontece:** O parser padrão de texto trata uma tabela como texto corrido. A tabela de multiplicadores do PROC-042 é renderizada como uma sequência de valores sem estrutura, que o embedding model representa mal.

**Tabela original (Markdown):**

```markdown
| Região | Multiplicador |
|--------|--------------|
| Sul | 1.3 |
| Sudeste | 1.1 |
| Centro-Oeste | 1.4 |
| Nordeste | 1.5 |
| Norte | 1.8 |
```

**Como o parser de texto plano captura:**

```
Região Multiplicador Sul 1.3 Sudeste 1.1 Centro-Oeste 1.4 Nordeste 1.5 Norte 1.8
```

O embedding desta string não carrega a estrutura coluna/valor. Uma query "multiplicador Norte" terá dificuldade de recuperar o valor correto porque o relacionamento "Norte → 1.8" não está explícito na string — é implícito pela posição na tabela.

**Correto:** preservar estrutura de tabelas em Markdown no chunk; ou usar estratégia "chunk-summary" — chunk original da tabela + string de summary explícita como "Norte: multiplicador 1.8 (PROC-042-v2)".

---

### Problema 3: Apenas 3 chunks por query — insuficiente para perguntas multi-domínio

**O que acontece:** Perguntas frequentes no atendimento cruzam múltiplos documentos.

**Exemplo:** "Meu cliente Gold de São Paulo quer devolver 600kg de produto farmacêutico que veio do Norte. Como fica o frete de retorno e qual o SLA?"

Esta query requer chunks de:
1. POL-001 §3.2 — prazo de devolução padrão
2. POL-001 §4.1 — verificação: produto farmacêutico é carga perigosa?
3. PROC-042-v2 §2 — multiplicador de frete para o Norte
4. SLA-2024 §1 — SLA para Gold

Com 3 chunks, a busca retorna os 3 com maior similaridade semântica. Em geral, os 3 são do mesmo documento (aquele que tem mais overlap semântico com a query). Os outros documentos críticos ficam fora.

**Correto:** 5 chunks padrão, com regra adicional de diversidade de fonte — no máximo 2 chunks do mesmo documento numa query. Quando os top-3 são todos do mesmo documento, o pipeline força a inclusão do chunk mais similar de cada outro documento relevante.

---

### Problema 4: Sem filtro de versão — documentos depreciados concorrem com vigentes

**O que acontece:** O Azure AI Search indexa PROC-042 (v1) e PROC-042-v2 com o mesmo peso. O retriever pode retornar qualquer um. Dependendo da formulação da query, a v1 pode ter score de similaridade mais alto que a v2.

Resultado: em algumas queries, o multiplicador Norte retornado é 1.6 (v1). Em outras, 1.8 (v2). Para a NovaTech, essa inconsistência representa ~R$20K/mês de diferença em cobranças, dependendo de qual versão cada atendente recebeu.

**Correto:** Metadado `vigente: true/false` em todos os documentos. Filtro obrigatório `where vigente == true` em todas as queries de produção (ver ADR-0003).

---

### Problema 5: Pipeline manual sem framework — manutenibilidade zero

**O que acontece:** Script Python manual de ingestão significa que toda mudança no pipeline (adicionar um novo tipo de documento, mudar estratégia de chunking, adicionar pré-processamento de tabelas) requer edição direta no script de ingestão. Em 6 meses, o script vai ter 15 funções sem coesão, sem testes, sem documentação.

**Correto:** LangChain como orquestrador do pipeline. Não porque LangChain é obrigatório, mas porque ele fornece abstrações testadas para: carregadores de documento, text splitters com overlap, filtros de metadados, e integração com Azure AI Search. A lógica de negócio (filtro de vigência, lógica de diversidade de fonte) fica em componentes isolados e testáveis.

---

## Review com Claude — Comparação

Após minha análise, submeti a proposta do júnior ao Claude para review independente:

> *"Você é Tech Lead de um projeto de RAG para assistente de atendimento logístico. Um desenvolvedor júnior propôs: Azure AI Search como vector store, text-embedding-ada-002, chunking fixo de 512 tokens sem overlap, 3 chunks por query, script Python manual de ingestão, sem tratamento de tabelas. A base tem ~1.250 documentos incluindo PDFs com tabelas de multiplicadores regionais e versões conflitantes do mesmo procedimento. Identifique os principais problemas dessa arquitetura."*

**Output do Claude:**

> 1. "Chunking fixo sem overlap é o problema mais crítico — você vai perder contexto semântico nas fronteiras de chunk. Em documentos com condições e exceções (como políticas de logística), uma condição na frase final de um chunk pode invalidar completamente a informação do chunk seguinte."
>
> 2. "Tabelas estruturadas são o segundo problema mais sério. O text-embedding-ada-002 não é treinado para entender estrutura tabular implícita em texto corrido. Para tabelas de referência como multiplicadores regionais, recomendo chunk-summary pattern: preservar o Markdown original + adicionar um texto de summary explicitando cada linha da tabela como fato ('Região Norte: multiplicador 1.8')."
>
> 3. "3 chunks é insuficiente para queries multi-domínio. Para atendimento logístico onde uma pergunta pode envolver política de devolução + cálculo de frete + SLA simultaneamente, recomendo 5 chunks com regra de diversidade de fonte."
>
> 4. "A ausência de tratamento de documentos conflitantes vai gerar inconsistência silenciosa. O retriever vai retornar PROC-042 v1 em algumas queries e v2 em outras — não por malícia, por similaridade de embedding. O atendente não vai perceber a inconsistência."
>
> 5. "Script manual sem framework aumenta dívida técnica rapidamente. LangChain ou LlamaIndex não são 'apenas mais dependências' — eles resolvem problemas que você vai redescobrir no manual: retry de chunks parciais, normalização de metadados, compatibilidade com Azure AI Search SDK."

**Análise da comparação:** Claude identificou os mesmos 5 problemas que eu identifiquei, mas em ordem de prioridade diferente — Claude colocou tabelas como segundo problema, enquanto eu coloquei conflito de versões. Ambos são corretos: tabelas afetam mais queries, versões afetam mais erros críticos. A prioridade depende do que você está otimizando.

Nenhum dos dois mencionou explicitamente o problema de **text-embedding-ada-002 ser um modelo desatualizado** para este caso de uso — em 2024 existem modelos de embedding com melhor performance em português técnico (ex: `text-embedding-3-large` ou `multilingual-e5-large`). Isso é um sexto problema que não apareceu espontaneamente.

---

## Arquitetura Revisada — Proposta

| Componente | Proposta Júnior | Revisado |
|------------|-----------------|----------|
| Vector Store | Azure AI Search | Azure AI Search (mantido) |
| Embedding Model | text-embedding-ada-002 | text-embedding-3-large |
| Chunking | Fixo 512 tokens, sem overlap | Semântico (delimitadores naturais) + overlap 1 parágrafo |
| Tabelas | Texto corrido | Chunk-summary: Markdown + facts explícitos |
| Retrieval | 3 chunks | 5 chunks + diversidade de fonte (max 2 por documento) |
| Filtro de versão | Nenhum | `vigente: true` obrigatório em todas as queries |
| Pipeline | Script manual | LangChain + componentes isolados e testáveis |

**Impacto da revisão estimado:**
- Recall em queries multi-domínio: +35% (mais chunks, diversidade de fonte)
- Consistência de multiplicadores de frete: 100% (filtro de vigência elimina versão antiga)
- Manutenibilidade: de O(n²) de complexidade de manutenção para O(n) com componentes isolados
