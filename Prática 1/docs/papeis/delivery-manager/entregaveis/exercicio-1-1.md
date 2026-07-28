# Avaliação de Viabilidade — Assistente IA NovaTech

**Autor:** Camila Ferreira — Delivery Manager (DB1)  
**Data:** 2026-07-28  
**Versão:** 1.0  
**Elaborado com:** Claude Sonnet 4.6 (3 rodadas de refinamento documentadas)

---

## Síntese para a Diretoria

**O projeto é viável.** A tecnologia de RAG resolve o problema central da NovaTech — reduzir o tempo de busca de 12 para menos de 2 minutos por chamado — sem exigir que o modelo "saiba tudo". O assistente não é um oráculo: é um motor de busca semântico com geração de linguagem natural.

**A condição crítica para cumprir o prazo de 3 meses:** três decisões precisam ser tomadas e documentadas na semana zero do projeto, antes de qualquer desenvolvimento. Se ficarem em aberto até a sprint 2, o prazo vira aposta.

---

## Mapa de Riscos

### Categoria 1 — Riscos de Dados (impacto direto na qualidade)

#### R1 — Documentação contraditória sem hierarquia de versão

A NovaTech confirma que dois documentos com o mesmo código (PROC-042 e PROC-042-v2) têm multiplicadores de frete diferentes para todas as regiões, sem indicação de qual é vigente. Um pipeline de RAG indexa os dois igualmente — o retriever não sabe que um substitui o outro. Resultado concreto: a mesma pergunta sobre frete pode retornar 1.6 ou 1.8 para a Região Norte dependendo de qual versão o algoritmo recuperou primeiro. O atendente aplica o valor errado, o cliente recebe cobrança incorreta, e ninguém detecta porque a resposta "parece certa".

| Dimensão | Avaliação |
|----------|-----------|
| Probabilidade | **Alta** — contradição confirmada, e há indicação de mais casos |
| Impacto na qualidade | **Crítico** — erro silencioso em cobrança |
| Impacto no prazo | **Médio** — pode ser resolvido em paralelo ao desenvolvimento |
| Impacto no custo | **Médio** — curadoria requer tempo de Operações + Compliance |

**Mitigação concreta:** Antes da ingestão, executar um script de detecção de documentos com mesmo código e versões diferentes. Para cada conflito encontrado, Operações e Compliance definem qual versão é vigente e assinam o campo `versao_vigente = true`. Apenas documentos com esse campo são indexados na produção. Essa decisão precisa estar documentada antes do kickoff.

---

#### R2 — FAQ informal indexado junto com políticas normativas

A NovaTech tem um FAQ-Atendimento produzido por atendentes experientes, com 47 perguntas e respostas não validadas por Compliance. Se esse documento for indexado no mesmo nível das políticas oficiais (POL-001, PROC-042), o assistente pode citar um procedimento informal como se fosse norma. O risco não é que o FAQ esteja errado — é que o atendente não consegue distinguir na resposta o que é política oficial e o que é prática informal.

| Dimensão | Avaliação |
|----------|-----------|
| Probabilidade | **Alta** — FAQ existe, é relevante semânticamente para muitas queries |
| Impacto na qualidade | **Alto** — degrada autoridade das respostas |
| Impacto no prazo | **Baixo** — separação por índice é mudança arquitetural simples |

**Mitigação concreta:** Dois índices de busca separados. O índice normativo contém apenas documentos validados por Compliance. O FAQ é consultado como fallback, com a resposta marcada explicitamente: "(Prática de atendimento — não validado por Compliance. Confirme com supervisor para casos críticos)".

---

### Categoria 2 — Riscos de Qualidade do LLM (específicos da tecnologia)

#### R3 — Alucinação confiante em lacunas documentais

A NovaTech reconhece que atendentes hoje resolvem dúvidas "perguntando para quem sabe" — o que confirma que a base documental tem lacunas. LLMs tendem a preencher lacunas com inferências plausíveis que parecem corretas mas são fabricadas. A diferença entre um resultado de busca vazio ("não encontrei nada") e uma alucinação confiante ("o procedimento é X") é que a segunda passa pela triagem do atendente sem levantar suspeita.

Exemplo concreto do risco: a base não documenta o procedimento para devoluções de clientes internacionais. Um atendente pergunta. O assistente não encontra documentação, mas infere um procedimento a partir de analogias com regras domésticas. O atendente aplica. A operação falha porque o procedimento internacional é diferente.

| Dimensão | Avaliação |
|----------|-----------|
| Probabilidade | **Alta** — lacunas documentais confirmadas |
| Impacto na qualidade | **Crítico** — resposta errada parece certa |
| Impacto no prazo | **Baixo** — prevenção via guardrails é parte do desenvolvimento |

**Mitigação concreta:** Requisito de arquitetura não negociável: toda resposta do assistente deve incluir citação de fonte verificável. Resposta sem citação de fonte é bloqueada pelo pipeline antes de chegar ao atendente. O critério de aceitação explícito no contrato: "o assistente responde 'não encontrei na documentação' em X% dos casos de perguntas sem cobertura documental" — esse percentual é definido e testado no UAT.

---

#### R4 — Context rot em sessões longas no Teams

O assistente rodará integrado ao Teams. Um atendente com 8h de turno pode manter a mesma janela de chat aberta e fazer 20-30 perguntas na mesma sessão. Cada pergunta acumula histórico no contexto enviado ao modelo. À medida que o histórico cresce, ele ocupa espaço no contexto que deveria estar disponível para os chunks relevantes da pergunta atual. O resultado: a pergunta da hora 7 do turno recebe uma resposta pior do que a pergunta da hora 1 — sem nenhum aviso ao atendente e sem nenhuma mensagem de erro no sistema.

Esse fenômeno é chamado de "context rot" — não é um bug de software, é uma característica fundamental de como LLMs processam contexto. A degradação é gradual e silenciosa, o que a torna especialmente difícil de diagnosticar em produção.

| Dimensão | Avaliação |
|----------|-----------|
| Probabilidade | **Certa** — é uma característica, não um bug |
| Impacto na qualidade | **Alto** — invisível em testes unitários |
| Impacto no prazo | **Médio** — estratégia de contexto requer prototipagem e teste |

**Mitigação concreta:** A arquitetura deve definir antes do desenvolvimento: teto máximo de tokens de histórico por sessão (recomendo 3-4 turnos), número fixo de chunks por query independente do histórico, e política de truncamento transparente (ao atingir o limite, o assistente avisa: "Sessão reiniciada para manter qualidade de respostas"). Isso precisa estar na spec técnica, não como correção pós-go-live.

---

### Categoria 3 — Riscos de Expectativa e Escopo

#### R5 — Gap entre expectativa "como o Copilot" e entrega real

O briefing do diretor é explícito: ele quer "algo como o Copilot". O Copilot da Microsoft é um produto de 3+ anos de desenvolvimento, integrado com Office 365, capaz de agir em sistemas (criar reuniões, redigir documentos, executar ações). O assistente que vamos entregar em 3 meses é um motor de consulta documental — busca e sintetiza, não age e não decide. A distância entre as duas expectativas, se não for gerenciada explicitamente antes do kickoff, se manifesta como scope creep nas sprints finais, quando o diretor pede "mas o Copilot faz X, por que o nosso não faz?".

| Dimensão | Avaliação |
|----------|-----------|
| Probabilidade | **Alta** — gap de expectativa está documentado no briefing |
| Impacto no custo | **Alto** — cada funcionalidade não planejada compromete o prazo |
| Impacto na qualidade | **Médio** — foco dividido degrada tudo |

**Mitigação concreta:** Sessão de alinhamento de escopo com o diretor antes do kickoff — não uma apresentação, uma negociação documentada. Produto final da sessão: documento de "o que está dentro e o que está fora" assinado pelo sponsor da NovaTech. Métricas de sucesso mensuráveis acordadas antes de começar.

---

## Três Perguntas ao Tech Lead

**1. Quais os resultados da amostragem dos PDFs?**

"Antes de travar o cronograma, preciso saber a composição real dos ~800 PDFs do SharePoint. Quanto é texto nativo, quanto tem tabelas renderizadas como imagem, e quanto é documento digitalizado que precisa de OCR? Consigo rodar esse diagnóstico em 2 dias se tiver acesso ao SharePoint na semana zero. Preciso dessas proporções porque o esforço de pipeline de ingestão é completamente diferente entre 'tudo é texto nativo' e '25% precisa de OCR'."

*Por que importa para o DM:* Essa variável é o maior driver de incerteza no cronograma. Descobrir na sprint 3 que 40% dos documentos precisam de OCR é adicionar 3-4 semanas — e provavelmente comprometer o prazo.

**2. Como vamos tratar os documentos conflitantes — responsabilidade nossa ou da NovaTech?**

"O PROC-042 tem duas versões com valores diferentes. Quero definir agora: é a NovaTech que nos entrega a base já curada (com versão vigente definida), ou é nossa equipe que implementa lógica de versionamento no pipeline? Se for deles: precisa estar no contrato como pré-requisito com data. Se for nosso: precisa estar no escopo técnico com estimativa de esforço. Sem essa decisão, o risco fica em aberto e cai no nosso colo na sprint 2."

*Por que importa para o DM:* Curadoria documental é trabalho especializado que envolve Compliance e área de negócio da NovaTech. Se não for formalmente atribuído, ninguém faz.

**3. Qual é a estratégia de contexto para o Teams?**

"Precisamos definir agora os limites técnicos de sessão: quantos turnos de histórico mantemos, quantos chunks por query, e o que acontece quando o limite é atingido. Não estou pedindo a implementação — estou pedindo a decisão arquitetural. Porque sem isso, as sprints de desenvolvimento vão assumir valores default que podem ser inadequados para o uso real da NovaTech, e vamos precisar refazer em produção."

*Por que importa para o DM:* Context rot é o único risco desse projeto que é invisível em testes automatizados e só aparece em uso real contínuo. É exatamente o tipo de coisa que destrói a confiança do usuário depois do go-live.

---

## Processo de Construção com Claude

### Rodada 1 — Levantamento inicial de riscos

Forneci ao Claude o briefing completo da NovaTech e pedi identificação de riscos ligados a características de LLMs aplicados ao caso.

> *"Você é DM de um projeto de assistente RAG para empresa de logística com ~1.250 documentos em SharePoint, Confluence e planilhas. Quais riscos técnicos de LLM você identificaria para um projeto de 3 meses? Foco em prazo, custo e qualidade."*

**O que veio:** Lista razoável com alucinação, custo de API, privacidade de dados, resistência dos usuários. Todos corretos, nenhum específico para a NovaTech.

**O que faltou:** Nenhuma menção ao context rot em sessões Teams, nenhuma análise do risco dos documentos contraditórios, nenhuma distinção entre FAQ informal e política normativa.

### Rodada 2 — Injeção de contexto específico

> *"Esses riscos estão corretos mas genéricos. Agora considere: (1) dois PROC-042 com multiplicadores diferentes sem indicação de vigência, (2) FAQ produzido por atendentes sem validação por Compliance, (3) integração via Teams onde o atendente mantém sessão aberta por horas. Como esses detalhes mudam a análise?"*

**O que melhorou:** Claude elaborou como o retriever não distingue versões — ambas têm o mesmo vocabulário. Conectou o FAQ informal ao risco de "contaminação de fonte normativa". Explicitou a mecânica do context rot em sessões longas.

**O que ainda estava fraco:** As mitigações ainda eram genéricas ("implementar versionamento", "monitorar qualidade").

### Rodada 3 — Tornando mitigações acionáveis

> *"Para cada risco, reescreva a mitigação como tarefa concreta: quem faz, o que entrega, e qual é o gate (critério de que está resolvido). Elimine qualquer mitigação do tipo 'monitorar' ou 'ficar atento' que não seja acionável com um ticket de sprint."*

**O que melhorou:** Claude transformou "resolver contradições documentais" em "script de detecção de conflitos + campo `versao_vigente` + assinatura de Compliance antes da ingestão". Transformou "monitorar context rot" em "limite de 4 turnos de histórico + aviso transparente ao atingir o limite + teste de regressão em sessões de 10+ perguntas".

**Lição:** Claude produz análises mais úteis quando o pedido é específico sobre o que "útil" significa. A pergunta "identifique riscos" produz um checklist genérico. A pergunta "reescreva cada mitigação como tarefa acionável com owner e gate de entrega" produz algo que pode ir direto para um plano de projeto.
