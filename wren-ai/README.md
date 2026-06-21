# Wren AI — self-hosted GenBI / text-to-SQL

[Wren AI](https://github.com/Canner/WrenAI) is an open-source GenBI / text-to-SQL
agent. This directory is a self-contained Docker deployment that lets you ask
questions in plain English and get back SQL, a results table, and charts —
running against a **Postgres** database you connect at onboarding.

It runs as its own container stack and connects to your database read-only.

## What's in here

| File | Purpose |
|------|---------|
| `docker-compose.yaml` | The 6-service Wren AI stack (engine, ibis-server, ai-service, qdrant, ui, bootstrap). |
| `.env.example` | Pinned image versions + vendor API keys. Copy to `.env`. |
| `config.yaml` | LLM/embedder wiring — **Anthropic Claude** for generation, **OpenAI** for embeddings. |
| `.gitignore` | Keeps `.env` and the local `data/` volume out of git. |

## Prerequisites

- Docker + Docker Compose v2 (`docker compose`, not the legacy `docker-compose`).
- An **Anthropic API key** (generation) — https://console.anthropic.com
- An **OpenAI API key** (embeddings only — Anthropic has no embeddings API).
- Postgres connection details for the database you want to query.

## Quick start

```bash
cd wren-ai
cp .env.example .env
# edit .env and set ANTHROPIC_API_KEY and OPENAI_API_KEY
docker compose up -d
```

Then open <http://localhost:3000> and complete onboarding, choosing **PostgreSQL**
as the data source. For hosted Postgres such as Neon, enable **SSL / require**.

To watch startup / debug: `docker compose logs -f wren-ai-service wren-ui`.
To stop: `docker compose down` (add `-v` to also wipe the indexed schema/volumes).

## Which Claude model

`config.yaml` defaults generation to **`anthropic/claude-sonnet-4-6`** — a strong,
cost-effective choice for text-to-SQL. Two alternates are pre-defined:

- `anthropic/claude-opus-4-8` — most capable reasoning (alias `opus`).
- `anthropic/claude-haiku-4-5-20251001` — lowest cost / fastest (alias `haiku`).

To switch, set the `model:` on the `default` alias in `config.yaml` (keep the
alias named `default` — the pipelines reference `litellm_llm.default`), then
`docker compose restart wren-ai-service`.

## Upgrading

Bump the `*_VERSION` values in `.env` to a newer upstream
[release](https://github.com/Canner/WrenAI/releases), then
`docker compose pull && docker compose up -d`.
