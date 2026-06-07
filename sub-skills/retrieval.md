# Retrieval Sub-Skill

Sub-skill of: [rag-memory/SKILL.md](../SKILL.md)
Handles: querying facts, asking questions, hybrid search, memory inspection,
         policy/preference management, episode storage, trace replay.

---

## Overview

Every query executes a **two-path retrieval + assembly loop**:

```
Query
  ├─ Path A (exact SQL): policies + preferences → injected every turn
  └─ Path B (hybrid):    BM25 (0.6) + cosine (0.4) over fact_memory
                         → top-k=5 facts, top-k=3 episodes
                         → min fused score 0.4 (weak matches dropped)
                         ↓
                    Assembler: policies → prefs → facts → episodes
                    (token budget 6000, ranked by relevance)
                         ↓
                    LLM: gpt-4o, temperature=0.2
                         ↓
                    Response + sources + trace
```

---

## Pre-Checks

1. Confirm service health: `GET /health`
2. Confirm facts exist for the tenant: `GET /api/rag/facts?tenant_id=<tenant>&limit=1`
   - If empty → run ingest workflow first (see [ingest.md](ingest.md))
3. Identify `tenant_id` and `user_id` for proper scope isolation

---

## Workflow A: Ask a Question

**Trigger**: user asks anything about their ingested documents

**Step 1 — Build query request**
```
Required:
  query     : the user's question (natural language)
  tenant_id : scope (default: "default")
  user_id   : personalization scope (default: "anonymous")
Optional:
  run_id    : pass existing run_id to continue a session
  history   : list of prior {role, content} turns (last 6 max)
```

**Step 2 — Call API**
```http
POST /api/rag/query
Content-Type: application/json

{
  "query":     "What are the vehicle requirements for Lyft drivers?",
  "tenant_id": "default",
  "user_id":   "alice",
  "run_id":    null,
  "history":   []
}
```

**Step 3 — Interpret response**
```json
{
  "answer":        "Lyft requires vehicles from 2009 or newer...",
  "sources":       ["lyft_policy.txt"],
  "facts_used":    3,
  "episodes_used": 0,
  "run_id":        "run-a3f9c2",
  "latency_ms":    843,
  "tokens_used":   412,
  "retrieval": {
    "facts": [
      {"fact_id": "...", "content": "...", "score": 0.74, "relevance": "high", "source": "lyft_policy.txt"}
    ]
  }
}
```

Key fields to surface to user:
- `answer` — the response
- `sources` — cite these
- `facts_used` / `episodes_used` — how much memory contributed
- `latency_ms` — performance indicator
- `retrieval.facts[].relevance` — high/standard/low tiers

**Step 4 — Multi-turn conversations**
Maintain `run_id` and pass `history` for follow-up questions:
```json
{
  "query":   "What about insurance during a ride?",
  "run_id":  "run-a3f9c2",
  "history": [
    {"role": "user",      "content": "What are vehicle requirements?"},
    {"role": "assistant", "content": "Lyft requires vehicles from 2009..."}
  ]
}
```

---

## Workflow B: Inspect What the Model Will See

**Trigger**: "what does the model know about this user?", "show memory context", "what's in the prompt?"

**Step 1 — Call context endpoint**
```http
GET /api/memory/context/{tenant_id}/{user_id}
```

**Step 2 — Interpret response**
```json
{
  "policies": {
    "max_response_words": {"max": 150},
    "language_requirement": {"lang": "en"}
  },
  "preferences": {
    "response_format": "json",
    "response_style":  "bullet_points"
  }
}
```

- `policies` → hard rules injected every turn regardless of relevance
- `preferences` → personalisation layer applied to every response
- Neither goes through BM25/cosine — exact SQL match always fires

**Step 3 — Report to user**
Explain what the model is constrained by and personalised with for this specific user + tenant combination.

---

## Workflow C: List Stored Facts

**Trigger**: "show me what's been ingested", "list knowledge base", "what facts exist?"

```http
GET /api/rag/facts?tenant_id=<tenant>&user_id=<user>&limit=50
```

Display as table:
| subject | content (truncated) | status | confidence |
|---------|---------------------|--------|-----------|
| lyft_policy.txt | Lyft drivers must pass... | active | 1.0 |

---

## Workflow D: Manage Policies

**Trigger**: "add a rule", "set a policy", "enforce X for all users of tenant Y"

### Add policy
```http
POST /api/memory/policy
Content-Type: application/json

{
  "tenant_id":    "default",
  "policy_type":  "guardrail",
  "policy_key":   "max_response_words",
  "policy_value": {"max": 150},
  "created_by":   "admin"
}
```

`policy_type` options:
- `guardrail` — hard behavioural constraint ("never discuss competitor pricing")
- `compliance` — regulatory rule ("always include disclaimer")
- `approval` — requires human review before acting

### List policies
```http
GET /api/memory/policy/{tenant_id}
```

**Important**: policies are injected into EVERY prompt for their tenant. Use sparingly — each policy consumes token budget.

---

## Workflow E: Manage Preferences

**Trigger**: "set user preference", "remember this user likes X", "personalise for user"

### Add preference
```http
POST /api/memory/preference
Content-Type: application/json

{
  "tenant_id":  "default",
  "user_id":    "alice",
  "pref_key":   "response_format",
  "pref_value": "bullet_points",
  "source":     "admin_set",
  "confidence": 1.0
}
```

`source` options: `user_stated` | `inferred` | `admin_set`
`confidence`: 0–1.0 (must be ≥ 0.5 to be written via promotion gate)

### List preferences
```http
GET /api/memory/preference/{tenant_id}/{user_id}
```

---

## Workflow F: Store an Episode

**Trigger**: "record this interaction", "save what happened", "log this resolved case"

Episodes are structured summaries of completed tasks — retrieved by similarity in future turns to inform the agent of past resolutions.

```http
POST /api/memory/episode
Content-Type: application/json

{
  "tenant_id":     "default",
  "user_id":       "alice",
  "task_type":     "fare_dispute",
  "title":         "Resolved fare dispute for trip T-9921",
  "summary":       "Driver disputed $12 surge charge. Verified trip logs showed valid surge. Explained surge pricing policy. Driver accepted resolution.",
  "outcome":       "resolved",
  "key_steps":     ["verified trip ID", "checked surge logs", "explained policy", "issued courtesy credit $2"],
  "source_run_id": "run-a3f9c2"
}
```

`outcome` options: `resolved` | `escalated` | `abandoned`

---

## Workflow G: Trace Replay

**Trigger**: "show audit log", "replay this run", "what happened in run X?", "debug this conversation"

```http
GET /api/rag/trace/{run_id}
```

Response contains ordered events:
```json
{
  "run_id": "run-a3f9c2",
  "events": [
    {"event_type": "user_msg",      "payload": {"content": "What are vehicle requirements?"}},
    {"event_type": "rag_retrieval", "payload": {"facts_returned": ["id1","id2"], "retrieval_ms": 12}},
    {"event_type": "model_msg",     "payload": {"content": "Lyft requires..."}, "latency_ms": 843, "token_cost": 412}
  ]
}
```

Event types: `user_msg` | `rag_retrieval` | `model_msg` | `tool_call` | `tool_result` | `promotion`

Use trace replay to:
- Debug why a bad answer was given (check `rag_retrieval.facts_returned`)
- Audit token costs per turn
- Verify retrieval latency

---

## Retrieval Quality Tuning

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| `facts_used: 0` | No chunks scored above 0.4 threshold | Rephrase query to match ingested terminology |
| Answer ignores policy | Policy key mismatch | Check `GET /api/memory/policy/{tenant_id}` |
| Irrelevant facts returned | Low BM25 lexical overlap | Add more specific terms to query |
| Slow retrieval (>500ms) | Large fact table, full scan | Production: migrate to pgvector with HNSW index |
| `relevance: low` facts dominating | Fused score just above 0.4 | Raise `MIN_FUSED_SCORE` in `.env` |

---

## Relevance Tiers

| Tier | Score | Meaning |
|------|-------|---------|
| `high` | ≥ 0.7 | Strongly relevant — high priority in prompt assembly |
| `standard` | ≥ 0.5 | Relevant — included if token budget allows |
| `low` | ≥ 0.4 | Weakly relevant — included last, may be cut |
| (dropped) | < 0.4 | Not included in context at all |
