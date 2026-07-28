# Exercício 2.3 — Artifact SKILL.md: create-integration-test e Review Checklist

**Autor:** Mariana Torres — QA  
**Data:** 2026-07-28

---

## Parte 1 — Artifact SKILL.md: create-integration-test

*Este arquivo seria salvo em `skills/artifact/create-integration-test.md`.*

```markdown
# SKILL: Create Integration Test

**Nível:** Artifact  
**Versão:** 1.0.0  
**Mantida por:** QA  
**Depende de:** `skills/foundation/project-conventions.md`, `skills/domain/zod-validation.md`  
**Quando usar:** Ao criar um novo arquivo `*.integration.test.ts` para um handler de Azure Function

---

## O Que Esta Skill Produz

Um arquivo de teste de integração que:
1. Usa msw para interceptar chamadas HTTP às APIs externas (Azure OpenAI, Azure Search)
2. Testa o handler completo — do input HTTP ao output JSON
3. Cobre: happy path, validação de input, guardrails, e pelo menos um cenário de erro de infra
4. NÃO usa `vi.mock()` de módulos — apenas msw

---

## Pré-requisitos

Antes de executar esta skill, verifique:
- [ ] O handler existe em `src/functions/[módulo]/handler.ts`
- [ ] O `requirements.md` do módulo está aprovado (status: `approved`)
- [ ] O `test-plan.md` existe em `specs/[módulo]/test-plan.md` (ou criar agora)
- [ ] Os cenários de teste foram definidos com IDs (TC-NN.N ou TR-NN)

---

## Passo a Passo

### Passo 1: Identificar as APIs externas que o handler chama

Leia `src/functions/[módulo]/handler.ts` e `src/functions/[módulo]/processor.ts`.
Liste cada URL de API externa. Você vai criar um handler msw para cada uma.

Exemplo para `query-endpoint`:
- Azure OpenAI: `POST https://*.openai.azure.com/openai/deployments/*/chat/completions*`
- Azure Search: `POST https://*.search.windows.net/indexes/*/docs/search*`

---

### Passo 2: Criar os handlers msw

```typescript
// No arquivo de teste
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";

// Handler feliz (happy path)
const openaiSuccessHandler = http.post(
  "https://*.openai.azure.com/openai/deployments/*/chat/completions*",
  () => HttpResponse.json({
    choices: [{ message: { content: "resposta do modelo", role: "assistant" } }],
    usage: { prompt_tokens: 100, completion_tokens: 50, total_tokens: 150 },
  })
);

const searchSuccessHandler = http.post(
  "https://*.search.windows.net/indexes/*/docs/search*",
  () => HttpResponse.json({
    value: [{
      id: "chunk-1",
      content: "Conteúdo relevante do documento.",
      document_code: "POL-001",
      section: "3.2",
      vigente: true,
      "@search.score": 0.87,
    }],
    "@odata.count": 1,
  })
);

const server = setupServer(openaiSuccessHandler, searchSuccessHandler);
```

---

### Passo 3: Configurar o ciclo de vida do servidor

```typescript
import { beforeAll, afterAll, afterEach } from "vitest";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**OBRIGATÓRIO:** `onUnhandledRequest: "error"` — detecta quando o código chama uma API não mockada.
**OBRIGATÓRIO:** `afterEach(() => server.resetHandlers())` — evita vazamento de handlers entre testes.

---

### Passo 4: Criar os cenários de teste

Para cada ID de cenário no test-plan.md, crie um `it()`:

```typescript
describe("[NomeHandler] integration", () => {

  // Happy path
  describe("VC-02: source_document presente", () => {
    it("deve retornar source_document preenchido quando query tem resposta de alta confiança", async () => {
      // Arrange
      const req = new Request("https://localhost/api/query", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ question: "qual SLA Gold?", attendantId: "att-001" }),
      });
      
      // Act — chamar o handler diretamente
      const response = await queryHandler(req, createMockContext());
      const body = await response.jsonBody;
      
      // Assert
      expect(response.status).toBe(200);
      expect(body.source_document).toMatch(/POL-001|SLA-2024/);
      expect(body.confidence).toBe("high");
    });
  });
  
  // Cenário de borda — baixa confiança
  describe("VC-05: baixa confiança", () => {
    it("deve retornar confidence: 'low' quando search retorna score abaixo do threshold", async () => {
      // Override do handler para simular baixa confiança
      server.use(
        http.post("https://*.search.windows.net/indexes/*/docs/search*", () =>
          HttpResponse.json({
            value: [{ id: "c1", content: "irrelevante", document_code: "X", section: "1", vigente: true, "@search.score": 0.35 }],
          })
        )
      );
      
      const req = new Request("https://localhost/api/query", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ question: "pergunta sem resposta", attendantId: "att-001" }),
      });
      
      const response = await queryHandler(req, createMockContext());
      const body = await response.jsonBody;
      
      expect(body.confidence).toBe("low");
      expect(body.source_document).toBeTruthy(); // G-02: obrigatório mesmo com baixa confiança
    });
  });
  
  // Erro de infra
  describe("robustez: erro de infra", () => {
    it("deve retornar 500 quando Azure Search retorna erro de rede", async () => {
      server.use(
        http.post("https://*.search.windows.net/indexes/*/docs/search*", () =>
          HttpResponse.error() // simula falha de rede
        )
      );
      
      const req = new Request("https://localhost/api/query", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ question: "qualquer coisa", attendantId: "att-001" }),
      });
      
      const response = await queryHandler(req, createMockContext());
      
      expect(response.status).toBe(500);
    });
  });
});
```

---

### Passo 5: Helper para criar o contexto da Azure Function

```typescript
import type { InvocationContext } from "@azure/functions";

function createMockContext(): InvocationContext {
  return {
    invocationId: "test-invocation-id",
    functionName: "test-function",
    extraInputs: { get: () => undefined },
    extraOutputs: { set: () => undefined },
    log: () => {},
    warn: () => {},
    error: () => {},
    trace: () => {},
    debug: () => {},
    info: () => {},
  } as unknown as InvocationContext;
}
```

---

### Passo 6: Verificar a cobertura

Execute:
```bash
npm run test:coverage -- tests/integration/[módulo]
```

Critério: ≥ 80% de linha em `src/functions/[módulo]/` e `src/services/`.

Se a cobertura estiver abaixo, identifique quais linhas não foram cobertas e adicione um cenário correspondente.

---

## Checklist de Conclusão

- [ ] `onUnhandledRequest: "error"` configurado
- [ ] `afterEach(() => server.resetHandlers())` presente
- [ ] Happy path coberto
- [ ] Pelo menos um cenário de guardrail coberto
- [ ] Pelo menos um cenário de erro de infra (HttpResponse.error())
- [ ] Cobertura ≥ 80% em funções/serviços do módulo
- [ ] Nenhum `vi.mock()` no arquivo
- [ ] Nomes dos `it()` seguem padrão "deve X quando Y"
```

---

## Parte 2 — Review Checklist com o Cowork

*Processo de revisão do arquivo de testes de integração com Claude Cowork.*

---

### Checklist de Revisão Aplicado

O QA usa o Claude Cowork para revisar os testes de integração antes de aprovar o Gate 4. O checklist abaixo é o output estruturado da revisão.

**Prompt enviado ao Cowork:**

> "Você é QA revisando um arquivo de testes de integração para um handler Azure Function que é um assistente RAG. Aplique o seguinte checklist e identifique: (1) cenários obrigatórios ausentes, (2) asserções que não verificam o que afirmam, (3) configurações de msw incorretas, (4) dependências de estado entre testes. Responda item a item."

---

### Output do Cowork (simulado para o módulo query-endpoint)

**Revisor:** Claude Cowork  
**Arquivo revisado:** `tests/integration/query/handler.integration.test.ts` (hipotético)  

---

**Item 1: Cenários obrigatórios ausentes**

- ✓ Happy path (TC-02.1): presente
- ✓ Baixa confiança (TC-05.1): presente  
- ⚠ Guardrail carga perigosa (TC-03.1): **ausente** — o test-plan define 5 cenários para VC-03 e o arquivo cobre apenas 1
- ⚠ Validação de input ausente (TR-09): **ausente** — request com JSON malformado não está coberto
- ✓ Erro de infra (TR-01): presente

**Ação:** Adicionar TC-03.2 a TC-03.5 e TR-09 antes da aprovação do Gate 4.

---

**Item 2: Asserções que não verificam o que afirmam**

```typescript
// Asserção vaga encontrada no arquivo:
expect(body).toBeTruthy(); // linha 47
```

- ⚠ `expect(body).toBeTruthy()` — um objeto vazio `{}` é truthy. A asserção não verifica se os campos obrigatórios estão presentes. Substituir por:
```typescript
expect(body.source_document).toBeTruthy();
expect(body.confidence).toMatch(/^(high|low)$/);
expect(body.answer).toBeTypeOf("string");
```

---

**Item 3: Configurações de msw incorretas**

- ✓ `onUnhandledRequest: "error"`: presente
- ✓ `afterEach(() => server.resetHandlers())`: presente
- ⚠ **Handler glob muito amplo**: um dos handlers usa `http.post("*")` — captura qualquer POST, incluindo chamadas internas do próprio handler ao sistema de logging. Refinar para URL específica da Azure API.

---

**Item 4: Dependências de estado entre testes**

- ✓ Nenhum estado global mutável compartilhado detectado
- ✓ `server.use()` dentro de `it()` com reset no `afterEach` — padrão correto
- ⚠ O helper `createMockContext()` usa o mesmo `invocationId` em todos os testes (`"test-invocation-id"`). Se o handler usar o `invocationId` para deduplificação ou logging correlacionado, dois testes com o mesmo ID podem interferir em asserções de log. Recomendação: gerar ID único por chamada (`crypto.randomUUID()` ou contador).

---

### Resultado da Revisão

| Categoria | Problemas encontrados | Bloqueio para Gate 4? |
|-----------|----------------------|----------------------|
| Cenários ausentes | 2 (TC-03.x, TR-09) | ✗ Não — podem ser adicionados antes do merge |
| Asserções vagas | 1 | ✗ Não — correção simples |
| Configuração msw | 1 (handler glob) | ✓ Sim — pode mascarar chamadas não intencionais |
| Dependência de estado | 1 (invocationId fixo) | ✗ Não — baixo risco para este handler |

**Decisão do QA:** Aprovação condicional — o handler glob no msw deve ser corrigido antes do merge. Os demais itens podem ser resolvidos em PR de follow-up com task dedicada.

---

**Reflexão sobre o uso do Cowork:**

O valor do Cowork na revisão de testes está nos itens 2 e 3 — asserções vagas e configurações incorretas são difíceis de ver na leitura humana porque o código *parece* certo. Um `expect(body).toBeTruthy()` em linha 47 de um arquivo de 200 linhas passa despercebido; o Cowork leu o arquivo e sinalizou o padrão.

A limitação: o Cowork não sabe quais cenários são obrigatórios sem o test-plan. Ele identificou "TC-03 ausente" apenas porque o test-plan foi fornecido no prompt. Sem o contexto do test-plan, a revisão teria sido superficial — validando sintaxe e padrões, não completude de cobertura.
