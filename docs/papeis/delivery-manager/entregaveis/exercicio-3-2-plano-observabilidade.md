# Exercício 3.2 — Plano de Observabilidade e Melhoria Contínua

**Autor:** Marcos Oliveira — Delivery Manager  
**Data:** 2026-07-28

---

## Parte 1 — Plano de Observabilidade

*Elaborado com Claude (chat), com ajuste próprio nos thresholds e no processo de feedback.*

---

### Dimensão 1 — Métricas de Uso

| Métrica | Coleta | Frequência de revisão |
|---------|--------|----------------------|
| Perguntas por dia (total e por atendente) | Log do query endpoint (`attendantId`, timestamp) | Diária |
| Horário de pico (janela de 1h com maior volume) | Agregação por hora no painel | Semanal |
| Taxa de sessões multi-turno vs single-turn | Contagem de sessões com > 1 turno | Semanal |
| Top 10 perguntas mais frequentes | Hash de question normalizada | Semanal |

**Por que importa:** Entender o padrão de uso real vs o esperado (192 queries/dia foi a estimativa). Se o volume dobrar, a conta de tokens e latência mudam.

---

### Dimensão 2 — Métricas de Qualidade

| Métrica | Coleta | Threshold de alerta |
|---------|--------|---------------------|
| % de feedback negativo (rating "incorrect") | Endpoint `POST /api/feedback` | **> 15% em janela de 24h** |
| % de respostas com `confidence_score < 0.70` (baixa confiança) | Campo no log do query endpoint | **> 25% do total diário** |
| % de respostas retidas pelo HITL (carga perigosa + baixa confiança) | Log do HITL handler | Monitoramento sem threshold inicial |
| NPS dos atendentes-piloto (primeiras 2 semanas) | Formulário semanal | Queda > 10 pontos semana a semana |

---

### Dimensão 3 — Métricas Técnicas

| Métrica | Coleta | Threshold de alerta |
|---------|--------|---------------------|
| Latência p50 do query endpoint | Application Insights | Informativo |
| Latência p95 do query endpoint | Application Insights | **> 3s por 10 minutos consecutivos** |
| Taxa de erro 5xx | Application Insights | **> 2% em janela de 1h** |
| Tokens consumidos por request (média e p95) | Log do LLM handler + ADR-0002 context budget | **Média > 80% do budget de 6350 tokens** |

---

### Dimensão 4 — Métricas de Conteúdo

| Métrica | Coleta | Revisão |
|---------|--------|---------|
| Documentos mais consultados como fonte (`source_document`) | Campo no log | Semanal — valida se os documentos certos estão sendo recuperados |
| Perguntas sem resposta (assistente escalou para supervisor ou não encontrou fonte) | Flag `no_answer: true` no log | Semanal — identifica gaps de documentação |
| Perguntas que acionaram guardrail de carga perigosa | Log do response-validator | Semanal — calibra se o guardrail é muito ou pouco restritivo |
| Documentos com vigência expirada nos últimos 30 dias | Tabela de vigência no Azure Search | Mensal — avisa quando a base está ficando desatualizada |

---

### Alertas Configurados

**Alerta 1 — Degradação de qualidade:**  
*Se feedback negativo > 15% em 24h → notificar canal `#assistente-ops` no Teams com link para dashboard.*  
Ação: DM abre investigação com QA em até 4h.

**Alerta 2 — Latência elevada:**  
*Se p95 > 3s por 10 minutos consecutivos → notificar Dev e TL.*  
Ação: TL verifica cota do Azure OpenAI e logs do pipeline.

**Alerta 3 — Taxa de erro elevada:**  
*Se erros 5xx > 2% em 1h → notificar Dev e acionar possível rollback se taxa subir para > 5%.*  
Ação: Dev analisa logs pino em Application Insights.

---

### Feedback Loop — Do Atendente à Melhoria

O feedback não pode ser coletado passivamente e ignorado. O processo abaixo fecha o ciclo:

```
Atendente clica "Incorreto" no bot do Teams
        ↓
Endpoint /api/feedback registra: queryId, rating, comment (opcional), timestamp
        ↓
[Weekly Review — toda segunda-feira]
QA revisa feedbacks negativos da semana agrupados por tipo de pergunta
        ↓
QA categoriza: alucinação / documento desatualizado / chunk errado / gap de cobertura
        ↓
[Triagem com PS e TL]
    → Alucinação → PS ajusta guardrail ou prompt (HITL: PS aprova antes de ir a produção)
    → Documento desatualizado → DM aciona responsável de conteúdo na NovaTech
    → Chunk errado → Dev reindexou com chunk correto
    → Gap de cobertura → PS avalia se novo documento deve ser adicionado à base
        ↓
Correção aplicada em staging → QA valida com o conjunto de perguntas do feedback
        ↓
Deploy para produção (aprovação TL + DM)
```

---

## Parte 2 — Template de Relatório Semanal (Claude Cowork)

*Template gerado via Claude Cowork para envio semanal à NovaTech.*

---

**RELATÓRIO SEMANAL — Assistente IA NovaTech**  
**Semana de:** [data início] a [data fim]  
**Preparado por:** [nome DM]

---

### Resumo Executivo

> [1 frase: o assistente está melhorando, estável ou piorando esta semana — baseado nos KPIs abaixo]

---

### KPIs da Semana

| Indicador | Esta Semana | Semana Anterior | Tendência |
|-----------|-------------|-----------------|-----------|
| Perguntas respondidas (total) | — | — | — |
| % Feedback positivo | — | — | ↑ / → / ↓ |
| Latência p95 | — | — | ↑ / → / ↓ |
| Respostas com baixa confiança (%) | — | — | ↑ / → / ↓ |
| Perguntas sem resposta (gap de cobertura) | — | — | ↑ / → / ↓ |

---

### Alertas da Semana

> [Liste os alertas disparados, se houver. Se nenhum: "Nenhum alerta disparado esta semana."]

---

### Top 3 Perguntas Mais Frequentes

1. [Pergunta 1] — respondida corretamente em [X]% dos casos
2. [Pergunta 2]
3. [Pergunta 3]

---

### Melhorias Implementadas Esta Semana

- [Melhoria 1 — ex: "Guardrail de carga perigosa ampliado para cobrir variações de linguagem"]
- [Melhoria 2]

---

### Ações Planejadas para a Próxima Semana

- [ ] [Ação 1 — ex: "Reindexar POL-001 com versão atualizada"]
- [ ] [Ação 2]

---

*Para dúvidas sobre este relatório: [email do DM]*

---

**Reflexão sobre o processo:**

O feedback loop conecta o atendente à equipe técnica de forma estruturada — sem esse processo, os "incorretos" viram ruído ignorado. A categorização semanal pelo QA é fundamental: um feedback "a resposta estava errada" sem categoria não leva a nenhuma ação concreta.

O relatório foi ajustado do que o Cowork gerou inicialmente: a versão original trazia tabelas muito técnicas (tokens, latência de inferência) que um executivo não consegue interpretar. Substituí por indicadores de negócio (% feedback positivo, tendência) mantendo só a latência p95 como proxy de experiência do atendente.
