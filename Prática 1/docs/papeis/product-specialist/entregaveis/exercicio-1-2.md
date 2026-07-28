# Design de Jornada — Atendente com Assistente IA

**Autor:** Beatriz Campos — Product Specialist  
**Data:** 2026-07-28

---

## Jornada do Atendente

A jornada foi desenhada a partir dos dados de discovery: 320 chamados/dia, 12 min médios de busca, 15% dos casos escalados por falta de resposta. Três fluxos cobrem toda a operação real.

---

### Fluxo 1 — Caminho Principal

> Atendente recebe dúvida do cliente → consulta o assistente → recebe resposta com fonte → usa no atendimento

**Passo 1: Atendente recebe a dúvida**
O cliente está na linha ou no chat. A dúvida é tipicamente sobre prazo de entrega, regra de frete, política de devolução ou procedimento de reclamação.

**Passo 2: Atendente formula a pergunta para o assistente**
O atendente não precisa usar terminologia técnica. O assistente entende linguagem natural: "meu cliente quer devolver uma carga, o que eu faço?" funciona tão bem quanto "qual é o procedimento POL-001 para devolução?".

**Passo 3: Assistente retorna resposta com fonte**
A resposta inclui: (a) a informação solicitada, (b) a citação da fonte com código e seção, (c) aviso se a pergunta envolver exceção ou restrição.

**Passo 4: Atendente verifica e usa**
O atendente lê a resposta, verifica a coerência com o que sabe da operação, e transmite ao cliente. A fonte citada permite verificação imediata se houver dúvida.

**Guardrail 1 — Toda resposta cita fonte verificável:**
O assistente não pode responder "o prazo é 7 dias" — precisa responder "o prazo é 7 dias (POL-001, seção 3.2)". Sem fonte, o atendente não tem como verificar, e a resposta perde credibilidade. Este guardrail é técnico (a pipeline bloqueia respostas sem fonte) e comportamental (o assistente é instruído a sempre citar).

**Guardrail 2 — Exceções têm prioridade sobre regras gerais:**
Se a pergunta envolve um caso que é exceção a uma regra (carga perigosa, cliente especial, situação fora do padrão), o assistente começa pela restrição, não pela regra geral. "Cargas perigosas classes 1-6 ANTT NÃO podem ser devolvidas" vem antes de "o prazo de devolução padrão é 7 dias".

**Guardrail 3 — Valores calculados precisam de insumo:**
O assistente fornece o multiplicador e a fórmula, mas não inventa o valor base do frete. "O frete será valor base × 1.8 (PROC-042-v2, seção 2). O valor base deve ser obtido no sistema de tarifas" é correto. Inventar o valor base é erro crítico.

---

### Fluxo 2 — Fallback (assistente não tem resposta suficiente)

Ocorre quando: (a) a pergunta não tem cobertura documental, (b) o assistente encontrou informações conflitantes, ou (c) a resposta requer julgamento situacional.

**Trigger:** Assistente responde "Não localizei informação suficiente na documentação" ou "Encontrei versões conflitantes — recomendo verificar com o supervisor".

**Passo 1: Atendente recebe resposta de fallback**
A mensagem de fallback inclui: o que foi encontrado (mesmo que parcial), o que não foi encontrado, e a recomendação de escalação.

**Passo 2: Atendente decide escalar ou fazer uma pergunta diferente**
Se a pergunta foi mal formulada, o atendente pode reformular. Se a informação genuinamente não existe, escala para o supervisor.

**Passo 3: Supervisor resolve e o atendente registra**
Se o supervisor responde, o atendente deve registrar a resolução no sistema de chamados com a tag "resposta-sem-doc" — esse dado alimenta o processo de manutenção da base (quais perguntas precisam de documentação nova).

**Guardrail 4 — Fallback transparente, não silencioso:**
O assistente nunca simula uma resposta quando não tem dados. "Não encontrei na documentação disponível" é preferível a uma resposta parcial que parece completa. O silêncio estratégico protege o atendente de dar informação incorreta.

---

### Fluxo 3 — Feedback (resposta estava errada ou desatualizada)

Ocorre quando: o atendente percebe que a resposta está errada, o cliente informa que o procedimento mudou, ou o supervisor corrige o atendente.

**Passo 1: Atendente sinaliza o problema**
Interface simples: botão "Resposta incorreta" ou "Informação desatualizada" ao lado de cada resposta. O atendente escolhe o motivo: factualmente errado / fonte desatualizada / exceção não mencionada / outro.

**Passo 2: Feedback é registrado com metadados**
O sistema registra: a pergunta, a resposta dada, o motivo do feedback, e o ID do atendente. Sem identificação pessoal dos feedbacks, há risco de não investigar casos específicos.

**Passo 3: Revisão periódica pela equipe de produto**
Feedbacks são revisados semanalmente. Se uma pergunta recebe 3+ feedbacks negativos em uma semana, entra na fila de revisão documental. Se o documento-fonte foi atualizado, re-indexação é disparada.

**Por que o feedback loop é parte do produto, não feature futura:**
RAG não é um produto estático. A base documental muda. Procedimentos são atualizados. Sem um mecanismo de feedback, o assistente degrada silenciosamente à medida que a base real e a base indexada divergem. O feedback loop não é manutenção — é parte do produto.

---

## Diagrama Visual de Fluxo

*(Produzido com Claude Design — versão textual estruturada)*

```
                    JORNADA DO ATENDENTE — ASSISTENTE NOVATECH
════════════════════════════════════════════════════════════════════

FLUXO PRINCIPAL
───────────────
  Cliente faz         Atendente formula      Assistente busca
  pergunta          → pergunta em           → nos documentos
  ao atendente        linguagem natural       indexados
      │                     │                      │
      │                     │                 ┌────▼──────────────┐
      │                     │                 │ Resposta + Fonte  │
      │                     │                 └────┬──────────────┘
      │                     │                      │
      │               Atendente lê, ◄──────────────┘
      └──────────────── verifica e usa
                        no atendimento


FLUXO DE FALLBACK (quando o assistente não tem resposta suficiente)
────────────────────────────────────────────────────────────────────
  Assistente retorna ──▶ Atendente decide ──▶ Reformula
  "Não encontrei" ou                          pergunta
  "Versões conflitantes"      │
                              └──▶ Escala    ──▶ Supervisor resolve
                                   para sup.     Atendente registra
                                                 com tag "sem-doc"


FLUXO DE FEEDBACK (quando resposta estava errada)
──────────────────────────────────────────────────
  Atendente percebe ──▶ Clica "Resposta ──▶ Seleciona motivo:
  resposta incorreta      incorreta"         • factualmente errado
                                             • fonte desatualizada
                                             • exceção não mencionada
                               │
                               ▼
                     Feedback registrado
                     com metadados
                               │
                               ▼ (semanal)
                     Revisão de produto ──▶ Re-indexação se
                                           documento mudou
                                      ──▶ Criação de doc se
                                           gap confirmado


GUARDRAILS ATIVOS EM TODOS OS FLUXOS
──────────────────────────────────────
  ① Toda resposta cita fonte verificável (técnico + comportamental)
  ② Exceções têm prioridade sobre regra geral
  ③ Valores calculados: fórmula + multiplicador, nunca valor base inventado
  ④ Fallback transparente: "não encontrei" > resposta simulada

════════════════════════════════════════════════════════════════════
```

---

## Notas de Uso das Ferramentas

**Claude (elaboração da jornada):**

Prompt inicial produziu um fluxo muito simples — apenas o caminho feliz. Forcei a inclusão dos fluxos de exceção:

> *"O fluxo de fallback e o fluxo de feedback são tão importantes quanto o fluxo principal para um produto de IA em uso real. Um produto sem fallback claro encoraja atendentes a confiar cegamente. Um produto sem feedback loop degrada silenciosamente. Reescreva incluindo esses dois fluxos com o mesmo nível de detalhe do principal."*

A segunda versão incluiu os três fluxos. Pedi então que os guardrails fossem específicos ao domínio logístico (não "nunca inventar" genérico, mas "nunca inventar o valor base do frete" e "exceções de carga perigosa têm prioridade").

**Claude Design (diagrama):**

Forneci a jornada textual completa. O Design produziu um fluxo com os três caminhos lado a lado, usando cores para distinguir o caminho principal (verde), fallback (amarelo) e feedback (azul). A versão acima é a transcrição estruturada do diagrama — o visual original está no artefato do Design para apresentação ao cliente.
