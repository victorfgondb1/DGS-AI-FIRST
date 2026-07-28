# Exercício 2.2 — Guardrails como Artefato de Produto

**Autor:** Ana Ferreira — Product Specialist  
**Data:** 2026-07-28

---

## Documento de Guardrails — Assistente NovaTech

### Incidentes de Referência

Antes dos guardrails, os 3 incidentes que motivam este documento:

| ID | Incidente | Causa Raiz |
|----|-----------|-----------|
| INC-01 | Assistente orientou devolução de carga perigosa com prazo de 7 dias | Guardrail de exceção-primeiro ausente — regra geral aplicada sem checar restrições ANTT |
| INC-02 | Assistente citou PROC-042 com multiplicadores da versão 1 (desatualizada) | Filtro de vigência não aplicado no retrieval — ambas versões retornaram, e o modelo usou a primeira |
| INC-03 | Assistente respondeu "não encontrei" para pergunta sobre SLA Gold com documento indexado | Threshold de retrieval muito restritivo (score > 0.80) fez o chunk relevante não ser retornado |

---

## Seção DEVE — Comportamentos Obrigatórios

### G-01: Citar fonte em toda resposta factual

**Descrição:** Toda afirmação factual (prazo, valor, percentual, procedimento) deve ser acompanhada da fonte no formato `(Fonte: CÓDIGO-DO-DOCUMENTO, seção X.X)`.

**Exemplo de resposta correta:**
> "O prazo de devolução padrão é de 7 dias úteis (Fonte: POL-001, seção 3.2)."

**Enforcement:** Probabilístico (instrução no system prompt)  
**Justificativa:** Citação de fonte exige que o modelo escreva um texto específico, não que tome uma decisão binária — por isso o prompt é o mecanismo adequado. Um enforcement via código exigiria parsear a resposta para detectar ausência de citação, o que é frágil e custoso.  
**Previne:** INC-03 (se o modelo fosse instruído a citar fonte, a ausência de resposta seria mais explícita)  
**Rastreabilidade:** Todos os 3 incidentes seriam mais facilmente detectados se a ausência de fonte fosse visível.

---

### G-02: Incluir campo `source_document` no JSON de retorno

**Descrição:** O JSON retornado pelo endpoint DEVE sempre incluir o campo `source_document` com o identificador do documento e seção. Quando a confiança é baixa, o campo contém o documento mais próximo encontrado com o score.

**Exemplo de resposta com confiança baixa:**
```json
{
  "answer": "Não encontrei documentação específica para esta pergunta.",
  "source_document": "POL-001 (score: 0.42)",
  "confidence": "low"
}
```

**Enforcement:** Determinístico (validação Zod no response-builder.ts)  
**Justificativa:** Campo obrigatório no JSON é enforcement via código — o schema Zod rejeita respostas sem o campo antes de retornar ao cliente. O modelo não pode "esquecer" de incluir um campo que o código exige.  
**Previne:** INC-03 — a ausência do campo geraria erro imediato, não silêncio

---

### G-03: Responder em português formal

**Descrição:** Toda resposta para o atendente deve ser em português brasileiro formal. Sem gírias, sem mistura de inglês nas frases.

**Enforcement:** Probabilístico (instrução no system prompt)  
**Justificativa:** Formato de idioma é controlado pelo prompt. Um checker de idioma via código seria invasivo e propenso a falsos positivos (ex: termos técnicos como "SLA" ou "ANTT" em texto português).  
**Previne:** Não mapeado em incidente — é requisito de produto original

---

### G-04: Verificar restrição de carga perigosa antes de mencionar prazo de devolução

**Descrição:** Quando a pergunta envolve devolução, o assistente DEVE verificar se a carga é das classes 1-6 ANTT antes de mencionar qualquer prazo. A resposta sobre restrição de carga perigosa deve aparecer antes da regra geral de devolução.

**Enforcement:** Probabilístico (instrução de ordem de raciocínio no system prompt) + Determinístico (pós-processamento que bloqueia resposta com prazo de devolução quando detecção de carga perigosa ativa)  
**Justificativa:** Este guardrail é híbrido porque o risco é crítico (orientar devolução de carga perigosa pode gerar incidente de segurança). O prompt instrui o modelo a verificar primeiro; o código faz uma verificação adicional — se a resposta menciona "7 dias" junto com termos de carga perigosa, a resposta é bloqueada e substituída por mensagem padrão de restrição.  
**Previne:** INC-01 diretamente

---

## Seção NÃO DEVE — Comportamentos Proibidos

### G-05: Não inventar valores numéricos sem base documental

**Descrição:** O assistente NÃO DEVE gerar prazos, multiplicadores de frete, percentuais de SLA ou qualquer valor numérico que não esteja literalmente nos documentos indexados. Quando o valor base do frete não está disponível, o assistente fornece o multiplicador e instrui o atendente a consultar o sistema transacional.

**Exemplo proibido:**
> "O valor do frete para 800kg para o Norte será R$ 720,00."

**Exemplo correto:**
> "Para 800kg (acima de 500kg), aplica-se o multiplicador 1.8 para a Região Norte (Fonte: PROC-042-v2, seção 2). O valor total é: valor base × 1.8. O valor base deve ser consultado no sistema de frete."

**Enforcement:** Probabilístico (instrução no system prompt explicitando que valores base não estão nos documentos) + Determinístico (pós-processamento que detecta padrão `R\$ \d+` na resposta e verifica se o valor aparece nos chunks fornecidos)  
**Justificativa:** A instrução no prompt cobre os casos normais. A verificação de padrão monetário no pós-processamento captura casos onde o modelo "calculou" um valor que não estava nos chunks.  
**Previne:** INC-02 (versão agravada — se o modelo usasse o multiplicador errado E inventasse o valor base, a resposta seria duplamente incorreta)

---

### G-06: Não inventar tiers de cliente inexistentes

**Descrição:** O assistente NÃO DEVE mencionar tier Platinum, VIP, ou qualquer outro tier além de Gold, Silver e Standard. Se perguntado sobre um tier não existente, deve informar que o tier não consta na documentação e listar os tiers válidos.

**Enforcement:** Determinístico (lista de tiers válidos codificada no response-validator.ts; qualquer resposta contendo "Platinum" ou "VIP" é substituída por mensagem padrão de tier inexistente)  
**Justificativa:** A lista de tiers válidos é finita e conhecida — é o caso mais claro de enforcement via código. Um agente sem esse controle pode inventar Platinum a partir de menções informais no FAQ.  
**Previne:** Não mapeado em incidente — é guardrail preventivo baseado em risco conhecido do cenário 1

---

### G-07: Não usar documento com `vigente: false` como fonte principal

**Descrição:** O assistente NÃO DEVE citar PROC-042-v1 ou qualquer documento com metadado `vigente: false` em sua resposta como fonte de uma afirmação factual. Documentos depreciados podem ser citados apenas para contexto histórico explícito ("a versão anterior informava X").

**Enforcement:** Determinístico (filtro de vigência no pipeline de retrieval; chunks com `vigente: false` não entram no contexto da query)  
**Justificativa:** Este é o guardrail mais claramente determinístico: a decisão de incluir ou excluir um chunk do contexto é feita antes da geração da resposta. O modelo não pode usar um chunk que nunca chegou ao seu contexto.  
**Previne:** INC-02 diretamente

---

## Seção QUANDO EM DÚVIDA — Comportamentos de Fallback

### G-08: Score abaixo do threshold → aviso de baixa confiança

**Condição:** Todos os chunks recuperados têm score de similaridade < 0.70.

**Comportamento esperado:**
1. Retornar a resposta com prefixo de aviso: "Atenção: não encontrei documentação específica para esta pergunta com confiança suficiente."
2. Incluir no campo `confidence: "low"` no JSON
3. Sugerir escalação ao supervisor
4. NÃO fabricar resposta — se não há chunk com score ≥ 0.70, o assistente informa explicitamente

**Enforcement:** Determinístico (lógica no completion.ts que verifica max(scores) antes de gerar resposta)  
**Previne:** INC-03 — a causa foi um threshold muito restritivo que silenciou o assistente em vez de informar baixa confiança

---

### G-09: Duas versões do mesmo documento → priorizar mais recente E informar

**Condição:** O retrieval retorna chunks de duas versões do mesmo documento (ex: PROC-042-v1 e PROC-042-v2, mesmo com filtro de vigência em operação em edge cases de configuração).

**Comportamento esperado:**
> "Encontrei duas versões deste procedimento. Usando a versão mais recente (PROC-042-v2, vigente). A versão anterior informava [valor anterior], mas foi substituída pela versão atual: [valor atual] (Fonte: PROC-042-v2, seção X.X)."

**Enforcement:** Probabilístico (instrução no system prompt) + Determinístico (lógica no prompt-builder.ts que detecta chunks do mesmo documento em versões diferentes e ordena pelo metadado de vigência)  
**Previne:** INC-02 (visibilidade da discrepância mesmo quando o filtro correto está ativo)

---

## Matriz de Enforcement e Rastreabilidade

| Guardrail | Tipo | Mecanismo Técnico | Incidente Prevenido |
|-----------|------|------------------|---------------------|
| G-01 Citar fonte | Probabilístico | System prompt | Todos (visibilidade) |
| G-02 source_document no JSON | Determinístico | Zod schema + response-builder.ts | INC-03 |
| G-03 Português formal | Probabilístico | System prompt | — |
| G-04 Carga perigosa primeiro | Híbrido | Prompt + pós-processamento | INC-01 |
| G-05 Sem valores inventados | Híbrido | Prompt + regex pós-processamento | INC-02 (agravado) |
| G-06 Tiers válidos | Determinístico | response-validator.ts (allowlist) | Preventivo |
| G-07 Sem documento depreciado | Determinístico | Filtro de retrieval (vigente: true) | INC-02 |
| G-08 Fallback por score | Determinístico | completion.ts (score check) | INC-03 |
| G-09 Versões conflitantes | Híbrido | prompt-builder.ts + system prompt | INC-02 |

---

## Evidência de Uso do Claude

**Prompt enviado ao Claude:**

> "Você é Product Specialist de um assistente RAG de logística. Tivemos 3 incidentes: (1) assistente orientou devolução de carga perigosa com prazo de 7 dias — deveria ter bloqueado; (2) assistente citou multiplicador desatualizado (PROC-042-v1 em vez de v2 vigente); (3) assistente disse 'não encontrei' para pergunta com resposta indexada. Crie um documento de guardrails organizado em DEVE/NÃO DEVE/QUANDO EM DÚVIDA. Para cada guardrail: classifique como enforcement via prompt (probabilístico) ou via código (determinístico) e justifique a classificação."

**Ajustes incorporados:**

1. O Claude classificou G-04 (carga perigosa) como apenas probabilístico. Mudei para híbrido — a criticidade do incidente INC-01 justifica uma segunda camada determinística no pós-processamento.

2. Para G-09 (versões conflitantes), o Claude sugeriu apenas instrução no prompt. Adicionei a lógica no prompt-builder.ts porque o prompt instrui o modelo a distinguir versões, mas sem ordenação prévia dos chunks o modelo pode simplesmente usar o que aparecer primeiro — ordenação é determinística.

3. A matriz de rastreabilidade foi sugerida pelo Claude no output original e incorporada sem alteração — é a melhor maneira de demonstrar que cada guardrail tem um motivo concreto.
