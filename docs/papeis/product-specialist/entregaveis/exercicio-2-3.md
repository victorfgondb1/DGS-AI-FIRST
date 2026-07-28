# Exercício 2.3 — Seção Product Rules & Guardrails para AGENTS.md

**Autor:** Ana Ferreira — Product Specialist  
**Data:** 2026-07-28

---

## Entregável: seção pronta para o AGENTS.md

O bloco abaixo é a seção `Product Rules & Guardrails` do AGENTS.md do repositório `novatech-assistant`.

---

```markdown
## Product Rules & Guardrails

> Esta seção instrui agentes de IA sobre as regras de produto e os guardrails do assistente NovaTech.
> Todo código gerado por agente que afete o comportamento do assistente DEVE estar alinhado com estas regras.
> Fonte de verdade: `/specs/query-endpoint/requirements.md` e `/docs/adr/`.

### Regras de Comportamento do Assistente

As regras abaixo são derivadas dos guardrails formalizados pelo Product Specialist.
Ao gerar código que afete responses, prompts ou lógica de retrieval, os agentes DEVEM respeitar estas regras.

**DEVE:**

1. `DEVE incluir source_document`: Todo response JSON do assistente DEVE ter o campo `source_document` preenchido com o identificador do documento e seção consultados. Campo obrigatório mesmo quando `confidence: "low"`. Implementado via Zod schema em `src/functions/query/response-builder.ts` — agentes não devem remover esse campo do schema.

2. `DEVE citar fonte em texto`: Toda afirmação factual na resposta em linguagem natural deve incluir a referência no formato `(Fonte: CÓDIGO, seção X.X)`. Instrução presente no system prompt em `/prompts/system-prompt.md` — agentes que editam o system prompt não devem remover esta instrução.

3. `DEVE verificar vigência no retrieval`: O pipeline de busca DEVE filtrar chunks por `vigente: true` antes de construir o contexto. Implementado em `src/services/search.ts` com parâmetro `filter: { vigente: true }`. Agentes que modificam a lógica de search NÃO devem remover esse filtro.

4. `DEVE bloquear resposta com carga perigosa + devolução`: Se a query detectar termos de carga perigosa (classes 1-6 ANTT) junto com solicitação de devolução, a resposta DEVE incluir negativa explícita antes de qualquer informação sobre prazos. Lógica em `src/services/response-validator.ts`.

5. `DEVE retornar aviso de baixa confiança`: Quando max(score) dos chunks recuperados < 0.70, a resposta DEVE incluir o campo `confidence: "low"` e prefixo de aviso no texto. Threshold definido na constante `CONFIDENCE_THRESHOLD` em `src/shared/config.ts`.

**NÃO DEVE:**

1. `NÃO DEVE gerar valores numéricos sem fonte`: Código de geração de resposta NÃO DEVE calcular ou interpolar valores de frete, prazos ou SLAs a partir de parciais. O assistente informa o multiplicador e instrui o atendente a consultar o sistema transacional para o valor base.

2. `NÃO DEVE aceitar tier inválido`: O response-validator NÃO DEVE deixar passar respostas contendo os termos "Platinum", "VIP" ou qualquer tier além de Gold, Silver e Standard. Allowlist de tiers em `src/shared/config.ts` na constante `VALID_TIERS`.

3. `NÃO DEVE usar chunk com vigente: false como fonte`: O campo `source_document` no response JSON NÃO DEVE referenciar documento com `vigente: false`. Agentes que modificam o prompt-builder devem preservar a ordenação de chunks por vigência.

4. `NÃO DEVE misturar inglês no texto de resposta ao atendente`: O texto no campo `answer` do response JSON DEVE estar em português formal. Campos internos de controle (`source_document`, `confidence`) são em inglês — apenas o texto visível ao atendente é português.

### Glossário de Linguagem Ubíqua

> Agentes que geram código, comentários ou documentação para este projeto DEVEM usar os termos abaixo com as definições canônicas. Não use sinônimos informais.

| Termo | Definição Canônica | Uso em Código |
|-------|-------------------|---------------|
| `hazardousCargo` | Carga classificada nas classes 1-6 ANTT (explosivos, gases, líquidos inflamáveis, sólidos inflamáveis, oxidantes, tóxicos). Não elegível para devolução pelo processo padrão. | Nome de campo: `isHazardousCargo: boolean` |
| `specialFreight` | Frete para carga acima de 500kg. Aplica multiplicador regional definido em PROC-042-v2. | Nome de variável: `isSpecialFreight: boolean` |
| `regionalMultiplier` | Fator aplicado ao valor base do frete por região de destino. Valores em PROC-042-v2, seção 2. Não confundir com `baseValue` (não disponível nos documentos). | Nome de campo: `regionalMultiplier: number` |
| `clientTier` | Categoria de SLA do cliente. Valores válidos: `"Gold"` (SLA 2h), `"Silver"` (SLA 4h), `"Standard"` (SLA 8h). Sem `"Platinum"` — não existe. | TypeScript enum: `ClientTier = "Gold" \| "Silver" \| "Standard"` |
| `activeDocument` | Documento com `vigente: true` no índice. Única fonte válida para respostas. | Campo: `vigente: boolean` em `ChunkMetadata` |
| `confidenceScore` | Score de similaridade semântica entre query e chunk (0-1). Threshold mínimo para resposta: 0.70 (constante `CONFIDENCE_THRESHOLD`). | Campo: `score: number` em `SearchResult` |
| `sourceDocument` | Identificador composto: código do documento + seção (ex: `"POL-001, seção 3.2"`). Campo obrigatório no response JSON. | Campo: `source_document: string` em `QueryResponse` |
| `attendant` | Usuário do assistente — funcionário da NovaTech. Não é o cliente final. | Contexto de log: `attendantId: string` |

### Restrições que Afetam Geração de Código

1. **Schema de resposta é imutável sem aprovação do PS:**
   O type `QueryResponse` em `src/shared/types.ts` define o contrato de response. Qualquer alteração que adicione, remova ou renomeie campos neste type DEVE ser aprovada pelo Product Specialist antes do merge. O campo `source_document` é obrigatório e não pode virar opcional.

2. **Constantes de produto ficam em `src/shared/config.ts`:**
   `CONFIDENCE_THRESHOLD`, `VALID_TIERS`, `HAZARDOUS_CARGO_CLASSES` — agentes não devem hardcodar esses valores no código de lógica de negócio. Devem importar de `config.ts`.

3. **Pós-processamento de resposta é obrigatório:**
   Todo response do assistente passa por `src/services/response-validator.ts` antes de ser retornado. Agentes que geram handlers de endpoint não devem contornar este passo.

4. **Threshold de confiança não é ajustável sem análise de impacto:**
   A constante `CONFIDENCE_THRESHOLD = 0.70` foi definida após análise do INC-03. Qualquer alteração neste valor deve ser acompanhada de evidência de que a mudança não cria falsos positivos (respostas fabricadas) ou falsos negativos (silêncio excessivo).

### Referências a Specs no Repositório

- Requirements do query endpoint: `/specs/query-endpoint/requirements.md`
- Guardrails formalizados (documento de produto): `/docs/product/guardrails.md`
- Documento de vigência (ADR): `/docs/adr/0003-tratamento-documentos-contraditórios.md`
- Contexto budget (ADR): `/docs/adr/0002-estrategia-de-contexto.md`
- System prompt versionado: `/prompts/system-prompt.md`
```

---

## Evidência de Uso do Claude

**Prompt enviado ao Claude:**

> "Você é Product Specialist escrevendo a seção 'Product Rules & Guardrails' do AGENTS.md de um assistente RAG de logística. Esta seção será lida por agentes de IA como Copilot e Claude Code. Ela deve conter: regras de comportamento do assistente (DEVE/NÃO DEVE), um glossário de linguagem ubíqua com nomes de campos TypeScript correspondentes, e restrições que afetam geração de código (ex: campos obrigatórios no response JSON). Referencie arquivos reais do repositório: src/shared/types.ts, src/services/response-validator.ts, src/shared/config.ts, src/functions/query/response-builder.ts."

**Iterações:**

1. O Claude gerou o glossário sem a coluna "Uso em Código" — adicionei a coluna com os nomes de tipo/campo TypeScript correspondentes, tornando o glossário diretamente acionável por um Copilot que gera código.

2. A seção de restrições original era genérica ("não altere o schema sem aprovação"). Especifiquei qual campo é imutável (`source_document`) e por que — sem essa especificidade, um agente não sabe o que "alterar o schema" significa na prática.

3. Adicionei a seção "Referências a Specs no Repositório" — ausente no output original. Um agente que encontrar uma dúvida sobre um guardrail precisa saber onde buscar mais detalhes, não apenas o que fazer.
