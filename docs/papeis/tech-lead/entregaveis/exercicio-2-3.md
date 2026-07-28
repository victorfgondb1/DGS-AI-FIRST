# Exercício 2.3 — Domain SKILL.md: Azure Functions Endpoint

**Autor:** Rafael Costa — Tech Lead  
**Data:** 2026-07-28

---

## Parte 1 — SKILL.md: azure-functions-endpoint

*Este arquivo seria salvo em `skills/domain/azure-functions.md`.*

```markdown
# SKILL: Azure Functions v4 — Endpoint Pattern

**Nível:** Domain  
**Versão:** 1.0.0  
**Mantida por:** Tech Lead  
**Depende de:** `skills/foundation/project-conventions.md`  
**Consumida por:** Devs ao criar novos endpoints; Copilot/Claude Code ao gerar handlers

---

## Contexto

Este projeto usa Azure Functions v4 com o model de programação baseado em `app.*` (não `module.exports`).
Todos os endpoints HTTP seguem o padrão descrito aqui. Desvios precisam de aprovação do Tech Lead.

---

## Estrutura de Diretórios por Endpoint

```
src/functions/
└── [nome-do-endpoint]/
    ├── handler.ts       ← ponto de entrada da Function — orquestra a cadeia
    ├── schema.ts        ← schemas Zod de input e output
    └── processor.ts     ← lógica de negócio — testável sem Azure Functions SDK
```

**Regra:** o `handler.ts` não contém lógica de negócio. Ele faz: (1) parse/validação, (2) chama o processor, (3) formata o response. A lógica fica no `processor.ts` para ser testada isoladamente.

---

## Template de Handler

```typescript
import { app, HttpRequest, HttpResponseInit, InvocationContext } from "@azure/functions";
import pino from "pino";
import { InputSchema } from "./schema";
import { process[NomeEndpoint] } from "./processor";

const logger = pino({ name: "[nome-do-endpoint]-handler" });

export const [nomeEndpoint]Handler = app.http("[nome-do-endpoint]", {
  methods: ["POST"],  // ou ["GET"] — nunca ambos no mesmo handler
  authLevel: "function",
  handler: async (req: HttpRequest, ctx: InvocationContext): Promise<HttpResponseInit> => {
    const startMs = Date.now();
    
    // 1. Parse e validação de input
    let body: unknown;
    try {
      body = await req.json();
    } catch {
      return { status: 400, jsonBody: { error: "invalid-json" } };
    }
    
    const parsed = InputSchema.safeParse(body);
    if (!parsed.success) {
      logger.warn({ issues: parsed.error.issues }, "[nome-do-endpoint].validation-error");
      return { status: 400, jsonBody: { error: "invalid-request", details: parsed.error.issues } };
    }
    
    // 2. Lógica de negócio (no processor)
    try {
      const result = await process[NomeEndpoint](parsed.data);
      
      logger.info(
        { latencyMs: Date.now() - startMs },
        "[nome-do-endpoint].success"
      );
      
      return { status: 200, jsonBody: result };
    } catch (err) {
      logger.error({ err, latencyMs: Date.now() - startMs }, "[nome-do-endpoint].error");
      return { status: 500, jsonBody: { error: "internal-error" } };
    }
  },
});
```

---

## Template de Schema (schema.ts)

```typescript
import { z } from "zod";

export const InputSchema = z.object({
  // campos da requisição
  exampleField: z.string().min(1),
  optionalField: z.string().optional(),
});

export const OutputSchema = z.object({
  // campos da resposta — obrigatórios por padrão
  result: z.string(),
  timestamp: z.string().datetime(),
});

export type Input = z.infer<typeof InputSchema>;
export type Output = z.infer<typeof OutputSchema>;
```

**Regra:** Types TypeScript são derivados dos schemas Zod com `z.infer<>` — nunca defina o mesmo tipo duas vezes (uma vez no Zod, uma vez no TypeScript). A fonte de verdade é o schema.

---

## Template de Processor (processor.ts)

```typescript
import pino from "pino";
import type { Input, Output } from "./schema";

const logger = pino({ name: "[nome-do-endpoint]-processor" });

// Dependências injetadas como parâmetros — não instanciadas aqui
export async function process[NomeEndpoint](
  input: Input,
  deps: { /* dependências externas */ } = {}
): Promise<Output> {
  logger.info({ input }, "[nome-do-endpoint].process.start");
  
  // lógica de negócio aqui
  
  const result: Output = { ... };
  
  logger.info({ result }, "[nome-do-endpoint].process.complete");
  return result;
}
```

**Regra de injeção de dependência:** clientes de serviço (TableClient, SearchClient) são passados como parâmetro, não instanciados dentro do processor. O handler injeta os clientes reais; os testes injetam mocks.

---

## Regras de Logging

Campos obrigatórios no log de cada request:

| Evento | Campos obrigatórios |
|--------|---------------------|
| validation-error | `issues` (array de erros Zod) |
| success | `latencyMs` |
| error | `err` (objeto de erro), `latencyMs` |

Campos proibidos: dados pessoais, connection strings, API keys, conteúdo raw de request (use hash ou truncamento).

---

## Regras de HTTP Status

| Situação | Status | Body |
|----------|--------|------|
| Input inválido (Zod falhou) | 400 | `{ error: "invalid-request", details: [...] }` |
| Recurso não encontrado | 404 | `{ error: "not-found" }` |
| Guardrail bloqueou a resposta | 200 | resposta padrão de restrição (não 422, não 403) |
| Erro de infra (Azure SDK, rede) | 500 | `{ error: "internal-error" }` |
| Sucesso | 200 ou 201 | response do processor validado pelo OutputSchema |

**Nota sobre guardrails:** respostas bloqueadas retornam 200 porque o atendente recebe uma resposta útil (mensagem de restrição). Um 403 ou 422 não é acionável para o atendente.

---

## Checklist Antes de Criar um Novo Endpoint

- [ ] Spec (tasks.md) aprovada pelo Tech Lead antes de implementar
- [ ] Diretório `src/functions/[nome]/` com handler, schema, processor separados
- [ ] Nenhuma lógica de negócio no handler.ts
- [ ] Zod schema para input e output com tipos derivados via `z.infer<>`
- [ ] Clientes injetados como dependência no processor — nunca instanciados no handler
- [ ] Logging com pino em todos os eventos relevantes (validation-error, success, error)
- [ ] Teste unitário para o processor em `tests/unit/[nome]/processor.test.ts`
- [ ] Teste de integração para o handler em `tests/integration/[nome]/handler.integration.test.ts`
- [ ] `docs/pull-requests/PR-NNNN.md` criado antes do primeiro commit
```

---

## Parte 2 — Copilot Before/After

### Before: código gerado sem a skill

*Prompt enviado sem a skill:* "Crie um endpoint Azure Function POST /api/query que recebe uma pergunta e retorna uma resposta do Azure OpenAI."

**Output gerado (antes da skill):**

```typescript
// src/query.ts — gerado sem skill, sem separação handler/processor
import { app } from "@azure/functions";
import { AzureKeyCredential, OpenAIClient } from "@azure/openai";

export const queryFunction = app.http("query", {
  methods: ["POST"],
  handler: async (req, ctx) => {
    const body = await req.json() as any;  // ← any explícito!
    const question = body.question;
    
    const client = new OpenAIClient(
      process.env.AZURE_OPENAI_ENDPOINT!,     // ← client instanciado no handler
      new AzureKeyCredential(process.env.AZURE_OPENAI_KEY!)
    );
    
    const response = await client.getChatCompletions("gpt-4o", [
      { role: "user", content: question }    // ← sem validação, sem system prompt
    ]);
    
    console.log("Query processed:", question);  // ← console.log proibido
    
    return { body: response.choices[0].message?.content };  // ← sem source_document
  },
});
```

**Problemas identificados:**
1. `as any` — viola `strict: true` do TypeScript
2. `OpenAIClient` instanciado no handler — não testável
3. `console.log` em vez de pino
4. Sem validação Zod do input
5. Sem `source_document` no response — viola guardrail G-02
6. Sem logging estruturado com `latencyMs`
7. Tudo em um único arquivo — sem separação handler/schema/processor

---

### After: código gerado com a skill ativa

*Prompt enviado com skill carregada:* "Seguindo a skill `skills/domain/azure-functions.md`, crie o endpoint `POST /api/query` que recebe `{ question: string, attendantId: string }` e retorna `{ answer: string, source_document: string, confidence: 'high' | 'low' }`."

**Output gerado (após a skill):**

```typescript
// src/functions/query/schema.ts
import { z } from "zod";

export const InputSchema = z.object({
  question: z.string().min(1).max(500),
  attendantId: z.string().min(1),
});

export const OutputSchema = z.object({
  answer: z.string(),
  source_document: z.string(),   // ← campo obrigatório — guardrail G-02
  confidence: z.enum(["high", "low"]),
});

export type QueryInput = z.infer<typeof InputSchema>;
export type QueryOutput = z.infer<typeof OutputSchema>;
```

```typescript
// src/functions/query/handler.ts
import { app, HttpRequest, HttpResponseInit, InvocationContext } from "@azure/functions";
import pino from "pino";
import { InputSchema } from "./schema";
import { processQuery } from "./processor";

const logger = pino({ name: "query-handler" });

export const queryHandler = app.http("query", {
  methods: ["POST"],
  authLevel: "function",
  handler: async (req: HttpRequest, ctx: InvocationContext): Promise<HttpResponseInit> => {
    const startMs = Date.now();
    
    let body: unknown;
    try {
      body = await req.json();
    } catch {
      return { status: 400, jsonBody: { error: "invalid-json" } };
    }
    
    const parsed = InputSchema.safeParse(body);
    if (!parsed.success) {
      logger.warn({ issues: parsed.error.issues }, "query.validation-error");
      return { status: 400, jsonBody: { error: "invalid-request", details: parsed.error.issues } };
    }
    
    try {
      const result = await processQuery(parsed.data);
      logger.info({ attendantId: parsed.data.attendantId, latencyMs: Date.now() - startMs }, "query.success");
      return { status: 200, jsonBody: result };
    } catch (err) {
      logger.error({ err, latencyMs: Date.now() - startMs }, "query.error");
      return { status: 500, jsonBody: { error: "internal-error" } };
    }
  },
});
```

```typescript
// src/functions/query/processor.ts
import pino from "pino";
import type { QueryInput, QueryOutput } from "./schema";
import type { SearchClient } from "@azure/search-documents";
import type { OpenAIClient } from "@azure/openai";

const logger = pino({ name: "query-processor" });

export async function processQuery(
  input: QueryInput,
  deps: { searchClient: SearchClient<any>; openaiClient: OpenAIClient }
): Promise<QueryOutput> {
  logger.info({ attendantId: input.attendantId }, "query.process.start");
  // implementação real usa search + completion
  // ... (lógica delegada para services injetados)
  throw new Error("not implemented — use searchDocuments + buildResponse services");
}
```

---

### Comparação e Critérios de Maturidade

| Critério | Antes da skill | Depois da skill |
|----------|---------------|-----------------|
| TypeScript strict | ✗ (`any` explícito) | ✓ (Zod + `z.infer`) |
| Separação handler/processor | ✗ (tudo no handler) | ✓ (3 arquivos) |
| Logging | ✗ (console.log) | ✓ (pino estruturado) |
| Validação de input | ✗ (sem Zod) | ✓ (safeParse antes da lógica) |
| Guardrail G-02 (source_document) | ✗ (ausente) | ✓ (campo obrigatório no schema) |
| Testabilidade | ✗ (clientes no handler) | ✓ (injeção de dependência) |
| Latência logada | ✗ | ✓ (`latencyMs`) |

**Critério de maturidade da skill:** uma skill está madura quando o código gerado com ela passa no checklist de gate review sem comentários de estrutura. A skill está desatualizada quando o code review começa a revelar padrões que ela não cobre — nesses casos, a skill deve ser atualizada antes da próxima sessão de trabalho.

---

**Evidência de uso do Claude:**

*Prompt:* "Compare dois outputs de Copilot para o mesmo endpoint Azure Function: um gerado sem skill de domínio e um com a skill. Crie uma tabela mostrando as diferenças por critério técnico. Depois, descreva o que significa uma skill de domínio estar 'madura' — como um Tech Lead sabe quando uma skill precisa ser atualizada."

*Ajuste:* O Claude listou "testabilidade" como critério mas sem explicar por que o before falha — adicionei a nota sobre injeção de dependência como o motivo concreto (o handler instancia o client, tornando impossível injetar um mock no teste).
