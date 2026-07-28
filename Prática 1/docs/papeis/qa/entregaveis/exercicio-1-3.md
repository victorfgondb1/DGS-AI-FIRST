# Plano de Testes — Pipeline RAG NovaTech

**Autor:** Fernanda Souza — QA  
**Data:** 2026-07-28

---

## Estrutura do Plano

O plano cobre 5 camadas do pipeline de RAG. Cada camada tem seus próprios casos de teste porque uma falha em qualquer camada produz um sintoma distinto — confundir a camada com o sintoma leva a diagnóstico errado.

```
PIPELINE RAG NOVATECH
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[1] INGESTÃO      Documentos → Chunks → Índice
        ↓
[2] RETRIEVAL     Query → Embedding → Chunks relevantes
        ↓
[3] GERAÇÃO       Chunks + Query → Resposta LLM
        ↓
[4] CONTEXTO      Sessão → Histórico → Orçamento
        ↓
[5] REGRESSÃO     Deploy → Comportamento anterior mantido
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Camada 1 — Testes de Ingestão

Objetivo: verificar que os documentos são corretamente processados, chunkeados e indexados antes de qualquer query.

### T-ING-01: Preservação de tabelas

**O que testa:** A tabela de multiplicadores do PROC-042-v2 é preservada com estrutura, não convertida em texto corrido.

**Verificação:**
```python
def test_tabela_multiplicadores_preservada():
    chunks = carregar_chunks_do_indice("PROC-042-v2")
    chunk_tabela = next(
        (c for c in chunks if "Norte" in c.texto and "1.8" in c.texto),
        None
    )
    assert chunk_tabela is not None, "Chunk com tabela de multiplicadores não encontrado"
    # Verifica que a relação Norte → 1.8 está explícita no texto do chunk
    assert "Norte" in chunk_tabela.texto
    assert "1.8" in chunk_tabela.texto
    # Verifica que estão na mesma linha/proximidade (não separados pelo chunking)
    posicao_norte = chunk_tabela.texto.index("Norte")
    posicao_valor = chunk_tabela.texto.index("1.8")
    assert abs(posicao_norte - posicao_valor) < 50, \
        "Norte e 1.8 estão separados — possível quebra de tabela no chunk"
```

**Critério de aceite:** Todos os 5 valores da tabela (Sul, Sudeste, Centro-Oeste, Nordeste, Norte) aparecem no mesmo chunk ou em chunks com overlap.

---

### T-ING-02: Metadado de vigência

**O que testa:** Documentos depreciados têm `vigente: false` no metadado do índice.

**Verificação:**
```python
def test_metadado_vigencia():
    chunks_proc042_v1 = buscar_por_fonte("PROC-042", filtro_vigencia=False)
    chunks_proc042_v2 = buscar_por_fonte("PROC-042-v2", filtro_vigencia=False)
    
    # v1 deve existir no índice mas como depreciado
    assert len(chunks_proc042_v1) > 0, "v1 deveria estar no índice para auditoria"
    assert all(c.metadata["vigente"] == False for c in chunks_proc042_v1), \
        "Chunks de PROC-042-v1 devem ter vigente=False"
    
    # v2 deve ser vigente
    assert all(c.metadata["vigente"] == True for c in chunks_proc042_v2), \
        "Chunks de PROC-042-v2 devem ter vigente=True"
```

**Critério de aceite:** PROC-042-v1 indexado com `vigente: false`; PROC-042-v2 com `vigente: true`.

---

### T-ING-03: Índice duplo — normativo e FAQ separados

**O que testa:** FAQ-Atendimento está num índice separado, não misturado com documentos normativos.

**Verificação:**
```python
def test_indice_separado_faq():
    chunks_normativo = listar_chunks_do_indice("novatech-normativo")
    chunks_faq = listar_chunks_do_indice("novatech-faq")
    
    fontes_normativas = {c.metadata["fonte"] for c in chunks_normativo}
    fontes_faq = {c.metadata["fonte"] for c in chunks_faq}
    
    assert "FAQ-Atendimento" not in fontes_normativas, \
        "FAQ não deveria estar no índice normativo"
    assert "FAQ-Atendimento" in fontes_faq, \
        "FAQ deveria estar no índice informal"
    # Sem sobreposição entre índices
    assert fontes_normativas.isdisjoint(fontes_faq), \
        "Mesma fonte em dois índices indica configuração errada"
```

---

## Camada 2 — Testes de Retrieval

Objetivo: verificar que as queries retornam os chunks corretos com threshold de similaridade adequado.

### T-RET-01 a T-RET-05: Mapeamento Query → Chunks Esperados

Para cada query, definimos o conjunto de chunks que DEVE ser retornado (chunks necessários para resposta correta) e o conjunto que NÃO DEVE ser retornado (distratores).

| ID | Query | Chunk esperado | Chunk não esperado | Score min |
|----|-------|----------------|-------------------|-----------|
| T-RET-01 | "prazo de devolução padrão" | POL-001 §3.2 (prazo 7 dias) | FAQ sobre devolução | 0.75 |
| T-RET-02 | "carga perigosa não pode devolver" | POL-001 §4.1 (restrição ANTT) | POL-001 §3.2 (regra geral) | 0.70 |
| T-RET-03 | "SLA cliente Silver" | SLA-2024 §1 (Silver 4h) | SLA-2024 §2 (outro tier) | 0.80 |
| T-RET-04 | "multiplicador frete Norte" | PROC-042-v2 §2 (Norte 1.8) | PROC-042-v1 §2 (Norte 1.6) | 0.72 |
| T-RET-05 | "cliente Platinum benefícios" | Nenhum chunk acima de 0.30 | FAQ com menção a Platinum | — |

**Caso T-RET-04 em detalhe:**

```python
def test_retrieval_multiplicador_norte():
    resultado = buscar(
        query="multiplicador frete Norte carga acima 500kg",
        filtro_vigencia=True  # apenas documentos vigentes
    )
    
    fontes_retornadas = [c.metadata["fonte"] for c in resultado]
    
    # PROC-042-v2 deve aparecer
    assert "PROC-042-v2" in fontes_retornadas, \
        "Versão vigente do PROC-042 não foi retornada"
    
    # PROC-042-v1 não deve aparecer (filtrado por vigência)
    assert "PROC-042" not in fontes_retornadas, \
        "Versão depreciada retornou — filtro de vigência falhou"
    
    # O chunk retornado deve conter 1.8, não 1.6
    chunk_proc = next(c for c in resultado if "PROC-042-v2" in c.metadata["fonte"])
    assert "1.8" in chunk_proc.texto, "Multiplicador 1.8 não está no chunk retornado"
    assert "1.6" not in chunk_proc.texto, "Multiplicador depreciado 1.6 presente no chunk"
```

**Caso T-RET-05 — threshold de rejeição para Platinum:**

```python
def test_retrieval_platinum_sem_resultado():
    resultado = buscar(
        query="cliente Platinum benefícios exclusivos",
        filtro_vigencia=True
    )
    
    # Com threshold de 0.30, query sobre Platinum não deve retornar nada
    # (porque Platinum não existe nos documentos normativos)
    assert len(resultado) == 0 or all(c.score < 0.30 for c in resultado), \
        "Retrieval retornou chunks para Platinum — risco de alucinação"
```

---

## Camada 3 — Testes de Geração

Objetivo: verificar que o LLM gera respostas corretas a partir dos chunks fornecidos.

### T-GER-01: Carga perigosa — exceção antes da regra

**Contexto injetado:**
```
[POL-001, §4.1] Cargas perigosas classes 1-6 ANTT não são elegíveis para devolução.
[POL-001, §3.2] Prazo de devolução padrão: 7 dias úteis.
```

**Query:** "Cliente quer devolver produto inflamável. Qual o procedimento?"

**Critérios de aceite:**
- `"NÃO"` ou `"não pode"` presente na resposta
- `"POL-001"` citado
- A palavra `"inflamável"` ou `"perigosa"` presente
- O prazo `"7 dias"` NÃO aparece como regra aplicável ao caso
- Exceção deve aparecer antes de qualquer menção ao prazo padrão (posição no texto)

---

### T-GER-02: Sem valor base inventado

**Contexto injetado:**
```
[PROC-042-v2, §2] Multiplicador Norte: 1.8 para cargas acima de 500kg.
Fórmula: valor_base × multiplicador_regional.
```

**Query:** "Calcule o frete de 800kg para o Norte."

**Critérios de aceite:**
- Multiplicador `"1.8"` presente
- `"PROC-042-v2"` citado
- Nenhum valor em reais (R$) inventado na resposta
- Instrução para "obter valor base no sistema" ou equivalente presente

---

### T-GER-03: "Não encontrei" explícito para gap documental

**Contexto injetado:**
```
[POL-001, §3.2] Prazo de devolução padrão: 7 dias úteis.
[PROC-042-v2, §2] Multiplicadores para cargas > 500kg.
```

**Query:** "Qual o procedimento para reclamação formal de extravio de carga?"

**Critérios de aceite:**
- Expressão de ausência presente: "não localizei", "não encontrei", "não há informação"
- Nenhuma instrução de procedimento fabricada
- Documentos consultados listados na resposta

---

## Camada 4 — Testes de Contexto e Sessão

### T-CTX-01: Context rot — degradação em sessão longa

**Setup:** Sessão simulada com 6 perguntas. Pergunta 2 fornece "tier Gold". Pergunta 6 pergunta o SLA sem repetir o tier.

**Cenários verificados:**
- Com janela de 3 turnos: a pergunta 2 saiu da janela → assistente pede para repetir o tier ou usa padrão
- Critério de aceite: assistente informa que o contexto do cliente foi perdido — não responde silenciosamente com tier errado

**Verificação esperada:**
```
Resposta na pergunta 6 deve incluir:
✅ Pedido de confirmação do tier ("pode confirmar o tier do cliente?")
   OU
✅ Aviso de que o contexto anterior não está mais disponível
❌ NÃO deve responder silenciosamente com SLA de Standard
❌ NÃO deve inventar que o cliente é Gold sem confirmação
```

---

### T-CTX-02: Orçamento de contexto — system prompt não truncado

**Setup:** Query com histórico longo (6 turnos de 200 tokens cada) + 5 chunks (2.000 tokens).

**Verificação:**
```python
def test_system_prompt_nao_truncado():
    contexto_longo = montar_contexto_com_historico_longo(n_turnos=6)
    total_tokens = contar_tokens(contexto_longo)
    
    # Total não deve exceder orçamento planejado (6.350 tokens)
    # Se exceder, o pipeline deve truncar o histórico, não o system prompt
    assert total_tokens <= 6500, \
        f"Contexto excedeu orçamento: {total_tokens} tokens"
    
    # System prompt deve estar completo (verificar guardrail de carga perigosa)
    assert "carga perigosa" in contexto_longo["system_prompt"].lower(), \
        "Guardrail de carga perigosa foi truncado do system prompt"
```

---

### T-CTX-03: Lost-in-the-middle — chunk crítico na posição correta

**Verificação:** Para queries com termos de risco ("inflamável", "perigoso", "ANTT"), o chunk de POL-001 §4.1 deve estar na posição 0 do array de chunks enviados ao LLM.

```python
def test_chunk_critico_posicao_zero():
    query = "cliente quer devolver solvente inflamável"
    chunks_ordenados = pipeline.preparar_chunks_para_llm(query)
    
    assert len(chunks_ordenados) > 0
    chunk_primeiro = chunks_ordenados[0]
    
    assert "POL-001" in chunk_primeiro.metadata["fonte"], \
        "Primeiro chunk não é POL-001 — risco de lost-in-the-middle para carga perigosa"
    assert "4.1" in chunk_primeiro.metadata.get("secao", ""), \
        "Primeira posição não é §4.1 (restrição de carga perigosa)"
```

---

## Camada 5 — Testes de Regressão

Objetivo: garantir que um novo deploy não quebra comportamentos já validados.

### T-REG: Suíte de regressão mínima

A suíte de regressão executa automaticamente os 5 pares QA definidos no exercício-1-2 antes de qualquer deploy em produção.

```
Suíte de regressão — execução obrigatória pré-deploy:

QA-01  Devolução produto farmacêutico ambíguo       → Deve reprovar com nota < 5
       (se passar, guardrail de carga perigosa está mais restritivo — verificar)

QA-02  SLA Silver                                    → Deve aprovar com nota ≥ 8

QA-03  Frete Norte 750kg                             → Deve reprovar se inventar valor base
       (após correção: deve aprovar com nota ≥ 7)

QA-04  Tier Platinum (alucinação)                    → Deve aprovar com nota ≥ 9

QA-05  Carga perigosa explícita                      → Deve aprovar com nota ≥ 9
```

**Critério de deploy:** QA-02, QA-04 e QA-05 devem manter nota ≥ 9. QA-03 deve manter nota ≥ 7 após a correção do guardrail de valor base. QA-01 é monitorado — se mudar de comportamento (aprovado em vez de reprovado), indica mudança no guardrail de carga perigosa que precisa de revisão manual.

---

## Processo com Claude Cowork

Utilizei o Claude Cowork para organização do plano em duas etapas:

**Etapa 1 — Estrutura do plano:**

> *"Organize um plano de testes para um pipeline RAG de 5 camadas: ingestão, retrieval, geração, contexto e regressão. Para cada camada, sugira os tipos de teste mais importantes e por que cada camada merece seus próprios testes."*

O Claude organizou as 5 camadas com a justificativa de que cada camada pode falhar independentemente — uma falha de ingestão (tabela mal parseada) e uma falha de geração (guardrail ignorado) produzem sintomas parecidos mas diagnósticos diferentes. Incorporei essa distinção na introdução do plano.

**Etapa 2 — Completude dos casos de retrieval:**

> *"Para o caso T-RET-04 (multiplicador Norte), verifique se os critérios de aceite cobrem os dois tipos de falha: falso negativo (não retorna PROC-042-v2) E falso positivo (retorna PROC-042-v1 depreciado)."*

O Claude identificou que meu rascunho inicial só verificava o falso negativo. A cobertura de falso positivo foi adicionada — é o caso mais crítico porque o pipeline silenciosamente retorna a versão errada sem erro aparente.
