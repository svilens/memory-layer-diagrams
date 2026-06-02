# OpenMemory — Write/Read Pipeline

Zero-LLM write path: text stored verbatim, classified by regex into 5 memory sectors. Read searches all 5 sector embeddings in parallel, scores candidates with a multi-factor formula (cosine × recency × salience), falls back to waypoint graph traversal on low-confidence queries.

```mermaid
sequenceDiagram
    participant App
    participant Embed as Embed API
    participant DB as SQLite + vectors

    Note over App,DB: WRITE — "I switched from dark mode to light mode"

    App->>DB: [DB] simhash near-dedup check (Hamming ≤ 3)
    DB-->>App: no match → proceed
    Note over App: regex classify (deterministic — no LLM, no embedding)
    Note over App: → primary="semantic", confidence=0.2

    App->>Embed: [EMBED] embed(text, sector="semantic")
    Embed-->>App: vector_semantic
    App->>DB: [DB] INSERT memories + vectors
    App->>DB: [DB] scan all alice memories → cosine_sim(m99, each)
    DB-->>App: m12 sim=0.81 (best match > 0.75 threshold)
    App->>DB: [DB] INSERT waypoints (m99→m12, weight=0.81)
    Note over App,DB: No conflict detection — m12 stays at full salience

    Note over App,DB: READ — "my screen feels harsh, can you suggest a better setup?"

    Note over App: regex classify query → "semantic"
    App->>Embed: [EMBED ×5] embed query for each sector
    Embed-->>App: qe[semantic], qe[episodic], qe[procedural], qe[emotional], qe[reflective]
    App->>DB: [DB ×5] cosine search per sector's vector index
    DB-->>App: candidates {m12, m99, m67}

    Note over App: avg top sim = 0.755 ≥ 0.55 → skip waypoint BFS
    Note over App: multi-vector fusion score per candidate (deterministic)<br/>weights: cosine × sector_weight × recency × salience → sigmoid
    Note over App: m99 wins (recency=0.99) but m12 also returned — contradiction!
```