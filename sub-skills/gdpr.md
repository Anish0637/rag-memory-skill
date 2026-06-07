# GDPR Sub-Skill

Sub-skill of: [rag-memory/SKILL.md](../SKILL.md)
Handles: user data erasure, right-to-forget, deletion auditing, scope verification,
         retention sweeps, and compliance validation.

---

## Overview

The GDPR erasure operation is **atomic** — a single SQLite transaction cascades
across all 5 memory types simultaneously:

```
DELETE FROM preference_memory WHERE tenant_id=? AND user_id=?
DELETE FROM fact_memory        WHERE tenant_id=? AND user_id=?
DELETE FROM episodic_memory    WHERE tenant_id=? AND user_id=?
DELETE FROM trace_memory       WHERE tenant_id=? AND user_id=?
-- policy_memory is tenant-scoped (not user-scoped), skipped

INSERT INTO deletion_events (tenant_id, user_id, erased_at, ...)
-- audit log entry written as proof of erasure
```

After erasure: the user's data is unrecoverable. The `deletion_events` record
remains as a compliance audit trail (contains no PII, only metadata).

---

## Pre-Checks

Before any erasure:
1. **Confirm service health**: `GET /health`
2. **Verify scope**: confirm `tenant_id` AND `user_id` with the requester — erasure is irreversible
3. **Check what exists**: run Verification step first so the requester knows what will be deleted
4. **Get explicit confirmation**: never erase without a clear "yes, proceed" from the authorised party
5. **Log the request**: note the timestamp, requestor identity, and justification before proceeding

> ⚠️ **IRREVERSIBLE**: There is no undo. Erased embeddings, preferences, episodes, and traces cannot be recovered from the database.

---

## Workflow A: Full User Erasure (Right to Forget)

**Trigger**: "delete all data for user X", "GDPR erasure", "right to forget", "remove user alice"

**Step 1 — Identify scope**
```
Required:
  tenant_id : which tenant the user belongs to
  user_id   : the specific user to erase
```
If either is ambiguous, ask before proceeding.

**Step 2 — Pre-erasure audit (what will be deleted)**
Run all four checks and present a summary:

```http
GET /api/memory/context/{tenant_id}/{user_id}
GET /api/rag/facts?tenant_id={tenant_id}&user_id={user_id}&limit=999
GET /api/memory/preference/{tenant_id}/{user_id}
GET /api/memory/episodes/{tenant_id}
```

Report to requestor:
```
About to erase for user "alice" in tenant "default":
  - Preferences : 3 records
  - Facts/chunks : 47 records
  - Episodes    : 2 records
  - Traces      : 18 events
  - Policies    : NOT erased (tenant-scoped, not user-scoped)
```

**Step 3 — Confirm with requestor**
Explicit confirmation required: "Confirmed — please proceed with erasure."
Do NOT proceed if confirmation is ambiguous.

**Step 4 — Execute erasure**
```http
DELETE /api/memory/erase
Content-Type: application/json

{
  "tenant_id": "default",
  "user_id":   "alice"
}
```

Expected response:
```json
{
  "ok":     true,
  "erased": "alice",
  "tenant": "default"
}
```

**Step 5 — Post-erasure verification**
Run all checks from Step 2 again and confirm all return empty:

```http
GET /api/memory/context/default/alice
→ {"policies": {}, "preferences": {}}   ✓

GET /api/rag/facts?tenant_id=default&user_id=alice
→ {"facts": []}   ✓

GET /api/memory/preference/default/alice
→ {"preferences": []}   ✓
```

**Step 6 — Report completion**
```
GDPR erasure complete for user "alice" (tenant: "default").
Deleted: 3 preferences, 47 facts, 2 episodes, 18 trace events.
Audit record written to deletion_events table.
Timestamp: 2026-06-07T14:32:10Z
```

---

## Workflow B: Verify Deletion Audit Trail

**Trigger**: "prove user was erased", "show deletion log", "compliance audit"

The `deletion_events` table is append-only — records are written at erasure time
and never deleted themselves (required for compliance).

```bash
# Direct SQLite query on the database
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "SELECT * FROM deletion_events WHERE tenant_id='default' ORDER BY erased_at DESC LIMIT 20;"
```

Returns:
```
event_id   | tenant_id | user_id | erased_at           | erased_tables
-----------|-----------|---------|---------------------|-------------------------
a3f9c2...  | default   | alice   | 2026-06-07 14:32:10 | preference,fact,episodic,trace
```

---

## Workflow C: Retention Sweep (Expired Memory)

**Trigger**: "clean up old data", "sweep expired memory", "run retention job", nightly cron

The sweep deletes facts with `expires_at < now()` and marks them as `revoked`.

```http
POST /api/memory/sweep
```

Response:
```json
{
  "swept_facts":    12,
  "swept_episodes": 0,
  "run_at":         "2026-06-07T02:00:00"
}
```

**Production setup** — add to crontab:
```cron
0 2 * * * curl -s -X POST http://localhost:8001/api/memory/sweep >> /var/log/rag-sweep.log 2>&1
```

---

## Workflow D: Partial Erasure (Specific Memory Types)

**Trigger**: "only delete preferences for user X", "remove episodes but keep facts"

The API erases all user data atomically. For partial erasure, use direct SQL:

```bash
# Erase only preferences
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "DELETE FROM preference_memory WHERE tenant_id='default' AND user_id='alice';"

# Erase only facts
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "DELETE FROM fact_memory WHERE tenant_id='default' AND user_id='alice';"

# Erase only episodes
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "DELETE FROM episodic_memory WHERE tenant_id='default' AND user_id='alice';"
```

> ⚠️ Manual SQL bypasses the `deletion_events` audit log. Write a manual audit entry:
```bash
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "INSERT INTO deletion_events (tenant_id, user_id, erased_tables) VALUES ('default','alice','preference');"
```

---

## Workflow E: Tenant-Level Erasure

**Trigger**: "delete all data for tenant X", "offboard customer", "remove entire tenant"

> ⚠️ **EXTREME CAUTION**: This deletes ALL data for ALL users in the tenant.

No API endpoint exists for tenant-level erasure (intentional — prevents accidental bulk delete).
Use direct SQL with explicit confirmation:

```bash
sqlite3 ~/rag-memory-system/data/rag_memory.db << 'EOF'
BEGIN;
DELETE FROM preference_memory WHERE tenant_id='acme-corp';
DELETE FROM fact_memory        WHERE tenant_id='acme-corp';
DELETE FROM episodic_memory    WHERE tenant_id='acme-corp';
DELETE FROM trace_memory       WHERE tenant_id='acme-corp';
DELETE FROM policy_memory      WHERE tenant_id='acme-corp';
INSERT INTO deletion_events (tenant_id, user_id, erased_tables)
  VALUES ('acme-corp', '__ALL_USERS__', 'all');
COMMIT;
EOF
```

Verify:
```bash
sqlite3 ~/rag-memory-system/data/rag_memory.db \
  "SELECT COUNT(*) FROM fact_memory WHERE tenant_id='acme-corp';"
# Should return 0
```

---

## Compliance Reference

| Requirement | Implementation |
|-------------|----------------|
| Right of erasure (Art. 17) | `DELETE /api/memory/erase` — atomic across all tables |
| Erasure within 30 days | Immediate — synchronous API call |
| Audit trail | `deletion_events` table — immutable record |
| Data minimisation | `expires_at` + `POST /api/memory/sweep` |
| Scope isolation | `tenant_id + user_id` enforced at SQL level — no cross-tenant access |
| No re-emergence | SHA-256 dedup ignores re-ingestion of erased content if same hash |

---

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `200 ok:true` but data still present | DB not committed (rare) | Re-run verification; check SQLite WAL mode |
| `422` on erase | Missing `tenant_id` or `user_id` | Both are required — neither can be null |
| `deletion_events` empty after erase | Schema not bootstrapped with latest schema.sql | Re-run `db/schema.sql` |
| Facts still retrievable after erase | Cached connection using stale in-memory state | Restart service |

---

## Production Hardening Checklist

- [ ] Erase endpoint behind authentication (API key or JWT) — never publicly exposed
- [ ] Rate-limit erasure endpoint (1 req/min per tenant)
- [ ] `deletion_events` table replicated to separate audit store (not same DB as operational data)
- [ ] SLA timer: log `requested_at` alongside `erased_at` to prove <30 day compliance
- [ ] Alert on erasure (Slack/PagerDuty) for compliance team awareness
- [ ] Regular retention sweeps scheduled (cron / cloud scheduler)
- [ ] Backup exclusion: ensure erased users are excluded from any DB backups taken after erasure
