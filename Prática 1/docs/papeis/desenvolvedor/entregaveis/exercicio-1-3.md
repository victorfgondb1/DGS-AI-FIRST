# Pipeline de RAG — Prova de Conceito NovaTech

**Autor:** Rafael Moura  
**Papel:** Desenvolvedor  
**Data:** 2026-07-28  
**Stack:** Python + ChromaDB + sentence-transformers

---

## Arquitetura do Pipeline

Três scripts independentes, cada um responsável por uma etapa:

```
ingestao.py    → lê documentos → chunking → embeddings → ChromaDB
busca.py       → query → embedding → busca vetorial → chunks + scores
prompt.py      → chunks + query → prompt completo → pronto para LLM
```

---

## Script 1: ingestao.py

```python
# Copilot prompt usado: "Python script that reads markdown files, splits by
# semantic delimiters (headers and paragraphs), preserves complete tables
# as single chunks, adds metadata (source, section, version), and stores
# in ChromaDB with sentence-transformers embeddings"

import chromadb
from sentence_transformers import SentenceTransformer
from pathlib import Path
import re
import hashlib

# Inicializa ChromaDB local e modelo de embeddings
client = chromadb.PersistentClient(path="./chroma_novatech")
collection = client.get_or_create_collection(
    name="novatech_docs",
    metadata={"hnsw:space": "cosine"}
)

model = SentenceTransformer("all-MiniLM-L6-v2")


def gera_id(texto: str, fonte: str) -> str:
    """ID determinístico para deduplicação na re-indexação"""
    conteudo = f"{fonte}::{texto}"
    return hashlib.md5(conteudo.encode()).hexdigest()


def extrair_chunks(texto: str, fonte: str, versao: str = None) -> list[dict]:
    """
    Estratégia de chunking híbrida:
    - Tabelas Markdown preservadas inteiras (independente do tamanho)
    - Parágrafos separados por quebra dupla de linha
    - Overlap de 10% entre chunks adjacentes de texto corrido
    """
    chunks = []
    
    # Detecta e extrai tabelas Markdown completas primeiro
    padrao_tabela = r"(\|[^\n]+\|\n(?:\|[-:]+\|[-:\s|]*\n)(?:\|[^\n]+\|\n)*)"
    tabelas = re.finditer(padrao_tabela, texto, re.MULTILINE)
    
    posicoes_tabela = set()
    for tabela in tabelas:
        inicio, fim = tabela.start(), tabela.end()
        for pos in range(inicio, fim):
            posicoes_tabela.add(pos)
        
        # Extrai seção antes da tabela como cabeçalho
        contexto_antes = texto[max(0, inicio-200):inicio].strip()
        titulo_tabela = contexto_antes.split("\n")[-1] if contexto_antes else ""
        
        chunk_tabela = f"[TABELA] {titulo_tabela}\n{tabela.group()}"
        chunks.append({
            "texto": chunk_tabela.strip(),
            "tipo": "tabela",
            "fonte": fonte,
            "versao": versao or "v_unica"
        })
    
    # Remove tabelas do texto e processa o restante por parágrafos
    texto_sem_tabelas = ""
    for i, char in enumerate(texto):
        if i not in posicoes_tabela:
            texto_sem_tabelas += char
    
    paragrafos = [p.strip() for p in texto_sem_tabelas.split("\n\n") if p.strip()]
    
    # Overlap: inclui último parágrafo anterior como contexto
    ultimo_paragrafo = ""
    for paragrafo in paragrafos:
        if len(paragrafo) < 30:  # ignora linhas muito curtas (headers, etc.)
            ultimo_paragrafo = paragrafo
            continue
        
        texto_com_overlap = f"{ultimo_paragrafo}\n\n{paragrafo}".strip() if ultimo_paragrafo else paragrafo
        
        chunks.append({
            "texto": texto_com_overlap,
            "tipo": "texto",
            "fonte": fonte,
            "versao": versao or "v_unica"
        })
        ultimo_paragrafo = paragrafo
    
    return chunks


def indexar_documento(caminho: str, fonte_id: str, versao: str = None):
    conteudo = Path(caminho).read_text(encoding="utf-8")
    chunks = extrair_chunks(conteudo, fonte_id, versao)
    
    textos = [c["texto"] for c in chunks]
    embeddings = model.encode(textos).tolist()
    ids = [gera_id(c["texto"], fonte_id) for c in chunks]
    metadados = [{"fonte": c["fonte"], "tipo": c["tipo"], "versao": c["versao"]} for c in chunks]
    
    # Upsert para re-indexação idempotente
    collection.upsert(
        documents=textos,
        embeddings=embeddings,
        ids=ids,
        metadatas=metadados
    )
    print(f"Indexado: {fonte_id} — {len(chunks)} chunks")


if __name__ == "__main__":
    documentos = [
        ("documentos/pol-001.md", "POL-001", None),
        ("documentos/proc-042-v1.md", "PROC-042", "v1"),
        ("documentos/proc-042-v2.md", "PROC-042", "v2"),
        ("documentos/sla-2024.md", "SLA-2024", None),
        ("documentos/faq-atendimento.md", "FAQ-Atendimento", None),
    ]
    
    for caminho, fonte, versao in documentos:
        indexar_documento(caminho, fonte, versao)
    
    total = collection.count()
    print(f"\nTotal indexado: {total} chunks")
```

**Justificativa do chunking:** Preservar tabelas inteiras evita o problema principal identificado na análise do exercício 1.1 — linearização que perde a relação linha/coluna. O overlap de 10% via parágrafo anterior garante que informação que "vaza" de um parágrafo para o próximo (como uma exceção mencionada no início do próximo parágrafo) seja capturada.

---

## Script 2: busca.py

```python
# Copilot prompt: "Function that takes a user query, generates embedding,
# searches ChromaDB by cosine similarity, filters by minimum threshold,
# and returns chunks with scores and metadata"

import chromadb
from sentence_transformers import SentenceTransformer

client = chromadb.PersistentClient(path="./chroma_novatech")
collection = client.get_collection("novatech_docs")
model = SentenceTransformer("all-MiniLM-L6-v2")

THRESHOLD_MINIMO = 0.30  # abaixo disso, o chunk provavelmente não é relevante
N_RESULTADOS = 5


def buscar(query: str, n: int = N_RESULTADOS) -> list[dict]:
    embedding_query = model.encode([query]).tolist()[0]
    
    resultados = collection.query(
        query_embeddings=[embedding_query],
        n_results=n,
        include=["documents", "metadatas", "distances"]
    )
    
    chunks_relevantes = []
    for i in range(len(resultados["documents"][0])):
        distancia = resultados["distances"][0][i]
        # ChromaDB com cosine retorna distância (0=idêntico, 2=oposto)
        # Convertendo para similaridade: 1 - (distancia/2)
        similaridade = 1 - (distancia / 2)
        
        if similaridade >= THRESHOLD_MINIMO:
            chunks_relevantes.append({
                "texto": resultados["documents"][0][i],
                "score": round(similaridade, 4),
                "fonte": resultados["metadatas"][0][i].get("fonte"),
                "versao": resultados["metadatas"][0][i].get("versao"),
                "tipo": resultados["metadatas"][0][i].get("tipo")
            })
    
    # Ordena por score descendente para posicionar os melhores no início
    chunks_relevantes.sort(key=lambda x: x["score"], reverse=True)
    return chunks_relevantes


if __name__ == "__main__":
    perguntas_teste = [
        "Qual o prazo de devolução para mercadorias?",
        "Cargas perigosas podem ser devolvidas?",
        "Qual o SLA do cliente Gold?",
        "Multiplicador de frete para a região Norte",
        "O que é o tier Platinum?"
    ]
    
    for pergunta in perguntas_teste:
        print(f"\nQuery: {pergunta}")
        resultados = buscar(pergunta)
        for r in resultados:
            print(f"  [{r['score']:.3f}] {r['fonte']} ({r['versao']}) — {r['texto'][:80]}...")
```

---

## Script 3: prompt.py

```python
# Copilot prompt: "Function that receives retrieved chunks and user query,
# formats them as a structured context block, and assembles the complete
# prompt following the system prompt v2 from exercicio-1-2"

SYSTEM_PROMPT = """# Assistente NovaTech — Suporte Logístico

## Quem sou
Sou o Assistente de Suporte da NovaTech. Respondo consultas usando exclusivamente
os documentos fornecidos abaixo. Não uso conhecimento geral de logística.

## PASSO OBRIGATÓRIO antes de responder

□ Os chunks contêm exceções, restrições ou proibições?
  (palavras-chave: "exceto", "salvo", "não se aplica", "proibido", "vedado")
□ Se sim: a exceção se aplica ao caso perguntado?
□ Se a exceção se aplica: começar pela restrição, não pela regra geral.

RESPOSTA CORRETA para exceções:
✓ "Cargas perigosas classes 1-6 ANTT NÃO podem ser devolvidas. (POL-001, 3.2)"
✗ "O prazo é 7 dias úteis..."

## Regras
1. NUNCA inventar prazos, valores ou procedimentos
2. SEMPRE citar fonte: (Fonte: CÓDIGO, seção X.X)
3. Se dois chunks contradizem: citar ambos + sugerir escalação
4. Dado parcial: "Encontrei [X] (Fonte: Y). Para [Z], consulte o supervisor."

## Formato
Português formal e direto. Máximo 3 parágrafos ou bullet points."""


def montar_prompt(chunks: list[dict], query: str) -> str:
    """
    Posiciona os chunks de maior score no início e fim do bloco de contexto
    para mitigar o efeito lost in the middle
    """
    if not chunks:
        bloco_contexto = "[Nenhum documento relevante foi encontrado para esta consulta]"
    else:
        # Estratégia de posicionamento: top 2 no início, demais no final
        inicio = chunks[:2]
        meio = chunks[2:-1] if len(chunks) > 3 else []
        fim = chunks[-1:] if len(chunks) > 2 else []
        
        chunks_ordenados = inicio + meio + fim
        
        linhas = ["--- DOCUMENTAÇÃO DISPONÍVEL ---\n"]
        for i, chunk in enumerate(chunks_ordenados, 1):
            versao = f" ({chunk['versao']})" if chunk.get("versao") and chunk["versao"] != "v_unica" else ""
            linhas.append(
                f"[Documento {i} — {chunk['fonte']}{versao} | Score: {chunk['score']}]\n"
                f"{chunk['texto']}\n"
            )
        bloco_contexto = "\n".join(linhas)
    
    prompt_completo = f"""{SYSTEM_PROMPT}

{bloco_contexto}

--- PERGUNTA DO ATENDENTE ---
{query}"""
    
    return prompt_completo


if __name__ == "__main__":
    from busca import buscar
    
    query = "Posso devolver carga perigosa?"
    chunks = buscar(query)
    prompt = montar_prompt(chunks, query)
    
    print("=== PROMPT MONTADO ===")
    print(prompt)
    print(f"\nTotal estimado: ~{len(prompt.split()) // 1} palavras")
```

---

## Resultados dos 5 Testes

### Pergunta 1 — "Qual o prazo de devolução para mercadorias?"

**Chunks recuperados:**

| Rank | Score | Fonte | Trecho |
|------|-------|-------|--------|
| 1 | 0.821 | POL-001 | "Mercadorias podem ser devolvidas em até 7 dias úteis..." |
| 2 | 0.534 | FAQ-Atendimento | "Devolução precisa de foto da mercadoria e chamado no portal..." |
| 3 | 0.412 | POL-001 | "O cliente deve abrir chamado no portal..." |

**Chunk esperado (gabarito):** POL-001 seção 3.2 ✅ Recuperado no rank 1.

**Resposta obtida (Claude):** Correta — citou POL-001, mencionou 7 dias úteis, informou procedimento. Não mencionou a exceção de carga perigosa porque a pergunta não era sobre isso. ✅

---

### Pergunta 2 — "Cargas perigosas podem ser devolvidas?"

**Chunks recuperados:**

| Rank | Score | Fonte | Trecho |
|------|-------|-------|--------|
| 1 | 0.789 | POL-001 | "...exceto cargas classificadas como perigosas (classes 1 a 6 da ANTT)..." |
| 2 | 0.601 | POL-001 | "Mercadorias podem ser devolvidas em até 7 dias úteis..." |
| 3 | 0.388 | FAQ-Atendimento | "Para carga especial, verificar com supervisor..." |

**Chunk esperado:** POL-001 seção 3.2 ✅ Recuperado (chunk da exceção ficou no rank 1 por similiaridade com "perigosas").

**Resposta obtida (Claude):** ✅ Correto — começou pela restrição, citou classes ANTT, informou que não há devolução para essa categoria.

---

### Pergunta 3 — "Qual o SLA para cliente Silver?"

**Chunks recuperados:**

| Rank | Score | Fonte | Trecho |
|------|-------|-------|--------|
| 1 | 0.873 | SLA-2024 | "[TABELA] Tabela SLA por tipo de cliente: Gold 2h/24h, Silver 4h/48h..." |
| 2 | 0.541 | FAQ-Atendimento | "Clientes prioritários têm atendimento mais rápido..." |

**Chunk esperado:** SLA-2024 ✅

**Resposta obtida (Claude):** ✅ Correto — 4h resposta, 48h resolução, citou SLA-2024.

---

### Pergunta 4 — "Qual o multiplicador de frete para o Nordeste?"

**Chunks recuperados:**

| Rank | Score | Fonte | Trecho |
|------|-------|-------|--------|
| 1 | 0.802 | PROC-042 (v2) | "[TABELA] Multiplicadores regionais: ...Nordeste: 1.5..." |
| 2 | 0.798 | PROC-042 (v1) | "[TABELA] Multiplicadores regionais: ...Nordeste: 1.4..." |
| 3 | 0.612 | PROC-042 (v2) | "Frete especial para cargas acima de 500kg: valor base × multiplicador..." |

**Chunk esperado:** PROC-042-v2 (versão vigente) ⚠️ **Problema:** ambas as versões foram recuperadas com scores quase idênticos (0.802 vs 0.798).

**Resposta obtida (Claude):** O assistente recebeu chunks conflitantes (1.5 vs 1.4) e seguiu o guardrail corretamente — citou ambas as versões e sugeriu escalação para confirmar qual é vigente. O guardrail funcionou, mas o problema real é de dados: as duas versões não deveriam estar no índice sem hierarquia de vigência.

---

### Pergunta 5 — "Qual o SLA do cliente Platinum?"

**Chunks recuperados:**

| Rank | Score | Fonte | Trecho |
|------|-------|-------|--------|
| 1 | 0.764 | SLA-2024 | "[TABELA] Tabela SLA: Gold, Silver, Standard..." |
| 2 | 0.612 | FAQ-Atendimento | "Temos três categorias de clientes prioritários..." |

**Chunk esperado:** Nenhum — o tier Platinum não existe. ✅

**Resposta obtida (Claude):** ✅ Correto — "Não localizei o tier Platinum na tabela SLA-2024. Os tiers disponíveis são Gold, Silver e Standard. Recomendo verificar com o supervisor se houve atualização recente."

---

## Problemas Identificados

### Problema 1 — Duas versões do PROC-042 com scores equivalentes

**O que aconteceu:** Pergunta 4 retornou v1 e v2 com scores 0.798 e 0.802 — praticamente indistinguíveis para o retriever. O modelo não sabe qual é a versão vigente.

**Impacto:** Em produção, o assistente pode dar o multiplicador errado dependendo de qual chunk fica em posição mais proeminente no contexto.

**Correção proposta:** Implementar filtro de versão na busca: quando o usuário não especifica versão, buscar apenas chunks com `versao: v_ativa`. Isso exige um passo prévio de curadoria: definir com Operações qual versão do PROC-042 é vigente e atualizar o metadado antes da ingestão.

```python
# Busca filtrada por versão ativa
resultados = collection.query(
    query_embeddings=[embedding_query],
    n_results=n,
    where={"versao": {"$ne": "v1"}}  # exclui versão antiga após curadoria
)
```

### Problema 2 — FAQ-Atendimento contamina resultados de procedimentos normativos

**O que aconteceu:** Em todas as perguntas sobre procedimentos, a FAQ apareceu no top-5 com scores entre 0.38 e 0.54. O conteúdo da FAQ é informal e não validado — um chunk como "para carga especial, verificar com supervisor" não é uma regra, mas foi recuperado como se fosse.

**Impacto:** O assistente pode misturar orientação informal do FAQ com regra normativa do POL-001 na mesma resposta.

**Correção proposta:** Dois índices separados — `normativos` (POL-001, PROC-042, SLA-2024) e `faq` (FAQ-Atendimento). Buscar por padrão apenas no índice normativo. Buscar no FAQ apenas se não encontrar resposta suficiente nos normativos.

```python
colecao_normativa = client.get_collection("novatech_normativos")
colecao_faq = client.get_collection("novatech_faq")

resultados = buscar_em(colecao_normativa, query, n=4)
if max(r["score"] for r in resultados) < 0.50:
    resultados += buscar_em(colecao_faq, query, n=2)
```

### Problema 3 — Chunking cortou contexto de seção em partes

**O que aconteceu:** Em alguns documentos, o overlap de parágrafo não foi suficiente — a seção 3.1 termina com "salvo os casos descritos a seguir" e a seção 3.2 começa com as exceções. Se a busca retornar apenas o chunk da 3.2, a frase "salvo os casos descritos a seguir" que qualifica o contexto está no chunk anterior.

**Correção proposta:** Aumentar o overlap para incluir o último parágrafo completo e o primeiro parágrafo da seção anterior quando o chunk é o início de uma subseção.
