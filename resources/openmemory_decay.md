# OpenMemory — Time-Decay Engine

Two-loop memory lifecycle: a background job probabilistically degrades salience and compresses/fingerprints cold embeddings; query hits reverse the process by boosting salience and restoring full-resolution vectors. Closest analogue to human memory consolidation among these frameworks.

```mermaid
sequenceDiagram
    participant Timer as Background Timer
    participant Decay as Decay Engine
    participant DB as SQLite
    participant Vec as Vector Store

    Note over Timer,Vec: BACKGROUND DECAY (runs every ~60s, samples 3% of memories)

    Timer->>Decay: apply_decay() triggered
    Decay->>Decay: skip if active_q > 0 (queries in flight)
    Decay->>DB: SELECT memories WHERE segment=X (random 3% batch)
    DB-->>Decay: rows with salience, last_seen_at, coactivations

    loop for each memory in batch
        Decay->>Decay: pick_tier()<br/>  hot  → λ=0.005  (recent + coactivations>5 or salience>0.7)<br/>  warm → λ=0.02   (recent OR salience>0.4)<br/>  cold → λ=0.05   (everything else)
        Decay->>Decay: sal_eff = salience × (1 + ln(1+coactivations))<br/>f = exp(−λ × dt_days / (sal_eff + 0.1))<br/>new_sal = sal_eff × f

        alt f < 0.7  →  compress
            Decay->>Vec: getVector(id, sector)
            Vec-->>Decay: embedding [1536 dims]
            Decay->>Decay: avg-pool to floor(1536 × f) dims  (min 64)<br/>truncate summary text proportionally
            Decay->>Vec: storeVector(id, compressed [~1000 dims])
        end

        alt f < 0.25  →  fingerprint (memory nearly dead)
            Decay->>Decay: replace embedding with 32-dim keyword hash<br/>replace summary with top-3 keywords only
            Decay->>Vec: storeVector(id, fingerprint [32 dims])
            Decay->>DB: UPDATE summary = "dark mode prefer"
        end

        Decay->>DB: UPDATE salience=new_sal, updated_at=now
    end

    Note over Timer,Vec: QUERY-TIME REINFORCEMENT (on every retrieval hit)

    participant App
    App->>Decay: on_query_hit(mem_id, sector, reembed_fn)
    Decay->>Vec: getVector(mem_id, sector)
    Vec-->>Decay: current embedding

    alt vector ≤ 64 dims  →  resurrect
        Decay->>App: reembed_fn(summary or content)
        App-->>Decay: full embedding [1536 dims]
        Decay->>Vec: storeVector(id, full [1536 dims])
        Note over Decay,Vec: Compressed/dead memory restored to full resolution
    end

    Decay->>DB: UPDATE salience = min(1.0, salience + 0.5)<br/>UPDATE last_seen_at = now
```