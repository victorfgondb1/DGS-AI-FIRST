# Plano de Discovery — Projeto Assistente IA NovaTech

**Autor:** Camila Ferreira — Delivery Manager (DB1)  
**Data:** 2026-07-28

---

## Estrutura: Intent (IA) → Discovery (Humano)

O discovery deste projeto tem duas camadas que operam em sequência. A fase de Intent usa agentes de IA para pré-processar o que pode ser processado automaticamente — catalogar, comparar, identificar padrões. O discovery humano foca no que IA não faz: validar, priorizar, decidir e entender o contexto organizacional por trás de um documento.

Essa sequência existe porque humanos são caros e finitos. Não faz sentido um analista passar 2 dias lendo 800 PDFs para identificar quais têm tabelas complexas — isso é trabalho de script. O analista deve entrar com os resultados já processados e usar seu tempo para o que só humano faz: entender por que aquele procedimento é escrito daquele jeito, quem depende dele, e o que vai mudar quando o assistente entrar em produção.

---

## Fase de Intent — Atividades de Agentes de IA

**Duração estimada: Dias 1-4 (paralelo à preparação de acessos)**

### IA-01: Auditoria de formato e conteúdo dos PDFs

**O que o agente faz:** Lê cada PDF do SharePoint, classifica por tipo (texto nativo, tabela complexa, fluxograma como imagem, documento escaneado), conta páginas, estima densidade de texto. Gera relatório: distribuição de formatos, lista de documentos que precisarão de tratamento especial (OCR, parser de tabelas).

**Por que IA:** É trabalho repetitivo, sistemático e sem necessidade de julgamento. Um humano levaria 3-4 dias. O script leva 2-3 horas.

**Entregável:** `relatorio-auditoria-pdfs.csv` com colunas: arquivo, tipo, páginas, flag_ocr, flag_tabela, flag_fluxograma.

---

### IA-02: Detecção de documentos conflitantes

**O que o agente faz:** Analisa todos os documentos buscando pares com: mesmo código (ex: PROC-042 e PROC-042-v2), conteúdo parcialmente sobrepostos (mesmos termos chave, mesma área temática), valores numéricos divergentes (multiplicadores, prazos, percentuais). Produz lista de conflitos com os valores divergentes lado a lado.

**Por que IA:** Encontrar divergências em 1.250 documentos manualmente não é viável em 2 semanas. O agente não decide qual versão é vigente (isso é humano), mas traz os conflitos já formatados para decisão.

**Entregável:** `relatorio-conflitos.md` com cada par de documentos conflitantes, os valores divergentes, e campo vazio para "versão vigente" a ser preenchido por humano.

---

### IA-03: Mapeamento de temas e gaps de cobertura

**O que o agente faz:** Lê todos os documentos disponíveis e produz um mapa temático: quais temas estão cobertos (devolução, frete, SLA, compliance), com que nível de detalhe, e quais temas são mencionados mas não detalhados (possíveis gaps). Também identifica os termos mais frequentes nas buscas do FAQ para cruzar com a cobertura documental.

**Por que IA:** Síntese de volume alto com identificação de padrões é onde LLMs têm vantagem clara sobre leitura humana.

**Entregável:** `mapa-temas.md` com cobertura por área temática e lista de gaps candidatos para validação humana.

---

### IA-04: Análise inicial do FAQ-Atendimento

**O que o agente faz:** Para cada uma das 47 perguntas do FAQ, verifica se há um documento normativo que a cobre (POL-001, PROC-042, SLA-2024) e, se sim, se as respostas são consistentes. Identifica perguntas do FAQ sem cobertura normativa — candidatas a lacunas que precisam de documentação nova.

**Por que IA:** Cruzamento sistemático entre FAQ e base normativa é trabalho de lookup — exatamente o que o agente faz bem.

**Entregável:** `analise-faq.md` com cada pergunta classificada como: coberta e consistente / coberta e inconsistente / sem cobertura normativa.

---

## Fase de Discovery Humano

**Duração estimada: Dias 3-10 (inicia quando os outputs de Intent chegam)**

### H-01: Workshop de resolução de conflitos documentais

**Quem:** DM + Tech Lead (DB1) + Responsável de Operações (NovaTech) + Compliance (NovaTech)  
**Quando:** Dia 5 (após IA-02 entregar lista de conflitos)  
**Duração:** 3 horas

**O que acontece:** O relatório de conflitos da fase Intent é usado como agenda. Para cada conflito, a NovaTech decide qual versão é vigente e assina formalmente. Resultado: tabela de vigência que bloqueia a ingestão de versões depreciadas.

**Por que humano:** A decisão de qual PROC-042 é vigente é decisão de negócio com implicação legal — não é decisão técnica. Nenhum agente pode fazer isso.

---

### H-02: Entrevistas com atendentes (sessões de 45 minutos)

**Quem:** Product Specialist + 3 atendentes selecionados (NovaTech)  
**Quando:** Dias 4-6  
**Número de sessões:** 3

**O que investigar:**
- Quais são os tipos de pergunta mais frequentes que hoje levam mais de 5 minutos para responder?
- Em que situações a resposta encontrada no documento não é suficiente — o atendente precisa interpretar, julgar ou escalar?
- Qual o vocabulário que os atendentes usam? (pode ser diferente do vocabulário formal dos documentos)
- Qual o maior medo em relação ao assistente?

**Por que humano:** O atendente sabe o que dói na operação. Nenhum documento descreve "na prática, quando o sistema cai às 14h, a gente faz assim". Essa informação só vem de entrevista.

---

### H-03: Validação do mapa de gaps com supervisores

**Quem:** DM + 2 supervisores de atendimento (NovaTech)  
**Quando:** Dias 7-8  
**Duração:** 2 horas

**O que acontece:** Os outputs de IA-03 e IA-04 (gaps candidatos, FAQ inconsistente) são apresentados aos supervisores para validação. Alguns gaps são reais e precisam de documentação nova. Outros são gaps intencionais ("isso a gente sempre delega para o supervisor — não deve ir para o assistente"). A distinção não aparece no documento — só na conversa.

---

### H-04: Definição de critérios de aceitação com o cliente

**Quem:** DM + Diretor de Operações (NovaTech)  
**Quando:** Dia 9  
**Duração:** 1,5 horas

**O que acontece:** Com o mapa de gaps e a lista de conflitos resolvidos em mãos, definir formalmente os critérios de sucesso do projeto. Os critérios propostos (tempo ≤ 30s, 95% com fonte, 90% acurácia) são negociados e documentados. Resultado: documento de aceite de escopo assinado.

---

## Cronograma Visual — 2 Semanas de Discovery

*(Gerado com Claude Cowork — versão textual estruturada)*

```
SEMANA 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Dia 1   │ Pré-req │ Checklist de acessos enviado para TI NovaTech
        │         │ Setup de ambientes DB1

Dia 1-2 │ Intent  │ IA-01: Auditoria PDFs (script em execução)
        │         │ IA-02: Detecção de conflitos

Dia 3   │ Intent  │ IA-03: Mapeamento de temas
        │         │ IA-04: Análise FAQ

Dia 4   │ Humano  │ Entrevista atendente #1 (NovaTech)
        │         │ Revisão dos outputs de Intent com Tech Lead

Dia 5   │ Humano  │ H-01: Workshop resolução de conflitos
        │         │ Entrevista atendente #2

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SEMANA 2
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Dia 6   │ Humano  │ Entrevista atendente #3
        │         │ Compilação de resultados de entrevistas

Dia 7-8 │ Humano  │ H-03: Validação de gaps com supervisores
        │         │ Refinamento do mapa de cobertura documental

Dia 9   │ Humano  │ H-04: Sessão de critérios de aceite com diretor

Dia 10  │ Síntese │ Consolidação do discovery (DM + Product Spec)
        │         │ Preparação do kickoff técnico (sprint planning)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## O que a NovaTech Precisa Fornecer

| Item | Prazo | Responsável NovaTech | Impacto se Atrasar |
|------|-------|----------------------|-------------------|
| Acesso ao SharePoint (leitura) | Dia 1 | TI | Bloqueia IA-01 e IA-02 |
| Acesso ao Confluence (export) | Dia 1 | TI | Bloqueia IA-03 e IA-04 |
| Confirmação de 3 atendentes para entrevistas | Dia 3 | Gerente de Atendimento | Bloqueia H-02 |
| Representante de Compliance disponível no Dia 5 | Dia 5 | Compliance | Bloqueia H-01 — sem isso, conflitos ficam em aberto |
| Representante de Operações disponível no Dia 5 | Dia 5 | Operações | Idem |
| Disponibilidade do diretor no Dia 9 | Dia 9 | Diretoria | Atrasa validação de escopo |

---

## Processo com Claude

**Prompt 1 — estrutura inicial:**
> *"Monte um plano de discovery de 2 semanas para um projeto de assistente RAG, onde agentes de IA analisam documentação antes de qualquer entrevista humana. Quais atividades pertencem à fase de Intent (IA) e quais pertencem ao discovery humano?"*

O Claude retornou uma lista bem estruturada mas sem clareza sobre o que torna uma atividade "de IA" versus "de humano". Ajustei:

> *"Para cada atividade de IA, explique em uma frase por que IA é a escolha certa (não apenas que é possível). Para cada atividade humana, explique por que IA não é suficiente."*

O segundo output foi significativamente mais útil — a distinção "IA faz o que é repetitivo e sistemático, humano faz o que requer julgamento e contexto organizacional" é o argumento central do plano.

**Prompt 2 — adaptação ao cronograma:**

> *"Reorganize em cronograma de 2 semanas considerando: acessos de TI não vêm antes do dia 1, outputs de Intent precisam ser revisados antes das entrevistas, e o workshop de conflitos documentais exige disponibilidade simultânea de Compliance e Operações da NovaTech (que é a maior dependência do projeto)."*

Essa rodada corrigiu um problema sério no rascunho: o workshop de conflitos estava no dia 3, antes de qualquer saída de Intent. O Claude ajustou para o dia 5, com as saídas de IA-01 e IA-02 já disponíveis como agenda.
