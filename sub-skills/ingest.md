# Ingest Sub-Skill

Sub-skill of: [rag-memory/SKILL.md](../SKILL.md)
Handles: adding documents, text, and files to the knowledge base.

---

## Overview

Ingestion is a 4-step pipeline:
```
Input (text/file)
  → LangChain loader (TextLoader / PyPDFLoader)
  → RecursiveCharacterTextSplitter (chunk_size=512, overlap=64)
  → OpenAI text-embedding-3-small (batch embed)
  → SQLite fact_memory (SHA-256 dedup, scoped by tenant + user)
```

Deduplication: identical content (same tenant + user scope) is never stored twice.
Returns: `{file, chunks, stored, deduped, run_id}`

---

## Pre-Checks

Before ingesting, always:
1. Confirm service health: `GET /health`
2. Establish scope — ask user for `tenant_id` if not provided (default: `"default"`)
3. For file ingestion, confirm file exists and is `.txt`, `.pdf`, or `.md`
4. Warn if ingesting sensitive PII — it will be stored in SQLite and retrievable

---

## Workflow A: Ingest Raw Text

**Trigger**: user provides raw text, a paragraph, a policy, or says "store this"

**Step 1 — Gather inputs**
```
Required:
  text        : the text content to ingest
  source_name : label for this document (e.g. "refund_policy", "faq_v2")
  tenant_id   : which tenant to scope to (default: "default")
Optional:
  user_id     : scope to a specific user (omit for tenant-wide knowledge)
```

**Step 2 — Call API**
```http
POST /api/rag/ingest/text
Content-Type: application/json

{
  "text":        "<content>",
  "source_name": "<label>",
  "tenant_id":   "<tenant>",
  "user_id":     "<user_or_omit>"
}
```

**Step 3 — Validate response**
```json
{
  "file":    "source_name",
  "chunks":  8,
  "stored":  7,
  "deduped": 1,
  "run_id":  "run-abc123"
}
```
- `stored + deduped` should equal `chunks`
- If `stored == 0` and `deduped > 0`: content already exists — no action needed
- If `stored == 0` and `deduped == 0`: investigate (possible empty text)

**Step 4 — Confirm to user**
Report: `"Ingested '<source_name>': {chunks} chunks processed, {stored} stored, {deduped} already existed."`

---

## Workflow B: Ingest File Upload

**Trigger**: user provides a file path or uploads a file (.txt / .pdf / .md)

**Step 1 — Validate file**
```bash
# Check file exists and has supported extension
ls -lh <file_path>
```
Supported: `.txt`, `.pdf`, `.md`
Not supported: `.docx`, `.xlsx`, `.html` → tell user to convert first

**Step 2 — Call API (multipart form)**
```http
POST /api/rag/ingest/file
Content-Type: multipart/form-data

file=@<file_path>
tenant_id=<tenant>
user_id=<user_or_omit>
```

CLI equivalent:
```bash
curl -X POST http://localhost:8001/api/rag/ingest/file \
  -F "file=@/path/to/document.pdf" \
  -F "tenant_id=default" \
  -F "user_id=alice"
```

**Step 3 — Validate response** (same as Workflow A Step 3)

**Step 4 — Confirm to user**
Report: `"Uploaded '<filename>': {chunks} chunks, {stored} stored."`

---

## Workflow C: Bulk Ingest Multiple Files

**Trigger**: user says "ingest all files in this folder" or provides multiple files

**Step 1 — List files**
```bash
ls ~/path/to/docs/*.{txt,pdf,md}
```

**Step 2 — Ingest each sequentially**
Loop through each file and call Workflow B.
Track cumulative stats: total_chunks, total_stored, total_deduped.

**Step 3 — Report summary**
```
Ingested 4 files:
  lyft_policy.txt    → 12 chunks, 12 stored
  support_guide.txt  → 9 chunks, 9 stored
  faq.pdf            → 22 chunks, 20 stored (2 deduped)
  notes.md           → 3 chunks, 3 stored
Total: 46 chunks, 44 stored, 2 deduped
```

---

## Workflow D: Ingest with Tenant Isolation

**Trigger**: user wants different knowledge bases for different customers/teams

**Key rule**: `tenant_id` is the primary isolation boundary.
Tenant A's documents are NEVER retrievable by Tenant B — enforced at SQL level.

```json
// Tenant A knowledge
{"text": "...", "source_name": "acme_policy", "tenant_id": "acme-corp"}

// Tenant B knowledge  
{"text": "...", "source_name": "globex_policy", "tenant_id": "globex-inc"}
```

**Verify isolation** after ingesting:
```http
GET /api/rag/facts?tenant_id=acme-corp
GET /api/rag/facts?tenant_id=globex-inc
```
Each should only return their own facts.

---

## Verify Ingestion

After any ingest workflow, optionally verify what was stored:

```http
GET /api/rag/facts?tenant_id=<tenant>&user_id=<user>&limit=20
```

Response shows:
```json
{
  "facts": [
    {
      "fact_id":    "a3f9...",
      "subject":    "lyft_policy.txt",
      "content":    "Lyft drivers must pass an annual background check...",
      "status":     "active",
      "confidence": 1.0,
      "created_at": "2026-06-07T10:23:11"
    }
  ]
}
```

---

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `stored: 0, deduped: 0, chunks: 0` | Text was empty or whitespace only | Check input text |
| `ModuleNotFoundError: pypdf` | Missing dependency | `pip install pypdf` in venv |
| `422` on file upload | Wrong field name | Use `file=` not `document=` in multipart |
| Very high dedup rate | Re-ingesting same source | Normal — dedup is working correctly |
| `chunks > 50` for small file | Overlap causing extra splits | Normal for chunk_size=512 with dense text |

---

## Production Notes

- **Chunk size 512** tokens balances retrieval precision vs context. Reduce to 256 for FAQ-style docs, increase to 1024 for long-form narrative.
- **SHA-256 dedup** includes `tenant_id:user_id:content` in hash — same text is safely stored for different tenants.
- **Embeddings** are OpenAI `text-embedding-3-small` (1536 dims). Stored as JSON in SQLite — swap for pgvector in production at scale.
- **Source name** is stored as `subject` in `fact_memory` and appears in source citations in the UI.
