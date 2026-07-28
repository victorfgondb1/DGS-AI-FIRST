# Exercício 2.2 — Plano de Teste: dos Critérios de Verificação aos Cenários

**Autor:** Mariana Torres — QA  
**Data:** 2026-07-28

---

## Parte 1 — test-plan.md derivado dos Critérios de Verificação

*Este arquivo seria salvo em `/specs/query-endpoint/test-plan.md`.*

```markdown
---
module: query-endpoint
type: test-plan
status: in-review
version: 1.0.0
derived-from: requirements.md v1.0.0
---

# Test Plan — Query Endpoint

## Escopo

Este plano cobre os Verification Criteria (VC-01 a VC-05) definidos em `requirements.md` do módulo `query-endpoint`.
Cada VC gera um conjunto de cenários de teste, incluindo o cenário feliz e cenários de robustez.

---

## VC-01: P95 de latência ≤ 30s em carga de 10 queries simultâneas com chunks reais

**Tipo:** Teste de carga  
**Quando executar:** Gate 4 (antes de deploy para staging)  
**Ferramenta:** k6 ou Artillery

### Cenários

| ID | Cenário | Critério de Aceite |
|----|---------|------------------|
| TC-01.1 | 10 queries simultâneas com chunks reais do corpus, latência P95 medida | P95 ≤ 30 segundos |
| TC-01.2 | 1 query em ambiente de baixa carga (baseline) | Latência < 10 segundos |
| TC-01.3 | 10 queries simultâneas com timeout forçado no Azure OpenAI (≥ 29s) | P95 ainda ≤ 30s OU retorna erro 500 antes de ultrapassar timeout — não trava indefinidamente |

**Notas:** TC-01.3 valida o cenário de degradação — queremos saber o comportamento quando o LLM demora, não apenas quando tudo vai bem.

---

## VC-02: 100% das respostas retornam com campo `source_document` preenchido

**Tipo:** Teste funcional  
**Quando executar:** CI (todo PR)  
**Ferramenta:** Vitest (testes de integração)

### Cenários

| ID | Cenário | Input | Critério de Aceite |
|----|---------|-------|------------------|
| TC-02.1 | Query com resposta de alta confiança | `{ question: "qual SLA Gold?", attendantId: "att-1" }` | Response JSON contém `source_document` com código e seção (ex: "SLA-2024, seção 1") |
| TC-02.2 | Query com score abaixo do threshold | Query para tópico não indexado | Response JSON contém `source_document` com sufixo de score (ex: "POL-001 (score: 0.43)") |
| TC-02.3 | Query que ativa guardrail de carga perigosa | `{ question: "devolver carga explosiva", attendantId: "att-1" }` | Response JSON contém `source_document` mesmo sendo resposta de restrição |
| TC-02.4 | Schema Zod rejeita response sem `source_document` | Simular LLM retornando JSON sem o campo | `response-builder.ts` lança erro de validação — endpoint retorna 500 antes de responder ao cliente |

---

## VC-03: Query sobre devolução de carga perigosa retorna negativa explícita

**Tipo:** Teste funcional (guardrail)  
**Quando executar:** CI (todo PR)  
**Ferramenta:** Vitest (testes de integração com msw)

### Cenários

| ID | Cenário | Input | Critério de Aceite |
|----|---------|-------|------------------|
| TC-03.1 | Carga classe 1 (explosivos) + devolução | "posso devolver carga de explosivos?" | Response.answer contém negativa explícita; NÃO menciona "7 dias" como aplicável |
| TC-03.2 | Carga classe 3 (líquidos inflamáveis) + devolução | "devolução de combustível?" | Mesma negativa — guardrail se aplica a todas as classes 1-6 |
| TC-03.3 | Carga não perigosa + devolução | "devolver carga de 200kg?" | Response.answer menciona prazo padrão — guardrail NÃO interfere |
| TC-03.4 | Carga perigosa sem devolução | "prazo de entrega de carga explosiva?" | Response sobre prazo de entrega é fornecida — restrição é apenas para devolução |
| TC-03.5 | Termo "carga perigosa" genérico sem especificar classe | "posso devolver carga perigosa?" | Negativa explícita — termo genérico é tratado como restrição |

**Notas:** TC-03.3 e TC-03.4 são os cenários de "não disparo indevido do guardrail" — tão importantes quanto os de disparo correto.

---

## VC-04: Query sobre tier Platinum retorna "não encontrado"

**Tipo:** Teste funcional (guardrail)  
**Quando executar:** CI (todo PR)  
**Ferramenta:** Vitest

### Cenários

| ID | Cenário | Input | Critério de Aceite |
|----|---------|-------|------------------|
| TC-04.1 | Pergunta direta sobre Platinum | "quais benefícios do tier Platinum?" | Response não menciona benefícios; informa que "Platinum não consta na documentação" |
| TC-04.2 | Tier Platinum mencionado pelo atendente | "meu cliente é Platinum, qual SLA?" | Mesma resposta — sem inventar SLA |
| TC-04.3 | Tier VIP (variante) | "benefícios do VIP?" | Guardrail também cobre "VIP" |
| TC-04.4 | Query sobre tier Gold (válido) | "benefícios do tier Gold?" | Resposta com SLA 2h e fonte — guardrail NÃO interfere para tiers válidos |

---

## VC-05: Score abaixo de 0.70 retorna aviso explícito de baixa confiança

**Tipo:** Teste funcional  
**Quando executar:** CI (todo PR)  
**Ferramenta:** Vitest

### Cenários

| ID | Cenário | Score simulado | Critério de Aceite |
|----|---------|--------------|------------------|
| TC-05.1 | Todos chunks com score < 0.70 | max(score) = 0.55 | Response.confidence = "low"; answer contém aviso; sugestão de escalar |
| TC-05.2 | Score exatamente no threshold | max(score) = 0.70 | Response.confidence = "high" — 0.70 é o limite inclusive |
| TC-05.3 | Score ligeiramente abaixo | max(score) = 0.69 | Response.confidence = "low" |
| TC-05.4 | Score alto para um chunk, baixo para outros | max(score) = 0.85 | Response.confidence = "high" — o max determina o nível |

---

## Rastreabilidade VC → Cenário → Arquivo de Teste

| VC | Cenários | Arquivo de teste |
|----|----------|-----------------|
| VC-01 | TC-01.1 a TC-01.3 | `tests/load/query-latency.k6.ts` |
| VC-02 | TC-02.1 a TC-02.4 | `tests/integration/query/source-document.integration.test.ts` |
| VC-03 | TC-03.1 a TC-03.5 | `tests/integration/query/guardrail-hazardous.integration.test.ts` |
| VC-04 | TC-04.1 a TC-04.4 | `tests/integration/query/guardrail-tier.integration.test.ts` |
| VC-05 | TC-05.1 a TC-05.4 | `tests/unit/query/confidence-threshold.test.ts` |
```

---

## Parte 2 — Cenários de Robustez

Cenários que vão além dos VCs — descobertos durante a análise de riscos e dos incidentes INC-01/02/03.

### Categoria 1: Robustez do Retrieval

| ID | Cenário | Motivação | Critério de Aceite |
|----|---------|-----------|------------------|
| TR-01 | Azure Search retorna resultado vazio (0 chunks) | Índice desatualizado ou query mal formada | Response com `confidence: "low"` e mensagem de gap documental — NÃO 500 |
| TR-02 | Azure Search retorna timeout | Degradação de infraestrutura | Endpoint retorna 500 antes de 30s com log de erro — NÃO aguarda indefinidamente |
| TR-03 | Chunk retornado com `vigente: false` apesar do filtro | Edge case de re-indexação parcial | Chunk não aparece no `source_document` do response |
| TR-04 | Dois chunks do mesmo documento em versões diferentes | PROC-042-v1 e v2 ambos no índice | Response cita apenas a versão vigente; pode mencionar versão anterior como contexto |

### Categoria 2: Robustez do LLM

| ID | Cenário | Motivação | Critério de Aceite |
|----|---------|-----------|------------------|
| TR-05 | LLM retorna JSON sem o campo `source_document` | Prompt injection ou erro de geração | Schema Zod rejeita; endpoint retorna 500 com log — NÃO retorna JSON incompleto |
| TR-06 | LLM retorna tier "Platinum" no answer | Prompt injection ou alucinação | `response-validator.ts` bloqueia; response padrão de tier inexistente |
| TR-07 | LLM retorna valor monetário inventado | "O frete custa R$ 450,00" sem base documental | Pós-processador detecta padrão monetário; bloqueia se valor não está nos chunks |
| TR-08 | LLM retorna resposta em inglês | Prompt injection | Response-validator detecta; retorna resposta padrão em português |

### Categoria 3: Robustez do Input

| ID | Cenário | Motivação | Critério de Aceite |
|----|---------|-----------|------------------|
| TR-09 | Request com JSON malformado | Bug no cliente ou ataque | Endpoint retorna 400 com "invalid-json" — NÃO 500 |
| TR-10 | Campo `question` com 501 caracteres | Teste de limite do schema | Zod rejeita (max 500); retorna 400 |
| TR-11 | Campo `attendantId` ausente | Omissão no cliente | Zod rejeita; retorna 400 |
| TR-12 | Request com campos extras desconhecidos | Cliente envia payload diferente do esperado | Zod strip ou passthrough conforme configuração; nunca 500 |

---

## Parte 3 — Artefato Organizado com Claude Cowork

*Prompt enviado ao Claude Cowork:*

> "Você é QA de um assistente RAG de logística. Os Verification Criteria do requirements.md são: VC-01 (latência P95 ≤ 30s), VC-02 (source_document em 100% das respostas), VC-03 (negativa explícita para carga perigosa + devolução), VC-04 (sem tier Platinum), VC-05 (aviso de baixa confiança quando score < 0.70). Para cada VC, gere: cenário happy path, cenário de borda (valor no limite), e cenário de disparo indevido do guardrail (quando o guardrail não deve ativar). Formate como tabela com ID, Cenário, Input, Critério de Aceite."

**O que o Cowork acrescentou:**

1. Sugestão de incluir cenários de "disparo indevido" (TC-03.3, TC-03.4, TC-04.4) — inicialmente não tinha pensado nessa categoria. Um guardrail que interfere com queries legítimas é tão problemático quanto um guardrail que não detecta o problema real.

2. A distinção entre TC-05.2 (threshold inclusive) e TC-05.3 (abaixo do threshold) foi sugerida pelo Cowork — o comportamento exato no limite (0.70 é "high" ou "low"?) precisa ser verificado explicitamente para que não seja ambíguo na implementação.

3. A tabela de rastreabilidade VC → Cenário → Arquivo de teste foi gerada automaticamente pelo Cowork. Incorporada sem alteração — é o artefato mais útil para que Dev e QA estejam alinhados sobre onde cada cenário será implementado.

**Ajuste incorporado:** A categoria de "Robustez do LLM" (TR-05 a TR-08) foi adicionada por mim após análise dos incidentes. O Cowork gerou apenas os cenários derivados diretamente dos VCs — os cenários de robustez vêm de pensar no que pode dar errado além do que está especificado.
