# Mem0 — Write/Read Pipeline

**v2.0+ additive architecture:** facts are only ever ADD'd — no UPDATE or DELETE at write time. Contradicting facts coexist in the store. Conflict resolution is delegated to retrieval time: the LLM sees all retrieved facts and the actual query, then reasons about which is current. This is intentional — Mem0's benchmarks show retrieval-time resolution outperforms write-time UPDATE/DELETE on LoCoMo (+20 pts) and LongMemEval (+26 pts).

```mermaid
sequenceDiagram
    participant App
    participant LLM as LLM (extraction)
    participant Embed as Embed API
    participant VDB as Vector DB

    Note over App,VDB: WRITE — "I replaced Python with Rust for my backend services"

    App->>LLM: [LLM CALL] extract facts from message<br/>(single call — ADD only, no conflict check)
    Note over LLM: [LLM DECIDES] what facts to extract
    LLM-->>App: ["User replaced Python with Rust for backend services"]

    Note over App: MD5 hash dedup — skip if exact text already stored
    App->>Embed: [EMBED] embed extracted fact
    Embed-->>App: embedding
    App->>VDB: [DB] INSERT new fact (both facts now coexist)

    Note over App,VDB: READ — "I'm starting a new microservice, any thoughts on the stack?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding
    App->>VDB: [DB] search(query_embedding, user_id=alice, top_k=5)
    VDB-->>App: "User writes backend in Python" 0.349<br/>"User replaced Python with Rust" 0.324

    Note over App: Both facts returned — older Python fact ranks higher<br/>LLM resolves using actual query context
```
