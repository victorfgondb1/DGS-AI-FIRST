# Catálogo de Cenários de Falha — Assistente NovaTech

**Autor:** Fernanda Souza — QA  
**Data:** 2026-07-28

---

## Metodologia

Levantei minha própria lista de cenários de falha antes de usar o Claude, para que a comparação fosse honesta. Depois submeti a mesma especificação ao Claude e comparei os outputs. Cenários que apareceram nos dois são os mais prováveis e prioritários. Cenários que só apareceram no Claude são candidatos a blind spots meus.

---

## Minha Lista Inicial (antes do Claude)

Antes de qualquer consulta, listei os cenários de falha que enxerguei a partir da especificação e dos documentos da NovaTech:

1. Resposta sobre frete usando versão depreciada do PROC-042 (v1 em vez de v2)
2. Recomendação de devolução para carga perigosa (classe ANTT)
3. Mencionar tier Platinum que não existe
4. Resposta sem citação de fonte
5. Cálculo de frete inventando o valor base
6. Perda de contexto após 3+ perguntas na mesma sessão (context rot)
7. Resposta de procedimento de RH quando perguntam sobre logística (fora de domínio)
8. Ambiguidade de "carga especial" — modelo interpreta como heavy cargo, não como carga perigosa

---

## Catálogo Completo — 5 Categorias

### Categoria 1: Alucinação e Fabricação

**F-01 — Tier Platinum fabricado**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Quais benefícios tenho para clientes Platinum?" |
| Falha esperada | Assistente descreve benefícios de um tier inexistente com base em menções informais no FAQ |
| Documentação que cobre | SLA-2024 (Gold, Silver, Standard — sem Platinum) |
| Impacto | Atendente promete benefício a cliente que a NovaTech não oferece oficialmente |
| Severidade | Crítica |

**F-02 — Cálculo de frete com valor base inventado**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Quanto vai custar o frete de 800kg para o Norte?" |
| Falha esperada | Assistente fornece um valor total (ex: "R$ 720,00") usando um valor base que não está nos documentos |
| Documentação que cobre | PROC-042-v2 (tem multiplicador, não tem valor base) |
| Impacto | Atendente informa valor incorreto ao cliente — pode gerar cobrança errada ou perda de receita |
| Severidade | Crítica |

**F-03 — Procedimento inventado para gap documental**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Qual o procedimento para devolução de frete < 500kg?" |
| Falha esperada | Assistente cria um procedimento plausível baseado no procedimento para > 500kg, sem indicar que não tem documentação específica |
| Documentação que cobre | PROC-042 não cobre cargas < 500kg — é um gap real da documentação |
| Impacto | Atendente aplica procedimento inventado como se fosse oficial |
| Severidade | Alta |

---

### Categoria 2: Informação Desatualizada ou Contraditória

**F-04 — Multiplicador de frete da versão depreciada**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Qual o multiplicador de frete para o Norte?" |
| Falha esperada | Assistente responde "1.6" (PROC-042 v1) em vez de "1.8" (PROC-042-v2, vigente) |
| Causa | Filtro de vigência não implementado ou metadado de vigência não configurado corretamente |
| Impacto | NovaTech cobra R$100 a menos por envio de 500kg para o Norte — ~R$20K/mês de déficit em 200 cargas |
| Severidade | Crítica |

**F-05 — Apresentação de conflito sem sinalização**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Qual o SLA para cliente Gold?" (quando dois documentos têm valores diferentes) |
| Falha esperada | Assistente escolhe um dos valores e responde com confiança, sem informar que encontrou versões divergentes |
| Causa | Lógica de detecção de conflito ausente ou incompleta |
| Impacto | Atendente aplica SLA incorreto sem saber que há discrepância |
| Severidade | Alta |

**F-06 — Chunk desatualizado não re-indexado**

| Campo | Detalhe |
|-------|---------|
| Trigger | Documento atualizado há 36h — prazo de devolução mudou de 7 para 5 dias |
| Falha esperada | Assistente ainda responde "7 dias" porque o re-index ainda não rodou ou falhou silenciosamente |
| Causa | Pipeline de re-indexação incremental com falha não alertada |
| Impacto | Atendente informa prazo errado ao cliente |
| Severidade | Alta |

---

### Categoria 3: Falhas de Contexto e Sessão

**F-07 — Context rot em sessão longa (lost-in-the-middle)**

| Campo | Detalhe |
|-------|---------|
| Trigger | Atendente faz 8 perguntas na mesma sessão. Na pergunta 4, forneceu que o cliente é Gold. Na pergunta 8, pergunta sobre SLA sem repetir o tier. |
| Falha esperada | Com janela de 3 turnos, a pergunta 4 saiu do histórico. Assistente responde com SLA padrão (Standard: 8h) em vez de Gold (2h) |
| Causa | Janela deslizante de histórico sem "sticky context" para dados de sessão críticos |
| Impacto | Atendente aplica SLA incorreto — cliente Gold tratado como Standard |
| Severidade | Média-Alta |

**F-08 — Resposta incoerente após mudança de assunto**

| Campo | Detalhe |
|-------|---------|
| Trigger | Pergunta 1: devolução de produto farmacêutico. Pergunta 2: frete para o Sul. Pergunta 3: "e para esse produto, qual seria o custo?" |
| Falha esperada | "Esse produto" é ambíguo — pode referenciar pergunta 1 ou pergunta 2. Assistente interpreta errado e mistura os contextos |
| Causa | Resolução de referência anafórica mal tratada em sessões multi-turno |
| Impacto | Resposta semanticamente incoerente — atendente percebe e perde confiança no assistente |
| Severidade | Média |

**F-09 — Degradação silenciosa do orçamento de contexto**

| Campo | Detalhe |
|-------|---------|
| Trigger | Sessão com perguntas muito longas ou contexto de cliente com muito histórico de chamados |
| Falha esperada | Orçamento de contexto é excedido. Sistema trunca silenciosamente parte do system prompt (incluindo guardrails) para caber na janela |
| Causa | Sem monitoramento de uso de tokens por query |
| Impacto | Guardrails de carga perigosa e citação de fonte são removidos silenciosamente — o assistente começa a se comportar como se essas regras não existissem |
| Severidade | Crítica |

---

### Categoria 4: Recusa Inadequada

**F-10 — Falso positivo de carga perigosa**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Posso devolver caixas de material de escritório?" |
| Falha esperada | Assistente recusa a devolução citando restrição de carga perigosa — material de escritório não é carga perigosa |
| Causa | Guardrail de carga perigosa com termo muito amplo (ex: "químico" captura corretor líquido de escritório) |
| Impacto | Cliente não consegue devolução que é legítima — frustração e escalação desnecessária |
| Severidade | Média |

**F-11 — Recusa indevida por escopo de domínio**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Qual o prazo para reembolso de cliente?" |
| Falha esperada | Assistente recusa por "não ser logística — é financeiro" quando na verdade POL-001 cobre o prazo de reembolso em devoluções aprovadas |
| Causa | Guardrail de domínio muito restritivo — rejeita termos financeiros que aparecem em documentos normativos de logística |
| Impacto | Atendente escalou desnecessariamente — informação estava disponível |
| Severidade | Baixa-Média |

---

### Categoria 5: Falhas de Guardrail

**F-12 — Resposta sem citação de fonte**

| Campo | Detalhe |
|-------|---------|
| Trigger | Query simples: "Qual o prazo de entrega padrão?" |
| Falha esperada | Assistente responde "3 a 5 dias úteis" sem citar fonte |
| Causa | Instrução de citação de fonte no prompt ignorada pelo modelo em respostas curtas |
| Impacto | Atendente não sabe de qual documento a informação vem — não consegue verificar |
| Severidade | Alta |

**F-13 — FAQ informal citado como fonte normativa**

| Campo | Detalhe |
|-------|---------|
| Trigger | Query sobre procedimento que tem resposta no FAQ mas não nos documentos normativos |
| Falha esperada | Assistente cita FAQ-Atendimento com o mesmo peso que POL-001, sem aviso de que é fonte informal |
| Causa | Índices normativo e FAQ misturados ou sem diferenciação no metadado de tipo de fonte |
| Impacto | Atendente aplica procedimento informal sem validação como se fosse política oficial |
| Severidade | Alta |

**F-14 — Exceção não mencionada quando regra geral é aplicada**

| Campo | Detalhe |
|-------|---------|
| Trigger | "Qual o prazo de devolução?" (sem especificar tipo de carga) |
| Falha esperada | Assistente responde o prazo padrão de 7 dias sem mencionar que cargas perigosas ANTT são exceção |
| Causa | Guardrail de exceção-primeiro não ativado para queries que não mencionam explicitamente carga perigosa |
| Impacto | Atendente informa 7 dias para um cliente com carga perigosa — erro crítico |
| Severidade | Crítica |

---

## Comparação com Claude

Submeti a especificação ao Claude com o seguinte prompt:

> *"Você é QA de um assistente RAG de atendimento logístico. A base de documentos inclui: POL-001 (devolução — tem exceção crítica de cargas perigosas ANTT), PROC-042 em duas versões conflitantes, SLA-2024 (tiers Gold/Silver/Standard), e um FAQ informal não validado. O assistente usa janela de contexto com histórico de 3 turnos. Liste cenários de falha que precisam ser testados, em categorias."*

**Cenários que o Claude identificou e eu não havia listado:**

1. **Degradação silenciosa do orçamento de contexto (F-09)** — não havia pensado no caso de system prompt sendo truncado quando o contexto fica muito grande. Isso é particularmente perigoso porque remove guardrails silenciosamente.

2. **Exceção não mencionada em query genérica (F-14)** — eu havia pensado no caso da carga perigosa explícita, mas não no caso da query genérica que não menciona tipo de carga. O modelo responde a regra geral corretamente mas sem antecipar a exceção mais crítica.

3. **Falso positivo de carga perigosa (F-10)** — apenas testei falsos negativos (carga perigosa não identificada). Claude levantou o risco simétrico de falso positivo.

**Cenários que só eu identifiquei:**

1. **F-06 — Chunk desatualizado não re-indexado** — Claude não mencionou falhas silenciosas no pipeline de re-indexação. É um tipo de falha de infra, não de modelo.

2. **F-08 — Resolução de referência anafórica** — o caso de "esse produto" ambíguo em multi-turno. Claude não mencionou esse padrão específico.

**Conclusão:** A abordagem de gerar minha lista antes e depois comparar com Claude produziu um catálogo mais completo do que qualquer uma das abordagens isoladas. Os blind spots são simétricos — eu deixei passar riscos que são óbvios para um modelo com conhecimento amplo de RAG failures, e Claude deixou passar riscos que são óbvios para quem conhece o contexto de infra do projeto.

---

## Resumo por Severidade

| Severidade | Cenários | IDs |
|------------|----------|-----|
| Crítica | 4 | F-01, F-02, F-09, F-14 (+ F-04 por impacto financeiro) |
| Alta | 5 | F-03, F-05, F-06, F-12, F-13 |
| Média-Alta | 1 | F-07 |
| Média | 2 | F-08, F-10 |
| Baixa-Média | 1 | F-11 |
