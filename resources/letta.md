# Letta — Write/Read Pipeline

In-context / out-of-context split: Core Memory blocks live inside the context window (always visible, char-limited); Archival Memory lives outside (vector DB, searched on demand). The LLM is the agent — it decides spontaneously when to update memory as part of every response. A tool call is required on every turn.

```mermaid
sequenceDiagram
    participant User
    participant Agent as LLM Agent
    participant Core as Core Memory (in-context blocks)
    participant Archival as Archival Memory (vector DB)
    participant Recall as Recall Memory (message history DB)

    Note over User,Recall: WRITE — user says "I switched from dark mode to light mode"

    User->>Agent: "I switched from dark mode to light mode"
    Note over Agent: System prompt includes full Core Memory blocks<br/>(always visible — no retrieval needed)
    Note over Agent: [LLM DECIDES] should I update memory? which tool?

    alt Fact updates existing core memory
        Agent->>Core: core_memory_replace(label="human", old="prefers dark mode", new="prefers light mode")
        Note over Core: String replace within char-limited block<br/>Immediate — visible next turn
        Core-->>Agent: "OK updated"
    else Fact is new, core block has space
        Agent->>Core: core_memory_append(label="human", content="prefers light mode")
        Core-->>Agent: "OK appended"
    else Core block full or fact is episodic
        Agent->>Archival: archival_memory_insert(content="User switched to light mode on 2026-05-26")
        Archival->>Archival: [EMBED+DB] embed + store in vector DB
        Archival-->>Agent: "OK stored"
    end

    Agent->>User: send_message("Got it, I'll remember you prefer light mode.")
    Agent->>Recall: [DB] conversation turn persisted automatically

    Note over User,Recall: READ — "my eyes are tired, should I change my display theme?"

    User->>Agent: "my eyes are tired, should I change my display theme?"
    Note over Agent: Core Memory already in context — no retrieval call needed<br/>"human: prefers light mode" visible immediately

    alt Agent needs more episodic/historical context
        Agent->>Archival: archival_memory_search(query="display theme preferences")
        Archival->>Archival: [EMBED+DB] vector search
        Archival-->>Agent: passages with metadata
    end

    alt Agent wants recent conversation history
        Agent->>Recall: conversation_search(query="dark mode light mode", page=0)
        Recall->>Recall: [DB] BM25 keyword search over message history
        Recall-->>Agent: matching turns
    end

    Note over Agent: [LLM DECIDES] sufficient context from Core + optional search<br/>reply informed by "prefers light mode" already in context
    Agent->>User: send_message("You're already on light mode — maybe try reducing brightness?")
```
