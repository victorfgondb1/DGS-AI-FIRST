# Exercício 2.2 — SDD na Prática: tasks.md e Primeira Implementação

**Autor:** Bruno Alves — Desenvolvedor  
**Data:** 2026-07-28

---

## Parte 1 — tasks.md derivado do plan.md

*Este arquivo seria salvo em `/specs/query-endpoint/tasks.md` no repositório. Derivado do `plan.md` aprovado pelo Tech Lead.*

```markdown
---
module: query-endpoint
type: tasks
status: in-review
version: 1.0.0
last-approved-by: —
last-approved-at: —
---

# Tasks — Query Endpoint

## TASK-001-types-query-response

**Labels:** `feat` `query-endpoint` `P`  
**Estimativa:** P (<2h)  
**Dependências:** nenhuma

**Descrição:** Criar os tipos TypeScript para o contrato de entrada e saída do query endpoint.

**Critérios de aceite:**
- Dado o tipo `QueryRequest`, quando compilado com `strict: true`, então não aceita chamada sem os campos obrigatórios `question` e `attendantId`
- Dado o tipo `QueryResponse`, quando instanciado sem `source_document`, então o TypeScript emite erro de compilação (campo obrigatório, não opcional)
- Dado o enum `ClientTier`, quando usado com valor `"Platinum"`, então TypeScript emite erro de compilação
- Todos os tipos exportados de `src/shared/types.ts`

---

## TASK-002-config-constants

**Labels:** `feat` `shared` `P`  
**Estimativa:** P (<2h)  
**Dependências:** nenhuma (paralela a TASK-001)

**Descrição:** Criar `src/shared/config.ts` com constantes de produto centralizadas.

**Critérios de aceite:**
- `CONFIDENCE_THRESHOLD` = 0.70 exportado como constante tipada
- `VALID_TIERS` = array readonly `["Gold", "Silver", "Standard"]` — imutável em runtime
- `HAZARDOUS_CARGO_CLASSES` = `[1, 2, 3, 4, 5, 6]` exportado como constante
- Nenhum arquivo de lógica de negócio hardcoda esses valores — apenas importa de `config.ts`

---

## TASK-003-search-service

**Labels:** `feat` `query-endpoint` `M`  
**Estimativa:** M (2-6h)  
**Dependências:** TASK-001, TASK-002

**Descrição:** Implementar `src/services/search.ts` — serviço de busca semântica com filtro de vigência.

**Critérios de aceite:**
- Dado `searchDocuments(query, options)`, quando chamado, então inclui `filter: { vigente: true }` na chamada ao Azure Cognitive Search
- Dado chunks retornados, quando todos têm score < `CONFIDENCE_THRESHOLD`, então retorna `{ results, lowConfidence: true }`
- Dado chunk com `vigente: false` no índice, quando o filtro está ativo, então o chunk não aparece nos resultados
- Serviço testado com mock do Azure Search SDK (usando msw)

---

## TASK-004-response-validator

**Labels:** `feat` `query-endpoint` `M`  
**Estimativa:** M (2-6h)  
**Dependências:** TASK-001, TASK-002

**Descrição:** Implementar `src/services/response-validator.ts` — validação de resposta gerada antes de retornar ao cliente.

**Critérios de aceite:**
- Dado resposta com tier `"Platinum"`, quando validada, então retorna `{ valid: false, reason: "invalid-tier" }`
- Dado resposta com menção a devolução e qualquer das classes ANTT 1-6, quando validada, então retorna `{ valid: false, reason: "hazardous-cargo-return" }`
- Dado resposta com padrão `R\$ \d+` que não aparece nos chunks do contexto, quando validada, então retorna `{ valid: false, reason: "fabricated-value" }`
- Dado resposta válida, quando validada, então retorna `{ valid: true }`

---

## TASK-005-response-builder

**Labels:** `feat` `query-endpoint` `M`  
**Estimativa:** M (2-6h)  
**Dependências:** TASK-001, TASK-003, TASK-004

**Descrição:** Implementar `src/functions/query/response-builder.ts` — monta o `QueryResponse` a partir dos chunks e da resposta do LLM, validado por Zod.

**Critérios de aceite:**
- Dado response do LLM sem campo `source_document`, quando processado pelo builder, então o schema Zod rejeita o response antes de retornar
- Dado `lowConfidence: true` do search service, quando processado, então o response inclui `confidence: "low"` e texto de aviso
- O schema Zod para `QueryResponse` é derivado do tipo TypeScript de TASK-001 (sem duplicação)

---

## TASK-006-query-handler

**Labels:** `feat` `query-endpoint` `M`  
**Estimativa:** M (2-6h)  
**Dependências:** TASK-003, TASK-004, TASK-005

**Descrição:** Implementar o handler da Azure Function `POST /api/query` em `src/functions/query/handler.ts`.

**Critérios de aceite:**
- Dado request sem `question`, quando POST /api/query, então retorna 400 com mensagem de erro
- Dado request válido, quando POST /api/query, então toda a cadeia (search → build → validate) é executada antes de retornar
- Dado response invalidado pelo validator, quando ocorre, então retorna 200 com resposta padrão de restrição (não 500)
- Todo request logado com pino: `{ attendantId, question, source_document, confidence, latencyMs }`

---

## TASK-007-integration-tests

**Labels:** `test` `query-endpoint` `M`  
**Estimativa:** M (2-6h)  
**Dependências:** TASK-006

**Descrição:** Escrever testes de integração para o endpoint completo usando msw para mock do Azure OpenAI e Azure Search.

**Critérios de aceite:**
- Cenário happy path: query sobre SLA Gold retorna resposta com `source_document` e `confidence: "high"`
- Cenário baixa confiança: query com score baixo retorna `confidence: "low"` e texto de aviso
- Cenário carga perigosa: query sobre devolução de carga classe 1 retorna resposta com negativa explícita
- Cobertura de linha ≥ 80% em `src/functions/query/` medida pelo Vitest coverage
```

---

## Parte 2 — Implementação de TASK-003 (search-service)

*Primeira task implementada com suporte do Claude Code. O código abaixo seria salvo em `src/services/search.ts`.*

```typescript
import { SearchClient, SearchOptions } from "@azure/search-documents";
import pino from "pino";
import { CONFIDENCE_THRESHOLD } from "../shared/config";
import type { ChunkMetadata, SearchResult } from "../shared/types";

const logger = pino({ name: "search-service" });

interface SearchServiceOptions {
  topK?: number;
  includeLowConfidence?: boolean;
}

interface SearchServiceResult {
  results: SearchResult[];
  lowConfidence: boolean;
}

export async function searchDocuments(
  query: string,
  client: SearchClient<ChunkMetadata>,
  options: SearchServiceOptions = {}
): Promise<SearchServiceResult> {
  const { topK = 5 } = options;

  const searchOptions: SearchOptions<ChunkMetadata> = {
    top: topK,
    filter: "vigente eq true",
    select: ["id", "content", "document_code", "section", "vigente", "score"],
    includeTotalCount: false,
  };

  logger.info({ query, topK }, "search.start");

  const rawResults = await client.search(query, searchOptions);

  const results: SearchResult[] = [];

  for await (const result of rawResults.results) {
    results.push({
      id: result.document.id,
      content: result.document.content,
      document_code: result.document.document_code,
      section: result.document.section,
      score: result.score ?? 0,
      vigente: result.document.vigente,
    });
  }

  const maxScore = results.length > 0
    ? Math.max(...results.map((r) => r.score))
    : 0;

  const lowConfidence = maxScore < CONFIDENCE_THRESHOLD;

  logger.info(
    { query, resultCount: results.length, maxScore, lowConfidence },
    "search.complete"
  );

  return { results, lowConfidence };
}
```

---

## Parte 3 — Revisão Crítica do Código Gerado

### O que o Claude Code gerou bem

1. **Filtro de vigência correto:** `filter: "vigente eq true"` está no lugar certo — na `searchOptions` passada para o Azure SDK, não em pós-processamento. O filtro acontece no índice, não na memória do serviço. Isso é o comportamento correto e mais eficiente.

2. **Logging estruturado com pino:** `logger.info({ query, topK }, "search.start")` e `logger.info({ ... }, "search.complete")` seguem o padrão do projeto (não `console.log`). O log inclui `maxScore` e `lowConfidence`, que são exatamente os campos necessários para debugar os incidentes INC-02 e INC-03.

3. **`lowConfidence` como campo explícito no retorno:** Em vez de lançar exceção ou retornar um código de erro especial, o serviço retorna `{ results, lowConfidence: boolean }`. O caller decide o que fazer com essa informação — o serviço não toma a decisão de negócio.

### Problemas identificados na revisão

**Problema 1: `for await` sem tratamento de erro do stream**

O loop `for await (const result of rawResults.results)` não tem `try-catch`. Se o stream do Azure Search falhar após retornar os primeiros resultados, o serviço retorna um array parcial silenciosamente.

**Correção:**

```typescript
try {
  for await (const result of rawResults.results) {
    results.push({ ... });
  }
} catch (err) {
  logger.error({ err, query, partialResults: results.length }, "search.stream-error");
  throw err; // propaga para o handler, que loga e retorna 500 com resposta de fallback
}
```

**Problema 2: `score` pode ser `undefined` — coerção silenciosa**

`result.score ?? 0` mascara o caso onde o Azure Search não retorna score (documentos sem rankeamento, ex: busca por ID exato). O `maxScore` seria 0, `lowConfidence` seria `true`, e o atendente receberia aviso de baixa confiança para uma resposta que pode ser perfeitamente válida.

**Correção:** Documentar nos tipos que score é esperado ser sempre definido para buscas semânticas, e adicionar log de warning quando `score === undefined`:

```typescript
if (result.score === undefined) {
  logger.warn({ resultId: result.document.id }, "search.missing-score");
}
results.push({
  ...
  score: result.score ?? 0,
});
```

**Problema 3: `select` hardcoded — acoplamento frágil**

A lista `select: ["id", "content", "document_code", "section", "vigente", "score"]` é um array de strings. Se o campo `document_code` for renomeado no índice para `doc_code`, o TypeScript não detecta o erro — o Azure SDK aceita qualquer string no `select`. O erro só aparece em runtime.

**Mitigação (sem alterar a implementação agora):** Adicionar um teste de integração que valida o mapeamento de campos. Se o índice mudar, o teste falha antes do deploy.

---

**Evidência de uso do Claude Code:**

*Prompt enviado:* "Implemente `src/services/search.ts` para o projeto novatech-assistant. Este serviço recebe uma query e retorna os chunks relevantes do Azure Cognitive Search. Regras: filtrar por `vigente: true`, usar `CONFIDENCE_THRESHOLD` de `../shared/config`, usar pino para logging (nunca console.log), retornar um campo `lowConfidence: boolean` quando o score máximo for abaixo do threshold."

*Ajustes realizados:* Os três problemas descritos acima foram identificados na revisão após geração. O tratamento de erro no stream e o log de warning para score undefined foram incorporados diretamente. O problema do `select` hardcoded foi documentado como tech debt a tratar nos testes de integração (TASK-007).
