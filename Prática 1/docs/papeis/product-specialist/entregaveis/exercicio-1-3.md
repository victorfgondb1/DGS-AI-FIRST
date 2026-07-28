# Especificação de Requisitos — Pipeline de RAG NovaTech

**Autor:** Beatriz Campos — Product Specialist  
**Data:** 2026-07-28  
**Versão:** 2.0 (após revisão com Claude)

---

## 1. Fontes de Dados — O que Entra e o que Fica de Fora

### Fontes incluídas na indexação

**SharePoint — documentos normativos:**
Todos os documentos com status "vigente" e responsável identificado (Operações, Compliance, Comercial). Inclui PDFs de procedimentos, políticas e tabelas de referência.

**Confluence — wiki oficial:**
Páginas publicadas com data de atualização e responsável identificado. Páginas sem responsável ou com data > 12 meses sem atualização entram em quarentena — não são excluídas, mas são marcadas com `status: revisar` e incluídas com aviso na resposta.

**Planilhas — tabelas de referência estáticas:**
Apenas planilhas com dados estáticos (tabelas de classificação ANTT, referências de código). Planilhas com dados operacionais dinâmicos (volumes, capacidades, tarifas atuais) ficam fora — esses dados mudam intradiariamente e qualquer versão indexada estará desatualizada.

### Fontes excluídas

**FAQ-Atendimento:** Indexado em índice separado com flag `fonte: informal`. Não é fonte primária de respostas. Consultado apenas como fallback com aviso explícito ao atendente. Razão: documento produzido por atendentes sem validação de Compliance — citar como fonte normativa cria risco de orientação incorreta.

**Documentos sem responsável identificado:** Excluídos da indexação até que um responsável seja atribuído. Um documento sem dono não tem processo de atualização — uma vez indexado, fica obsoleto sem que ninguém saiba.

**Versões depreciadas de documentos:** Excluídas após resolução formal de conflito (ver item 2). Mantidas em arquivo com flag `status: depreciado` para auditoria.

---

## 2. Tratamento de Documentos Contraditórios

### Quando dois documentos têm versões com valores conflitantes

**Pré-indexação (requisito de curadoria):**
Antes de qualquer documento entrar no índice, o pipeline verifica conflitos por código de documento (ex: PROC-042 e PROC-042-v2). Conflitos detectados são bloqueados para resolução humana.

O bloqueio é deliberado: indexar um conflito sem resolução é pior do que não indexar nenhum dos dois. Um conflito não resolvido significa que o assistente retornará valores inconsistentes dependendo de qual versão o retriever escolher — e o atendente não terá como identificar o problema.

**Resolução formal:**
Conflitos são resolvidos em workshop com Operações e Compliance (ver plano de discovery). Para cada conflito, é gerado um registro de decisão com: código do documento, versão vigente, data de vigência, responsável pela decisão, e assinatura. Apenas após esse registro o documento entra no índice.

**Em runtime (conflitos não detectados no pré-processamento):**
Se dois chunks recuperados para uma query tiverem valores numéricos conflitantes para o mesmo parâmetro (ex: dois multiplicadores diferentes para a Região Norte), o assistente:
1. Apresenta os dois valores com suas respectivas fontes
2. Indica que há divergência
3. Recomenda escalação para o supervisor

Formato esperado: "Encontrei dois valores para esse parâmetro: PROC-042-v1 indica 1.6, PROC-042-v2 indica 1.8. Recomendo confirmar com o supervisor qual versão está vigente."

---

## 3. Comportamento Quando a Pergunta Não Tem Resposta

**Regra:** O assistente nunca usa "conhecimento geral" de logística para preencher lacunas documentais.

**O que faz quando não encontra resposta:**
Responde explicitamente que não encontrou, informando o que buscou: "Não encontrei informação sobre [tema] na documentação disponível (POL-001, PROC-042-v2, SLA-2024). Recomendo consultar o supervisor ou verificar se há documentação específica para este caso."

**Razão:** A diferença entre "não sei" e uma resposta fabricada pode ser imperceptível para o atendente. Uma resposta fabricada confiante é mais prejudicial do que silêncio — o atendente aplica o procedimento errado acreditando que está correto. "Não encontrei" preserva a integridade operacional.

**Exceção para dados parciais:**
Quando o assistente encontra parte da informação mas não toda (ex: tem o multiplicador mas não o valor base do frete), ele fornece o que tem com a fonte e informa o que falta: "O multiplicador para a Região Norte é 1.8 (PROC-042-v2). Para calcular o valor final, preciso do valor base do frete — não localizado na documentação disponível."

---

## 4. Requisitos de Atualização

**SLA de atualização:** Documentos novos ou modificados devem estar disponíveis no assistente em até 24 horas após publicação na fonte original (SharePoint ou Confluence).

**Mecanismo:**
- Pipeline de re-indexação incremental executado 2x/dia (6h e 18h)
- Detecta documentos com data de modificação mais recente que a última indexação
- Re-indexa apenas os documentos alterados (não re-indexação total)
- Gera log de cada re-indexação com: documentos atualizados, chunks alterados, timestamp

**Notificação de atualização:**
Quando um documento-fonte de uma resposta recente é atualizado, o assistente inclui aviso nas próximas respostas que usarem aquele chunk: "(Nota: este documento foi atualizado em [data]. Confirme se o procedimento abaixo ainda é válido)". O aviso é removido após 48h.

**Documentos críticos — re-indexação manual disponível:**
Para documentos com alto impacto operacional (POL-001, PROC-042-v2, SLA-2024), o responsável pela área pode acionar re-indexação imediata via interface administrativa sem esperar o ciclo automático.

---

## 5. Requisitos de Rastreabilidade

**Citação de fonte — obrigatória:**
Toda resposta do assistente deve incluir, ao final de cada informação factual, a citação no formato: `(Fonte: [CÓDIGO], seção [X.X])`. Respostas sem citação de fonte são consideradas defeitos — não features.

**Por que toda informação, não só a resposta final:**
Se a resposta integra múltiplos documentos (ex: prazo de devolução + SLA do cliente + procedimento de abertura de chamado), cada parte deve citar sua fonte independente. Citação única no final não permite ao atendente identificar qual documento contradiz outro.

**Trecho do documento:**
A resposta deve incluir, quando possível, o trecho exato do documento que fundamenta a resposta. Não é obrigatório incluir o texto completo, mas o atendente deve conseguir verificar a origem sem abrir o documento.

Formato sugerido:
```
Resposta: O prazo de devolução é de 7 dias úteis.
Trecho: "Mercadorias podem ser devolvidas em até 7 dias úteis após o
recebimento" (POL-001, seção 3.2)
```

**Log de auditoria:**
Para fins de rastreabilidade operacional, cada interação deve ser registrada com: timestamp, ID do atendente, pergunta, chunks recuperados com scores, e resposta gerada. Retenção: 90 dias. Acesso: Compliance e supervisores.

---

## Histórico de Iteração com Claude

**Versão 1 — Problemas identificados pelo Claude:**

Apresentei a primeira versão da especificação ao Claude pedindo que identificasse gaps e ambiguidades.

> *"Revise essa especificação de requisitos de produto para um pipeline de RAG. Identifique: (1) requisitos que não são testáveis, (2) ambiguidades que dariam margem a interpretações diferentes, (3) casos de borda que não estão cobertos."*

**Feedback do Claude:**

1. "O requisito de atualização em 24h não especifica a partir de quando: 24h da publicação, da aprovação, ou de quando o sistema detecta a mudança? Esses podem ser momentos muito diferentes."

2. "A regra de tratar documentos contraditórios diz 'apresentar os dois valores' mas não define o que acontece se o atendente não conseguir escalar para o supervisor durante o chamado — o que ele faz com o cliente na linha?"

3. "A exclusão do FAQ está justificada pela origem informal, mas não há critério para documentos que começam como informais e são posteriormente validados. Como um documento 'promove de categoria'?"

**Alterações incorporadas:**

- Item 4 explicitou "24h após publicação na fonte original" para resolver a ambiguidade #1
- Item 3 adicionou instrução de dados parciais para resolver o caso de "não consegue escalar imediatamente" (#2)
- Item 1 adicionou "páginas em quarentena" para o caso de documentos sem responsável, e o status `revisar` como categoria intermediária — endereça a promoção de categoria (#3)
