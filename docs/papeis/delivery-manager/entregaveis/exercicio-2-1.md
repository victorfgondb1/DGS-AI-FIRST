# Exercício 2.1 — Workflow de Desenvolvimento AI First

**Autor:** Carla Mendes — Delivery Manager  
**Data:** 2026-07-28

---

## Parte 1 — Fluxo de Trabalho por Papel

### Visão Geral

O fluxo segue o ciclo SDD (Spec → Plan → Tasks → Implement → Review → Deploy), com cada papel usando ferramentas de IA distintas e pontos de controle humano obrigatórios em cada transição.

```
CICLO AI FIRST — NOVATECH ASSISTANT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ETAPA          QUEM FAZ           FERRAMENTA IA        OUTPUT
───────────────────────────────────────────────────────────
SPEC           Product Specialist Claude (chat)         requirements.md
               ↓ [GATE 1: PS aprova, TL valida]
PLAN           Tech Lead          Claude (chat)         plan.md
               ↓ [GATE 2: TL aprova estrutura, Dev revisa]
TASKS          Desenvolvedor      Claude + Copilot      tasks.md
               ↓ [GATE 2b: TL aprova tasks.md]
IMPLEMENT      Desenvolvedor      GitHub Copilot        código
               ↓ [GATE 3: TL code review + 1 approval]
REVIEW         Tech Lead + QA     Claude (chat)         feedback PR
               ↓ [GATE 4: QA valida cobertura]
DEPLOY         Tech Lead          —                     tag de release
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Mapa por Papel

#### Product Specialist
| Etapa | Ferramenta | O que faz |
|-------|-----------|-----------|
| Spec | Claude (chat) | Redige `requirements.md` — outcomes, scope boundaries, constraints, critérios de verificação |
| Spec | Claude Design | Cria mockups da interface para validar entendimento com stakeholders antes da aprovação |
| Review | Claude Cowork | Registra feedback de stakeholders e consolida decisões de mudança de escopo |

#### Tech Lead
| Etapa | Ferramenta | O que faz |
|-------|-----------|-----------|
| Plan | Claude (chat) | Converte requirements.md em plan.md — abordagem técnica, decisões de arquitetura, dependências |
| Review | GitHub Copilot | Valida que o código implementado segue os padrões do AGENTS.md |
| Deploy | Claude (chat) | Gera notas de release e atualiza o AGENTS.md com novas decisões incorporadas |

#### Desenvolvedor
| Etapa | Ferramenta | O que faz |
|-------|-----------|-----------|
| Tasks | Claude (chat) | Converte plan.md em tasks.md atômicas com critérios de aceite |
| Implement | GitHub Copilot | Implementa cada task seguindo o código scaffold e as skills do projeto |
| Implement | Claude (chat) | Consultas pontuais para decisões de design não cobertas pelas skills |

#### QA
| Etapa | Ferramenta | O que faz |
|-------|-----------|-----------|
| Spec | Claude Cowork | Revisa critérios de verificação do requirements.md — aponta o que não é testável |
| Review | Claude (chat) | Gera casos de borda não cobertos pelos testes existentes |
| Deploy | Claude Cowork | Organiza suíte de regressão e consolida resultados de cobertura |

#### Delivery Manager
| Etapa | Ferramenta | O que faz |
|-------|-----------|-----------|
| Todas | Claude Cowork | Acompanha status do board SDD (Rascunho → Aprovado → Em Implementação → Validado) |
| Todas | Claude (chat) | Gera relatórios de progresso, identifica bloqueios e escalações necessárias |

---

## Parte 2 — Checklist de Validation Gates

*Gerado com Claude Cowork, consolidando as decisões do time.*

---

### Gate 1 — Spec → Plan

**Gatilho:** Product Specialist finalizou `requirements.md` e está pronto para o Tech Lead gerar o `plan.md`.

**Quem aprova:** Product Specialist (dono do requisito) + Tech Lead (valida viabilidade técnica)

**O que o Tech Lead verifica:**

- [ ] Cada outcome do requirements.md é orientado a resultado do usuário, não a feature técnica
- [ ] Todos os verification criteria são testáveis por QA (têm condição mensurável)
- [ ] Os scope boundaries estão explícitos — o que está fora do escopo está documentado
- [ ] As prior decisions referenciam ADRs existentes (não há decisão técnica embutida no requirements.md sem ADR correspondente)
- [ ] Não há contradição com a estratégia de contexto (ADR-0002) ou tratamento de documentos (ADR-0003)

**Tempo máximo de revisão:** 1 dia útil

**O que acontece se reprovar:**

O Tech Lead devolve o requirements.md com comentários inline no arquivo. Product Specialist tem até 1 dia útil para revisar e reabrir o gate. O plan.md **não é iniciado** enquanto o gate não for aprovado.

---

### Gate 2 — Tasks → Implement

**Gatilho:** Dev finalizou `tasks.md` a partir do `plan.md` e vai iniciar a implementação.

**Quem aprova:** Tech Lead

**O que o Tech Lead verifica:**

- [ ] Cada task tem ID único no formato `TASK-NNN-slug`
- [ ] Cada task tem critérios de aceite verificáveis (frases no formato "dado X, quando Y, então Z")
- [ ] Dependências entre tasks estão explícitas (nenhuma task referencia dependência implícita)
- [ ] Estimativas (P/M/G) estão presentes para cada task
- [ ] O conjunto de tasks cobre todos os requisitos do plan.md (sem gaps)
- [ ] Nenhuma task é grande demais para ser implementada em uma única sessão de trabalho

**Tempo máximo de revisão:** 4 horas

**O que acontece se reprovar:**

Tech Lead cria subtasks de refinamento dentro do tasks.md com `# TODO:` no início. Dev itera e solicita nova revisão via comentário no arquivo. O Copilot **não deve ser usado para implementação** enquanto o gate não fechar.

---

### Gate 3 — Code → Merge

**Gatilho:** Dev finalizou a implementação de uma ou mais tasks e abriu PR (branch criada + `docs/pull-requests/PR-NNNN.md` escrito).

**Quem aprova:** Tech Lead (obrigatório) + 1 membro do time (aprovação adicional)

**O que o Tech Lead verifica:**

- [ ] O código segue TypeScript strict mode (sem `any` não justificado, sem `!` de assertiva sem comentário explicando)
- [ ] Logging usa `pino` em todo o código novo — nenhum `console.log` presente
- [ ] Toda entrada externa passa por validação Zod antes de ser processada
- [ ] Testes unitários existem para toda lógica de negócio nova (cobertura ≥ 80% de linhas)
- [ ] Mensagem de commit segue Conventional Commits (`feat:`, `fix:`, `refactor:` etc.)
- [ ] PR description no `docs/pull-requests/PR-NNNN.md` inclui: objetivo, mudanças, checklist de validation gates e link para a task implementada

**Critério especial para código com IA:** Se o Copilot gerou o bloco, o Dev deve ter lido e compreendido cada linha antes de abrir o PR. A descrição do PR deve mencionar quais partes foram geradas por IA e o que foi revisado.

**Tempo máximo de revisão:** 1 dia útil

**O que acontece se reprovar:**

Tech Lead fecha o PR como `needs-work` com comentários específicos. Dev não pode abrir novo PR sem endereçar todos os comentários. Reaberturas parciais são reprovadas.

---

### Gate 4 — Tests → Deploy

**Gatilho:** QA validou os testes do PR aprovado no Gate 3 e o build está verde.

**Quem aprova:** QA (cobertura e qualidade dos testes) + Tech Lead (aprovação final de deploy)

**O que o QA verifica:**

- [ ] Cobertura de linhas ≥ 80% para o código modificado
- [ ] Todos os verification criteria do requirements.md correspondente têm ao menos um teste rastreável
- [ ] Nenhum teste usa `toBeDefined()` ou `toBeTruthy()` como única assertion
- [ ] Testes de carga perigosa e de tier inexistente (guardrails críticos) estão presentes
- [ ] Fixtures em `/tests/fixtures/` foram usadas para dados do domínio (nenhum dado hardcoded inline nos testes)
- [ ] Nenhum teste acessa serviços externos reais (msw ou mock para chamadas HTTP)

**O que acontece se reprovar:**

QA devolve o PR com lista de testes faltantes ou inadequados. Dev adiciona os testes e solicita nova revisão do Gate 4. O deploy é bloqueado até aprovação explícita do QA.

---

## Evidência de Uso das Ferramentas

### Uso do Claude — Geração do fluxo inicial

**Prompt enviado ao Claude:**

> "Você é Delivery Manager de um projeto de assistente RAG para logística. O time tem: Tech Lead, 2 Devs, QA, Product Specialist e Delivery Manager. As ferramentas disponíveis são: Claude (todos), GitHub Copilot (devs e TL), Claude Cowork (papéis não-dev), Claude Design (PS). O ciclo de trabalho é SDD: Spec → Plan → Tasks → Implement → Review → Deploy. Crie um mapeamento de ferramenta de IA por papel por etapa do ciclo, considerando que cada papel tem competências diferentes e as ferramentas têm capacidades diferentes."

**Ajustes incorporados após o output:**

1. O Claude separou "Review" em duas sub-etapas (code review e validação de testes) — mantive, porque na prática são gates distintos com aprovadores diferentes.
2. O output original não incluía o Delivery Manager como consumidor ativo de IA durante o ciclo. Adicionei explicitamente o uso do Cowork para acompanhamento de status.
3. A etapa de Deploy estava vazia no output original. Adicionei a geração de notas de release pelo TL com Claude.

### Uso do Claude Cowork — Geração do checklist de gates

**Prompt enviado ao Claude Cowork:**

> "Crie um template de checklist de validation gates para um time de desenvolvimento AI First. O ciclo é SDD. Gates obrigatórios: (1) Spec→Plan: quem valida que a spec é boa o suficiente para gerar o plano? (2) Tasks→Implement: quem valida que as tasks fazem sentido antes de codar? (3) Code→Merge: quem faz code review do código gerado por IA? (4) Tests→Deploy: quem valida cobertura? Para cada gate: quem aprova, critérios concretos de aprovação, tempo máximo, o que acontece se reprovar."

**O que o Cowork fez que o Claude simples não faria:**

O Cowork identificou a ausência de um critério específico para "código gerado por IA" no Gate 3 — adicionei o item "Dev deve ter lido e compreendido cada linha antes de abrir o PR". Sem esse critério, o gate vira rubber stamp para outputs do Copilot sem revisão real.
