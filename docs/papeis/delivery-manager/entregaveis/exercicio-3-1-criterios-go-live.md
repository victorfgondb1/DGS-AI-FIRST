# Exercício 3.1 — Critérios de Go-Live com Harness de Governança

**Autor:** Marcos Oliveira — Delivery Manager  
**Data:** 2026-07-28

---

## Parte 1 — Critérios de Go-Live por Camada do Harness

*Elaborado com suporte do Claude (chat), com ajuste e julgamento próprio sobre o que é bloqueante vs desejável.*

---

### Camada 1 — Tool Orchestration

| Critério | Tipo | Responsável | Status-alvo |
|---------|------|-------------|-------------|
| Pipeline de ingestão executa end-to-end sem erro para os 847 documentos | **Bloqueante** | Dev | 🟡 Em andamento |
| Query endpoint retorna resposta estruturada (JSON com `answer`, `source_document`, `confidence_score`) | **Bloqueante** | Dev | 🟡 Em andamento |
| Bot do Teams em staging processa perguntas dos 5 atendentes-piloto sem falhas críticas | **Bloqueante** | Dev | 🟡 Em andamento |
| Reindexação incremental funciona (novos documentos aparecem em < 1h) | Desejável | Dev | 🔴 Não iniciado |

**Raciocínio:** Sem a orquestração básica funcionando, não há produto. A reindexação incremental pode ser manual nas primeiras semanas.

---

### Camada 2 — Verification Loops

| Critério | Tipo | Responsável | Status-alvo |
|---------|------|-------------|-------------|
| `response-validator.ts` bloqueia respostas sem `source_document` | **Bloqueante** | Dev | 🟡 Em andamento |
| Guardrail de carga perigosa + devolução testado com 3 cenários de happy path e 2 edge cases | **Bloqueante** | QA | 🔴 Não iniciado |
| Testes de integração cobrindo ≥ 75% do código em `src/functions/` e `src/services/` | **Bloqueante** | Dev / QA | 🟡 Em andamento |
| Cobertura de 80% | Desejável | Dev | 🔴 Não iniciado |

**Raciocínio:** 12% de respostas incorretas em testes — o verification loop é condição mínima de confiança. 75% de cobertura já está quase pronto; 80% é melhoria incremental que não precisa segurar o go-live.

---

### Camada 3 — Context & Memory

| Critério | Tipo | Responsável | Status-alvo |
|---------|------|-------------|-------------|
| Janela deslizante de 3 turnos configurada conforme ADR-0002 (context budget de ~6350 tokens) | **Bloqueante** | Dev | 🟡 Em andamento |
| Sistema não excede context budget em consultas com histórico completo de 3 turnos | **Bloqueante** | Dev | 🔴 Não testado |
| Filtro de vigência (`vigente: true`) ativo no retrieval — documentos vencidos excluídos | **Bloqueante** | Dev | 🟢 Implementado |
| Cache de sessão por atendente (Teams session ID) | Desejável | Dev | 🔴 Não iniciado |

**Raciocínio:** A ADR-0002 definiu o context budget para garantir custo e latência previsíveis. Um overflow silencioso pode causar respostas truncadas ou erros de API sem mensagem clara para o atendente.

---

### Camada 4 — Guardrails

| Critério | Tipo | Responsável | Status-alvo |
|---------|------|-------------|-------------|
| Structured output com schema Zod validado em 100% das respostas | **Bloqueante** | Dev | 🟡 Em andamento |
| Ponto de HITL: respostas com `confidence_score < 0.70` sobre carga perigosa são retidas para revisão humana antes de chegar ao atendente | **Bloqueante** | PS + Dev | 🔴 Não iniciado |
| Tiers inválidos (ex: "Platinum") bloqueados pelo response-validator | **Bloqueante** | Dev | 🟡 Em andamento |
| HITL para respostas de baixa confiança sobre qualquer tema (não só carga perigosa) | Desejável | Dev | 🔴 Futuro |

**Raciocínio:** O HITL de carga perigosa é o caso de maior risco legal e operacional — um atendente orientado erroneamente sobre devolução de carga perigosa pode gerar incidente grave. O HITL amplo pode esperar a segunda sprint de produção.

---

### Camada 5 — Observability

| Critério | Tipo | Responsável | Status-alvo |
|---------|------|-------------|-------------|
| Logs estruturados com pino em todas as chamadas (attendantId, query_hash, source_document, latencyMs) | **Bloqueante** | Dev | 🟡 Em andamento |
| Alerta configurado: se feedback negativo > 15% em 24h, notificar canal #assistente-ops | **Bloqueante** | Dev + DM | 🔴 Não iniciado |
| Painel de métricas básico (perguntas/dia, % feedback positivo, latência p95) | **Bloqueante** | Dev | 🔴 Não iniciado |
| Alerta de latência p95 > 3s | Desejável | Dev | 🔴 Futuro |
| Dashboard de conteúdo (perguntas sem resposta, documentos mais consultados) | Desejável | DM | 🔴 Futuro |

**Raciocínio:** Sem observabilidade mínima, o time é cego em produção. O painel básico e o alerta de feedback são os dois instrumentos mínimos para reagir a problemas reais.

---

## Parte 2 — Dashboard de Readiness (Claude Cowork)

*Template gerado via Claude Cowork para acompanhamento semanal nas 2 semanas até o go-live.*

---

**Dashboard Go-Live NovaTech Assistant — Semana 1 (2026-07-28)**

| Camada | Critério | Status | Responsável | Data-Alvo | Bloqueante? |
|--------|---------|--------|-------------|-----------|-------------|
| Tool Orchestration | Pipeline end-to-end | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Tool Orchestration | Query endpoint JSON | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Tool Orchestration | Bot Teams staging | 🟡 Em andamento | Bruno (Dev) | 2026-08-03 | Sim |
| Verification | Response-validator bloqueia | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Verification | Cenários guardrail QA | 🔴 Não iniciado | Carla (QA) | 2026-08-04 | Sim |
| Verification | Cobertura 75% | 🟡 Em andamento | Bruno + Carla | 2026-08-04 | Sim |
| Context & Memory | Context budget ADR-0002 | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Context & Memory | Teste overflow 3 turnos | 🔴 Não testado | Bruno (Dev) | 2026-08-03 | Sim |
| Guardrails | Structured output Zod | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Guardrails | HITL carga perigosa < 0.70 | 🔴 Não iniciado | Rafael (TL) + Bruno | 2026-08-05 | Sim |
| Guardrails | Tiers inválidos bloqueados | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Observability | Logs pino estruturados | 🟡 Em andamento | Bruno (Dev) | 2026-08-01 | Sim |
| Observability | Alerta feedback > 15% | 🔴 Não iniciado | Bruno + DM | 2026-08-06 | Sim |
| Observability | Painel básico | 🔴 Não iniciado | Bruno (Dev) | 2026-08-06 | Sim |

**Critérios bloqueantes: 14 total — 5 verde, 7 amarelo, 2 vermelho.**  
**Previsão atual: go-live em 2026-08-08 (conforme prazo da demo com diretoria).**

---

## Parte 3 — Plano de Rollback

### Trigger de acionamento

O rollback é acionado quando **qualquer um** dos seguintes critérios for atendido nas primeiras 48h de produção:

- Taxa de feedback negativo > 20% em um período de 4h  
- Mais de 3 reclamações de atendentes com descrição de "resposta errada" no canal #assistente-suporte em 1h  
- Latência p95 > 5s por mais de 15 minutos consecutivos  
- Qualquer resposta sobre carga perigosa aprovada sem revisão humana (falha no HITL)

### Quem decide

**Rafael Costa (Tech Lead)** avalia o trigger e decide acionar o rollback.  
**Marcos Oliveira (Delivery Manager)** comunica a decisão para a NovaTech e coordena a comunicação com os atendentes.

Decisão autônoma do TL — não é necessária reunião ou aprovação de diretoria para acionar.

### Ação de rollback

1. Rafael desabilita o bot do Teams via feature flag em `AZURE_AI_ENABLED=false` no Azure App Configuration — efeito imediato, sem deploy.  
2. Atendentes recebem mensagem automática: *"O assistente está temporariamente indisponível. Use o portal interno para consultar SLAs e procedimentos."*  
3. TL e Dev analisam logs das últimas 2h para identificar a causa raiz.  
4. Correção aplicada, testada em staging, e reativação somente com aprovação do TL e DM.

**Tempo estimado para rollback completo: < 5 minutos.**
