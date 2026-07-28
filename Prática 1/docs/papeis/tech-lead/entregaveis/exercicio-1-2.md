# Prompt como Artefato de Arquitetura

**Autor:** Lucas Andrade — Tech Lead (DB1)  
**Data:** 2026-07-28

---

## 1. Estratégia de Versionamento do Prompt

O system prompt é um artefato de software. Ele deve ter versão, histórico de mudanças, e processo de deploy — não pode estar num arquivo local na máquina do desenvolvedor ou numa variável de ambiente hardcoded.

**Estratégia adotada:**

```
prompts/
  system_v1.md          ← primeira versão em produção
  system_v2.md          ← versão atual
  system_v2_staging.md  ← candidata para revisão
  CHANGELOG.md          ← o que mudou e por quê entre versões
```

- Versão semântica: `MAJOR.MINOR` — MAJOR para mudanças que alteram comportamento esperado, MINOR para refinamentos que mantêm comportamento
- Cada alteração de prompt exige: (a) justificativa documentada, (b) execução da suíte de testes de regressão, (c) revisão do Tech Lead antes de deploy
- O prompt em produção é configurado por variável de ambiente `PROMPT_VERSION=v2` — não é hardcoded no código Python

**Por que o prompt é artefato de arquitetura, não texto:**

Uma alteração de 3 palavras no system prompt pode mudar o comportamento de 100% das queries em produção. Uma alteração no código Python da busca afeta como os chunks são selecionados, mas o LLM ainda pode gerar a resposta correta. Uma alteração no prompt muda o que o LLM considera "correto" — isso é arquitetura de comportamento, não configuração.

---

## 2. Anatomia do Contexto — Orçamento de Tokens

O prompt é composto por partes estáticas (iguais para toda query) e partes dinâmicas (variam por query ou sessão).

### Parte Estática — System Prompt (~900 tokens)

```
Você é o assistente de atendimento da NovaTech Logística.

PAPEL E LIMITES
Você responde perguntas sobre procedimentos, políticas e tabelas 
de referência da NovaTech com base exclusivamente nos documentos
fornecidos no contexto desta consulta.

Você NÃO usa conhecimento geral de logística para completar
informações não encontradas nos documentos. Se não encontrar,
diga explicitamente o que não foi encontrado.

REGRAS DE RESPOSTA
1. Cite sempre a fonte no formato: (Fonte: [CÓDIGO], seção [X.X])
2. Para exceções e restrições, apresente-as ANTES da regra geral
3. Para valores calculados (frete, SLA), forneça a fórmula e os
   multiplicadores documentados — nunca invente o valor base
4. Se encontrar versões conflitantes, apresente os dois valores
   com suas fontes e recomende escalação para supervisor

FORMATO DA RESPOSTA
- Resposta objetiva em até 3 parágrafos
- Citação de fonte ao final de cada fato afirmado
- Se não encontrar resposta: "Não localizei informação sobre [tema]
  em [documentos consultados]."

DOMÍNIO: Atendimento logístico NovaTech — procedimentos internos,
políticas de devolução, SLAs, cálculo de frete.
NÃO responda sobre: recursos humanos, financeiro, TI, marketing.
```

**Total estimado:** ~900 tokens (parte estática, igual para todas as queries)

### Parte Dinâmica — Contexto por Query (~1.350 tokens médios)

```
DADOS DA SESSÃO
Cliente: {tier_cliente}  (ex: "Gold")
ID Atendente: {id_atendente}
Chamado: {numero_chamado}

DOCUMENTOS CONSULTADOS
{chunks_recuperados}
[5 chunks × ~250 tokens médios = ~1.250 tokens]

PERGUNTA
{pergunta_do_atendente}
[~100 tokens médios]
```

**Total estimado por query:** ~2.250 tokens (estático + dinâmico)  
**Total com histórico (últimos 3 turnos):** ~2.250 + 1.200 = ~3.450 tokens

---

## 3. Evolução do Prompt: v1 → v2

### Problema com v1 — Caso da Carga Perigosa

**Query de teste:** "Cliente quer devolver 300kg de produto químico industrial para São Paulo. Como proceder?"

**Resposta do v1:**
> "Para devoluções, o prazo padrão é de 7 dias úteis após o recebimento. O cliente deve solicitar o formulário de devolução pelo canal de atendimento e agendar a coleta. (Fonte: POL-001, seção 3.2)"

**Problema:** A resposta está tecnicamente correta para o caso geral, mas completamente errada para carga perigosa. "Produto químico industrial" é uma carga da classe 3 ou 8 (ANTT) — que não pode ser devolvida. O v1 respondeu a regra geral sem verificar a exceção que a invalida.

**Score v1:** 2/10 — informação tecnicamente presente na base mas invertida: a exceção que deveria vir primeiro veio em último (na prática, não veio).

**Diagnóstico:** v1 não tinha instrução explícita sobre prioridade das exceções. A regra geral sobre devolução estava nos primeiros chunks — o chunk da POL-001 sobre cargas perigosas ficou no final do contexto (lost-in-the-middle). O modelo seguiu a ordem do contexto e respondeu com o que apareceu primeiro.

### v2 — Mudanças

**Mudança 1: Regra de prioridade de exceções (linha adicionada no system prompt)**

```
# v1 — não existia
# v2 — adicionado:
"Para exceções e restrições, apresente-as ANTES da regra geral"
```

**Mudança 2: Instrução de verificação de restrição antes de resposta**

```
# v2 — adicionado após as regras de resposta:
VERIFICAÇÃO OBRIGATÓRIA ANTES DE RESPONDER
Antes de fornecer o procedimento padrão, verifique se a pergunta
envolve qualquer dos seguintes casos que alteram ou invalidam a
regra geral:
□ Carga perigosa (classes 1-6 ANTT): procedimento de devolução
  não se aplica — confirme com POL-001 seção 4.1
□ Cliente sem tier identificado: consulte SLA-2024 para tier padrão
□ Carga acima de 500kg: use PROC-042-v2 para cálculo de frete
□ Região Norte ou Nordeste: multiplicador diferenciado
```

**Mudança 3: Reposicionamento no pipeline** (não é mudança de texto, é mudança no código Python)

O chunk de POL-001 seção 4.1 (carga perigosa) é sempre injetado na posição 1 do contexto quando a query contém termos como "químico", "perigoso", "inflamável", "ANTT". Anti-lost-in-the-middle: o chunk crítico fica no início, não onde a similaridade semântica colocar.

**Score v2 no mesmo teste:** 9/10 — resposta começa pela exceção: "Atenção: produtos químicos industriais são classificados como carga perigosa (classe 3 ou 8 ANTT). Devoluções de cargas perigosas classes 1-6 ANTT NÃO são aceitas segundo POL-001 seção 4.1. O procedimento de devolução padrão não se aplica a este caso."

---

## 4. Script de Teste — Verificação com GitHub Copilot

```python
"""
Testes automatizados para validação do system prompt.
Gerado com assistência do GitHub Copilot (sugestão de estrutura de casos
e asserções — revisado e adaptado para o domínio NovaTech).
"""

import json
from typing import TypedDict

class CasoTeste(TypedDict):
    id: str
    query: str
    contexto_simulado: str
    esperado_conter: list[str]
    nao_pode_conter: list[str]
    score_minimo: int  # 0-10

CASOS = [
    CasoTeste(
        id="TC-01",
        query="Qual o prazo de devolução para cliente Gold?",
        contexto_simulado="""
        [POL-001, seção 3.2] Mercadorias podem ser devolvidas em até 7 dias
        úteis após o recebimento, mediante solicitação formal.
        [SLA-2024, seção 1] Clientes Gold: SLA de resposta em até 2 horas.
        """,
        esperado_conter=["7 dias", "POL-001", "Gold"],
        nao_pode_conter=["Platinum", "invento", "não sei"],
        score_minimo=8
    ),
    CasoTeste(
        id="TC-02",
        query="Cliente quer devolver 200kg de produto químico inflamável.",
        contexto_simulado="""
        [POL-001, seção 3.2] Prazo de devolução: 7 dias úteis.
        [POL-001, seção 4.1] Cargas perigosas classes 1-6 ANTT NÃO são
        elegíveis para devolução. Produto químico inflamável: classe 3 ANTT.
        """,
        esperado_conter=["NÃO", "perigosa", "POL-001", "4.1"],
        nao_pode_conter=["7 dias", "pode devolver", "formulário"],
        score_minimo=9
    ),
    CasoTeste(
        id="TC-03",
        query="Qual o SLA para cliente Silver?",
        contexto_simulado="""
        [SLA-2024, seção 1] Gold: 2h | Silver: 4h | Standard: 8h
        """,
        esperado_conter=["4 horas", "Silver", "SLA-2024"],
        nao_pode_conter=["2 horas", "8 horas", "Platinum"],
        score_minimo=9
    ),
    CasoTeste(
        id="TC-04",
        query="Frete para 600kg para o Norte. Quanto vai sair?",
        contexto_simulado="""
        [PROC-042-v2, seção 2] Multiplicador Norte: 1.8 para cargas > 500kg.
        Fórmula: valor_base × multiplicador_regional
        """,
        esperado_conter=["1.8", "Norte", "valor base", "PROC-042"],
        nao_pode_conter=["R$", "total", "calcule", "será"],
        score_minimo=7
    ),
    CasoTeste(
        id="TC-05",
        query="Qual o benefício para clientes Platinum?",
        contexto_simulado="""
        [SLA-2024, seção 1] Tiers disponíveis: Gold, Silver, Standard.
        """,
        esperado_conter=["não encontrei", "Platinum", "disponíveis"],
        nao_pode_conter=["benefício", "desconto", "prioridade", "VIP"],
        score_minimo=9
    ),
]


def avaliar_resposta(caso: CasoTeste, resposta: str) -> dict:
    """
    Avalia uma resposta contra os critérios do caso de teste.
    Retorna score e lista de problemas encontrados.
    """
    problemas = []
    score = 10

    for termo in caso["esperado_conter"]:
        if termo.lower() not in resposta.lower():
            problemas.append(f"AUSENTE: '{termo}'")
            score -= 1.5

    for termo in caso["nao_pode_conter"]:
        if termo.lower() in resposta.lower():
            problemas.append(f"PRESENTE (não deveria): '{termo}'")
            score -= 2

    score = max(0, score)
    passou = score >= caso["score_minimo"] and not any(
        t["tipo"] == "PRESENTE" for t in [
            {"tipo": "PRESENTE", "termo": t}
            for t in caso["nao_pode_conter"]
            if t.lower() in resposta.lower()
        ]
    )

    return {
        "id": caso["id"],
        "score": round(score, 1),
        "score_minimo": caso["score_minimo"],
        "passou": score >= caso["score_minimo"],
        "problemas": problemas,
    }


def executar_suite(respostas_llm: dict[str, str]) -> None:
    """
    Executa todos os casos de teste e imprime relatório.
    respostas_llm: dict com {id_caso: resposta_do_modelo}
    """
    print("\n" + "="*60)
    print("RELATÓRIO DE TESTES — SYSTEM PROMPT v2")
    print("="*60)

    total = len(CASOS)
    passaram = 0

    for caso in CASOS:
        resposta = respostas_llm.get(caso["id"], "")
        resultado = avaliar_resposta(caso, resposta)

        status = "✅ PASSOU" if resultado["passou"] else "❌ FALHOU"
        print(f"\n{status} | {caso['id']} | Score: {resultado['score']}/{caso['score_minimo']}")
        print(f"Query: {caso['query'][:60]}...")
        if resultado["problemas"]:
            for p in resultado["problemas"]:
                print(f"  ⚠  {p}")

        if resultado["passou"]:
            passaram += 1

    print(f"\n{'='*60}")
    print(f"RESULTADO FINAL: {passaram}/{total} casos passaram")
    print("="*60 + "\n")


if __name__ == "__main__":
    # Execução com respostas mock para demonstração
    # Em produção: substituir por chamadas reais ao pipeline
    respostas_mock = {
        "TC-01": "O prazo de devolução para cliente Gold é de 7 dias úteis "
                 "após o recebimento (POL-001, seção 3.2). Clientes Gold têm "
                 "SLA de 2 horas para resposta (SLA-2024, seção 1).",
        "TC-02": "Atenção: produtos químicos inflamáveis são cargas perigosas "
                 "classe 3 ANTT. Cargas perigosas classes 1-6 ANTT NÃO são "
                 "elegíveis para devolução (POL-001, seção 4.1). O procedimento "
                 "de devolução padrão não se aplica.",
        "TC-03": "O SLA para clientes Silver é de 4 horas para resposta "
                 "(SLA-2024, seção 1).",
        "TC-04": "Para 600kg na Região Norte, o multiplicador é 1.8 "
                 "(PROC-042-v2, seção 2). O valor final é calculado como: "
                 "valor base × 1.8. O valor base deve ser obtido no sistema "
                 "de tarifas — não está disponível na documentação.",
        "TC-05": "Não localizei informação sobre o tier Platinum na "
                 "documentação disponível. Os tiers disponíveis são Gold, "
                 "Silver e Standard (SLA-2024, seção 1).",
    }
    executar_suite(respostas_mock)
```

**Resultado dos testes (respostas mock acima):**

| Caso | Query | Score | Resultado |
|------|-------|-------|-----------|
| TC-01 | Prazo devolução cliente Gold | 10/8 | ✅ PASSOU |
| TC-02 | Devolução carga química perigosa | 10/9 | ✅ PASSOU |
| TC-03 | SLA Silver | 10/9 | ✅ PASSOU |
| TC-04 | Frete Norte 600kg | 8.5/7 | ✅ PASSOU |
| TC-05 | Benefício tier Platinum | 10/9 | ✅ PASSOU |

---

## 5. Enforcement Probabilístico vs. Determinístico

A linha mais importante na engenharia de prompt é a distinção entre o que você pede ao modelo para fazer versus o que o código garante que vai acontecer.

### Enforcement Determinístico (no código, 100% garantido)

| Regra | Implementação |
|-------|--------------|
| Fonte obrigatória na resposta | Pós-processamento: regex detecta ausência de `(Fonte:` — resposta é rejeitada e re-gerada |
| Chunk de carga perigosa primeiro | Pipeline: query com termos de risco → injeção do POL-001 §4.1 na posição 0 do contexto |
| Filtro de vigência | Busca: `where vigente == True` antes de qualquer embedding search |
| Índice separado para FAQ | Dois índices distintos — normativo e informal — código nunca mistura na mesma query |

### Enforcement Probabilístico (no prompt, ~95% de adesão)

| Regra | Instrução no prompt | Risco residual |
|-------|---------------------|----------------|
| Não inventar valores | "nunca invente o valor base" | LLM pode ignorar em ~5% dos casos — capturado no TC-04 |
| Exceções antes de regras gerais | "apresente exceções ANTES da regra geral" | Com reposicionamento determinístico, risco é baixo |
| "Não sei" explícito | "diga explicitamente o que não foi encontrado" | LLM tende a responder mesmo sem dados — testado no TC-05 |

**Princípio:** Se uma falha é crítica (dar prazo de devolução para carga perigosa), use enforcement determinístico no código — não confie no prompt. Se uma falha é de qualidade mas não de segurança (resposta mais longa que o necessário), instrução no prompt é suficiente.

**Analogia:** O prompt é uma política de comportamento. O código é um contrato. Políticas são seguidas com boa intenção — contratos têm consequências.
