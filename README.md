# The Memory Layer — Pipeline Diagrams

Sequence diagrams for the write and read pipelines of seven agent memory frameworks, annotated with the type of external call at each step.

## Legend

| Tag | Meaning |
|-----|---------|
| `[EMBED]` | Embedding API call |
| `[DB]` | Database read / write |
| `[LLM CALL]` | LLM API call |
| `[LLM DECIDES]` | Step where LLM makes a probabilistic decision |
| `[RERANKER]` | Cross-encoder reranking call |

## Diagrams

| Framework | Architecture style | Conflict handling | Diagrams |
|-----------|-------------------|-------------------|---------|
| [Mem0](./resources/mem0.md) | Retrieve-first, single vector store | LLM decides UPDATE / DELETE in-place | [pipeline →](./resources/mem0.md) |
| [Graphiti](./resources/graphiti.md) | Temporal knowledge graph (Neo4j) | LLM flags contradictions; old edge kept with `invalid_at` | [pipeline →](./resources/graphiti.md) |
| [Hindsight](./resources/hindsight.md) | Store-first, 4-lane parallel read | None — contradicting facts coexist, caller resolves | [pipeline →](./resources/hindsight.md) |
| [OpenMemory](./resources/openmemory.md) | Regex classify, per-sector vectors, salience decay | Simhash near-dedup only; recency score breaks ties | [pipeline →](./resources/openmemory.md) · [decay →](./resources/openmemory_decay.md) |
| [Honcho](./resources/honcho.md) | Observation store + background dream cycle | Deduction specialist detects contradictions, deletes outdated observations | [pipeline →](./resources/honcho.md) |
| [MemPalace](./resources/mempalace.md) | MCP-native, LLM-directed spatial filing | LLM decides placement; SHA-256 drawer ID prevents exact duplicates | [pipeline →](./resources/mempalace.md) |
| [Letta](./resources/letta.md) | In-context core blocks + out-of-context archival | LLM replaces core memory strings; archival append-only | [pipeline →](./resources/letta.md) |

## Key contrasts

**Write path LLM calls**

| Framework | LLM calls on write | Who triggers the write |
|-----------|-------------------|----------------------|
| Mem0 | 1 (extract + decide) | Developer calls `add()` |
| Graphiti | 3 (entity extraction → fact extraction → contradiction check) | Developer calls `add_episode()` |
| Hindsight | 1 (fact normalisation, optional) | Developer calls `retain()` |
| OpenMemory | 0 | Developer calls `POST /memory/add` |
| Honcho | 0 on message write; 2+ on background dream cycle | Message: developer; Dream: background scheduler |
| MemPalace | LLM decides when + where (tool call) | LLM autonomously |
| Letta | LLM decides when (tool call, required every turn) | LLM autonomously |

**Contradiction handling**

| Framework | Approach |
|-----------|----------|
| Mem0 | Probabilistic — LLM may overwrite or leave both |
| Graphiti | Deterministic after LLM decision — old fact stamped `invalid_at`, never deleted |
| Hindsight / OpenMemory | None — both facts returned, caller resolves |
| Honcho | Deduction specialist detects + deletes contradicted observations in dream cycle |
| MemPalace | None — LLM must use `tool_check_duplicate` before writing |
| Letta | `core_memory_replace` is string-level overwrite; archival is append-only |

**Read-time retrieval**

| Framework | Retrieval mechanism |
|-----------|-------------------|
| Mem0 | Single vector search, optional graph append (hosted only) |
| Graphiti | Hybrid RRF (vector + BM25), filtered by `invalid_at IS NULL` |
| Hindsight | 4 parallel lanes (semantic, BM25, graph, temporal) → RRF → optional cross-encoder |
| OpenMemory | 5 sector embeddings in parallel → multi-factor score → waypoint BFS fallback |
| Honcho | Recency-ordered observations + keyword message search; no vector retrieval |
| MemPalace | HNSW ANN (ChromaDB) + optional graph tunnel traversal |
| Letta | Core Memory always in context; Archival: vector search; Recall: BM25 keyword |
