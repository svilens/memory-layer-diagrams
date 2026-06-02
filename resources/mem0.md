# Mem0 — Write/Read Pipeline

Retrieve-first architecture: existing memories are fetched before writing so the LLM can decide ADD / UPDATE / DELETE in a single call. No conflict graph — contradiction resolution is probabilistic.

```mermaid
sequenceDiagram
    participant App
    participant Embed as Embed API
    participant VDB as Vector DB
    participant LLM

    Note over App,LLM: WRITE — "I switched from dark mode to light mode"

    App->>Embed: [EMBED] embed(new message)
    Embed-->>App: query_embedding
    App->>VDB: [DB] search(query_embedding, user_id=alice, top_k=10)
    VDB-->>App: [m0:"Alice prefers dark mode" 0.91, ...]

    App->>LLM: [LLM CALL] fact extract + conflict decision<br/>(new message + 10 retrieved memories)
    Note over LLM: [LLM DECIDES] ADD / UPDATE / DELETE / NONE per fact
    LLM-->>App: UPDATE id=0 → "Alice prefers light mode"

    App->>Embed: [EMBED] embed("Alice prefers light mode")
    Embed-->>App: new_embedding
    App->>VDB: [DB] overwrite id=0 with new text + embedding

    Note over App,LLM: READ — "what display settings do I have?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding
    App->>VDB: [DB] search(query_embedding, user_id=alice, top_k=5)
    VDB-->>App: "Alice prefers light mode" 0.79, ...
```
