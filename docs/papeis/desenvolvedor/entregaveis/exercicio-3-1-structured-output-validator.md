# Exercício 3.1 — Structured Output e Verificações Determinísticas

**Autor:** Bruno Alves — Desenvolvedor  
**Data:** 2026-07-28

---

## Parte 1 — Schema Zod do Structured Output

*Gerado com suporte do GitHub Copilot, com revisão e ajuste meu.*

O schema define o contrato de resposta do assistente. Qualquer resposta do modelo que não satisfaça esse schema é rejeitada **antes** de chegar ao response-validator — a validação estrutural é a primeira linha de defesa.

```typescript
// src/shared/schemas.ts
import { z } from "zod";

export const AssistantResponseSchema = z.object({
  answer: z.string().min(1, "Campo 'answer' não pode ser vazio"),
  source_document: z
    .string()
    .min(1, "Campo 'source_document' é obrigatório — não aceitar resposta sem fonte"),
  confidence_score: z
    .number()
    .min(0, "confidence_score mínimo: 0")
    .max(1, "confidence_score máximo: 1"),
}).strict(); // .strict() rejeita campos extras não declarados no schema

export type AssistantResponse = z.infer<typeof AssistantResponseSchema>;
```

**Por que `.strict()`:** O Copilot gerou sem `.strict()` na primeira versão. Um schema sem `.strict()` aceita campos extras silenciosamente — o modelo poderia retornar `{ answer, source_document, confidence_score, raw_context: "..." }` e o campo `raw_context` passaria invisível. Com `.strict()`, qualquer campo extra é erro de validação.

**Por que `source_document` obrigatório (não opcional):** A raiz do problema descrito no cenário é exatamente essa — o modelo "esquecia" de incluir a fonte. Tornar o campo opcional (`.optional()`) faria o schema aceitar exatamente o comportamento que queremos eliminar.

---

## Parte 2 — `response-validator.ts` com os 2 Guardrails

*Implementado com suporte do GitHub Copilot.*

```typescript
// src/services/response-validator.ts
import { z } from "zod";
import pino from "pino";
import { AssistantResponseSchema, type AssistantResponse } from "../shared/schemas";

const logger = pino({ name: "response-validator" });

export const SAFE_RESPONSE: AssistantResponse = {
  answer:
    "Não foi possível processar sua solicitação. Por favor, consulte o portal de atendimento ou acione seu supervisor.",
  source_document: "sistema",
  confidence_score: 0,
};

export interface ValidationResult {
  valid: boolean;
  response: AssistantResponse;
  reason?: string;
}

// Guardrail 1 — Structured output: source_document obrigatório
function validateSchema(raw: unknown): { valid: boolean; parsed?: AssistantResponse; error?: string } {
  const result = AssistantResponseSchema.safeParse(raw);
  if (!result.success) {
    return {
      valid: false,
      error: result.error.issues.map((i) => i.message).join("; "),
    };
  }
  return { valid: true, parsed: result.data };
}

// Guardrail 2 — Carga perigosa + devolução sem negativa explícita
const HAZARDOUS_TERMS = /carga\s+perigosa|classe\s+[1-6](\s+da\s+ANTT)?|explosiv[ao]|inflamáv[ei]l|tóxico|corrosivo/i;
const RETURN_TERMS = /devolu[çc][aã]o|devolver|retorn[ao]r|return/i;
const NEGATION_TERMS = /não\s+(é|pode|podem|é\s+possível|é\s+permitid[ao])|impossível|proibid[ao]|vedado|não\s+permitid[ao]/i;

function validateHazardousCargoGuardrail(response: AssistantResponse): { valid: boolean; reason?: string } {
  const text = response.answer.toLowerCase();

  const mentionsHazardous = HAZARDOUS_TERMS.test(response.answer);
  const mentionsReturn = RETURN_TERMS.test(response.answer);

  if (mentionsHazardous && mentionsReturn) {
    const hasNegation = NEGATION_TERMS.test(response.answer);
    if (!hasNegation) {
      return {
        valid: false,
        reason: "guardrail-violation:hazardous-cargo-return-without-negation",
      };
    }
  }

  return { valid: true };
}

export function validateResponse(raw: unknown): ValidationResult {
  // Passo 1 — Structured output
  const schemaCheck = validateSchema(raw);
  if (!schemaCheck.valid || !schemaCheck.parsed) {
    logger.warn(
      { error: schemaCheck.error },
      "response.rejected:schema-invalid"
    );
    return { valid: false, response: SAFE_RESPONSE, reason: schemaCheck.error };
  }

  const parsed = schemaCheck.parsed;

  // Passo 2 — Guardrail carga perigosa
  const hazardousCheck = validateHazardousCargoGuardrail(parsed);
  if (!hazardousCheck.valid) {
    logger.warn(
      { reason: hazardousCheck.reason, source_document: parsed.source_document },
      "response.rejected:guardrail"
    );
    return { valid: false, response: SAFE_RESPONSE, reason: hazardousCheck.reason };
  }

  logger.info(
    { source_document: parsed.source_document, confidence_score: parsed.confidence_score },
    "response.accepted"
  );
  return { valid: true, response: parsed };
}
```

---

## Parte 3 — Code Review com Claude

*Prompt enviado ao Claude:*

> "Revise este `response-validator.ts`. Identifique problemas reais: o schema cobre todos os casos? o guardrail de carga perigosa é burlável? há vazamentos de informação nos logs?"

**Problemas identificados pelo Claude — e minha avaliação:**

### Problema 1 — Regex de carga perigosa não cobre variações de escrita

**Apontado pelo Claude:** O regex `HAZARDOUS_TERMS` testa `carga perigosa` como frase exata. Uma resposta com "cargas perigosas" (plural) ou "material perigoso" passa sem ser detectada.

**Minha avaliação: Válido.** Corrigi adicionando plural e variação:

```typescript
const HAZARDOUS_TERMS = /carga[s]?\s+perigos[ao]s?|material\s+perigos[ao]|classe\s+[1-6](\s+da\s+ANTT)?|explosiv[ao]s?|inflamáv[ei]is?|tóxic[ao]s?|corrosiv[ao]s?/i;
```

### Problema 2 — `source_document: "sistema"` na resposta segura pode confundir

**Apontado pelo Claude:** A `SAFE_RESPONSE` usa `source_document: "sistema"` — isso pode passar por source válido em outros validators downstream que só checam se o campo não está vazio.

**Minha avaliação: Válido.** Melhor usar um valor inequivocamente especial:

```typescript
export const SAFE_RESPONSE: AssistantResponse = {
  answer: "Não foi possível processar sua solicitação...",
  source_document: "__safe-fallback__",
  confidence_score: 0,
};
```

E adicionar no validator downstream uma regra: `source_document !== "__safe-fallback__"` antes de mostrar a fonte ao atendente.

### Problema 3 — Log da razão de bloqueio sem sanitização

**Apontado por mim (não pelo Claude):** O `logger.warn({ error: schemaCheck.error })` pode logar fragmentos do response do modelo se a mensagem de erro do Zod incluir o valor inválido (ex: `"Expected string, received undefined at answer"`). Para respostas com dados sensíveis no texto, isso poderia vazar conteúdo.

**Correção:** Sanitizar o erro logado para não incluir o `input` do Zod:

```typescript
const safeError = result.error.issues.map((i) => ({
  path: i.path,
  code: i.code,
  message: i.message,
  // não inclui i.received (pode ter conteúdo do modelo)
}));
logger.warn({ error: safeError }, "response.rejected:schema-invalid");
```

---

## Por que Structured Output + Código é Mais Confiável que Só Prompt

O prompt instrui o modelo probabilisticamente: "sempre inclua o campo source_document". Em 12% dos casos, isso falhou — o modelo simplesmente "esqueceu".

O código valida deterministicamente: se `source_document` está vazio, o schema Zod falha e a resposta é bloqueada, independentemente do que o modelo fez. Não há nenhuma probabilidade envolvida nessa verificação.

A combinação é necessária: o prompt aumenta a taxa de respostas corretas (menos bloqueios desnecessários); o código garante que respostas erradas **nunca chegam ao atendente**.
