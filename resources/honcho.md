# Honcho — Write/Read Pipeline (Dreamer)

Observation-based architecture: raw messages are stored immediately; a background "dream cycle" runs two specialist LLM agents (deduction + induction) that synthesise new observations from conversation history. Optional surprisal sampling pre-filters which observations are worth reasoning about.

```mermaid
sequenceDiagram
    participant App
    participant DB as Postgres (messages + observations)
    participant LLM as LLM (specialist)

    Note over App,LLM: WRITE — user says "I switched from dark mode to light mode"

    App->>DB: [DB] INSERT message (role=user, content=..., session_id)
    Note over App,DB: No embedding, no LLM call — message stored verbatim

    Note over App,LLM: DREAM CYCLE (background, triggered after N messages)

    alt Surprisal sampling enabled
        LLM->>DB: [DB] fetch recent observations
        Note over LLM: [LLM DECIDES] score each observation by geometric surprisal<br/>(how unexpected is this given prior beliefs?)
        LLM-->>LLM: high-surprisal obs → exploration_hints for specialists
    end

    Note over LLM: DEDUCTION SPECIALIST

    LLM->>DB: [DB] get_recent_observations(observer, observed)
    LLM->>DB: [DB] search_messages(query, session_id)
    Note over LLM: [LLM DECIDES] what logical implications follow?<br/>Subject is always {observed} = "Alice" (passed as param)<br/>finds contradiction → creates "Alice switched from dark to light mode"
    LLM->>DB: [DB] create_observations_deductive([new facts])
    LLM->>DB: [DB] delete_observations([outdated contradicted obs])

    Note over LLM: INDUCTION SPECIALIST

    LLM->>DB: [DB] get_recent_observations(observer, observed)
    LLM->>DB: [DB] search_messages(query, session_id)
    Note over LLM: [LLM DECIDES] what patterns emerge?<br/>creates "Alice consistently updates her tools after trying new features"
    LLM->>DB: [DB] create_observations_inductive([new patterns])

    Note over App,LLM: READ — "my eyes are tired, should I change my display theme?"

    App->>DB: [DB] get_observations(observer=assistant, observed=alice, limit=N)
    DB-->>App: observations ranked by recency
    App->>DB: [DB] search_messages(query, session_id)
    DB-->>App: relevant conversation turns
    Note over App: Inject observations + messages into LLM context<br/>No vector search — retrieval is recency + keyword
```
