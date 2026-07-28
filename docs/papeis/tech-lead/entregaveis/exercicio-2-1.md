# Exercício 2.1 — AGENTS.md: Criação, Teste e Refinamento

**Autor:** Rafael Costa — Tech Lead  
**Data:** 2026-07-28

---

## Parte 1 — AGENTS.md v1 (Versão Inicial)

*Versão inicial criada com base nas definições de cada papel. Este arquivo seria a raiz do repositório `novatech-assistant/AGENTS.md`.*

```markdown
# AGENTS.md — NovaTech Assistant

> Este arquivo é lido por todo agente de IA (Copilot, Claude Code) antes de gerar qualquer artefato neste repositório.
> Segue o formato máquina-legível. Cada seção define as regras de uma dimensão do projeto.
> Última atualização: 2026-07-28 — versão 1.0

---

## Project Overview

**Projeto:** novatech-assistant — Assistente RAG para atendentes de logística da NovaTech  
**Stack:** TypeScript 5 + Azure Functions v4 + Azure Cognitive Search + Azure OpenAI (GPT-4o)  
**Módulos:**
- `pipeline-ingestao` — indexação e re-indexação de documentos normativos
- `query-endpoint` — recebimento de queries e geração de respostas com citação de fonte
- `feedback-api` — recebimento e armazenamento de feedback dos atendentes
- `teams-bot` — integração com Microsoft Teams (canal de atendimento)
- `painel-web` — painel React para supervisores (métricas e revisão de respostas)
- `shared` — tipos, constantes e utilitários compartilhados

**Estrutura de diretórios relevantes:**
- `/src/` — código fonte
- `/specs/[módulo]/` — requirements.md, plan.md, tasks.md por módulo
- `/skills/` — foundation/, domain/, artifact/
- `/tests/` — testes unitários e de integração
- `/docs/adr/` — Architecture Decision Records
- `/docs/pull-requests/` — PRs (arquivos markdown)

---

## Tech Stack & Architecture

### Regras de TypeScript

- `strict: true` obrigatório — sem exceções
- Sem `any` explícito — use `unknown` + narrowing
- Tipos de domínio: `src/shared/types.ts` — não redefina localmente
- Constantes de produto: `src/shared/config.ts` — não hardcode

### Logging

```typescript
// CORRETO: pino com campos estruturados
const logger = pino({ name: "nome-do-serviço" });
logger.info({ campo }, "evento.descricao");

// PROIBIDO
console.log(...);
console.error(...);
```

### Azure Functions v4

- Handler: `export const funcName = app.http(...)` — não use o padrão v3 com `module.exports`
- Validação de input: Zod no início do handler antes de qualquer lógica de negócio
- Error handling: erros de validação → 400; erros de infra → 500 com log pino; guardrail violation → 200 com resposta padrão

### Testes

- Framework: Vitest
- Mocks de APIs externas: msw (Mock Service Worker) — nunca mock direto de módulo
- Cobertura mínima: 80% de linha em `src/functions/` e `src/services/`
- Testes de integração: arquivo `*.integration.test.ts` — separados dos unitários

---

## Coding Standards

### Commits (Conventional Commits)

```
type(scope): descrição imperativa em inglês

[corpo opcional]
[ai-generated]    ← obrigatório para commits com código gerado por agente
```

Types válidos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`  
Scope: slug do módulo ou `shared`

### PRs

- Arquivo obrigatório: `docs/pull-requests/PR-NNNN.md` criado antes do primeiro commit na branch
- Conteúdo mínimo: objetivo, lista de mudanças, tasks implementadas, checklist de gate

### Nomenclatura

- Arquivos de código: kebab-case (`response-builder.ts`, `search-service.ts`)
- Variáveis e funções: camelCase
- Types e interfaces: PascalCase
- Constantes: UPPER_SNAKE_CASE

### Escopo Permitido para Agentes

Agentes podem modificar: `/src`, `/specs`, `/skills`, `/tests`, `/docs/pull-requests`  
Agentes NÃO podem modificar: `/docs/adr`, `AGENTS.md`, `.mcp/`, arquivos raiz (`.env`, `package.json`, `tsconfig.json`)

---

## Product Rules & Guardrails

> Veja: [Product Rules & Guardrails section] — [inserir conteúdo da seção PS aqui no AGENTS.md real]

---

## Testing Standards

> Veja: [Testing Standards section] — [inserir conteúdo da seção QA aqui no AGENTS.md real]

---

## Project Management Rules

> Veja: [Project Management Rules section] — [inserir conteúdo da seção DM aqui no AGENTS.md real]

---

## Build & Deploy

### Build

```bash
npm run build          # tsc --project tsconfig.json
npm run test           # vitest run
npm run test:coverage  # vitest run --coverage
npm run lint           # eslint src/ --ext .ts
```

### Deploy

- Deploy é feito via Azure DevOps pipeline (`.azure-pipelines/`)
- Agentes NÃO fazem deploy — apenas preparam notas de release em `docs/releases/`
- Ambiente de staging: `novatech-assistant-stg`
- Ambiente de produção: `novatech-assistant-prd`
- Variáveis de ambiente: Azure Key Vault — nunca em `.env` commitado
```

---

## Parte 2 — Teste com Copilot: Tarefa de Referência e Output

### Tarefa enviada ao Copilot com AGENTS.md v1 ativo

**Prompt:**

> "Crie um novo endpoint Azure Function `POST /api/feedback` que recebe `{ attendantId: string, questionId: string, rating: 'correct' | 'incorrect', comment?: string }` e salva no Azure Table Storage. Siga as regras do AGENTS.md."

**Output gerado pelo Copilot (condensado):**

```typescript
// src/functions/feedback/handler.ts
import { app, HttpRequest, HttpResponseInit, InvocationContext } from "@azure/functions";
import { z } from "zod";
import pino from "pino";
import { TableClient } from "@azure/data-tables";

const logger = pino({ name: "feedback-handler" });

const FeedbackSchema = z.object({
  attendantId: z.string().min(1),
  questionId: z.string().min(1),
  rating: z.enum(["correct", "incorrect"]),
  comment: z.string().optional(),
});

export const feedbackHandler = app.http("feedback", {
  methods: ["POST"],
  authLevel: "function",
  handler: async (req: HttpRequest, ctx: InvocationContext): Promise<HttpResponseInit> => {
    const body = await req.json();
    const parsed = FeedbackSchema.safeParse(body);

    if (!parsed.success) {
      logger.warn({ errors: parsed.error.issues }, "feedback.validation-error");
      return { status: 400, jsonBody: { error: "invalid-request", details: parsed.error.issues } };
    }

    const client = TableClient.fromConnectionString(
      process.env.AZURE_STORAGE_CONNECTION_STRING!,
      "feedback"
    );

    await client.createEntity({
      partitionKey: parsed.data.attendantId,
      rowKey: `${parsed.data.questionId}-${Date.now()}`,
      ...parsed.data,
    });

    logger.info({ attendantId: parsed.data.attendantId, questionId: parsed.data.questionId }, "feedback.saved");

    return { status: 201, jsonBody: { ok: true } };
  },
});
```

---

## Parte 3 — Análise Crítica do Output

### O que funcionou

1. **Seguiu o padrão Azure Functions v4** (`app.http(...)` — não o v3 com `module.exports`)
2. **Usou Zod para validação** e verificou com `safeParse` antes de qualquer lógica
3. **Usou pino para logging** com campos estruturados — sem `console.log`
4. **Retornou 400 para validação inválida** — correto conforme o AGENTS.md
5. O Copilot adicionou `authLevel: "function"` sem ser solicitado — bom padrão de segurança

### Problemas Encontrados

**Problema 1: `process.env.AZURE_STORAGE_CONNECTION_STRING!` hardcoded no handler**

O handler instancia o `TableClient` diretamente com a connection string do environment. Isso:
- Quebra a testabilidade (teste precisa de variável de ambiente real ou mock de `process.env`)
- Dificulta troca de cliente em testes (msw não intercepta Table Storage SDK diretamente)
- Viola o padrão de injeção de dependência do projeto

**Esperado:** o `TableClient` deve ser injetado como dependência (ou criado em um módulo de infraestrutura separado), e o teste passa um mock.

**Problema 2: Ausência de tratamento de erro para a chamada ao Table Storage**

A linha `await client.createEntity(...)` não está em `try-catch`. Uma falha de rede ou quota excedida gera exceção não capturada que sobe para o runtime das Azure Functions como erro 500 sem log contextual.

**Esperado:** envolver em try-catch, logar com pino (`logger.error({ err }, "feedback.save-error")`), e retornar 500 com corpo estruturado.

**Problema 3: `rowKey` usa `Date.now()` — não determinístico em testes**

`rowKey: ${parsed.data.questionId}-${Date.now()}` gera um rowKey diferente a cada execução. Em testes de integração, fica impossível verificar se a entidade foi salva com o rowKey correto sem mockar o tempo.

**Melhor abordagem:** gerar o rowKey a partir de um campo determinístico (ex: hash do `attendantId + questionId + rating`) ou passar o `rowKey` como input da operação de storage.

---

## Parte 4 — AGENTS.md v2 (Após Análise)

As seções que precisaram de atualização após os problemas encontrados:

```markdown
## Coding Standards (adições ao v1)

### Injeção de Dependência em Handlers

Handlers de Azure Function NÃO devem instanciar clientes de serviço diretamente (TableClient, SearchClient, etc.).
Clientes são criados em `src/infrastructure/clients.ts` e injetados como parâmetro da função de handler testável.

```typescript
// CORRETO
export async function processFeedback(
  data: FeedbackInput,
  tableClient: TableClient  // ← injetado
): Promise<void> { ... }

// PROIBIDO
export const feedbackHandler = app.http("feedback", {
  handler: async (req, ctx) => {
    const client = new TableClient(...); // instancia direto no handler
  }
});
```

### Tratamento de Erros em Chamadas de Infra

Toda chamada a serviço externo (Azure Storage, Azure Search, Azure OpenAI) DEVE estar em try-catch:

```typescript
try {
  await client.createEntity(entity);
  logger.info({ ... }, "operation.success");
} catch (err) {
  logger.error({ err, context }, "operation.error");
  throw err; // deixa o handler retornar 500 com log
}
```

### Determinismo em Identificadores Gerados

Identificadores gerados em runtime (rowKeys, IDs) DEVEM ser derivados de campos de entrada, não de `Date.now()` ou `Math.random()`.
Use UUIDs determinísticos (ex: UUIDv5) ou hashes quando um identificador único é necessário.
```

---

**Reflexão sobre o processo:**

A diferença entre o v1 e o v2 do AGENTS.md ilustra o valor do ciclo de teste com agentes reais. Regras abstratas ("escreva código testável") não são suficientes — o Copilot seguiu todas as regras explícitas do v1 e ainda gerou código com problemas. As adições no v2 são derivadas diretamente dos problemas observados: cada nova regra tem um contraexemplo concreto, não uma instrução genérica.

O AGENTS.md é um artefato vivo — cada sprint de desenvolvimento pode revelar padrões não cobertos que precisam ser codificados.
