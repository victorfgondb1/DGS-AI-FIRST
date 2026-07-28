# ADRs — Decisões Arquiteturais do Assistente NovaTech

**Autor:** Lucas Andrade — Tech Lead (DB1)  
**Data:** 2026-07-28

---

# ADR-0001: Escolha do Modelo de LLM

## Status: Aceito

## Contexto

Volume operacional: 320 chamados/dia × 60% com consulta = 192 consultas/dia. Cada consulta envolve: system prompt (~900 tokens) + 4-5 chunks (~2.000 tokens) + pergunta (~100 tokens) + resposta gerada (~400 tokens). Total por query: ~3.400 tokens.

Volume mensal: 192 × 30 × 3.400 = ~19,7M tokens/mês.

Restrições do cliente: NovaTech tem licenças Microsoft 365 E3 e Azure provisionado. Compliance exige que dados não saiam do ambiente Azure da NovaTech (dados de atendimento ao cliente são considerados sensíveis).

Alternativas avaliadas: Azure OpenAI (GPT-4o), Claude via API (Anthropic), modelos open-source via Ollama.

## Decisão

**Azure OpenAI (GPT-4o) como modelo de geração.**

## Consequências

**Positivas:**
- Roda inteiramente no ambiente Azure da NovaTech — dado não sai do tenant
- Integração nativa com Azure AI Search, que será usado como vector store em produção
- Suporte Microsoft disponível para a NovaTech (já têm contrato enterprise)
- Janela de contexto de 128K tokens — suficiente para o volume de chunks necessários

**Negativas:**
- Custo por token mais alto que modelos menores: estimativa ~$39/mês para o volume atual (19,7M tokens × $2/1M tokens input)
- Menos flexibilidade de configuração do que um modelo local
- Dependência de disponibilidade do serviço Azure OpenAI (SLA 99,9%)

**Por que não Ollama/modelos open-source:** Requer infraestrutura de GPU própria. A NovaTech não tem ambiente de GPU disponível e o custo de provisionar supera a economia em tokens. Além disso, modelos open-source no nível de GPT-4o em português técnico são escassos.

**Por que não Claude via API:** Claude tem performance comparável ou superior em português técnico, mas exige que os dados saiam do ambiente Azure para a API da Anthropic — incompatível com a restrição de compliance do cliente.

## Alternativas Consideradas

| Alternativa | Vantagem | Por que descartada |
|-------------|----------|-------------------|
| Claude via API | Performance em português | Dados fora do Azure |
| Ollama (Mistral) | Custo zero de tokens | Sem GPU, latência alta |
| Azure OpenAI GPT-3.5 | Custo menor | Qualidade em casos de exceção insuficiente |

---

**Devil's advocate (Claude):**

> *"Argumente contra a escolha do GPT-4o no Azure. O que poderia fazer essa decisão ser errada?"*

**Resposta do Claude:** "O principal argumento contra é que você está pagando por 128K de janela de contexto numa aplicação que usa 4-5K por query. Você poderia usar GPT-4o-mini (70-80% mais barato) para a maioria das queries e reservar GPT-4o apenas para queries com conflito de versão ou exceções complexas. Além disso, o custo de $39/mês parece baixo, mas em escala (NovaTech crescendo 2x), você chega a $78/mês — ainda barato, mas o padrão arquitetural de 'um modelo para tudo' pode não escalar."

**Resposta incorporada:** Adicionada nota no documento de arquitetura: modelo pode ser revisado para GPT-4o-mini em queries simples com router baseado em complexidade da pergunta. Decisão atual é GPT-4o por simplicidade de implementação — revisão agendada para revisão de 3 meses.

---

# ADR-0002: Estratégia de Gerenciamento de Contexto

## Status: Aceito

## Contexto

O assistente será usado no Teams com sessões persistentes. Um atendente pode fazer 15-20 perguntas na mesma sessão durante um turno. Sem política de contexto, a qualidade das respostas degrada progressivamente à medida que o histórico cresce e ocupa espaço que deveria ser dos chunks relevantes.

O problema é assimétrico: a degradação é silenciosa (não há erro, a resposta ainda "parece certa") e só aparece em uso real prolongado — não em testes automatizados com queries isoladas.

## Decisão

**Contexto com janela deslizante de 3 turnos de histórico, máximo de 5 chunks por query, threshold de similaridade mínimo de 0.30.**

**Anatomia do contexto por query (orçamento fixo):**

| Componente | Tokens | Tipo |
|------------|--------|------|
| System prompt + guardrails | ~900 | Estático |
| Metadados do cliente (tier, ID) | ~100 | Dinâmico (por sessão) |
| Histórico (últimos 3 turnos) | ~1.200 | Dinâmico (cresce, depois trunca) |
| Chunks recuperados (5 × 400 tokens) | ~2.000 | Dinâmico (por query) |
| Pergunta atual | ~150 | Dinâmico |
| Buffer para resposta | ~2.000 | Reserva |
| **Total** | **~6.350** | |

Orçamento total: 6.350 tokens. GPT-4o tem 128K — a margem é enorme, mas o orçamento fixo garante comportamento previsível independente do modelo futuro.

## Consequências

**Positivas:**
- Comportamento de qualidade previsível do início ao fim do turno
- Se o contexto da sessão crescer, o truncamento é explícito e transparente ao atendente
- Facilita testes de regressão: o contexto por query é determinístico

**Negativas:**
- Com 3 turnos de histórico, o assistente pode "esquecer" algo dito na pergunta 1 quando estiver na pergunta 8
- Em conversas com alta dependência de contexto anterior (raras, mas existem), a janela deslizante pode degradar a coerência

**Mitigação do negativo:** Quando o histórico é truncado, o assistente inclui aviso: "Esta sessão tem mais de 3 interações — contexto anterior foi resumido para manter qualidade. Se precisar referenciar uma consulta anterior, reformule a pergunta."

## Estratégia para Perguntas Multi-domínio

Quando uma pergunta cruza múltiplos temas (ex: "qual o SLA para um cliente Gold que precisa devolver uma carga perigosa?"), o pipeline aumenta o número de chunks para 6-7 e prioriza chunks de documentos distintos. O re-ranqueamento garante que o chunk mais relevante de cada domínio (POL-001, SLA-2024) fica no início do bloco de contexto.

## Alternativas Consideradas

| Estratégia | Vantagem | Por que descartada |
|------------|----------|-------------------|
| Histórico completo | Máxima coerência | Degradação inevitável em sessões longas |
| Sem histórico | Máxima estabilidade | Perde coerência em perguntas de follow-up |
| Resumo comprimido | Coerência sem tamanho fixo | Complexidade de implementação alta para V1 |

---

**Devil's advocate (Claude):**

> *"Argumente contra a janela de 3 turnos. Quais são os cenários onde isso vai falhar na prática?"*

**Resposta do Claude:** "Cenário crítico: o atendente está num chamado complexo sobre devolução + frete + SLA combinados. Na pergunta 2, o atendente forneceu o contexto do cliente (tier Gold, carga 800kg, Nordeste). Na pergunta 5, pergunta 'então qual seria o custo total?' — mas o contexto do cliente já saiu da janela (pergunta 2 foi truncada). O assistente não sabe mais que é um cliente Gold com 800kg no Nordeste, e vai pedir para repetir o contexto, frustrando o atendente."

**Resposta incorporada:** Adicionada sugestão de investigar na revisão de 3 meses: "sticky context" — campos como tier do cliente e carga atual permanecem fixos na sessão mesmo quando o histórico de turnos é truncado. Para V1, a janela de 3 turnos é suficiente para cobertura de 90% dos casos.

---

# ADR-0003: Tratamento de Documentos Contraditórios

## Status: Aceito

## Contexto

A NovaTech confirmou a existência de pelo menos um par de documentos contraditórios: PROC-042 (v1) e PROC-042-v2 com multiplicadores de frete diferentes para todas as regiões. Há indicação de que outros procedimentos possam ter versões conflitantes.

Um pipeline de RAG sem política de tratamento de contradições indexa ambas as versões igualmente, e o retriever retorna qualquer uma das duas baseado em similaridade semântica — sem garantia de consistência entre queries.

Opções consideradas:
1. Manter apenas a versão mais recente por data de modificação do arquivo
2. Manter ambas com metadado de vigência explícito (`vigente: true/false`)
3. Delegar a decisão ao LLM com instrução no prompt

## Decisão

**Opção 2: manter ambas com metadado de vigência, filtrar na busca por `vigente: true`.**

A versão depreciada é mantida no índice (mas filtrada nas queries) para auditoria: se um atendente questionar uma cobrança histórica feita com o multiplicador v1, a equipe pode recuperar o documento que estava vigente na época.

## Consequências

**Positivas:**
- Consultas em produção sempre retornam apenas a versão vigente
- Histórico auditável — documentos depreciados não são deletados, apenas filtrados
- Processo claro: uma decisão humana (quem tem autoridade para marcar `vigente`) define o comportamento do sistema

**Negativas:**
- Requer um passo de curadoria antes da ingestão — não é possível automatizar quem é vigente
- Se a curadoria não for feita antes do go-live, a opção 2 não funciona e o pipeline fica bloqueado
- Complexidade adicional no pipeline de busca: filtro por metadado em todas as queries

**Por que não opção 1 (mais recente por data):**
Data de modificação do arquivo no SharePoint pode não refletir data de vigência. Um documento pode ter sido editado apenas para corrigir um erro tipográfico e ter data mais recente que a versão vigente real. Data de arquivo é metadata técnico, não metadata de negócio.

**Por que não opção 3 (delegar ao LLM):**
O LLM não tem como saber qual versão é vigente sem informação externa. Instruir o LLM a "usar a versão mais recente" não funciona porque o LLM recebe os chunks sem acesso à data de modificação original. E mesmo que tivesse, a decisão de vigência é de negócio — não deve ser delegada a um modelo probabilístico.

## Alternativas Consideradas

| Opção | Vantagem | Por que descartada |
|-------|----------|-------------------|
| Manter só a mais recente | Simples | Data ≠ vigência |
| Delegar ao LLM | Sem curadoria | Decisão de negócio em modelo probabilístico |
| Manter ambas sem filtro | Máxima cobertura | Respostas inconsistentes |

---

# ADR-0004: Build vs Buy para o Pipeline de RAG

## Status: Aceito

## Contexto

Duas opções principais foram avaliadas:

**Build:** Python + LangChain/LlamaIndex + ChromaDB (PoC) → Azure AI Search (produção). Mais controle, mais esforço de desenvolvimento, mais responsabilidade operacional.

**Buy (managed):** Azure AI Search + Azure OpenAI nativo + Azure AI Studio. Menos controle, menos código para manter, integração nativa com o stack da NovaTech.

Contexto decisivo: a NovaTech já tem Azure provisionado, o projeto tem prazo de 3 meses, e a equipe DB1 tem experiência em ambos os stacks.

## Decisão

**Híbrido:** Azure AI Search como vector store em produção (buy), orquestração do pipeline com Python + LangChain (build) para manter flexibilidade de chunking, re-ranqueamento e lógica de filtros de versão.

**Por que híbrido e não fully managed:** O Azure AI Studio é um bom produto para casos de uso padrão. O caso da NovaTech tem dois requisitos não-padrão que o Azure AI Studio não suporta nativamente: (1) filtro de metadado de vigência na busca (ADR-0003) e (2) lógica de índice duplo normativo/FAQ (requisito do Product Specialist). Ambos são nativos em LangChain com Azure AI Search, mas requerem customização no Azure AI Studio.

## Consequências

**Positivas:**
- Azure AI Search roda no tenant da NovaTech (compliance satisfeito)
- SLA managed do Azure para o vector store (sem necessidade de manter ChromaDB em produção)
- Lógica de pipeline em Python permite implementar filtros de versão e índice duplo nativamente
- Prova de conceito com ChromaDB (feita pelo desenvolvedor) pode ser migrada com mudança mínima de configuração

**Negativas:**
- Mais código para manter do que fully managed
- Custo do Azure AI Search ($2,5/hora para unidade básica) em addition ao GPT-4o
- Equipe precisa de familiaridade com Azure AI Search SDK

**Custo total estimado mensal:**
- GPT-4o: ~$39
- Azure AI Search (1 unidade): ~$75
- Storage para embeddings: ~$5
- **Total: ~$119/mês** — dentro do orçamento operacional esperado para uma solução enterprise

## Alternativas Consideradas

| Stack | Vantagem | Por que descartada |
|-------|----------|-------------------|
| Fully managed (Azure AI Studio) | Zero código | Não suporta requisitos não-padrão |
| Full open-source (ChromaDB em prod) | Custo zero infra | Responsabilidade operacional alta, sem SLA |
| FAISS + Python | Flexibilidade máxima | Sem persistência managed, risco de prod |
