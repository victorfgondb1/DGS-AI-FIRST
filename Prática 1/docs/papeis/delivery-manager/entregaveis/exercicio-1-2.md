# Comunicação de Expectativas — NovaTech

**Autor:** Camila Ferreira — Delivery Manager (DB1)  
**Data:** 2026-07-28

---

## E-mail ao Diretor de Operações

**De:** Camila Ferreira (DB1)  
**Para:** [Diretor de Operações — NovaTech]  
**Assunto:** Projeto Assistente IA — Alinhamento de expectativas antes do kickoff

---

Prezado [Diretor],

O entusiasmo do time com o projeto é exatamente o combustível que precisamos para um go-live bem-sucedido em 3 meses. Antes do kickoff, quero garantir que estamos alinhados sobre o que o assistente vai entregar — porque a diferença entre "virou sucesso" e "decepcionou todo mundo" quase sempre está em expectativas desalinhadas desde o início, não na tecnologia em si.

**O assistente que vamos construir faz uma coisa muito bem:** quando um atendente faz uma pergunta, ele busca nos documentos da NovaTech, encontra as informações relevantes, e responde em linguagem natural citando a fonte. "Qual o prazo de devolução para clientes Gold?" — resposta em segundos, com fonte citada. "Qual o multiplicador de frete para a Região Norte?" — idem. O que hoje leva 12 minutos de busca manual cai para menos de 30 segundos.

**O que ele não faz** é diferente do Copilot da Microsoft, que vocês mencionaram como referência. O Copilot é um produto de 4 anos que age dentro do Office — cria reuniões, redige documentos, executa ações. O assistente que estamos construindo é um motor de consulta inteligente: busca e informa, não decide e não age. Essa distinção importa porque define o escopo do que será entregue em 3 meses.

Há também uma característica importante da tecnologia que precisa ser entendida: o assistente responde com base nos documentos que indexamos. Se a documentação tiver uma versão atualizada que ainda não foi indexada, ele vai responder com a versão antiga — sem nenhum aviso de que pode estar desatualizado. É como um colaborador muito eficiente que só sabe o que está nos documentos que ele leu. Precisaremos de um processo de atualização periódica da base (detalhado no plano de projeto).

Para que o sucesso do projeto seja objetivo e verificável — e não "ficou bom" ou "ficou ruim" —, proponho três critérios de aceitação mensuráveis:

1. **Tempo médio de consulta:** ≤ 30 segundos para responder uma pergunta que está coberta na documentação (medido em UAT com atendentes reais).
2. **Taxa de resposta com fonte:** ≥ 95% das respostas incluem citação de fonte verificável.
3. **Taxa de respostas corretas:** ≥ 90% de acurácia no conjunto de 50 perguntas de teste que definiremos juntos antes do go-live.

Podemos conversar sobre esses critérios no kickoff para ajustá-los ao que faz mais sentido para a operação de vocês.

Att,  
Camila Ferreira  
Delivery Manager — DB1

---

## One-Pager: Como o Assistente Funciona

*(Produzido com apoio do Claude Cowork — versão textual para referência)*

```
┌─────────────────────────────────────────────────────────────────┐
│         ASSISTENTE IA NOVATECH — Como funciona                  │
└─────────────────────────────────────────────────────────────────┘

  FLUXO DE UMA CONSULTA
  ─────────────────────

  Atendente pergunta         Pipeline busca              Assistente responde
  ┌──────────────┐          ┌────────────────┐          ┌─────────────────┐
  │ "Qual o SLA  │─────────▶│ Busca nos docs │─────────▶│ "Cliente Gold:  │
  │ do cliente   │          │ da NovaTech    │          │ 2h resposta,    │
  │ Gold?"       │          │ por similarid. │          │ 24h resolução.  │
  └──────────────┘          └────────────────┘          │ (SLA-2024)"     │
                                    │                   └─────────────────┘
                         ┌──────────┘
                         ▼
                    Documentos indexados:
                    • SharePoint (~800 PDFs)
                    • Confluence (~400 páginas)
                    • Planilhas (~50 arquivos)


  O QUE FAZ BEM                    O QUE NÃO FAZ
  ─────────────────────────────    ──────────────────────────────
  ✓ Responde perguntas             ✗ Não age em sistemas
    sobre procedimentos,             (não abre chamados,
    SLAs e fretes                    não envia e-mails)

  ✓ Cita a fonte de cada           ✗ Não decide por conta
    informação fornecida             própria em casos de
                                     exceção ou conflito

  ✓ Admite quando não sabe         ✗ Não garante informação
    e sugere escalação               100% atualizada se doc
                                     não foi re-indexado

  ✓ Responde em segundos,          ✗ Não é o Copilot da
    não minutos                      Microsoft (escopo menor,
                                     custo menor, prazo real)

  CRITÉRIOS DE SUCESSO (acordados antes do go-live)
  ─────────────────────────────────────────────────
  ○ Tempo de consulta: ≤ 30 segundos (vs. 12 minutos hoje)
  ○ Respostas com fonte: ≥ 95%
  ○ Acurácia: ≥ 90% no conjunto de perguntas de teste
```

---

## Notas de Uso das Ferramentas

**Claude (elaboração do e-mail):**

Prompt inicial solicitou e-mail de ajuste de expectativas para diretor que referenciou o Copilot. O Claude produziu uma versão demasiado técnica (mencionava "context window" e "embeddings"), precisei refinamento explícito:

> *"Reescreva o e-mail eliminando qualquer jargão técnico. O diretor não sabe o que é embedding ou janela de contexto. Use analogias do cotidiano: 'como um colaborador que só sabe o que leu' é mais claro do que 'limitado pela documentação indexada'."*

A versão final usa a analogia do colaborador eficiente que só conhece os documentos que leu — e elimina todos os termos técnicos.

**Claude Cowork (one-pager visual):**

Forneci a estrutura textual e os critérios de sucesso. O Cowork gerou uma versão formatada em colunas com comparativo "faz vs. não faz" — mais claro para apresentação executiva do que o texto corrido. A versão acima é a transcrição textual do visual gerado.
