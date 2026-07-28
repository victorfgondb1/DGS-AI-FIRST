# Exercício 2.3 — Seção Project Management Rules para AGENTS.md

**Autor:** Carla Mendes — Delivery Manager  
**Data:** 2026-07-28

---

## Entregável: seção pronta para o AGENTS.md

O bloco abaixo vai direto para o `AGENTS.md` do repositório. Escrito para ser lido por agentes de IA — prescritivo, sem ambiguidade, com referências a caminhos e IDs reais do projeto.

---

```markdown
## Project Management Rules

> Esta seção instrui agentes de IA (Copilot, Claude Code) sobre as regras de gestão do projeto NovaTech Assistant.
> Todo artefato de gestão (tasks, ADRs, status reports, PRs) gerado por agente DEVE seguir estas regras.

### Nomenclatura de Tasks e Issues

**Formato obrigatório de ID:** `TASK-NNN-slug-descritivo`
- `NNN` é sequencial global (não por módulo): TASK-001, TASK-002...
- `slug` é kebab-case, máximo 5 palavras
- Exemplos válidos: `TASK-015-query-endpoint-zod-validation`, `TASK-023-mcp-filesystem-config`
- Exemplos inválidos: `task-query`, `TASK-query endpoint validation`, `T015`

**Labels obrigatórias em tasks:**
- Tipo: `feat` | `fix` | `refactor` | `test` | `docs` | `infra`
- Módulo: `pipeline-ingestao` | `query-endpoint` | `feedback-api` | `teams-bot` | `painel-web` | `shared`
- Tamanho: `P` (< 2h) | `M` (2-6h) | `G` (> 6h — deve ser quebrada antes de implementar)

**Tasks geradas por agente devem incluir:**
```
- ID: TASK-NNN-slug
- Labels: [tipo] [módulo] [tamanho]
- Descrição: frase imperativa (ex: "Implementar validação Zod para input do query endpoint")
- Critérios de aceite: lista de frases "dado X, quando Y, então Z"
- Dependências: IDs das tasks que devem ser concluídas antes (vazio se nenhuma)
- Estimativa: P | M | G
```

### Documentação de Decisões

**Toda decisão de escopo técnico ou de produto DEVE ser registrada como ADR** em `/docs/adr/`.

**Formato de nome de arquivo:** `NNNN-titulo-da-decisao.md` (ex: `0005-estrategia-retry-azure-openai.md`)

**Quando criar ADR (obrigatório):**
- Escolha de biblioteca ou serviço externo
- Mudança de estratégia arquitetural (ex: alterar estratégia de chunking)
- Decisão que afeta mais de um módulo
- Reversão de decisão anterior (nova ADR referenciar a que está sendo substituída)

**Formato mínimo de ADR:**
```markdown
# ADR-NNNN — [Título]
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX
**Contexto:** [Por que essa decisão precisa ser tomada]
**Decisão:** [O que foi decidido — frase afirmativa]
**Consequências:** [O que muda no projeto a partir desta decisão]
**Alternativas Consideradas:** [O que foi descartado e por quê]
```

**Agentes NÃO devem:**
- Tomar decisão arquitetural sem criar ADR correspondente
- Referenciar decisão que não tem ADR (usar "conforme ADR-XXXX" com número real)
- Criar ADRs com status `Proposed` sem indicar data prevista de revisão

### Validation Gates

Os gates abaixo são pontos de controle onde execução humana é obrigatória. Agentes devem parar e notificar quando um gate é atingido.

**Gate 1 — Spec → Plan**
- Condição de entrada: `requirements.md` com status `in-review`
- Aprovador: Product Specialist (dono do requisito)
- Ação do agente quando atingir este gate: adicionar comentário no arquivo `"## GATE 1: aguardando aprovação do Product Specialist"` e PARAR
- Condição de saída: aprovador atualiza status para `approved` via commit

**Gate 2 — Tasks → Implement**
- Condição de entrada: `tasks.md` com status `in-review`
- Aprovador: Tech Lead
- Ação do agente: idem Gate 1 com tag `"## GATE 2"`
- Condição de saída: Tech Lead aprova, status → `approved`

**Gate 3 — Code → Merge**
- Condição de entrada: PR aberto (`docs/pull-requests/PR-NNNN.md` criado)
- Aprovador: Tech Lead + 1 membro do time
- Agentes NÃO fazem merge — apenas abrem o PR e aguardam aprovação humana
- Condição de saída: aprovação explícita no arquivo do PR

**Gate 4 — Tests → Deploy**
- Condição de entrada: CI verde + QA revisou cobertura
- Aprovador: QA (cobertura) + Tech Lead (deploy)
- Agentes NÃO executam deploy — apenas preparam notas de release
- Condição de saída: Tech Lead fecha com `deploy: approved` no arquivo de release notes

### Regras de Comunicação e Artefatos

**Idioma:**
- Documentos de gestão (ADRs, specs, PRs, reports): **português brasileiro**
- Código fonte, comentários inline, nomes de variáveis, commits: **inglês**
- Mensagens de log em runtime: **inglês** (para análise de logs em ferramentas internacionais)

**PRs (pull requests):**
- Todo PR tem um arquivo em `docs/pull-requests/PR-NNNN.md`
- O arquivo inclui: objetivo, lista de mudanças, link para tasks implementadas, e checklist dos gates relevantes
- Agentes que criam branches devem criar o arquivo do PR imediatamente após criar a branch

**Status reports:**
- Agentes que geram relatórios de progresso devem salvar em `docs/status/YYYY-MM-DD-status.md`
- Formato: resumo executivo (3 linhas), status por módulo, bloqueios, próximas ações

**Mensagens de commit:**
- Seguir Conventional Commits: `type(scope): descrição`
- Types válidos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`
- Scope = slug do módulo: `feat(query-endpoint): add Zod input validation`
- Commits gerados por agente devem incluir `[ai-generated]` no corpo (não no título)

### Regras de Escopo para Agentes

**Agentes NÃO devem:**
- Modificar arquivos fora de `/src`, `/specs`, `/skills`, `/tests`, `/docs` sem aprovação explícita do Tech Lead
- Alterar `AGENTS.md` diretamente — mudanças no AGENTS.md passam pelo Gate 3
- Criar novos módulos em `/specs/` que não estejam listados no project overview deste AGENTS.md
- Fazer commit com mensagem genérica como "update" ou "changes"

**Agentes DEVEM:**
- Criar o arquivo `docs/pull-requests/PR-NNNN.md` antes de qualquer commit em feature branch
- Referenciar o ID da task (`TASK-NNN`) no título ou corpo de todo commit relacionado
- Verificar se um ADR existe antes de citar uma decisão técnica; se não existir, criar o ADR antes de citar
```

---

## Evidência de Uso do Claude

**Prompt enviado ao Claude:**

> "Você é um agente de IA lendo o AGENTS.md de um projeto TypeScript + Azure Functions chamado novatech-assistant. Você vai gerar a seção 'Project Management Rules' que outros agentes (Copilot, Claude Code) vão ler antes de gerar tasks, ADRs ou PRs. A seção deve ser prescritiva e machine-readable. Inclua: nomenclatura de tasks com formato de ID, labels obrigatórias, regras de ADR para decisões técnicas, os 4 validation gates do projeto (Gate 1 a Gate 4), e regras de idioma (português para gestão, inglês para código). Referências: as specs ficam em /specs/[módulo]/, os ADRs em /docs/adr/, os PRs em /docs/pull-requests/."

**Iterações realizadas:**

1. **Primeira geração:** A seção de gates usava linguagem descritiva ("quando chegar no gate, revise o código"). Substituí por linguagem imperativa com ação explícita do agente ("adicionar comentário no arquivo e PARAR") — agentes precisam saber o que executar, não o que observar.

2. **Segunda iteração:** Adicionei a regra `[ai-generated]` no corpo dos commits, ausente no output original. É importante para rastreabilidade de auditoria — saber quais partes do histórico vieram de agentes.

3. **Terceira iteração:** O Claude gerou regras de escopo genéricas ("não modifique arquivos de configuração"). Substituí por caminhos concretos do projeto (`/src`, `/specs`, `/skills`, etc.) — regra genérica é inútil para um agente que não sabe o que é "arquivo de configuração" no contexto específico.
