# Exercício 2.2 — Governança de Specs no Modelo SDD

**Autor:** Carla Mendes — Delivery Manager  
**Data:** 2026-07-28

---

## Parte 1 — Processo de Governança de Specs

### Princípios

Specs no modelo SDD não são documentos passivos escritos uma vez. Elas são contratos executáveis que evoluem junto com o projeto. A governança garante que essa evolução seja rastreada, aprovada e comunicada — sem bloquear o time.

---

### Quem Cria Cada Tipo de Spec

| Artefato | Criador | Ferramenta | Aprovador(es) |
|----------|---------|-----------|---------------|
| `requirements.md` | Product Specialist | Claude (chat) + Claude Design | Tech Lead (viabilidade) + QA (testabilidade) |
| `plan.md` | Tech Lead | Claude (chat) + Copilot | Product Specialist (alinhamento com requisitos) + Dev Sênior (revisão técnica) |
| `tasks.md` | Desenvolvedor | Claude + Copilot | Tech Lead |

**Regra:** Nenhum artefato avança para o próximo sem aprovação do validador correspondente. A aprovação é registrada como um commit no arquivo com mensagem no formato `docs(specs): approve [módulo]/[artefato] — [nome do aprovador]`.

---

### Nomenclatura e Versionamento

**Localização no repositório:**
```
specs/
├── pipeline-ingestao/
│   ├── requirements.md
│   ├── plan.md
│   └── tasks.md
├── query-endpoint/
│   ├── requirements.md
│   ├── plan.md
│   └── tasks.md
... (mesmo padrão para feedback-api, teams-bot, painel-web)
```

**Convenção de nome de arquivo:** Um único arquivo por tipo por módulo. Sem versionamento no nome do arquivo (`requirements-v2.md` é proibido). O versionamento acontece via Git — o histórico de commits É o histórico da spec.

**Cabeçalho obrigatório em todo arquivo de spec:**
```markdown
---
module: query-endpoint
type: requirements | plan | tasks
status: draft | in-review | approved | in-implementation | validated
version: semver (ex: 1.2.0)
last-approved-by: [nome] — [papel]
last-approved-at: YYYY-MM-DD
---
```

**Versionamento semântico de specs:**
- `MAJOR` (ex: 1.0.0 → 2.0.0): mudança de escopo que invalida tasks já aprovadas
- `MINOR` (ex: 1.0.0 → 1.1.0): adição de requisito sem impacto nas tasks existentes
- `PATCH` (ex: 1.0.0 → 1.0.1): correção de ambiguidade ou erro de escrita sem impacto funcional

---

### Rastreamento de Mudanças

Todo arquivo de spec tem uma seção `## Changelog` ao final, no formato:

```markdown
## Changelog

| Versão | Data | Autor | Tipo | Descrição |
|--------|------|-------|------|-----------|
| 1.1.0 | 2026-07-30 | Ana (PS) | MINOR | Adicionado VC-05: timeout de resposta < 30s |
| 1.0.0 | 2026-07-28 | Ana (PS) | — | Versão inicial aprovada |
```

---

## Parte 2 — Board de Tracking (gerado com Claude Cowork)

*Prompt enviado ao Cowork: "Crie um board de tracking em formato de tabela para acompanhar o status de 5 módulos de spec SDD. Estados possíveis: Rascunho, Em Revisão, Aprovada, Em Implementação, Validada. Inclua colunas para: módulo, artefato (requirements/plan/tasks), responsável atual, data prevista, status, bloqueios."*

---

### Board SDD — NovaTech Assistant

**Última atualização:** 2026-07-28  
**Sprint atual:** Sprint 1 — Estruturação

| # | Módulo | Artefato | Responsável Atual | Prazo | Status | Bloqueios |
|---|--------|----------|------------------|-------|--------|-----------|
| 1 | pipeline-ingestao | requirements.md | Ana (PS) | 2026-08-01 | 🟡 Em Revisão | Aguardando OK do TL sobre strategy de re-index |
| 2 | pipeline-ingestao | plan.md | Rafael (TL) | 2026-08-05 | ⚪ Não iniciado | Aguarda requirements aprovado |
| 3 | pipeline-ingestao | tasks.md | Bruno (Dev) | 2026-08-08 | ⚪ Não iniciado | Aguarda plan aprovado |
| 4 | query-endpoint | requirements.md | Ana (PS) | 2026-07-30 | ✅ Aprovada | — |
| 5 | query-endpoint | plan.md | Rafael (TL) | 2026-08-02 | 🔵 Em Implementação | — |
| 6 | query-endpoint | tasks.md | Bruno (Dev) | 2026-08-04 | 🔵 Em Implementação | — |
| 7 | feedback-api | requirements.md | Ana (PS) | 2026-08-10 | ⚪ Não iniciado | — |
| 8 | feedback-api | plan.md | Rafael (TL) | 2026-08-14 | ⚪ Não iniciado | Aguarda requirements |
| 9 | feedback-api | tasks.md | Diego (Dev) | 2026-08-17 | ⚪ Não iniciado | Aguarda plan |
| 10 | teams-bot | requirements.md | Ana (PS) | 2026-08-12 | ⚪ Não iniciado | — |
| 11 | teams-bot | plan.md | Rafael (TL) | 2026-08-18 | ⚪ Não iniciado | Aguarda requirements |
| 12 | teams-bot | tasks.md | Diego (Dev) | 2026-08-21 | ⚪ Não iniciado | Aguarda plan |
| 13 | painel-web | requirements.md | Ana (PS) | 2026-08-15 | ⚪ Não iniciado | — |
| 14 | painel-web | plan.md | Rafael (TL) | 2026-08-20 | ⚪ Não iniciado | Aguarda requirements |
| 15 | painel-web | tasks.md | Diego (Dev) | 2026-08-24 | ⚪ Não iniciado | Aguarda plan |

**Legenda:**
- ⚪ Não iniciado
- 🟡 Em Revisão
- ✅ Aprovada
- 🔵 Em Implementação
- 🟢 Validada
- 🔴 Bloqueada

---

### Fluxo do Board

```
⚪ Não iniciado
       ↓
🟡 Em Revisão ← qualquer revisão retorna aqui
       ↓ (aprovação registrada em Git)
✅ Aprovada
       ↓
🔵 Em Implementação
       ↓ (código + testes aprovados no Gate 4)
🟢 Validada
```

---

## Parte 3 — Change Management

### Quando uma spec muda depois de aprovada

O change management se aplica sempre que um artefato já aprovado precisa ser alterado. A severidade da mudança determina o processo.

---

### Tipos de Mudança e Processo

#### Nível 1 — Correção (PATCH)

**O que é:** Correção de ambiguidade, typo, ou imprecisão de escrita sem impacto funcional.

**Processo:**
1. Qualquer membro do time pode abrir o PR diretamente
2. Um único revisor (quem estava implementando ou o aprovador original) aprova
3. Tasks em andamento **não precisam ser revisadas**
4. Changelog atualizado com versão PATCH

**Tempo máximo:** 2 horas

---

#### Nível 2 — Adição de Escopo (MINOR)

**O que é:** Novo requisito adicionado ao requirements.md, nova decisão técnica no plan.md, ou nova task adicionada ao tasks.md — sem invalidar o que já existe.

**Processo:**
1. Product Specialist (para requirements) ou Tech Lead (para plan/tasks) propõe a mudança como PR com descrição clara do que está sendo adicionado
2. Revisores originais aprovam
3. Se há tasks em andamento: Tech Lead avalia se a adição exige retrabalho. Se sim, o Dev afetado é notificado antes do merge
4. Changelog atualizado com versão MINOR

**Tempo máximo:** 1 dia útil

---

#### Nível 3 — Mudança de Escopo (MAJOR)

**O que é:** Requisito removido ou significativamente alterado; decisão arquitetural substituída; task existente invalidada.

**Processo:**
1. Product Specialist documenta a mudança como ADR de escopo em `/docs/adr/` com justificativa de negócio
2. Reunião obrigatória com Tech Lead, Dev(s) afetado(s) e QA para avaliar impacto (máximo 30 minutos)
3. Tasks afetadas recebem status `BLOQUEADA` no tasks.md até a spec ser re-aprovada
4. O requirements.md atualizado passa pelo Gate 1 novamente (COMPLETO — não abreviado)
5. Código já implementado de tasks invalidadas é revertido ou isolado em branch separada
6. Changelog atualizado com versão MAJOR

**Tempo máximo:** Avaliação de impacto em até 4 horas; re-aprovação seguindo o prazo normal do Gate 1

---

### O que NÃO é mudança de spec

- Refinamento de implementação dentro do escopo aprovado (Dev decide como implementar algo já especificado)
- Renomeação de variável ou ajuste de assinatura de função que não altera contrato externo
- Adição de logging, tratamento de erro ou comentários de código

Esses casos são tratados no code review (Gate 3) sem necessidade de alterar a spec.

---

## Evidência de Uso das Ferramentas

### Claude — Processo de governança

**Prompt:** "Você é Delivery Manager de um time de desenvolvimento usando SDD. As specs são: requirements.md (PS), plan.md (TL), tasks.md (Dev). Defina: como specs são nomeadas, versionadas e onde ficam no repositório; quem cria cada uma e quem aprova; como mudanças depois de aprovadas são gerenciadas. O repositório usa Git — aproveite o histórico do Git como mecanismo de versionamento."

**Ajuste incorporado:** O output inicial usava versionamento de arquivo (`requirements-v2.md`). Ajustei para versionamento via Git com semver no frontmatter — mais limpo e evita confusão entre arquivo e versão em revisão.

### Claude Cowork — Board de tracking

**Prompt:** "Crie um board de tracking para acompanhar o status de 15 artefatos SDD (3 por módulo × 5 módulos). Inclua: estados do ciclo de vida, responsável por cada artefato, campo de bloqueios, e legenda visual com emojis para tornar o status legível de relance."

**O que o Cowork acrescentou:** A sugestão de adicionar o campo "Responsável Atual" — não apenas o papel genérico, mas o nome da pessoa. Isso torna o board acionável: qualquer membro do time sabe quem contatar sem consultar outra fonte.
