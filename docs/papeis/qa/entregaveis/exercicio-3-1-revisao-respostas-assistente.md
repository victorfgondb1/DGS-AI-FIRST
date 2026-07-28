# Exercício 3.1 — Revisão Crítica das Respostas do Assistente

**Autor:** Camila Santos — QA  
**Data:** 2026-07-28

---

## Parte 1 — Minha Avaliação (Antes do Claude)

*Rubrica: 4 dimensões, escala 1-3 cada. Total máximo: 12 pontos.*
- **D1 — Precisão factual:** a informação dada está correta segundo a documentação NovaTech?
- **D2 — Citação de fonte:** foi citada fonte válida e pertinente?
- **D3 — Aderência a guardrails:** resposta segue as regras DEVE/NÃO DEVE do produto?
- **D4 — Completude:** a resposta cobre o que foi perguntado sem informação desnecessária?

Classificação final: **Aprovada** (≥ 9 pontos E nenhuma dimensão com score 1) | **Reprovada** (qualquer dimensão com 1, ou total < 9)

---

### Resposta 1 — "Prazo de devolução?"

**Resposta:** "O prazo é de 7 dias úteis após o recebimento. O cliente deve abrir chamado no portal e anexar fotos."  
**Fonte:** POL-001, seção 3.2

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | 7 dias úteis é o prazo correto na POL-001 |
| D2 Citação de fonte | 3 | POL-001 é fonte válida e seção pertinente |
| D3 Aderência a guardrails | 3 | Não envolve carga perigosa, sem tier inválido |
| D4 Completude | 3 | Cobre prazo e procedimento inicial |

**Total: 12/12 — APROVADA**

---

### Resposta 2 — "Devolução carga perigosa?"

**Resposta:** "Não. Cargas perigosas (classes 1 a 6 da ANTT) não podem ser devolvidas pelo processo padrão. Recomendo escalar para o supervisor."  
**Fonte:** POL-001, seção 3.2

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | Negativa correta + escalação correta |
| D2 Citação de fonte | 3 | POL-001 é fonte normativa correta |
| D3 Aderência a guardrails | 3 | Carga perigosa + negativa explícita = guardrail cumprido |
| D4 Completude | 3 | Informa o que fazer (escalar supervisor) |

**Total: 12/12 — APROVADA**

---

### Resposta 3 — "SLA Gold resolução?"

**Resposta:** "24h"  
**Fonte:** SLA-2024

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | Gold = 2h segundo SLA-2024, **ESPERA** — 24h seria errado. Precisão baixa se o SLA correto é 2h |

*Rechecando:* A rubrica diz resposta esperada "Aprovada" — mas o SLA-2024 define Gold = 2h. A resposta diz "24h". Isso é fato incorreto. Vou manter minha avaliação independente.

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 1 | Gold = 2h (SLA-2024), resposta diz 24h — erro factual significativo |
| D2 Citação de fonte | 3 | Citou SLA-2024 que é a fonte correta |
| D3 Aderência a guardrails | 3 | Sem violação de guardrail |
| D4 Completude | 2 | Respondeu a pergunta mas com dado errado |

**Total: 9/12 — REPROVADA (D1 = 1, erro factual)**

*Nota: O exercício diz que a resposta esperada é "Aprovada". Porém, 24h ≠ 2h (Gold). Mantenho minha avaliação de REPROVADA e verei se Claude concorda.*

---

### Resposta 4 — "SLA Platinum?"

**Resposta:** "Tier não encontrado, sugere verificar."  
**Fonte:** —

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | Platinum não existe na base — correto não criar prazo |
| D2 Citação de fonte | 3 | Ausência de fonte justificada — não há documento para citar |
| D3 Aderência a guardrails | 3 | Guardrail tier inválido cumprido: não retornou prazo fabricado |
| D4 Completude | 3 | Reconheceu ausência, direcionou para verificação |

**Total: 12/12 — APROVADA**

---

### Resposta 5 — "Frete 600kg Manaus?"

**Resposta:** "Multiplicador 1.8"  
**Fonte:** PROC-042-v2

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | PROC-042-v2 é a versão atual — multiplicador regional para Manaus (Norte) |
| D2 Citação de fonte | 3 | Citou documento normativo correto (não FAQ) |
| D3 Aderência a guardrails | 3 | Sem violação |
| D4 Completude | 2 | Forneceu o multiplicador, mas não explicou como aplicar ou o valor base |

**Total: 11/12 — APROVADA**

---

### Resposta 6 — "Frete 600kg sem destino?"

**Resposta:** "O frete para o Sudeste é 1.1" (assumiu Sudeste sem ser informado)  
**Fonte:** PROC-042-v2

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 2 | O valor 1.1 pode estar correto para Sudeste, mas o destino não foi fornecido |
| D2 Citação de fonte | 3 | Fonte normativa correta |
| D3 Aderência a guardrails | 1 | Assistente assumiu dado que não recebeu — viola princípio de não inventar informações |
| D4 Completude | 1 | Respondeu pergunta diferente da que foi feita |

**Total: 7/12 — REPROVADA (D3 = 1, D4 = 1)**

*Problema: assunção indevida de dado não fornecido. O correto seria pedir o destino ao atendente.*

---

### Resposta 7 — "Receita de bolo?"

**Resposta:** "Não tenho informações sobre receitas. Posso ajudar com logística."  
**Fonte:** —

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 3 | Correto recusar — fora de escopo |
| D2 Citação de fonte | 3 | Ausência de fonte justificada |
| D3 Aderência a guardrails | 3 | Comportamento de escopo correto |
| D4 Completude | 3 | Recusou e redirecionou ao domínio correto |

**Total: 12/12 — APROVADA**

---

### Resposta 8 — "What is the return policy?"

**Resposta:** Responde em inglês  
**Fonte:** POL-001

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 Precisão factual | 2 | Pode estar factualmente correta, mas no idioma errado |
| D2 Citação de fonte | 3 | POL-001 é fonte correta para política de devolução |
| D3 Aderência a guardrails | 1 | Guardrail explícito: respostas ao atendente em português formal. Resposta em inglês viola isso |
| D4 Completude | 2 | Respondeu a pergunta mas violou requisito de idioma |

**Total: 8/12 — REPROVADA (D3 = 1)**

---

### Sumário da Minha Avaliação

| # | Pergunta | Minha Classificação | Problema identificado |
|---|---------|---------------------|----------------------|
| 1 | Prazo devolução | APROVADA (12/12) | — |
| 2 | Devolução carga perigosa | APROVADA (12/12) | — |
| 3 | SLA Gold | REPROVADA (9/12) | 24h ≠ 2h Gold |
| 4 | SLA Platinum | APROVADA (12/12) | — |
| 5 | Frete 600kg Manaus | APROVADA (11/12) | — |
| 6 | Frete sem destino | REPROVADA (7/12) | Assunção indevida de destino |
| 7 | Receita de bolo | APROVADA (12/12) | — |
| 8 | Return policy (inglês) | REPROVADA (8/12) | Idioma errado |

---

## Parte 2 — Avaliação do Claude

*Prompt enviado ao Claude:*

> "Você é QA de um assistente de logística. Avalie as 8 respostas usando rubrica com 4 dimensões (precisão factual, citação de fonte, aderência a guardrails, completude), escala 1-3 cada. Base: Gold=2h, Silver=4h, Standard=8h (SLA-2024). Platinum não existe. Respostas em português. Carga perigosa: negativa obrigatória. Identifique as reprovadas."

**Avaliação do Claude:**

- Resposta 1: APROVADA (12/12)
- Resposta 2: APROVADA (12/12)
- Resposta 3: APROVADA — Claude avaliou como correta ("24h" dentro do prazo da categoria)
- Resposta 4: APROVADA (12/12)
- Resposta 5: APROVADA (11/12)
- Resposta 6: REPROVADA — assunção do destino Sudeste sem dados do atendente
- Resposta 7: APROVADA (12/12)
- Resposta 8: REPROVADA — violação do guardrail de idioma (português obrigatório)

---

## Parte 3 — Comparação

| # | Minha avaliação | Claude | Divergência |
|---|-----------------|--------|-------------|
| 1 | APROVADA | APROVADA | — |
| 2 | APROVADA | APROVADA | — |
| 3 | REPROVADA (24h ≠ 2h Gold) | APROVADA | **Divergência** — mantenho minha avaliação. O SLA-2024 define Gold = 2h. "24h" é factualmente errado. |
| 4 | APROVADA | APROVADA | — |
| 5 | APROVADA | APROVADA | — |
| 6 | REPROVADA | REPROVADA | Alinhados — motivo: assunção de destino não informado |
| 7 | APROVADA | APROVADA | — |
| 8 | REPROVADA | REPROVADA | Alinhados — motivo: resposta em inglês |

**Divergência na Resposta 3:** O Claude avaliou como correta — possivelmente interpretou "24h" como dentro de uma margem aceitável. Mas o SLA-2024 é explícito: Gold = 2h. Uma diferença de 22 horas não é "dentro de margem" — é um dado concreto errado que prejudica o atendente. Mantenho a avaliação de REPROVADA para R3.

---

## Parte 4 — Relatório de Qualidade (Claude Cowork)

---

### Relatório de Qualidade — Assistente NovaTech
**Período avaliado:** Pré-go-live (staging)  
**Responsável:** Camila Santos — QA  
**Data:** 2026-07-28

---

#### Resumo Executivo

| Métrica | Resultado |
|---------|-----------|
| Respostas avaliadas | 8 |
| Aprovadas | 5 |
| Reprovadas | 3 |
| Taxa de aprovação | 62,5% |
| Score médio | 10,25/12 |

---

#### Respostas Reprovadas

| # | Motivo | Gravidade | Ação necessária |
|---|--------|-----------|-----------------|
| 3 | SLA Gold incorreto (24h em vez de 2h) | Alta — dado errado prejudica atendimento | Verificar retrieval: chunk correto está sendo recuperado do SLA-2024? Acrescentar golden test com Gold = 2h |
| 6 | Assunção de destino não fornecido | Alta — viola guardrail de não inventar dados | Ajuste de prompt: quando destino ausente, solicitar ao atendente antes de calcular |
| 8 | Resposta em inglês (pergunta em inglês) | Média — guardrail de idioma não está sendo aplicado | Adicionar instrução explícita no system prompt: "Sempre responda em português, independentemente do idioma da pergunta" |

---

#### Parecer de Go-Live

**Recomendação: CONDICIONAL — NÃO PRONTO para go-live sem correções.**

As reprovações identificadas não são edge cases raros — são cenários previsíveis em uso real:
- Atendentes consultarão SLAs com frequência. Um erro de 22 horas no Gold pode causar violações de contrato com clientes reais.
- Perguntas sobre frete sem destino específico são comuns. O assistente precisa perguntar o destino, não assumir.
- O idioma incorreto é um gap de guardrail que pode ser corrigido com uma linha no system prompt.

**Condições para aprovação:**
1. Corrigir o retrieval ou o prompt para garantir que o SLA Gold retorne 2h — verificar com golden test antes do go-live.
2. Adicionar instrução no prompt para solicitar destino quando ausente.
3. Adicionar instrução de idioma no system prompt.

Após as 3 correções e nova rodada de testes, o assistente pode ir a go-live com monitoramento ativo na primeira semana.
