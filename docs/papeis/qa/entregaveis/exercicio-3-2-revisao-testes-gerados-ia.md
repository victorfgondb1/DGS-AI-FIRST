# Exercício 3.2 — Revisão Crítica dos Testes Gerados por IA

**Autor:** Camila Santos — QA  
**Data:** 2026-07-28

---

## Parte 1 — Minha Revisão (Antes do Claude)

*Avaliação independente dos 3 testes gerados pelo Copilot, com base no AGENTS.md e nos requisitos do domínio.*

---

### Teste 1 — Query endpoint (assertions vagas)

```typescript
it('should return a response', async () => {
  const res = await request(app).post('/api/query').send({ question: 'prazo devolução' });
  expect(res.status).toBe(200);
  expect(res.body).toBeDefined();
});
```

**O que testa:** Que o endpoint retorna status 200 e que o body existe.

**O que falha em testar:**
- Não verifica se a resposta tem o campo `answer` preenchido
- Não verifica se `source_document` está presente (requisito crítico — é o campo que motivou o structured output)
- Não verifica se a resposta menciona "7 dias" ou "POL-001" — a pergunta tem uma resposta esperada específica
- `expect(res.body).toBeDefined()` é verdadeiro para `{}` (objeto vazio) ou `{ answer: null }` — não testa nada útil

**Risco se o teste passa mas o código está errado:**
- O endpoint poderia retornar `{ answer: "", source_document: "" }` e o teste passaria
- O endpoint poderia retornar `{ error: "timeout" }` com status 200 e o teste passaria
- O guardrail que bloqueia respostas sem source_document poderia ser removido e o teste continuaria passando

**Classificação:** Insuficiente — teste de fumaça sem valor de regressão real.

---

### Teste 2 — Edge case com question vazia

```typescript
it('should handle empty question', async () => {
  const res = await request(app).post('/api/query').send({ question: '' });
  expect(res.status).toBe(400);
});
```

**O que testa:** Que o endpoint rejeita uma question vazia com 400.

**O que falha em testar:**
- É um teste de validação de input, não de domínio — testa que o sistema não aceita input inválido, que é básico
- Não testa nenhuma pergunta do domínio de logística: nenhum SLA, nenhuma carga perigosa, nenhum frete
- Não testa o comportamento do assistente com perguntas ambíguas mas não vazias (ex: "frete?" sem outros dados)
- A descrição "edge cases" promete mais do que o teste entrega — só há um edge case, e é trivial

**Risco se o teste passa mas o código está errado:**
- O teste passaria mesmo se o retrieval estivesse completamente quebrado (retornando sempre documentos errados)
- O teste passaria mesmo se o assistente alucinasse em perguntas de frete ou SLA
- Falsa sensação de segurança: o arquivo é chamado "edge cases" mas não cobre nenhum edge case real do domínio

**Classificação:** Incompleto — valida validação de input, ignora comportamento de domínio.

---

### Teste 3 — Feedback endpoint com mock permissivo

```typescript
it('should save feedback', async () => {
  const mockCreate = jest.fn().mockResolvedValue({ id: '123' });
  const res = await request(app).post('/api/feedback').send({
    queryId: 'q1', rating: 5, comment: 'great'
  });
  expect(res.status).toBe(200);
  expect(mockCreate).toHaveBeenCalled();
});
```

**O que testa:** Que o mock é chamado e que o status é 200.

**Problemas:**

1. **Mock nunca é conectado ao código:** `mockCreate` é criado mas não substitui o `container.items.create` real em nenhum lugar. O teste pode estar chamando o Cosmos de verdade (ou falhando silenciosamente) — `expect(mockCreate).toHaveBeenCalled()` passaria sempre como falso positivo se a asserção não fosse verificada corretamente, ou o mock simplesmente não intercepta nada.

2. **`rating: 5` — dado fora do schema:** O schema do feedback-handler define `rating` como `z.enum(["correct", "incorrect"])`. Enviar `5` deveria retornar 400 de validação. Se o teste espera 200 e o teste passa, significa que ou a validação Zod não está implementada, ou o teste está passando pelo motivo errado.

3. **`jest.fn()` em projeto que usa Vitest:** O AGENTS.md e o projeto usam Vitest como framework. `jest.fn()` não existe em Vitest — deveria ser `vi.fn()`. Um teste que usa `jest` em projeto Vitest ou falha na importação ou funciona por compatibilidade acidental, mas é inconsistente e pode quebrar com atualizações.

4. **Status 200 esperado, mas o código correto retornaria 201:** A versão corrigida do feedback-handler retorna `201 Created` para criação. O teste espera `200` — após a correção do handler, o teste falharia, mesmo com código correto.

**Risco se o teste passa mas o código está errado:**
- O Zod pode não estar validando o `rating` — feedback com dado inválido entra no Cosmos
- O `attendantEmail` pode estar sendo logado (dado pessoal) e o teste não detecta
- O mock desconectado significa que o Cosmos real pode estar sendo chamado no CI, gerando escrita real em staging

**Classificação:** Perigoso — mock desconectado mascara comportamento real, dado de teste viola schema, inconsistência de framework.

---

### Sumário da Minha Revisão

| Teste | Classificação | Principal problema |
|-------|--------------|-------------------|
| 1 | Insuficiente | Assertions vagas — não verifica conteúdo |
| 2 | Incompleto | Não exercita domínio real |
| 3 | Perigoso | Mock não conectado, dado fora de schema, jest vs Vitest |

**Observação sobre o framework:** Os testes usam `jest` (`jest.fn()`, `describe`/`it` jest-style), mas o projeto usa **Vitest**. Isso é inconsistência com o AGENTS.md e com a estrutura do repositório. Em Vitest, a API equivalente é `vi.fn()`. Um time novo que leia esses testes pode não identificar que o framework está errado — e testes que "passam" com compatibilidade acidental são difíceis de depurar.

---

## Parte 2 — Revisão do Claude

*Prompt enviado ao Claude:*

> "Revise estes 3 testes de integração. O projeto usa Vitest (não jest), TypeScript strict, Zod para validação de feedback com rating como enum('correct','incorrect'). Identifique problemas em cada teste: o que o teste não verifica, qual o risco se o teste passa e o código está errado, e se há inconsistências com o framework."

**Problemas identificados pelo Claude:**

**Teste 1:**
- Status 200 + body definido não verifica correctitude da resposta
- Não checa `source_document` — o campo mais crítico do structured output
- Sugestão: verificar conteúdo da resposta (presença de prazo, fonte, confidence_score)

**Teste 2:**
- Testa validação de input, não comportamento de domínio
- Não há nenhuma pergunta sobre logística real
- Sugestão: adicionar testes com perguntas de SLA, frete, carga perigosa

**Teste 3:**
- `jest.fn()` em projeto Vitest — inconsistência identificada
- Mock não está conectado ao handler real — `expect(mockCreate).toHaveBeenCalled()` é falso positivo
- `rating: 5` deveria retornar 400 se Zod está implementado
- Status 200 vs 201 — handler correto retorna 201

---

## Parte 3 — Comparação

| Problema | Eu identifiquei | Claude identificou |
|---------|-----------------|-------------------|
| Teste 1: assertions vagas | ✅ | ✅ |
| Teste 1: source_document não verificado | ✅ | ✅ |
| Teste 2: não exercita domínio | ✅ | ✅ |
| Teste 3: mock desconectado | ✅ | ✅ |
| Teste 3: rating=5 viola schema | ✅ | ✅ |
| Teste 3: jest vs Vitest | ✅ | ✅ |
| Teste 3: status 200 vs 201 | ✅ | ✅ |

Convergência total — os dois chegaram aos mesmos problemas. Nenhuma divergência.

---

## Parte 4 — Teste 1 Reescrito

*Reescrito com verificação real de conteúdo e usando Vitest.*

```typescript
// tests/integration/query-endpoint.test.ts
import { describe, it, expect } from "vitest";
import request from "supertest";
import { app } from "../../src/app";

describe("query endpoint — devolução standard", () => {
  it("should return correct return deadline with valid source", async () => {
    const res = await request(app)
      .post("/api/query")
      .send({ question: "Qual o prazo de devolução para produtos standard?" });

    // Status correto
    expect(res.status).toBe(200);

    // Structured output: campos obrigatórios presentes
    expect(res.body).toHaveProperty("answer");
    expect(res.body).toHaveProperty("source_document");
    expect(res.body).toHaveProperty("confidence_score");

    // Conteúdo correto: prazo de 7 dias, fonte POL-001
    expect(res.body.answer).toMatch(/7\s+dias/i);
    expect(res.body.source_document).toMatch(/POL-001/);

    // confidence_score no range válido
    expect(res.body.confidence_score).toBeGreaterThanOrEqual(0);
    expect(res.body.confidence_score).toBeLessThanOrEqual(1);

    // source_document não é o fallback de erro
    expect(res.body.source_document).not.toBe("__safe-fallback__");
  });
});
```

**Por que é melhor:**
- Verifica que o conteúdo da resposta está correto ("7 dias"), não apenas que existe
- Verifica que a fonte citada é POL-001 (documento normativo correto para devolução)
- Verifica que confidence_score está no range válido — se o schema Zod falhar, este teste falha
- Verifica que a resposta não é a `SAFE_RESPONSE` (fallback de erro) — se o guardrail bloqueou indevidamente, este teste falha
- Usa `vitest` (framework correto do projeto), não `jest`

**Diferença prática:** Na versão original, remover a lógica de retrieval completamente e retornar `{}` faria o teste passar. Na versão reescrita, esse cenário causa falha em 3 asserções diferentes.
