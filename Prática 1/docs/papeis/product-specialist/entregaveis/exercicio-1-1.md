# Mapeamento de Intent — Análise de Documentação NovaTech

**Autor:** Beatriz Campos — Product Specialist  
**Data:** 2026-07-28

---

## Estratégia de Contexto

Minha abordagem é progressive disclosure: forneço ao modelo apenas o que é necessário em cada etapa, e só aprofundo onde faz sentido. Jogar 5 documentos completos no primeiro prompt seria desperdiçar o orçamento de atenção do modelo em leitura extensiva quando eu ainda nem sei quais documentos têm os maiores problemas.

**Princípio que guiou as escolhas:** antes de dar ao modelo mais dados, aproveite ao máximo o que já foi processado. Cada etapa produz um filtro que reduz o que a próxima etapa precisa consumir.

---

## Etapa 1 — Visão Geral (metadados e resumos apenas)

**Decisão de contexto:** Forneço apenas título, propósito declarado, status (formal/informal) e um resumo de 2 linhas de cada documento. Não o conteúdo. O objetivo é um mapa estruturado de cobertura, não análise profunda.

**Por quê essa ordem:** Se eu fornecer tudo de uma vez, o modelo vai tentar fazer análise profunda de 5 documentos simultaneamente. Com metadados, ele produz o mapa de cobertura em contexto mínimo — e eu uso esse mapa para decidir onde investir atenção na Etapa 2.

**Prompt:**
```
Analisando os metadados abaixo de 5 documentos da NovaTech:

1. POL-001 — Política de Devolução de Mercadorias (formal, Compliance)
   Resumo: Define regras para devolução em até 7 dias, com exceções não especificadas.

2. PROC-042 — Procedimento de Cálculo de Frete Especial (formal, Operações)
   Resumo: Fórmula para fretes acima de 500kg com tabela de multiplicadores regionais.

3. SLA-2024 — Tabela de SLA por Tipo de Cliente (formal, Comercial)
   Resumo: Prazos de resposta diferenciados por tier de cliente.

4. PROC-042-v2 — Procedimento de Cálculo de Frete (Revisado) (formal, Operações)
   Resumo: Mesma numeração do item 2, multiplicadores possivelmente diferentes.
   Sem indicação de vigência relativa ao item 2.

5. FAQ-Atendimento — Perguntas Frequentes (informal, produzido por atendentes)
   Resumo: 47 perguntas e respostas não validadas formalmente.

Produza:
(a) Mapa de temas cobertos pelos documentos
(b) Hipóteses de gaps não cobertos
(c) Documentos que mais merecem análise profunda na próxima etapa, com justificativa
```

**Output obtido:**

> **Temas cobertos:**
> - Devolução de mercadorias (POL-001 + FAQ parcialmente)
> - Cálculo de frete especial (PROC-042 + PROC-042-v2)
> - SLA por tier de cliente (SLA-2024)
>
> **Hipóteses de gaps:**
> - Nenhum documento cobre frete para cargas < 500kg (valor "normal")
> - Não há cobertura de procedimentos de reclamação formal
> - Processo de escalação para exceções não está documentado
>
> **Para análise profunda:**
> 1. PROC-042 e PROC-042-v2 (prioridade máxima): mesmo código, sem indicação de vigência → risco direto de respostas contraditórias sobre frete
> 2. POL-001 (prioridade alta): as "exceções não especificadas" no resumo podem ser críticas para operação

**Análise da etapa:** O output foi preciso e acionável com contexto mínimo. A hipótese de gap sobre frete < 500kg não estava na minha lista inicial — o modelo inferiu a ausência a partir dos limites declarados nos resumos. Isso demonstra o valor de um mapa estruturado antes da análise profunda.

---

## Etapa 2 — Análise Profunda (PROC-042 v1 e v2)

**Decisão de contexto:** Com base na Etapa 1, seleciono os dois PROC-042 para análise profunda. Forneço o conteúdo completo de ambos, lado a lado, pedindo análise específica de inconsistências.

**Por quê apenas dois documentos:** O budget de atenção do modelo é finito. Fornecer os 5 documentos completos aqui fragmentaria a análise — o modelo dividiria atenção entre todos os documentos em vez de focar nos dois que têm o problema mais crítico. Análise concentrada produz resultado melhor.

**Prompt:**
```
Analise os dois documentos abaixo — versões do mesmo procedimento de frete.
Identifique:
(a) Todos os valores numéricos divergentes entre as versões
(b) O impacto operacional de cada divergência
(c) O que estaria faltando para um sistema RAG saber qual usar

[PROC-042]
Multiplicadores regionais (cargas acima de 500kg):
Sul: 1.2 | Sudeste: 1.0 | Centro-Oeste: 1.3 | Nordeste: 1.4 | Norte: 1.6

[PROC-042-v2]
Multiplicadores regionais (cargas acima de 500kg):
Sul: 1.3 | Sudeste: 1.1 | Centro-Oeste: 1.4 | Nordeste: 1.5 | Norte: 1.8
```

**Output obtido:**

> **Divergências numéricas:**
>
> | Região | v1 | v2 | Diferença |
> |--------|----|----|-----------|
> | Sul | 1.2 | 1.3 | +8,3% |
> | Sudeste | 1.0 | 1.1 | +10% |
> | Centro-Oeste | 1.3 | 1.4 | +7,7% |
> | Nordeste | 1.4 | 1.5 | +7,1% |
> | Norte | 1.6 | 1.8 | +12,5% |
>
> **Impacto operacional:** Todas as regiões têm multiplicador maior na v2. Para uma carga de 1.000kg com valor base de R$500, a diferença entre v1 e v2 na Região Norte é R$100 por envio (500 × 0.2). Para 200 cargas/mês nessa rota, R$20.000/mês de diferença em cobrança.
>
> **O que falta para RAG:** Metadado de vigência com data de início de validade. Sem isso, o sistema de busca não tem critério objetivo para escolher qual versão usar.

**Análise da etapa:** A análise financeira do impacto (R$20.000/mês) não estava no meu prompt — o modelo inferiu a partir dos dados fornecidos. Esse tipo de cálculo de impacto é exatamente o que preciso para levar para o discovery humano com argumentação concreta.

---

## Etapa 3 — Cruzamento com FAQ

**Decisão de contexto:** Forneço os outputs condensados das Etapas 1 e 2 (não os documentos originais de novo) mais o conteúdo do FAQ. O modelo já tem o contexto das inconsistências — quero que cruze com o que os atendentes realmente perguntam.

**Prompt:**
```
Context da análise anterior:
- PROC-042 tem duas versões sem indicação de vigência (multiplicadores divergem em 7-12%)
- POL-001 tem exceção de carga perigosa (classes 1-6 ANTT) não detalhada no resumo
- Gaps identificados: frete < 500kg, procedimento de reclamação, escalação de exceções

Agora analise o FAQ de atendentes abaixo e identifique:
(a) Perguntas do FAQ que se relacionam com as inconsistências identificadas
(b) Práticas informais que contradizem ou complementam políticas formais
(c) Perguntas frequentes sem cobertura em nenhum documento formal

[FAQ-ATENDIMENTO — seleção relevante]
P: "Como calcular frete para cliente que quer enviar 600kg para o Norte?"
R: "Usa a tabela mais recente que o Comercial mandou no último mês."

P: "O cliente perguntou se pode devolver eletrônico danificado."
R: "Depende. Carga normal, 7 dias. Se for carga especial perigosa, não pode."

P: "Temos tier Platinum para clientes VIP?"
R: "Não existe oficialmente, mas alguns supervisores dão tratamento preferencial."
```

**Output obtido:**

> **Cruzamentos com inconsistências:**
> - O FAQ orienta usar "a tabela mais recente do Comercial" para frete — isso indica que os atendentes já sabem que há versões diferentes, mas a prática informal (pegar a versão que o Comercial mandou) não é documentada nem auditável.
> - A resposta sobre carga perigosa está correta mas incompleta: confirma a exceção, mas não menciona as classes ANTT (1-6) que delimitam o escopo.
>
> **Práticas informais preocupantes:**
> - A menção ao "tier Platinum" sem cobertura normativa é um risco: se o assistente indexar o FAQ, pode responder que Platinum existe, quando não há SLA documentado para esse tier.
>
> **Gaps não cobertos:**
> - Frete para cargas < 500kg: nem o PROC-042 nem o FAQ explica esse cenário
> - O procedimento de reclamação formal não aparece em nenhum dos documentos analisados

**Análise da etapa:** O cruzamento revelou algo que eu não havia percebido: a prática do FAQ de "usar a tabela mais recente que o Comercial mandou" é a solução informal exata para o problema formal da coexistência das duas versões do PROC-042. Os atendentes já lidam com isso — mas de forma não rastreável.

---

## Riscos Identificados para o Discovery Humano

**R1 — Tier Platinum como alucinação potencial**

O FAQ menciona "alguns supervisores dão tratamento preferencial" para VIPs. Se esse texto for indexado, o assistente pode inferir que existe um tier Platinum com benefícios não documentados. Isso é exatamente o tipo de alucinação que não parece errado — parece como "informação extra útil".

**Ação no discovery:** Entrevistar os supervisores mencionados no FAQ. Entender se existe de fato um processo informal de VIP. Se sim, documentar ou excluir explicitamente do escopo do assistente. Se não, excluir a menção do FAQ antes da indexação.

**R2 — Procedimento informal de versão de frete**

A prática de "usar a tabela que o Comercial mandou" existe porque o problema de versão do PROC-042 é real e os atendentes encontraram uma solução de workaround. O problema é que esse workaround não é auditável.

**Ação no discovery:** Workshop com Operações e Comercial para formalizar qual versão é vigente. O discovery humano precisa transformar esse workaround informal em política explícita.

---

## Reflexão: Progressive Disclosure vs. Dump Total

Se eu tivesse colado os 5 documentos completos no primeiro prompt, o resultado provável seria:

1. O modelo tentaria sintetizar todos os temas simultaneamente — análise superficial de tudo em vez de análise profunda de nada.
2. Os documentos menores (FAQ, SLA) teriam menos atenção relativa do que deveriam — precisamente os que têm os riscos mais interessantes (Platinum, prática informal de versão).
3. A inconsistência dos PROC-042 poderia aparecer na análise, mas sem o cálculo de impacto financeiro que emergiu quando o contexto era focado.

O que a abordagem progressiva comprou: análise financeira do impacto do PROC-042 (R$20K/mês), detecção da prática informal como sinal de risco latente, e identificação do tier Platinum como alucinação potencial — todos com contexto total menor do que um dump único teria consumido.

O custo da abordagem progressiva: 3 interações em vez de 1. Para um processo de discovery profissional, esse custo é irrisório frente à qualidade do output.
