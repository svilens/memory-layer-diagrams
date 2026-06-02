# Hindsight — Write/Read Pipeline

Store-first architecture: write is immediate (LLM extracts facts, no conflict check). Read runs 4 retrieval lanes in parallel (semantic, BM25, graph links, temporal) fused with RRF, then optionally re-ranked by a pluggable cross-encoder.

```mermaid
sequenceDiagram
    participant App
    participant LLM as LLM (retain)
    participant Embed as Embed API
    participant PG as PostgreSQL+pgvector
    participant Reranker

    Note over App,Reranker: WRITE — "I am now using light mode"

    App->>LLM: [LLM CALL] fact extraction from raw text + context
    Note over LLM: [LLM DECIDES] extract atomic facts<br/>fact_type="assistant" → first-person preserved
    LLM-->>App: [{what: "I am now using light mode", fact_type: "assistant"}]
    Note over App,LLM: (skips LLM if retain_extraction_mode="chunks" — raw text stored verbatim)

    App->>Embed: [EMBED] embed("I am now using light mode")
    Embed-->>App: embedding
    App->>PG: [DB] INSERT memory_units (text, embedding, fact_type, event_date=now)
    App->>PG: [DB] kNN search — top-5 in bank, sim ≥ 0.7
    PG-->>App: m12:"I prefer dark mode" sim=0.84
    App->>PG: [DB] INSERT memory_links (m99→m12, SEMANTIC_LINK 0.84)
    Note over App,PG: No conflict check — m12 still alive at full score

    Note over App,Reranker: READ — "how do I change my theme settings?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding

    par [DB] semantic cosine search
        App->>PG: pgvector ANN — m99(0.87) m12(0.85) m67(0.62)
    and [DB] BM25 full-text search
        App->>PG: tsvector — tokens: [theme, settings, change]
    and [DB] graph link expansion
        App->>PG: BFS from semantic seeds via memory_links (max 2 hops)
    and temporal search
        App->>PG: (skipped — no date markers in query)
    end

    Note over App: RRF fusion (deterministic)
    App->>Reranker: [RERANKER] cross-encoder score each (query, candidate) pair
    Reranker-->>App: re-ordered by joint relevance score
    Note over App: Both m12 + m99 returned — contradicting facts<br/>Caller must instruct LLM to prefer the most recent

    Note over App,Reranker: READ (temporal) — "what display changes did I make last month?"

    App->>Embed: [EMBED] embed(query)
    Embed-->>App: query_embedding

    par [DB] semantic cosine search
        App->>PG: pgvector ANN
    and [DB] BM25 full-text search
        App->>PG: tsvector — tokens: [display, change]
    and [DB] graph link expansion
        App->>PG: BFS from seeds via memory_links
    and [DB] temporal window search
        App->>PG: SELECT WHERE occurred_start >= now-30d AND occurred_end <= now<br/>+ temporal_proximity score (closer to mid-window = higher score)
    end

    Note over App: RRF fusion includes temporal lane results
    App->>Reranker: [RERANKER] cross-encoder re-score
    Reranker-->>App: m99 boosted (event_date=today, in window)<br/>m12 also in window if stored last month
```