# Exercício 2.1 — Recorte de Domínio e Spec de Produto (SDD)

**Autor:** Ana Ferreira — Product Specialist  
**Data:** 2026-07-28

---

## Parte 1 — Mapa de Bounded Contexts

### Contexto

Antes de escrever qualquer requisito, é necessário definir as fronteiras do que o assistente faz, o que está fora do seu escopo, e como os diferentes subdomínios se relacionam. Sem esse recorte, agentes de IA geram outputs que cruzam fronteiras implícitas e criam ambiguidade.

---

### Bounded Contexts do Assistente NovaTech

#### Context 1: Atendimento Operacional

**O que está DENTRO:**
- Respostas sobre prazos de entrega e devolução
- Cálculo de multiplicadores de frete (com base em tabela vigente)
- Consulta de SLAs por tier de cliente (Gold, Silver, Standard)
- Identificação de restrições por tipo de carga (cargas perigosas ANTT)
- Sinalização de quando um documento está desatualizado

**O que está FORA:**
- Tomada de decisão sobre exceções (o assistente informa — o atendente decide)
- Consultas sobre clientes específicos (não acessa CRM ou banco transacional)
- Status de rastreamento de carga em tempo real
- Procedimentos de RH, financeiro ou jurídico

**Relacionamento com outros contexts:**
- Consome do Context 2 (documentação vigente) para responder
- Produce para o Context 3 (feedback de resposta incorreta quando atendente sinaliza)

---

#### Context 2: Gestão Documental

**O que está DENTRO:**
- Indexação e versionamento de documentos normativos (POL-001, PROC-042, SLA-2024)
- Controle de vigência (marcar `vigente: true/false`)
- Detecção de contradições entre versões de um mesmo documento
- Re-indexação incremental quando um documento é atualizado

**O que está FORA:**
- Criação ou edição de documentos (só consome, não produz documentos normativos)
- Aprovação de novos procedimentos
- Comunicação das mudanças para a equipe de atendimento

**Relacionamento com outros contexts:**
- Serve o Context 1 com os chunks corretos e vigentes
- Registra no Context 4 quais documentos foram consultados por query

---

#### Context 3: Feedback e Qualidade

**O que está DENTRO:**
- Recebimento de feedback do atendente ("resposta incorreta")
- Rastreamento de qual chunk gerou a resposta problemática
- Dashboard de qualidade por tipo de pergunta (taxa de acerto por categoria)

**O que está FORA:**
- Correção automática de documentos (requer humano do Context 2)
- Disciplinar ou treinar o modelo (responsabilidade do time de IA)

**Relacionamento com outros contexts:**
- Recebe sinalização do Context 1
- Alimenta relatórios do Context 4

---

#### Context 4: Auditoria e Observabilidade

**O que está DENTRO:**
- Log estruturado de toda query: pergunta, chunks usados, resposta gerada, score de confiança
- Rastreabilidade: dado um incidente, conseguir reconstruir o que o modelo viu
- Métricas de uso por atendente, por canal (Teams, painel web), por tipo de pergunta

**O que está FORA:**
- Dados pessoais de clientes finais (não armazenados — atendente é o usuário, não o cliente)
- Análise preditiva de demanda (fora do escopo do projeto)

---

### Fronteiras entre Contexts

```
┌─────────────────────┐     documentos vigentes    ┌──────────────────────┐
│ 2: Gestão           │ ──────────────────────────► │ 1: Atendimento       │
│    Documental       │                             │    Operacional       │
└─────────────────────┘                             └──────────┬───────────┘
                                                               │ feedback de
                                                               │ resposta incorreta
                                                               ▼
                                                   ┌──────────────────────┐
                                                   │ 3: Feedback e        │
                                                   │    Qualidade         │
                                                   └──────────┬───────────┘
                                                               │ métricas + logs
                                                               ▼
                                                   ┌──────────────────────┐
                                                   │ 4: Auditoria e       │
                                                   │    Observabilidade   │
                                                   └──────────────────────┘
```

---

## Parte 2 — Linguagem Ubíqua

Termos que DEVEM ser usados de forma consistente por humanos e agentes. A definição aqui é canônica — quando um agente encontrar esses termos, deve usar a definição abaixo, não o significado coloquial.

| Termo | Definição Canônica | Não Confundir Com |
|-------|-------------------|-------------------|
| **carga perigosa** | Carga classificada nas classes 1 a 6 da ANTT (explosivos, gases, líquidos inflamáveis, sólidos inflamáveis, substâncias oxidantes, substâncias tóxicas). Restrição de devolução total. | "carga pesada", "carga frágil", "carga especial" |
| **frete especial** | Frete para cargas acima de 500kg. Aplica multiplicador regional (PROC-042-v2). | "frete expresso", "frete prioritário" |
| **multiplicador regional** | Fator aplicado ao valor base do frete para cargas acima de 500kg por região de destino (ex: Norte = 1.8). Definido em PROC-042-v2. | "taxa regional", "coeficiente de distância" |
| **valor base** | Preço do frete antes da aplicação do multiplicador regional. Não está nos documentos indexados — deve ser obtido do sistema transacional. | O multiplicador em si |
| **tier de cliente** | Categoria de SLA do cliente. Valores válidos: Gold (2h), Silver (4h), Standard (8h). Não existe tier Platinum na NovaTech. | Nível de importância do cliente, segmentação comercial |
| **documento vigente** | Documento com metadado `vigente: true` no índice. Quando há duas versões de um documento, apenas a vigente deve ser usada para respostas. A versão anterior permanece no índice com `vigente: false` para fins de auditoria. | "documento mais recente por data de upload" |
| **fonte normativa** | Documento com status de política oficial: POL-001, PROC-042-v2, SLA-2024. Deve ser distinguido de fonte informal (FAQ-Atendimento). | FAQ-Atendimento (fonte informal) |
| **gap documental** | Pergunta para a qual nenhum documento indexado tem resposta com score acima do threshold. O assistente deve informar explicitamente que não encontrou resposta — não deve inventar. | Resposta com baixa confiança (que ainda tem uma fonte) |
| **score de confiança** | Score de similaridade semântica entre a query e o chunk recuperado. Limiar mínimo: 0.70 para resposta; abaixo disso → aviso de baixa confiança ou "não encontrei". | Acurácia da resposta gerada |
| **atendente** | Usuário do assistente — funcionário da NovaTech que usa o sistema para atender clientes. Não é o cliente final da NovaTech. | Cliente final, usuário externo |

---

## Parte 3 — requirements.md do Query Endpoint

*Este arquivo seria salvo em `/specs/query-endpoint/requirements.md` no repositório.*

```markdown
---
module: query-endpoint
type: requirements
status: approved
version: 1.0.0
last-approved-by: Rafael Costa — Tech Lead
last-approved-at: 2026-07-28
---

# Requirements — Query Endpoint

## Outcomes (orientados ao usuário)

- Atendentes consultam o assistente e recebem resposta relevante e rastreável em menos de 30 segundos, sem precisar buscar manualmente nos documentos normativos.
- Atendentes podem confiar na resposta: ela cita a fonte e não inventa informações que não estão na documentação.
- Quando o assistente não sabe, diz explicitamente — o atendente sabe quando precisa escalar para um supervisor.
- Atendentes que atendem clientes com cargas perigosas nunca recebem orientação de devolução indevida.

## Scope Boundaries

**Este módulo cobre o Context 1 (Atendimento Operacional):**
- Recebimento de pergunta via POST /api/query
- Busca dos chunks relevantes nos índices (normativo + FAQ)
- Montagem do prompt respeitando o context budget (ADR-0002)
- Geração da resposta com citação de fonte
- Retorno da resposta estruturada com `source_document`

**Este módulo NÃO cobre:**
- Re-indexação de documentos (Context 2 — módulo pipeline-ingestao)
- Armazenamento de feedback (Context 3 — módulo feedback-api)
- Interface do usuário final (módulos teams-bot e painel-web)
- Autenticação de atendentes (responsabilidade do API gateway)

## Constraints

- Latência P95 ≤ 30 segundos para toda a cadeia (embedding + busca + geração)
- Context budget por query: máximo ~4K tokens para system prompt + ~8K tokens para chunks (ADR-0002)
- Documentos com `vigente: false` não podem ser usados como fonte principal (ADR-0003)
- Toda resposta DEVE incluir o campo `source_document` no JSON, mesmo quando confiança é baixa
- O endpoint nunca retorna erro 5xx sem log estruturado com o contexto completo da query

## Prior Decisions

- Modelo LLM: Azure OpenAI GPT-4o — janela de 128K tokens (ADR-0001)
- Context budget: ~4K system + ~8K chunks + pergunta + histórico 3 turnos (ADR-0002)
- Documentos contraditórios: metadado `vigente`, priorizar mais recente, informar ao usuário que existe versão anterior (ADR-0003)
- Stack: TypeScript + Azure Functions v4 + Zod (validação) + pino (logging)

## Verification Criteria

- VC-01: P95 de latência ≤ 30s em carga de 10 queries simultâneas com chunks reais do corpus
- VC-02: 100% das respostas retornam com campo `source_document` preenchido
- VC-03: Query sobre devolução de carga perigosa retorna negativa explícita (sem mencionar prazo de 7 dias como aplicável)
- VC-04: Query sobre tier Platinum retorna mensagem de "não encontrado" — não fabrica benefícios
- VC-05: Query com score abaixo de 0.70 para todos os chunks retorna aviso explícito de baixa confiança

## Changelog

| Versão | Data | Autor | Tipo | Descrição |
|--------|------|-------|------|-----------|
| 1.0.0 | 2026-07-28 | Ana Ferreira (PS) | — | Versão inicial aprovada |
```

---

## Parte 4 — Mockup da Interface de Resposta no Teams

*Criado com Claude Design representando como a resposta aparece no card adaptativo do Teams.*

```
┌─────────────────────────────────────────────────────────┐
│  🤖 Assistente NovaTech                                  │
├─────────────────────────────────────────────────────────┤
│  Pergunta: "Qual o SLA para cliente Silver?"             │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Para clientes **Silver**, o prazo máximo de resposta    │
│  a chamados é de **4 horas** a partir da abertura,      │
│  em dias úteis.                                         │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 📄 Fonte: SLA-2024, seção 1 (tier Silver)       │    │
│  │    Confiança: ██████████ Alta                   │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
│  [👍 Resposta correta]  [👎 Resposta incorreta]          │
│                                                          │
└─────────────────────────────────────────────────────────┘

─── Para resposta com baixa confiança: ───────────────────

┌─────────────────────────────────────────────────────────┐
│  🤖 Assistente NovaTech                            ⚠️   │
├─────────────────────────────────────────────────────────┤
│  ⚠️ Confiança baixa — não encontrei documentação         │
│  específica para esta pergunta.                         │
│                                                          │
│  A informação mais próxima encontrada é: [...]          │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 📄 Fonte: [documento] (score: 0.55)             │    │
│  │    Confiança: ██░░░░░░░░ Baixa                  │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
│  Recomendo escalar para seu supervisor para confirmar.  │
│                                                          │
│  [👍 Resposta correta]  [👎 Resposta incorreta]          │
└─────────────────────────────────────────────────────────┘
```

**Decisões do mockup:**
- A fonte aparece em destaque visual — não no rodapé, mas logo abaixo da resposta
- O indicador de confiança é visual (barra de progresso) — atendente não precisa interpretar um número
- O botão de feedback está em toda resposta — facilita captura de dados para o Context 3
- O aviso de baixa confiança é proeminente (ícone + borda laranja) para que atendente não passe a informação sem escalar

---

## Parte 5 — Histórico de Iteração (Claude como Tech Lead)

**Prompt enviado ao Claude para simular revisão do Tech Lead:**

> "Atue como Tech Lead revisando este requirements.md para o query endpoint. Aponte ambiguidades nos critérios de verificação, requisitos que não têm critério de verificação correspondente, e qualquer scope boundary que poderia gerar confusão na implementação."

**Feedback recebido:**

1. **Ambiguidade em VC-01:** "carga de 10 queries simultâneas" — o Tech Lead perguntou se isso é o ambiente de teste ou o ambiente de produção previsto. Ajustei para especificar que é para fins de teste de carga, não implica capacidade máxima do sistema.

2. **Ausência de critério para o campo source_document em gap documental:** VC-02 dizia "100% das respostas", mas quando o score é muito baixo o assistente pode responder "não encontrei" — esse caso também precisa do campo? Ajustei o VC-02 para incluir "mesmo quando confiança é baixa" explicitamente.

3. **Scope boundary impreciso:** "Autenticação de atendentes (responsabilidade do API gateway)" — o Tech Lead apontou que isso precisa de referência a um ADR de infraestrutura ou pelo menos a confirmação de que o API gateway já tem essa responsabilidade definida. Deixei a nota para criar ADR-0005 cobrindo autenticação antes da implementação.
