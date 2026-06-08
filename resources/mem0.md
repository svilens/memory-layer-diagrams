# Mem0 — Write/Read Pipeline

**v2.0+ additive architecture:** facts are only ever ADD'd — no UPDATE or DELETE at write time. Contradicting facts coexist in the store. Conflict resolution is delegated to retrieval time: the LLM sees all retrieved facts and the actual query, then reasons about which is current. This is intentional — Mem0's benchmarks show retrieval-time resolution outperforms write-time UPDATE/DELETE on LoCoMo (+20 pts) and LongMemEval (+26 pts).

> The diagram below shows the **v1 retrieve-first pipeline** (ADD/UPDATE/DELETE) for reference. v2.0+ skips the retrieval step on write and always ADDs.

```mermaid
sequenceDiagram
    participant App
    participant Embed as Embed API
    participant VDB as Vector DB
    participant LLM

    Note over App,LLM: WRITE (v1) — "I switched from dark mode to light mode"
    Note over App: v2.0+: skip retrieval, go straight to LLM extraction → ADD only

    App->>Embed: [EMBED] embed(new message)
    Embed-->>App: query_embedding
    App->>VDB: [DB] search(query_embedding, user_id=alice, top_k=10)
    VDB-->>App: [m0:"Prefers dark mode" 0.91, ...]

    App->>LLM: [LLM CALL] fact extract + conflict decision<br/>(new message + 10 retrieved memories)
    Note over LLM: [LLM DECIDES] ADD / UPDATE / DELETE / NONE per fact
    LLM-->>App: UPDATE id=0 → "Prefers light mode"

    App->>Embed: [EMBED] embed("Prefers light mode")
    Embed-->>App: new_embedding
    App->>VDB: [DB] overwrite id=0 with new text + embedding

    Note over App,LLM: READ — "what display settings do I have?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding
    App->>VDB: [DB] search(query_embedding, user_id=alice, top_k=5)
    VDB-->>App: "Prefers light mode" 0.79, ...
```
