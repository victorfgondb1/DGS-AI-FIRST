# Exercício 2.2 — Arquitetura MCP: Documento, Health Check e Contingência

**Autor:** Rafael Costa — Tech Lead  
**Data:** 2026-07-28

---

## Parte 1 — Documento de Arquitetura MCP

### Visão Geral

O MCP (Model Context Protocol) é a camada de integração entre as ferramentas de IA (Copilot, Claude Code) e o repositório `novatech-assistant`. Sem MCP, cada agente usa apenas o contexto da janela de conversa — o que é insuficiente para um projeto com múltiplos módulos, ADRs, specs e guardrails. Com MCP, o agente pode consultar arquivos reais do repositório antes de gerar código.

Esta arquitetura foi desenhada com duas prioridades:
1. **Segurança**: menor privilégio — o agente só acessa o que precisa para a tarefa em curso
2. **Contexto correto**: o agente lê specs e guardrails reais, não documentos copiados na conversa

---

### Diagrama de Arquitetura

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Ambiente de Desenvolvimento                     │
│                                                                     │
│  ┌───────────────┐    ┌───────────────────────────────────────────┐ │
│  │  Dev / TL / QA│    │              IDE / Terminal                │ │
│  │   (humano)    │───►│   GitHub Copilot / Claude Code            │ │
│  └───────────────┘    └──────────────────┬────────────────────────┘ │
│                                          │ MCP Protocol             │
│                                          ▼                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                   MCP Server Layer (.mcp/mcp.json)            │  │
│  │                                                               │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐  │  │
│  │  │ filesystem-src  │  │ filesystem-docs  │  │     git      │  │  │
│  │  │ (rw: src,specs, │  │ (ro: docs,data,  │  │ (ro: hist.)  │  │  │
│  │  │  skills,tests,  │  │  AGENTS.md,.mcp) │  │              │  │  │
│  │  │  docs/pr)       │  │                  │  │              │  │  │
│  │  └────────┬────────┘  └────────┬─────────┘  └──────┬───────┘  │  │
│  │           │                   │                    │           │  │
│  └───────────┼───────────────────┼────────────────────┼───────────┘  │
│              │                   │                    │              │
│              ▼                   ▼                    ▼              │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │               Repositório novatech-assistant/                 │  │
│  │  /src/  /specs/  /skills/  /tests/  /docs/  /data/  AGENTS.md│  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Fora do escopo MCP (inacessível ao agente):
  /.env  /.env.local  /*.pem  /node_modules  /.azure-pipelines
```

---

### Inventário de Servidores

| Servidor | Tipo | Escopo de Acesso | Permissão | Processo |
|----------|------|-----------------|-----------|---------|
| `filesystem-src` | stdio | `/src`, `/specs`, `/skills`, `/tests`, `/docs/pull-requests` | Leitura + Escrita | `npx @modelcontextprotocol/server-filesystem` |
| `filesystem-docs` | stdio | `/docs`, `/data`, `AGENTS.md`, `.mcp/` | Somente Leitura | `npx @modelcontextprotocol/server-filesystem` |
| `git` | stdio | Repositório completo (histórico) | Somente Leitura | `uvx mcp-server-git` |
| `memory` | stdio | Armazenamento persistente de sessão | Leitura + Escrita | `npx @modelcontextprotocol/server-memory` |

---

### Decisões de Arquitetura

**Decisão 1: filesystem separado em dois servidores**

*Alternativa rejeitada:* um único servidor filesystem com acesso completo ao repositório.
*Razão da separação:* sem a separação, um agente com instrução ambígua poderia sobrescrever um ADR, o AGENTS.md, ou um documento de produto. O erro seria silencioso — o arquivo seria sobrescrito sem aviso. Com dois servidores, a tentativa de escrita no servidor `filesystem-docs` retorna um erro explícito de permissão.

**Decisão 2: servidor `git` separado (não usar filesystem para histórico)**

O servidor `git` expõe operações do Git como ferramentas MCP (`git_log`, `git_diff`, `git_show`). O servidor filesystem também pode ler arquivos do repositório, mas não consegue reconstruir o histórico. Para tarefas de rastreabilidade (ex: "por que esse comportamento mudou?"), o servidor `git` é o meio correto.

**Decisão 3: sem `everything` em produção**

O servidor `everything` demonstra todas as primitivas MCP e é útil para debugging do protocolo. Em sessões de desenvolvimento normal, aumenta a superfície de ataque sem benefício funcional. Está disponível via `.mcp/mcp.dev.json` para uso explícito durante setup.

---

## Parte 2 — Health Check Script

*Este script seria salvo em `scripts/check-mcp-health.ts` e executado como `npm run mcp:health`.*

```typescript
#!/usr/bin/env npx ts-node
/**
 * Health check dos servidores MCP antes de iniciar uma sessão de trabalho.
 * Verifica: conectividade dos servidores, permissões de escrita, leitura de AGENTS.md.
 */

import { execSync } from "child_process";
import { existsSync, readFileSync, writeFileSync, unlinkSync } from "fs";
import { join } from "path";

const REPO_ROOT = process.cwd();
const RESULTS: { check: string; status: "ok" | "fail" | "warn"; detail?: string }[] = [];

function check(name: string, fn: () => void) {
  try {
    fn();
    RESULTS.push({ check: name, status: "ok" });
  } catch (err) {
    RESULTS.push({ check: name, status: "fail", detail: String(err) });
  }
}

// --- Verificação 1: mcp.json existe e é válido JSON ---
check("mcp.json exists and is valid", () => {
  const mcpPath = join(REPO_ROOT, ".mcp", "mcp.json");
  if (!existsSync(mcpPath)) throw new Error(".mcp/mcp.json not found");
  JSON.parse(readFileSync(mcpPath, "utf8")); // throws se JSON inválido
});

// --- Verificação 2: AGENTS.md existe e é legível ---
check("AGENTS.md is readable", () => {
  const agentsPath = join(REPO_ROOT, "AGENTS.md");
  if (!existsSync(agentsPath)) throw new Error("AGENTS.md not found at repo root");
  const content = readFileSync(agentsPath, "utf8");
  if (!content.includes("## Tech Stack")) throw new Error("AGENTS.md missing expected sections");
});

// --- Verificação 3: diretórios de escopo existem ---
const WRITE_DIRS = ["src", "specs", "skills", "tests", "docs/pull-requests"];
for (const dir of WRITE_DIRS) {
  check(`write-scope dir exists: ${dir}`, () => {
    const fullPath = join(REPO_ROOT, dir);
    if (!existsSync(fullPath)) throw new Error(`Directory not found: ${dir}`);
  });
}

// --- Verificação 4: teste de escrita no escopo permitido ---
check("write permission in /specs", () => {
  const testPath = join(REPO_ROOT, "specs", ".mcp-health-check");
  writeFileSync(testPath, "health check");
  unlinkSync(testPath); // limpa imediatamente
});

// --- Verificação 5: git disponível e repositório válido ---
check("git repository valid", () => {
  const result = execSync("git rev-parse --is-inside-work-tree", {
    cwd: REPO_ROOT,
    encoding: "utf8",
  }).trim();
  if (result !== "true") throw new Error("Not inside a git work tree");
});

// --- Verificação 6: servidores MCP respondem (ping via stdio) ---
// Nota: verificação simplificada — apenas testa se o binário existe no PATH
check("mcp filesystem server binary available", () => {
  execSync("npx --no @modelcontextprotocol/server-filesystem --version", {
    cwd: REPO_ROOT,
    encoding: "utf8",
    stdio: "pipe",
  });
});

// --- Relatório ---
console.log("\n=== MCP Health Check ===\n");
let hasFailure = false;
for (const result of RESULTS) {
  const icon = result.status === "ok" ? "✓" : result.status === "warn" ? "⚠" : "✗";
  console.log(`${icon} ${result.check}`);
  if (result.detail) console.log(`  → ${result.detail}`);
  if (result.status === "fail") hasFailure = true;
}

console.log(`\n${RESULTS.filter((r) => r.status === "ok").length}/${RESULTS.length} checks passed`);

if (hasFailure) {
  console.log("\n⚠ Falhas detectadas. Verifique os erros antes de iniciar sessão de trabalho com agentes.\n");
  process.exit(1);
} else {
  console.log("\n✓ Ambiente MCP pronto para uso.\n");
}
```

**Execução esperada (ambiente saudável):**

```
=== MCP Health Check ===

✓ mcp.json exists and is valid
✓ AGENTS.md is readable
✓ write-scope dir exists: src
✓ write-scope dir exists: specs
✓ write-scope dir exists: skills
✓ write-scope dir exists: tests
✓ write-scope dir exists: docs/pull-requests
✓ write permission in /specs
✓ git repository valid
✓ mcp filesystem server binary available

10/10 checks passed

✓ Ambiente MCP pronto para uso.
```

---

## Parte 3 — Plano de Contingência

### Cenários de Falha e Respostas

**Cenário 1: servidor `filesystem-src` não inicia (binário não encontrado ou erro de permissão)**

| Campo | Detalhe |
|-------|---------|
| Diagnóstico | `npm run mcp:health` retorna falha em "mcp filesystem server binary available" |
| Causa provável | `npx` não tem o pacote em cache + sem acesso à internet; ou versão do Node incompatível |
| Mitigação imediata | Instalar globalmente: `npm install -g @modelcontextprotocol/server-filesystem` e re-executar health check |
| Fallback de trabalho | Trabalhar com contexto manual: copiar conteúdo relevante de specs e AGENTS.md para a conversa antes de cada sessão de trabalho com o agente |
| Impacto | Agentes não têm acesso direto ao repositório — risco de gerar código inconsistente com specs. Gate 2 e Gate 3 devem compensar com revisão mais cuidadosa |

**Cenário 2: servidor `filesystem-docs` em modo de escrita (configuração incorreta)**

| Campo | Detalhe |
|-------|---------|
| Diagnóstico | Um agente modifica um ADR ou o AGENTS.md sem aprovação explícita |
| Causa provável | `.mcp/mcp.json` com `--read-write` no servidor `filesystem-docs` por erro de merge |
| Ação imediata | Reverter o commit com `git revert` — não usar `git reset --hard` sem verificar o que mais foi modificado |
| Prevenção | Health check verifica que `filesystem-docs` está configurado como `--read-only`; adicionar verificação explícita de configuração no script |
| Processo de revisão | Todos os commits em `/docs/adr/` e `AGENTS.md` passam por Gate 3 — revisor verifica que a mudança foi aprovada por humano, não gerada por agente |

**Cenário 3: servidor `memory` perde persistência entre sessões**

| Campo | Detalhe |
|-------|---------|
| Diagnóstico | Agente não lembra de decisões de sessão anterior; começa do zero |
| Causa provável | Storage do servidor memory está em memória volátil (configuração padrão não persiste em disco) |
| Impacto | Agente pode gerar código redundante ou inconsistente com decisões anteriores |
| Mitigação | Para decisões importantes de sessão, registrar em comentário no tasks.md ou em ADR — não confiar no memory como única fonte de verdade para decisões persistentes |
| Prevenção | Configurar o servidor memory com storage em arquivo: `--storage-path .mcp/memory-store.json` (excluído do Git via `.gitignore`) |

**Cenário 4: servidor `git` retorna histórico de repositório errado (multi-repo workspace)**

| Campo | Detalhe |
|-------|---------|
| Diagnóstico | Agente cita commits de outro projeto como contexto |
| Causa provável | `uvx mcp-server-git --repository .` resolve para o repositório pai se executado fora da raiz do `novatech-assistant` |
| Ação | Verificar que o script de inicialização do servidor é executado com `cwd` explícito apontando para a raiz do projeto |
| Configuração correta | `"args": ["mcp-server-git", "--repository", "/caminho/absoluto/novatech-assistant"]` no mcp.json |

---

**Evidência de uso do Claude:**

*Prompt enviado:* "Você é Tech Lead documentando a arquitetura MCP de um projeto TypeScript. O projeto tem 4 servidores MCP: filesystem-src (rw), filesystem-docs (ro), git (ro), memory (rw). Documente: diagrama de arquitetura mostrando como o agente interage com cada servidor, decisões que justificam a separação, e os 4 principais cenários de falha com plano de contingência para cada um."

*Ajuste principal:* O plano de contingência gerado pelo Claude tinha apenas "reiniciar o servidor" como ação para todos os cenários. Substituí por ações específicas por cenário — o plano de contingência do Cenário 2 (escrita acidental em docs) é completamente diferente do Cenário 1 (servidor não inicia), e um plano genérico não ajuda quando o problema é urgente.
