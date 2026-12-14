# M365 HLD Agent Platform v2.1

Ask plain-English questions about your High-Level Design (HLD) documents. The platform combines a **local searchable document library** with your **Microsoft 365 Copilot Studio agent** and shows answers with their sources.

**Only required setting:** `M365_DIRECT_LINE_SECRET`

| Read this | If you are |
|-----------|------------|
| [`docs/README_BUSINESS.md`](docs/README_BUSINESS.md) | A business stakeholder |
| [`docs/how-it-works-simulator.html`](docs/how-it-works-simulator.html) | Anyone: open in a browser for the step-by-step simulator |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Deploying to a server / cloud |

## The flow

**Ask:** browser → `POST /api/chat` → agent-configured check → local BM25 search (top 8) → top 5 excerpts added to the prompt → Copilot agent via Direct Line → sources extracted + audit log → answer, sources, local hits and latency back to the browser.

**Upload:** browser → type/size/name validation → saved → duplicate check (SHA-256) → text extracted (PDF, DOCX, MD, TXT) → version/system/component read from file name → section-aware chunks → stored → search index rebuilt.

## Run it

```bash
# Docker (recommended)
cp .env.example .env            # set M365_DIRECT_LINE_SECRET (and API_KEY for production)
docker compose up -d --build    # http://localhost:8000

# or plain Python 3.12
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env
python run.py
```

Run the tests: `pytest -q` (no Microsoft account needed; the agent is faked).

## API

| Endpoint | Description |
|----------|-------------|
| `POST /api/chat` | Ask the agent (optionally with local context) |
| `GET  /api/search?q=` | Local BM25 search (`system`, `component` filters) |
| `GET  /api/documents` | Document registry |
| `POST /api/documents/upload` | Upload + index (`version`, `system`, `component`, `title` optional) |
| `DELETE /api/documents/{doc_id}` | Delete document and its sections |
| `POST /api/documents/reindex` | Rebuild the search index |
| `GET  /api/stats` | Counts and filter values |
| `GET  /api/health` | Health + agent status (always public) |

If `API_KEY` is set, send `X-API-Key: <key>` on every call except `/api/health` (the web UI asks once and remembers it for the browser session).

## Layout

```
backend/app/   api/ (routes)  core/ (config, security)  db/  models/  services/ (chat, agent, documents, chunker, extractor)
frontend/      static chat UI + upload/document panel
tests/         pytest suite      Dockerfile / docker-compose.yml     docs/
```

## Good to know

- Run **one worker**: the search index is held in memory.
- Search is keyword-based (BM25). The `embedding` column exists but dense search is not active yet.
- Answer quality depends on your Copilot agent's SharePoint grounding.
- Name files like `Ordering_Service_HLD_v2.1.docx` so version/component/system are detected.
