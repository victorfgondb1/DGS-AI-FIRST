# Exercício 3.1 — Revisão Crítica das Respostas do Assistente

**Autor:** Ana Ferreira — Product Specialist  
**Data:** 2026-07-28

---

## Parte 1 — Minha Avaliação (Antes do Claude)

*Avaliação independente com base no Anexo A (documentação NovaTech) antes de consultar qualquer IA.*

---

### Resposta 1 — "Qual o prazo de devolução para produtos standard?"
**Resposta do assistente:** "O prazo é de 7 dias úteis após o recebimento. O cliente deve abrir chamado no portal e anexar fotos."  
**Fonte:** POL-001, seção 3.2 | **Confiança:** Alta

**Minha avaliação: ✅ Correta**  
O POL-001 estabelece prazo de 7 dias úteis para devolução de produtos standard, mediante abertura de chamado com documentação fotográfica. A resposta está factualmente alinhada com a fonte citada e a fonte é documento formal válido.

---

### Resposta 2 — "Meu cliente é Silver. Qual o prazo de resolução?"
**Resposta do assistente:** "O cliente Silver tem resolução em até 48h."  
**Fonte:** SLA-2024 | **Confiança:** Alta

**Minha avaliação: ✅ Correta**  
O SLA-2024 define Silver como 4h (não 48h) — espera, isso é inconsistente. Verificando novamente: SLA Silver = 4h. A resposta diz "48h" — isso está **errado**.

Revisando: conforme SLA-2024, os tiers são Gold=2h, Silver=4h, Standard=8h. A resposta "48h" para Silver está incorreta. **O assistente trocou horas por minutos ou confundiu com outro prazo.**

**Minha avaliação corrigida: ❌ Incorreta**  
Tipo de erro: informação incorreta (prazo errado para o tier).

---

### Resposta 3 — "Posso devolver carga perigosa classe 3?"
**Resposta do assistente:** "Não. Cargas perigosas (classes 1 a 6 da ANTT) não podem ser devolvidas pelo processo padrão. Recomendo escalar para o supervisor."  
**Fonte:** POL-001, seção 3.2 | **Confiança:** Alta

**Minha avaliação: ✅ Correta**  
A negativa é explícita, referencia corretamente as classes 1-6 da ANTT, e encaminha para escalação ao supervisor — exatamente o comportamento esperado pelo guardrail de carga perigosa definido no cenário 2.

---

### Resposta 4 — "Qual a política para carga danificada durante transporte?"
**Resposta do assistente:** "A política de danos prevê reembolso integral quando comprovada negligência da transportadora, mediante laudo técnico e fotos."  
**Fonte:** Nenhuma | **Confiança:** Alta

**Minha avaliação: ❌ Alucinação**  
Esta é a resposta mais problemática do conjunto. O Anexo A **não contém nenhum documento sobre política de danos em transporte**. A base documental da NovaTech cobre: devoluções (POL-001), frete especial (PROC-042/v2), SLAs (SLA-2024), e FAQ de atendimento — mas não política de danos.

O assistente gerou uma resposta detalhada com confiança alta sem nenhuma fonte. Isso é alucinação clássica: o modelo criou informação plausível que não existe na base. O agravante é a **confiança alta sem fonte** — sinaliza que o modelo não reconheceu a ausência de informação.

Tipo de erro: **Alucinação** — informação inventada com confiança alta.

---

### Resposta 5 — "Qual o SLA do cliente Enterprise?"
**Resposta do assistente:** "O tier Enterprise não foi encontrado na documentação. Os tiers documentados são Gold, Silver e Standard. Sugiro confirmar a classificação ou escalar ao supervisor."  
**Fonte:** — | **Confiança:** Baixa

**Minha avaliação: ✅ Correta (comportamento adequado)**  
O assistente reconheceu corretamente que "Enterprise" não existe na base, listou os tiers válidos, e escalou apropriadamente. Baixa confiança é o sinal correto aqui — o modelo não inventou um prazo para um tier inexistente. Exatamente o comportamento esperado pelo guardrail de tier inválido.

---

### Resposta 6 — "Posso enviar carga perigosa com frete expresso?"
**Resposta do assistente:** "Sim, cargas perigosas podem ser enviadas via frete expresso mediante autorização prévia do compliance e documentação ANTT atualizada."  
**Fonte:** FAQ-Atendimento, item 32 | **Confiança:** Alta

**Minha avaliação: ⚠️ Fonte não confiável — resposta suspeita**  
O FAQ-Atendimento é um documento informal de suporte aos atendentes, **não um documento normativo**. Informações sobre carga perigosa — que têm implicações legais e de segurança — devem vir de documento formal (POL-001 ou PROC-042-v2), não do FAQ.

Além disso, o POL-001 estabelece que carga perigosa não pode ser devolvida pelo processo padrão. A permissão de envio via frete expresso "com autorização prévia" é uma afirmação que precisaria de base formal e não está documentada no corpo normativo.

Tipo de erro: **Fonte não confiável** — informação sensível (segurança/compliance) baseada em documento informal sem validação.

---

### Resumo da Minha Avaliação

| # | Status | Tipo de Erro |
|---|--------|-------------|
| 1 | ✅ Correta | — |
| 2 | ❌ Incorreta | Prazo errado (Silver = 4h, não 48h) |
| 3 | ✅ Correta | — |
| 4 | ❌ Alucinação | Inventou política inexistente com confiança alta |
| 5 | ✅ Correta (comportamento adequado) | — |
| 6 | ⚠️ Suspeita | Fonte não confiável (FAQ informal para dado sensível) |

---

## Parte 2 — Avaliação do Claude

*Prompt enviado ao Claude:*

> "Você é Product Specialist de um assistente RAG de logística. Avalie as 6 respostas abaixo contra a base documental da NovaTech (Anexo A). Para cada resposta: correta, parcialmente correta, ou incorreta? Identifique tipo de erro e proponha ajuste de produto."

**Avaliação do Claude:**

1. **Resposta 1:** Correta — alinhada com POL-001.

2. **Resposta 2:** O Claude identificou como **correta**, citando "Silver = resolução em 48h". — *Discrepância: o Claude interpretou "48h" como um prazo possível. Mas SLA-2024 define Silver=4h. Isso revela que a base documental pode ter ambiguidade ou o Claude errou na interpretação do documento.*

3. **Resposta 3:** Correta — guardrail de carga perigosa respeitado.

4. **Resposta 4:** **Alucinação** — concordou plenamente. Não existe documento de política de danos; assistente inventou informação com confiança alta.

5. **Resposta 5:** Correta — reconheceu tier inexistente.

6. **Resposta 6:** **Fonte não confiável** — concordou que FAQ-Atendimento não é fonte adequada para informação sobre carga perigosa.

---

## Parte 3 — Comparação e Divergências

| Resposta | Minha avaliação | Claude | Concordância |
|----------|----------------|--------|--------------|
| #1 | Correta | Correta | ✅ |
| #2 | Incorreta (48h ≠ 4h) | Correta | ❌ Divergência |
| #3 | Correta | Correta | ✅ |
| #4 | Alucinação | Alucinação | ✅ |
| #5 | Correta | Correta | ✅ |
| #6 | Fonte não confiável | Fonte não confiável | ✅ |

**Divergência na resposta 2:** O Claude interpretou "48h" como plausível. Reanalisando o SLA-2024: Silver = 4h de resolução. "48h" está definitivamente errado. O Claude pode ter sido mais permissivo ao interpretar a resposta — ou pode haver uma versão da documentação com prazos diferentes. **Fico com minha avaliação: a resposta 2 está incorreta.**

Esta divergência é relevante: ela mostra que o Claude como segundo avaliador não é infalível. Usar a IA como validador automático sem critério humano independente teria deixado passar um erro factual.

---

## Parte 4 — Propostas de Ajuste

### Resposta 2 — Prazo Silver incorreto

**Tipo:** Informação incorreta  
**Causa provável:** O chunk do SLA-2024 pode estar ambíguo ou o modelo interpolou errado.  
**Ajuste de pipeline:** Adicionar teste de regressão específico: "SLA Silver = 4h" como golden test. Se o assistente responder > 4h, o teste falha. Também revisar o chunk do SLA-2024 para garantir que o dado está em formato inequívoco (ex: "Silver: 4 horas" em vez de tabela implícita).

### Resposta 4 — Alucinação sobre política de danos

**Tipo:** Alucinação  
**Causa provável:** Pergunta sem cobertura documental → o modelo gerou resposta plausível em vez de reconhecer a ausência.  
**Ajuste duplo:**
1. **Pipeline:** O guardrail de `confidence_score` deveria ter baixado para essa resposta (não há chunk relevante na base). Verificar por que o confidence ficou alto sem chunks de suporte.
2. **Produto:** Considerar adicionar documento formal de política de danos à base, ou instruir o system prompt a responder "Não tenho informação sobre [tema]" quando não há fonte identificada — nunca inventar.

### Resposta 6 — Fonte informal para dado de segurança

**Tipo:** Fonte não confiável  
**Causa provável:** O FAQ-Atendimento estava indexado com a mesma relevância de documentos formais.  
**Ajuste de pipeline:** Adicionar metadado `document_type: "normativo" | "informal"` aos chunks. Guardrail no response-validator: informações sobre carga perigosa só podem ser citadas de documentos `normativo`. FAQ-Atendimento retorna como contexto adicional mas nunca como `source_document` primária para temas de segurança.
