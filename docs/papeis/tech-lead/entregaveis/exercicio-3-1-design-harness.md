# Exercício 3.1 — Design do Harness do Projeto

**Autor:** Rafael Costa — Tech Lead  
**Data:** 2026-07-28

---

## Parte 1 — Design do Harness por 5 Camadas

*Elaborado com suporte do Claude (chat), com análise de gaps e prescrições de implementação próprias.*

---

### Camada 1 — Tool Orchestration

**O que já está implementado:**
- Pipeline de ingestão processa 847 documentos e indexa no Azure AI Search
- Query endpoint orquestra: retrieval → context-building → completion → resposta
- Bot do Teams recebe perguntas e encaminha para o query endpoint
- Feedback API recebe avaliações dos atendentes

**O que falta:**
- Não há orquestração de retry: se o Azure OpenAI retornar rate-limit (429), o sistema falha sem tentar novamente
- Não há fallback de retrieval: se o Azure AI Search estiver indisponível, o endpoint falha sem mensagem amigável

**Como fechar o gap:**
- Implementar retry com exponential backoff para chamadas ao Azure OpenAI (3 tentativas, backoff de 1s/2s/4s)
- Adicionar health check no query handler: se Azure Search está indisponível, retornar mensagem padrão ao atendente em vez de 500 opaco

---

### Camada 2 — Verification Loops

**O que já está implementado:**
- Testes de integração cobrindo ~75% do código
- `response-validator.ts` bloqueia respostas sem `source_document`

**O que falta:**
- O schema Zod dos structured outputs ainda não está em produção — respostas ainda saem como texto livre
- Não há verificação de que a fonte citada (`source_document`) existe na lista de documentos válidos — o modelo pode citar um documento inventado (ex: "POL-999")

**Como fechar o gap:**
- Ativar o schema Zod em produção (desenvolvedor já implementou — precisa ir a produção)
- Implementar a função `verifySourceDocument` (ver Parte 2) que valida a fonte contra a lista de documentos conhecidos

---

### Camada 3 — Context & Memory

**O que já está implementado:**
- Filtro `vigente: true` no retrieval (ADR-0003) — documentos vencidos não entram no contexto
- Janela deslizante de 3 turnos de histórico

**O que falta:**
- O context budget da ADR-0002 (~6350 tokens, considerando system prompt + contexto + histórico + resposta) ainda não tem verificação antes do envio ao Azure OpenAI — se o contexto exceder, a chamada falha com erro de token limit sem mensagem amigável
- Não há controle de sessão por atendente no Teams (hoje o histórico de 3 turnos é por request, não por sessão real do atendente)

**Como fechar o gap (ADR-0002):**
- Antes de chamar o Azure OpenAI, contar tokens do payload com `tiktoken` e truncar o histórico mais antigo se necessário para respeitar o budget de ~6350 tokens
- A estratégia de truncagem já foi definida na ADR-0002: histórico deslizante descarta o turno mais antigo primeiro — não reinventar essa estratégia, apenas implementá-la com verificação de tokens

---

### Camada 4 — Guardrails

**O que já está implementado:**
- `response-validator.ts` com guardrail de carga perigosa + devolução
- Schema Zod com `source_document` obrigatório (aguardando ativação em produção)
- Tier inválido bloqueado (Platinum, Enterprise)

**O que falta:**
- **Structured output** ainda não é aplicado em todas as respostas — o modelo ainda pode responder em texto livre e passar pela validação atual (que verifica campos mas não força o formato JSON)
- **HITL para respostas de baixa confiança sobre carga perigosa:** quando `confidence_score < 0.70` E a resposta envolve carga perigosa, a resposta deveria ser retida para revisão humana antes de chegar ao atendente. Hoje não há este ponto de parada.

**Como fechar o gap:**
- Ativar structured output forçando o Azure OpenAI a responder em `response_format: { type: "json_object" }` com o schema como instrução no system prompt
- Implementar fila de revisão HITL: respostas com `confidence_score < 0.70` E `isHazardousCargo: true` → enviadas para canal `#assistente-revisao` no Teams para supervisor aprovar antes de liberar ao atendente

---

### Camada 5 — Observability

**O que já está implementado:**
- Logs estruturados com pino nos handlers principais
- Application Insights configurado para capturar logs e exceções

**O que falta:**
- Não há métricas de negócio (% feedback negativo, documentos mais consultados) — só métricas técnicas
- Não há alertas configurados — logs existem mas não notificam ninguém
- Nenhum painel para o DM ou QA acompanhar qualidade do assistente

**Como fechar o gap:**
- Exportar `rating` do endpoint de feedback como métrica no Application Insights (contagem de "correct" vs "incorrect" por dia)
- Configurar 2 alertas: feedback negativo > 15% em 24h, e latência p95 > 3s
- Criar painel básico no Azure Monitor com: perguntas/dia, % feedback positivo, top documentos consultados

---

## Parte 2 — Função de Verificação de Fonte (`verifySourceDocument`)

*Implementada com suporte do GitHub Copilot.*

```typescript
// src/services/source-verifier.ts
import pino from "pino";

const logger = pino({ name: "source-verifier" });

const VALID_DOCUMENT_IDS = new Set([
  "POL-001",
  "PROC-042",
  "PROC-042-v2",
  "SLA-2024",
  "FAQ-Atendimento",
] as const);

export interface SourceVerificationResult {
  valid: boolean;
  sourceDocument: string;
  reason?: string;
}

export function verifySourceDocument(sourceDocument: string): SourceVerificationResult {
  // Normaliza: remove espaços extras, preserva case (identificadores são case-sensitive)
  const normalized = sourceDocument.trim();

  // Extrai o identificador base: "POL-001, seção 3.2" → "POL-001"
  const docId = normalized.split(",")[0].split(" ")[0].trim();

  if (VALID_DOCUMENT_IDS.has(docId as typeof VALID_DOCUMENT_IDS extends Set<infer T> ? T : never)) {
    logger.info({ sourceDocument: docId }, "source.verified");
    return { valid: true, sourceDocument: docId };
  }

  // Fonte não reconhecida — resposta suspeita
  logger.warn({ sourceDocument: normalized, extractedId: docId }, "source.unrecognized");
  return {
    valid: false,
    sourceDocument: docId,
    reason: `source_document '${docId}' não está na lista de documentos válidos da NovaTech`,
  };
}
```

**Como integrar no pipeline:**

```typescript
// No response handler, após validação Zod e antes de retornar ao atendente:
const sourceCheck = verifySourceDocument(parsed.source_document);
if (!sourceCheck.valid) {
  logger.warn({ reason: sourceCheck.reason }, "response.suspicious-source");
  // Não bloqueia automaticamente — marca como suspeita para revisão
  // Em v2: roteado para HITL se confidence_score também for baixo
  return {
    ...parsed,
    _suspicious_source: true,
    answer: parsed.answer + "\n\n⚠️ Atenção: a fonte desta resposta não foi reconhecida. Verifique com seu supervisor.",
  };
}
```

**Por que não bloqueia automaticamente:** Bloquear imediatamente toda resposta com fonte não reconhecida seria muito restritivo na fase inicial — documentos podem ser referenciados com variações de formato. A verificação marca como suspeita e adiciona aviso ao atendente. Em v2, combinar com HITL quando `confidence_score < 0.70`.
