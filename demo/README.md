# Demo — Mem0 vs Graphiti

## Setup

```bash
cp .env.example .env
# add your OPENAI_API_KEY

# Start FalkorDB (required for Graphiti)
docker compose up -d

uv venv
source .venv/bin/activate
uv sync
uv run jupyter notebook demo.ipynb
```

## Stop services

```bash
docker compose down
```
