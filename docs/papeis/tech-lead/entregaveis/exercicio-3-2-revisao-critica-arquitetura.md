# Exercício 3.2 — Revisão Crítica da Arquitetura Gerada com IA

**Autor:** Rafael Costa — Tech Lead  
**Data:** 2026-07-28

---

## Parte 1 — Minha Avaliação de Riscos (Antes do Claude)

*Análise independente por artefato, antes de consultar qualquer IA.*

---

### Artefato 1 — AGENTS.md (gerado pelo Claude, 4 refinamentos, 15 páginas)

**Risco:** Documentos longos gerados por IA tendem a acumular redundância e contradições entre seções. Com 4 refinamentos sem revisão diff sistemática, é provável que existam regras duplicadas com formulações diferentes ou regras que se contradizem.

**Risco adicional:** 15 páginas é muito longo para um agente consumir eficientemente como contexto. Agentes tendem a dar menos peso a seções distantes do início e do fim do documento. Regras críticas enterradas no meio do AGENTS.md podem ser silenciosamente ignoradas pelo Copilot.

**O que verificar antes do go-live:**
1. Revisar diff do v1 para v4 — identificar quais seções foram alteradas e se a intenção original foi preservada
2. Checar se há contradições entre seções (ex: duas regras diferentes para o mesmo comportamento)
3. Verificar que as regras mais críticas (Zod, pino, não logar dados pessoais) estão no início ou em destaque, não enterradas na página 12

---

### Artefato 2 — 3 Skills (1 testada, 2 sem refinamento)

**Risco:** Uma skill é o contexto que o agente usa antes de executar uma tarefa. Uma skill incorreta ou ambígua não falha com erro — ela faz o agente gerar código "correto" segundo a skill mas errado segundo os padrões reais do projeto.

**As 2 skills sem refinamento são o principal risco técnico do go-live.** Se essas skills forem usadas pelo Copilot em ambiente de desenvolvimento, elas podem:
- Instrucionar o Copilot a usar padrões diferentes dos do AGENTS.md
- Não cobrir casos de borda que a Foundation (testada) cobre
- Gerar inconsistência de comportamento entre desenvolvedores que usam skills diferentes

**O que verificar:**
1. Identificar quais as 2 skills sem refinamento e qual tipo são (Domain ou Artifact)
2. Para cada uma: comparar com a Foundation e o AGENTS.md para identificar inconsistências
3. Executar pelo menos uma tarefa com cada skill e revisar o output — isso é o "refinamento" que falta

---

### Artefato 3 — Pipeline de Ingestão e Query Endpoint (~60-70% Copilot)

**Risco:** Código gerado por IA sem revisão cuidadosa pode ter problemas que passam nos testes mas falham em edge cases de produção: connection leaks, falta de tratamento de erros em caminhos raros, assunções sobre tamanho de payload.

**Risco específico ao contexto:** O `feedback-handler.ts` que o Dev revisou neste cenário ilustra exatamente o tipo de problema que surge: código que parece funcionar mas viola regras de segurança e do AGENTS.md. Se 60-70% do pipeline principal foi gerado assim, há risco de problemas similares escondidos.

**O que verificar:**
1. Code review focado em: error handling em chamadas externas (Azure Search, Azure OpenAI), logging de dados pessoais, tratamento de respostas parciais do Azure Search
2. Verificar se o filtro `vigente: true` está sendo aplicado corretamente (crítico — chunk desatualizado gerando resposta errada é o INC-03)
3. Verificar se o context budget da ADR-0002 está sendo respeitado programaticamente (não apenas no prompt)

---

### Artefato 4 — System Prompt (6 iterações sem changelog)

**Risco:** Este é o risco de governança mais crítico do go-live. Sem documentar por que cada versão mudou, o time não pode:
- Fazer rollback para uma versão anterior que funcionava melhor
- Entender qual mudança causou uma degradação que surgir em produção
- Justificar para a NovaTech por que uma resposta mudou entre sprints

**Analogia com código:** É como um arquivo crítico com 6 commits com mensagem "update" sem descrição — no momento de um bug, você não sabe qual mudança causou o problema.

**O que verificar:**
1. Reconstruir (por memória ou histórico de conversa) a justificativa de cada mudança nas 6 versões
2. Estabelecer controle de versão formal: cada versão do prompt tem um ID, data, autor, e justificativa de mudança
3. Testar a versão atual contra os golden tests antes do go-live — se falhar, saber qual versão foi a última que passava

---

## Parte 2 — Co-Revisão com Claude

*Prompt enviado ao Claude:*

> "Você é Tech Lead revisando riscos pré-go-live de um projeto com vários artefatos gerados por IA: AGENTS.md (4 refinamentos, 15p), 3 skills (1 testada, 2 não), pipeline ~60-70% Copilot, system prompt com 6 iterações sem changelog. Identifique os principais riscos por artefato e adicione riscos que eu possa ter perdido."

**Riscos adicionais levantados pelo Claude:**

1. **AGENTS.md:** O Claude identificou que um documento de 15 páginas pode ter *scope creep* de regras — regras adicionadas ao longo dos refinamentos que não deveriam estar no AGENTS.md (ex: detalhes de implementação que pertencem às skills). Isso dilui o documento e confunde os agentes.

2. **Skills sem refinamento:** O Claude acrescentou que skills de Artifact são especialmente arriscadas sem refinamento — elas contêm receitas step-by-step que, se incorretas, geram código estruturalmente errado que compila mas viola padrões do projeto.

3. **System prompt sem changelog:** O Claude identificou o risco de *prompt drift* — pequenas mudanças acumuladas ao longo de 6 iterações podem ter deslocado o comportamento do assistente de forma não intencional, sem que ninguém perceba porque o sistema parece funcionar.

4. **Pipeline Copilot:** O Claude adicionou: código gerado por IA em TypeScript com `strict: true` pode ter typecasts forçados (`as unknown as Type`) que suprimem erros do compilador. Precisa de revisão manual nos pontos de conversão de tipo.

---

## Parte 3 — Comparação

| Artefato | Minha avaliação | Claude acrescentou |
|---------|-----------------|-------------------|
| AGENTS.md | Contradições, tamanho | Scope creep, regras fora de lugar |
| Skills sem refinamento | Risco de inconsistência | Skills de Artifact têm risco específico |
| Pipeline Copilot | Error handling, ADR-0002, logging | Typecasts forçados |
| System prompt | Risco de governança, sem rollback | Prompt drift não intencional |

Concordei com todos os adicionais do Claude. Eles são complementares — não contradizem minha análise, expandem com ângulos que eu não havia articulado explicitamente.

---

## Parte 4 — Priorização para as 2 Semanas

Com apenas 2 semanas para o go-live, não é possível verificar tudo. A priorização abaixo foca no que reduz mais risco em menos tempo.

### Verificar primeiro (semana 1)

1. **System prompt: criar changelog retroativo** — 2h de trabalho, elimina o risco de governança mais imediato. Mesmo que a reconstrução seja parcial, ter qualquer documentação é melhor que zero.

2. **Skills sem refinamento: executar uma tarefa com cada** — 4h por skill. Se gerar output inconsistente, a skill é bloqueada até ser refinada. Melhor descobrir agora do que ter o Copilot gerando código errado em produção.

3. **AGENTS.md: diff v1→v4 e checagem de contradições** — 3h. Foco nas seções de segurança (logging de dados pessoais, Zod) — contradições nessas seções têm maior impacto.

### Verificar na semana 2 (se houver tempo)

4. **Pipeline: code review focado em error handling e context budget** — verificar os 5-10 arquivos críticos de `src/services/` manualmente, não o código inteiro.

### Aceitar como risco residual

5. **Cobertura de 100% do código gerado pelo Copilot** — impossível nas 2 semanas disponíveis. O risco residual é aceito, documentado, e monitorado via observabilidade pós-go-live: alertas de erro 5xx detectarão problemas que passaram no code review.

6. **Refactoring do AGENTS.md para remover scope creep** — pode ser feito na primeira sprint após o go-live, sem urgência de segurança.

**Critério de priorização:** Priorizo o que pode causar dano silencioso (system prompt, skills) sobre o que causa falha visível (pipeline com error handling ruim gera 500 que o DM vê no painel).
