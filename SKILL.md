---
name: rag-memory
description: >
  End-to-end RAG Memory System operations. USE FOR: ingest documents, ingest text,
  upload file, add knowledge, store facts, query facts, ask question, search memory,
  hybrid retrieval, BM25, vector search, erase user, GDPR delete, right to forget,
  manage memory, list facts, list policies, add policy, add preference, store episode,
  replay trace, inspect context, sweep expired, promote memory, tenant management,
  user memory, memory inspector, memory context, scope context. Backed by the
  rag-memory-system FastAPI service (default: http://localhost:8001).
  DO NOT USE FOR: general LLM chat, Azure deployments, unrelated APIs.
license: MIT
metadata:
  author: Anish Kumar
  version: "1.0.0"
  service_base_url: "http://localhost:8001"
  repo: "https://github.com/Anish0637/rag-memory-system"
---

# RAG Memory System Skill

This skill operates the **RAG Memory System** — a production-grade retrieval-augmented
generation service with 5 typed memory stores (policy, preference, fact, episodic, trace).

Architecture reference: `~/rag-memory-system/docs/rag_flow.png`

---

## Pre-Execution Requirements

> **MANDATORY before any workflow step:**
> 1. Confirm the service is reachable: `GET /health` → `{"status":"ok"}`
> 2. If unreachable, instruct: `cd ~/rag-memory-system && uvicorn api.server:app --port 8001 --reload`
> 3. Identify `tenant_id` and `user_id` from context. Default: `tenant_id="default"`, `user_id="anonymous"`
> 4. Load the matching sub-skill document before executing any workflow-specific steps.

---

## Sub-Skills

> **MANDATORY: Read the sub-skill document before executing its workflow.**

| Sub-Skill | When to Use | File |
|-----------|-------------|------|
| **ingest** | Add documents/text/files to knowledge base, chunk, embed, store | [ingest.md](sub-skills/ingest.md) |
| **retrieval** | Query facts, ask questions, hybrid search, inspect retrieved context | [retrieval.md](sub-skills/retrieval.md) |
| **gdpr** | Erase user data, right-to-forget, audit deletion, scope cleanup | [gdpr.md](sub-skills/gdpr.md) |

---

## API Reference

Base URL: `http://localhost:8001`

### Health
| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/health` | Service liveness check |

### RAG
| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/api/rag/ingest/text` | Ingest raw text |
| `POST` | `/api/rag/ingest/file` | Upload file (.txt/.pdf/.md) |
| `POST` | `/api/rag/query` | RAG query → answer |
| `GET`  | `/api/rag/facts` | List stored facts |
| `GET`  | `/api/rag/trace/{run_id}` | Replay trace |

### Memory
| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/api/memory/policy` | Upsert tenant policy |
| `GET`  | `/api/memory/policy/{tenant_id}` | List policies |
| `POST` | `/api/memory/preference` | Upsert user preference |
| `GET`  | `/api/memory/preference/{tenant_id}/{user_id}` | List preferences |
| `POST` | `/api/memory/episode` | Store episodic memory |
| `GET`  | `/api/memory/episodes/{tenant_id}` | List episodes |
| `GET`  | `/api/memory/context/{tenant_id}/{user_id}` | Inspect prompt context |
| `POST` | `/api/memory/promote` | Manually promote memory |
| `DELETE` | `/api/memory/erase` | GDPR erasure |
| `POST` | `/api/memory/sweep` | Retention sweep |

---

## Intent Routing

| User says | Route to |
|-----------|----------|
| "ingest", "upload", "add document", "store", "index" | [ingest.md](sub-skills/ingest.md) |
| "ask", "query", "search", "what is", "find", "retrieve" | [retrieval.md](sub-skills/retrieval.md) |
| "erase", "delete", "forget", "GDPR", "right to forget", "remove user" | [gdpr.md](sub-skills/gdpr.md) |
| "add policy", "add preference", "set rule" | [retrieval.md](sub-skills/retrieval.md) → Memory Management section |
| "show memory", "inspect context", "what does the model know" | [retrieval.md](sub-skills/retrieval.md) → Context Inspection section |
| "trace", "replay", "audit log" | [retrieval.md](sub-skills/retrieval.md) → Trace Replay section |

---

## Error Handling (Global)

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `Connection refused :8001` | Server not running | `cd ~/rag-memory-system && uvicorn api.server:app --port 8001 --reload` |
| `422 Unprocessable Entity` | Missing required field | Check request body against API Reference above |
| `500` with `"No module named"` | Venv not active | `source ~/rag-memory-system/.venv/bin/activate` |
| Empty facts returned | Nothing ingested for this tenant | Run ingest workflow first |
| Answer ignores documents | Query embedding very different from chunk embeddings | Try more specific query terms matching ingested text |
