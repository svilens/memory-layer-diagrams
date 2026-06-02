# Graphiti — Write/Read Pipeline

Temporal knowledge graph: 3 LLM calls per write (entity extraction → fact extraction → contradiction check). Contradicted edges are kept with `invalid_at` set — full history preserved, filtered at query time.

```mermaid
sequenceDiagram
    participant App
    participant Embed as Embed API
    participant GDB as Graph DB (Neo4j)
    participant LLM

    Note over App,LLM: WRITE — add_episode(source_name="Alice", content="I switched from dark mode to light mode")

    Note over App: Framework creates/reuses EntityNode for source_name="Alice" — no LLM involved
    App->>GDB: [DB] upsert EntityNode(name="Alice") → uuid=e1

    App->>LLM: [LLM CALL] entity extraction from content only
    Note over LLM: [LLM DECIDES] what entities exist in "I switched from dark mode to light mode"?
    LLM-->>App: ["light mode", "dark mode"]

    App->>Embed: [EMBED] embed each entity name
    Embed-->>App: entity embeddings
    App->>GDB: [DB] semantic search → resolve to existing nodes

    App->>LLM: [LLM CALL] edge (fact) extraction
    Note over LLM: [LLM DECIDES] what relationships + valid_at?
    LLM-->>App: e1/Alice PREFERS light mode, valid_at=2026-05-22

    App->>GDB: [DB] get_between_nodes(e1/Alice, dark_mode) → edge x7 found
    App->>Embed: [EMBED] embed new fact
    Embed-->>App: fact_embedding
    App->>GDB: [DB] hybrid semantic search → candidate contradictions

    App->>LLM: [LLM CALL] contradiction check
    Note over LLM: [LLM DECIDES] contradicted_facts=[x7]
    LLM-->>App: x7 contradicts new fact

    App->>GDB: [DB] set x7.invalid_at = now
    App->>GDB: [DB] insert new edge (Alice PREFERS light mode)

    Note over App,LLM: READ — "my eyes are tired, should I change my display theme?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding
    App->>GDB: [DB] vector cosine search (fact_embedding)
    App->>GDB: [DB] BM25 text search
    Note over App: RRF fusion (deterministic)
    App->>GDB: [DB] filter WHERE invalid_at IS NULL
    GDB-->>App: "Alice prefers light mode" (x7 excluded)
```