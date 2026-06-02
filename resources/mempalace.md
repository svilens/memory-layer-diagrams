# MemPalace — Write/Read Pipeline

MCP-native architecture: the LLM itself decides when and where to file memories by calling tools exposed over the Model Context Protocol. Storage is ChromaDB (vector + metadata); the spatial "wing/room/drawer" hierarchy is LLM-navigable taxonomy, not enforced structure.

```mermaid
sequenceDiagram
    participant LLM as LLM (agent)
    participant MCP as MCP Server
    participant Chroma as ChromaDB

    Note over LLM,Chroma: WRITE — LLM decides to store a memory about switching to light mode
    Note over LLM: [LLM DECIDES] what text to file — stored verbatim as written<br/>e.g. "I switched from dark mode to light mode" or "User prefers light mode"<br/>No extraction prompt — content is whatever the LLM chooses to pass

    LLM->>MCP: tool_check_duplicate(content="I switched from dark mode to light mode", threshold=0.9)
    MCP->>Chroma: [EMBED+DB] cosine search — is this already stored?
    Chroma-->>MCP: no duplicate found
    MCP-->>LLM: {"is_duplicate": false}

    Note over LLM: [LLM DECIDES] which wing/room to file under?<br/>e.g. wing="preferences", room="display"

    LLM->>MCP: tool_add_drawer(wing="preferences", room="display", content="...")
    Note over MCP: drawer_id = sha256(wing+room+content)[:24] — deterministic, idempotent
    MCP->>Chroma: [EMBED+DB] upsert(id=drawer_id, document=content, metadata={wing, room, filed_at})
    MCP->>Chroma: [DB] verify inserted ID is readable (detects stale HNSW index)
    Chroma-->>MCP: confirmed
    MCP-->>LLM: {"success": true, "drawer_id": "drawer_preferences_display_a3f7..."}

    Note over LLM,Chroma: READ — "my eyes are tired, should I change my display theme?"

    LLM->>MCP: tool_search(query="display theme preferences", wing="preferences", limit=5)
    Note over MCP: sanitize_query — strips system-prompt injection patterns
    MCP->>Chroma: [EMBED+DB] HNSW ANN search (max_distance=1.5)
    Chroma-->>MCP: [{drawer_id, content, wing, room, distance}, ...]

    alt transient HNSW error (post-bulk-write flush window)
        MCP->>MCP: reset cache, sleep 2s, retry once
        MCP->>Chroma: [EMBED+DB] retry search
    end

    MCP-->>LLM: results with wing/room metadata
    Note over LLM: [LLM DECIDES] traverse graph links?<br/>tool_follow_tunnels(wing, room) for cross-wing associations
    LLM->>MCP: tool_follow_tunnels(wing="preferences", room="display")
    MCP->>Chroma: [DB] fetch tunnel edges → linked rooms
    MCP-->>LLM: related memories from linked wings/rooms
```
