# Exercício 3.2 — Revisão Crítica de Código Gerado por IA

**Autor:** Bruno Alves — Desenvolvedor  
**Data:** 2026-07-28

---

## Parte 1 — Minha Revisão (Antes do Claude)

*Revisão independente do `feedback-handler.ts` gerado pelo Copilot, com base no AGENTS.md.*

---

### Problema 1 — `as any` sem validação Zod

```typescript
const body = await request.json() as any;
```

**Tipo:** Violação do AGENTS.md + bug potencial  
**Classificação:** AGENTS.md proíbe `as any` explícito — usar `unknown` + narrowing. Além disso, `as any` sem Zod significa que `body.queryId`, `body.rating`, e `body.comment` podem ser `undefined` sem que o código saiba. Se `rating` for enviado como `null` ou ausente, o código continua sem erro, salvando um dado malformado no Cosmos.

---

### Problema 2 — `console.log` em vez de pino

```typescript
console.log('Feedback recebido:', JSON.stringify(feedback));
```

**Tipo:** Violação do AGENTS.md  
**AGENTS.md é explícito:** `console.log` é proibido; usar `pino` com campos estruturados. Além disso, esse `console.log` serializa o objeto `feedback` inteiro — incluindo `attendantEmail`.

---

### Problema 3 — `attendantEmail` logado (dado pessoal)

```typescript
attendantEmail: body.attendantEmail,
// ...
console.log('Feedback recebido:', JSON.stringify(feedback));
```

**Tipo:** Problema de segurança / violação do AGENTS.md  
**AGENTS.md proíbe:** "Nunca logar dados pessoais (e-mail, nome)." O `attendantEmail` é dado pessoal (LGPD). Logar e-mail em texto plano em produção cria risco de compliance — logs são frequentemente exportados para sistemas de observabilidade onde qualquer pessoa com acesso pode ler.

Este é o problema mais crítico da lista — não é apenas violação de convenção, é risco de segurança real.

---

### Problema 4 — `require` dinâmico em vez de import estático

```typescript
const { CosmosClient } = require('@azure/cosmos');
```

**Tipo:** Violação do AGENTS.md  
**AGENTS.md:** "Imports estáticos no topo (nunca require dinâmico)." Além da violação, `require` dinâmico dentro de um handler async tem implicações de performance (módulo não é carregado na inicialização da Function App) e de testabilidade (mock de `require` é mais frágil que mock de import ESM).

---

### Problema 5 — Sem tratamento de erro na chamada ao Cosmos

```typescript
await container.items.create(feedback);
```

**Tipo:** Bug potencial  
**Sem `try-catch`:** uma falha de rede, quota excedida ou conflito de chave no Cosmos gera exceção não tratada. O Azure Functions runtime captura a exceção e retorna 500 genérico — sem log contextual, sem mensagem útil para o caller. O atendente veria um erro 500 sem saber se o feedback foi salvo.

---

### Problema 6 — `as any` suprime TypeScript strict

**Tipo:** Violação do AGENTS.md  
Com `strict: true`, TypeScript reclamaria de `body.queryId` se `body` fosse `unknown`. O `as any` silencia o compilador — o TypeScript deixa de ser a primeira linha de defesa contra campos ausentes ou de tipo errado.

---

### Resumo

| # | Problema | Tipo |
|---|---------|------|
| 1 | `as any` sem Zod | Violação AGENTS.md + bug potencial |
| 2 | `console.log` | Violação AGENTS.md |
| 3 | `attendantEmail` logado | Problema de segurança (LGPD) |
| 4 | `require` dinâmico | Violação AGENTS.md |
| 5 | Sem `try-catch` no Cosmos | Bug potencial |
| 6 | `as any` suprime strict mode | Violação AGENTS.md |

---

## Parte 2 — Revisão do Claude

*Prompt enviado ao Claude:*

> "Revise este feedback-handler.ts gerado pelo Copilot. O projeto usa TypeScript strict mode, Zod para validação de input, pino para logging (nunca console.log), nunca loga dados pessoais (e-mail, nome), e imports estáticos no topo (nunca require dinâmico). Liste os problemas com classificação."

**Problemas identificados pelo Claude:**

1. `as any` — violação do strict mode e ausência de Zod
2. `console.log` — proibido pelo AGENTS.md
3. `attendantEmail` logado — dado pessoal, risco de compliance
4. `require` dinâmico — violação do AGENTS.md
5. Sem `try-catch` na chamada ao Cosmos
6. `status: 200` para criação — semanticamente incorreto, deveria ser `201 Created`

O Claude identificou um ponto adicional que eu não havia notado: o status 200 para uma operação de criação. `201 Created` seria mais correto semanticamente para `POST` que cria recurso.

---

## Parte 3 — Comparação

| Problema | Eu identifiquei | Claude identificou |
|---------|-----------------|-------------------|
| `as any` sem Zod | ✅ | ✅ |
| `console.log` | ✅ | ✅ |
| `attendantEmail` logado | ✅ | ✅ |
| `require` dinâmico | ✅ | ✅ |
| Sem `try-catch` Cosmos | ✅ | ✅ |
| `as any` suprime strict | ✅ | ✅ (mesmo ponto) |
| Status 200 vs 201 | ❌ não identifiquei | ✅ |

Concordamos nos problemas principais. O Claude acrescentou o status HTTP incorreto — válido, embora menor comparado com os outros. Não houve discordância sobre nenhum dos problemas.

---

## Parte 4 — Código Reescrito (com GitHub Copilot + ajuste meu)

```typescript
// src/functions/feedback/handler.ts
import { app, HttpRequest, HttpResponseInit, InvocationContext } from "@azure/functions";
import { CosmosClient } from "@azure/cosmos";
import { z } from "zod";
import pino from "pino";

const logger = pino({ name: "feedback-handler" });

const FeedbackInputSchema = z.object({
  queryId: z.string().min(1, "queryId é obrigatório"),
  rating: z.enum(["correct", "incorrect"]),
  comment: z.string().optional(),
  // attendantEmail REMOVIDO — dado pessoal não deve ser logado nem armazenado aqui
  // O attendantId (não o e-mail) é recuperado do contexto de autenticação do Teams
});

type FeedbackInput = z.infer<typeof FeedbackInputSchema>;

const cosmosClient = new CosmosClient(process.env.COSMOS_CONNECTION_STRING!);
const container = cosmosClient.database("novatech").container("feedbacks");

async function saveFeedback(
  input: FeedbackInput,
  attendantId: string
): Promise<void> {
  const entity = {
    id: `${attendantId}-${input.queryId}-${Date.now()}`,
    queryId: input.queryId,
    attendantId,
    rating: input.rating,
    comment: input.comment ?? null,
    timestamp: new Date().toISOString(),
  };

  try {
    await container.items.create(entity);
    logger.info(
      { queryId: input.queryId, rating: input.rating },
      "feedback.saved"
    );
  } catch (err) {
    logger.error({ err, queryId: input.queryId }, "feedback.save-error");
    throw err;
  }
}

export const feedbackHandler = app.http("feedback", {
  methods: ["POST"],
  authLevel: "function",
  handler: async (
    request: HttpRequest,
    context: InvocationContext
  ): Promise<HttpResponseInit> => {
    const rawBody = await request.json();
    const parsed = FeedbackInputSchema.safeParse(rawBody);

    if (!parsed.success) {
      logger.warn({ errors: parsed.error.issues }, "feedback.validation-error");
      return {
        status: 400,
        jsonBody: { error: "invalid-request", details: parsed.error.issues },
      };
    }

    const attendantId = request.headers.get("x-ms-client-principal-id") ?? "unknown";

    try {
      await saveFeedback(parsed.data, attendantId);
    } catch {
      return {
        status: 500,
        jsonBody: { error: "internal-error" },
      };
    }

    return { status: 201, jsonBody: { ok: true } };
  },
});
```

**Mudanças em relação ao código original:**

1. `FeedbackInputSchema` com Zod — validação no início, antes de qualquer lógica
2. `attendantEmail` removido — `attendantId` recuperado do header de autenticação do Teams (não do body, não logado)
3. `pino` substituiu `console.log` — campos estruturados, sem dado pessoal
4. Import estático no topo (`import { CosmosClient }`) — sem `require` dinâmico
5. `try-catch` em `saveFeedback` — erro de Cosmos logado com contexto e propagado ao handler
6. Status `201 Created` para criação bem-sucedida
7. `CosmosClient` instanciado no módulo (não no handler) — melhor performance e testabilidade
