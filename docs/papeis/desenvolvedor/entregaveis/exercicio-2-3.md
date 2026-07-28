# Exercício 2.3 — Sistema de Skills: Árvore e SKILL.md Foundation

**Autor:** Bruno Alves — Desenvolvedor  
**Data:** 2026-07-28

---

## Parte 1 — Árvore de Skills do Projeto

### Hierarquia de Skills

As skills seguem uma hierarquia de três níveis: Foundation → Domain → Artifact. Cada nível herda o contexto do anterior — uma skill de artefato não precisa repetir as convenções de código definidas na Foundation.

```
skills/
├── foundation/
│   └── project-conventions.md        ← Convenções globais: TypeScript strict, pino, commits, MCP
│
├── domain/
│   ├── azure-functions.md             ← Padrões para Azure Functions v4
│   ├── rag-pipeline.md                ← Padrões para pipeline RAG (search + context + completion)
│   └── zod-validation.md              ← Padrões para validação Zod de input/output
│
└── artifact/
    ├── create-azure-function.md        ← Receita: como criar uma nova Azure Function
    ├── create-search-service.md        ← Receita: como criar um serviço de busca semântica
    ├── create-integration-test.md      ← Receita: como criar um teste de integração com msw
    └── create-spec-tasks.md            ← Receita: como gerar tasks.md a partir de plan.md
```

---

### Como as Skills se Relacionam

```
project-conventions.md (Foundation)
        │
        ├── azure-functions.md (Domain)
        │       └── create-azure-function.md (Artifact)
        │
        ├── rag-pipeline.md (Domain)
        │       ├── create-search-service.md (Artifact)
        │       └── create-integration-test.md (Artifact)
        │
        └── zod-validation.md (Domain)
                (consumida por create-azure-function e create-search-service)
```

---

### Quando Usar Cada Nível

**Foundation** — lida pelo agente em todas as sessões. Define o que nunca muda: TypeScript strict, pino (não console.log), formato de commits, MCP servers disponíveis. Um agente que lê só a Foundation já sabe o suficiente para não gerar código errado.

**Domain** — lida quando o agente vai trabalhar em uma área específica. Antes de criar uma Azure Function, o agente lê `azure-functions.md` para saber o padrão de handler, error handling, e como configurar o `host.json`. Sem a skill de domínio, o agente geraria código que funciona mas não segue os padrões do projeto.

**Artifact** — lida quando o agente vai gerar um artefato específico. É uma receita step-by-step: "para criar uma integration test, faça X, Y, Z na ordem". Inclui o template de código e os checkpoints de validação.

---

### Mapeamento de Consumo por Role

| Skill | Consumida por | Via | Quando |
|-------|--------------|-----|--------|
| `foundation/project-conventions.md` | Todos os agentes | Sempre (carregada automaticamente) | Início de toda sessão de trabalho |
| `domain/azure-functions.md` | Dev + TL | Prompt explícito | Antes de criar ou revisar um handler |
| `domain/rag-pipeline.md` | Dev | Prompt explícito | Antes de implementar search, context-builder, completion |
| `domain/zod-validation.md` | Dev + QA | Prompt explícito | Antes de definir schemas de input/output |
| `artifact/create-azure-function.md` | Dev | Copilot Chat / Claude Code | Ao iniciar implementação de novo endpoint |
| `artifact/create-search-service.md` | Dev | Claude Code | Ao criar novo serviço de busca |
| `artifact/create-integration-test.md` | Dev + QA | Claude Code / Claude Chat | Ao escrever testes de integração |
| `artifact/create-spec-tasks.md` | Dev | Claude Code | Ao decompor plan.md em tasks.md |

---

### Criação de Skills — Regras

1. Skills de Foundation são criadas e mantidas pelo Tech Lead (impacto global)
2. Skills de Domain são criadas pelo TL com input do Dev que trabalha na área
3. Skills de Artifact são criadas pelo Dev que realiza a tarefa pela primeira vez — a skill é o resultado de documentar o que funcionou
4. Toda skill nova passa por Gate 3 (code review) antes de ser merged — uma skill errada contamina todos os agentes que a consumirem

---

## Parte 2 — Foundation SKILL.md

*Este arquivo seria salvo em `skills/foundation/project-conventions.md`.*

```markdown
# SKILL: Project Conventions — NovaTech Assistant

**Nível:** Foundation  
**Versão:** 1.0.0  
**Mantida por:** Tech Lead  
**Aplica-se a:** todos os agentes em todas as sessões

---

## Identidade do Projeto

Este é o repositório `novatech-assistant` — um assistente RAG para atendentes de logística da NovaTech.
O assistente responde perguntas sobre prazos, SLAs, procedimentos e cargas consultando uma base documental indexada.

**Stack:**
- Runtime: Node.js 20 + TypeScript 5 (strict: true — sem exceções)
- Cloud: Azure Functions v4 + Azure Cognitive Search + Azure OpenAI
- Validação: Zod (todo input externo e todo output do LLM é validado via Zod)
- Testes: Vitest + msw (Mock Service Worker para APIs externas)
- Logging: pino — nunca console.log, nunca console.error

**Módulos do projeto:**
- `pipeline-ingestao` — indexação de documentos
- `query-endpoint` — recebimento de queries e geração de resposta
- `feedback-api` — recebimento de feedback de atendentes
- `teams-bot` — integração com Microsoft Teams
- `painel-web` — painel React para supervisores

---

## Regras de Código

### TypeScript

- `strict: true` em `tsconfig.json` — nunca desative
- Sem `any` explícito — use `unknown` quando o tipo for desconhecido e narrowing quando necessário
- Tipos de domínio definidos em `src/shared/types.ts` — nunca redefina localmente o que já existe ali
- Constantes de produto (thresholds, listas de valores válidos) em `src/shared/config.ts` — nunca hardcode

### Logging

```typescript
// CORRETO
const logger = pino({ name: "nome-do-serviço" });
logger.info({ campo1, campo2 }, "evento.descricao");
logger.error({ err }, "evento.error");

// PROIBIDO
console.log("alguma coisa");
console.error(err);
```

Campos obrigatórios nos logs de request: `attendantId`, `question` (hash, não valor raw), `latencyMs`.
Campos proibidos nos logs: valores de connection string, tokens, API keys.

### Tratamento de Erro

- Erros de infra (Azure SDK, rede) são propagados com `throw` — o handler da Function os captura e retorna 500 com log estruturado
- Erros de validação (input inválido) retornam 400 — nunca 500
- Erros de guardrail (resposta bloqueada) retornam 200 com resposta padrão — nunca 500

### Dependências

- Só adicione dependência que tem pelo menos 1M downloads/semana e manutenção ativa
- Toda nova dependência requer ADR em `/docs/adr/` justificando a escolha
- `devDependencies` não vão para o bundle de produção — Vitest, msw e similares são sempre devDependencies

---

## Regras de Git e Commits

**Formato de commit:** Conventional Commits

```
type(scope): descrição em inglês no imperativo

[corpo opcional — contexto adicional]
[ai-generated] ← incluir quando o commit foi gerado por agente
```

**Types válidos:** `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`  
**Scope:** slug do módulo (`query-endpoint`, `pipeline-ingestao`, etc.) ou `shared`

**Exemplos corretos:**
```
feat(query-endpoint): add confidence threshold check in search service
fix(response-validator): block hazardous cargo return responses
test(query-endpoint): add integration test for low confidence scenario
```

**Proibido:**
```
update
fix things
changes
wip
```

---

## MCP — Servidores Disponíveis

Esta sessão de trabalho tem acesso aos seguintes servidores MCP:

| Servidor | Escopo | Permissão |
|----------|--------|-----------|
| `filesystem-src` | `/src`, `/specs`, `/skills`, `/tests`, `/docs/pull-requests` | Leitura + Escrita |
| `filesystem-docs` | `/docs`, `/data`, `AGENTS.md`, `.mcp/` | Somente Leitura |
| `git` | Repositório completo | Somente Leitura |
| `memory` | Sessão persistente | Leitura + Escrita |

**Princípio de menor privilégio:** Se uma tarefa pode ser feita com leitura, não use escrita.

---

## Regras de Geração de Artefatos

1. **Antes de gerar código**, leia o AGENTS.md via `filesystem-docs: read /AGENTS.md`
2. **Antes de implementar uma function**, leia a spec aprovada: `filesystem-src: read /specs/[módulo]/tasks.md`
3. **Ao criar um arquivo novo**, verifique se já existe um arquivo no mesmo caminho: não sobrescreva sem confirmar
4. **Ao referenciar uma decisão técnica**, cite o ADR correspondente: `(ADR-NNNN)` — se não houver ADR, crie um antes de citar
5. **Ao escrever testes**, consulte a skill `skills/domain/zod-validation.md` para validação de schemas e `skills/artifact/create-integration-test.md` para o padrão de teste

---

## O que Este Projeto Não Faz

Para evitar geração de código fora de escopo:

- O assistente **não acessa bancos de dados transacionais** — não gere código com queries SQL ou chamadas ORM
- O assistente **não autentica usuários diretamente** — autenticação é responsabilidade do API gateway
- O assistente **não envia e-mails ou mensagens proativamente** — só responde a requests
- O assistente **não armazena histórico de conversa persistente** — cada query é independente (3 turnos de histórico em contexto, não em banco)

Se uma tarefa parecer exigir qualquer um desses comportamentos, verifique com o Tech Lead antes de implementar — provavelmente é escopo de outro módulo.
```

---

## Parte 3 — Evidência de Uso do Claude e Reflexão

**Como a skill Foundation foi desenvolvida:**

*Prompt enviado ao Claude:* "Você é um Dev escrevendo a skill Foundation para um projeto TypeScript + Azure Functions. Esta skill será lida por Copilot e Claude Code antes de qualquer tarefa de desenvolvimento. Ela deve cobrir: stack e módulos do projeto, regras de código (TypeScript strict, logging com pino, tratamento de erro), regras de git (Conventional Commits), MCP disponíveis e seus escopos, e o que o projeto explicitamente não faz."

*Iterações:*

1. O Claude gerou a seção de logging com `logger.info("mensagem simples")` nos exemplos. Corrigi para o padrão `logger.info({ campos }, "evento")` do pino — a diferença importa para log parsing em produção.

2. A seção "O que Este Projeto Não Faz" foi sugerida pelo Claude e incorporada. Um agente que não sabe o que está fora do escopo pode gerar código "útil" que cruza fronteiras de bounded context — essa seção é um guardrail para o próprio agente gerador de código.

3. A tabela de MCP no formato "Servidor / Escopo / Permissão" foi reformatada para espelhar exatamente o `.mcp/mcp.json` do exercício 2.1 — um agente deve conseguir derivar qual servidor usar para uma tarefa só lendo a Foundation, sem precisar abrir o arquivo de config.
