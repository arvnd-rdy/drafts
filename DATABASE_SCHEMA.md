# Database Master Reference

Complete column-level reference for every table: PostgreSQL types, example values, and why each field exists.

All timestamps use `TIMESTAMPTZ` in UTC.

---

## Quick Database Map

| Category | Table Name | Purpose (1-line summary) |
| --- | --- | --- |
| Runtime (2 tables) | `classification_requests` | 1 row per incoming `POST /v1/classify` call (request info, lease lock, loaded PDFs, timing). |
| Runtime (2 tables) | `classification_branch_results` | 1 row per requested taxonomy per request (results, hashes, prompt/LLM audit, reuse). |
| Prompts (1 table) | `prompt_registry` | Versioned prompts, schemas, and eval metrics across Risk, Product, and GAU. |
| Risk Reference (3 tables) | `risk_taxonomy_sync_runs` | Log of every Risk GRC sync execution (`FULL_REFRESH` / `DELTA` / `dry_run` / errors). |
| Risk Reference (3 tables) | `risk_taxonomy_data` | Versioned Risk rows + `RETRIEVAL_DOCUMENT` vectors (`from_version` / `to_version`). |
| Risk Reference (3 tables) | `risk_taxonomy_releases` | 1 row per published Risk version (`version_num`, full-table hash, `is_active`). |
| Product & GAU (3 each) | `product_taxonomy_*` & `gau_taxonomy_*` | Exact same 3-table structure (`*_sync_runs`, `*_data`, `*_releases`) as independent pipelines. |

---

## 1. `classification_requests` (Runtime — Table 1)

**Granularity:** 1 row per incoming `POST /v1/classify` API call.

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `request_id` | `VARCHAR(128)` (PK, NOT NULL) | `"req-100"` | Caller-generated unique ID. Enforces idempotency so network retries never double-run or double-bill. |
| `reginsight_document_id` | `VARCHAR(128)` (NOT NULL) | `"REG-9981"` | Parent URL/document ID from Reg Drafting. Used to fetch chunks and query how many times REG-9981 ran. |
| `requested_taxonomies` | `TEXT[]` (NOT NULL) | `["risk", "product", "gau"]` | List of taxonomies requested in this call. Controls which RAM caches are pinned and which classifiers run. |
| `status` | `VARCHAR(32)` (NOT NULL) | `"PARTIAL_SUCCESS"` | Current state: `IN_PROGRESS`, `COMPLETED`, `PARTIAL_SUCCESS`, `FAILED`, or `LOCK_RELEASED`. |
| `worker_id` | `VARCHAR(128)` (NOT NULL while active) | `"reg-tax-pod-7b9f8-x2k1"` | Kubernetes Pod hostname running this request. Lets engineers jump straight to the right pod's logs. |
| `lease_token` | `UUID` (NULLABLE) | `"e4eaaaf2-d142-11e1-b3e4-080027620cdd"` | Pod-generated secret ownership badge. Every update requires `WHERE lease_token = ...` so stale/frozen pods can't overwrite newer pods. Cleared to `NULL` when done. |
| `lease_expires_at` | `TIMESTAMPTZ` (NULLABLE) | `"2026-12-20T15:51:30Z"` | Safety timer set by Postgres (`NOW() + 90s`, refreshed every ~30s for 30–60s reasoning calls). Unlocks the row if a pod crashes. Cleared to `NULL` when done. |
| `doc_content_hash` | `VARCHAR(128)` (NULLABLE until fetch) | `"sha256:9f8a71c3..."` | Deterministic SHA-256 across all loaded PDFs/chunks. Proves the exact text read in RAM. |
| `embedding_contract_id` | `VARCHAR(64)` (NULLABLE until fetch) | `"reginsight-gem2-1536-v1"` | Agreed embedding recipe label from Data Team. Checked against taxonomy contract before cosine scoring. |
| `total_chunks` | `INT` (NULLABLE until fetch) | `24` | Total chunk count loaded into RAM across all PDFs under this `reginsight_document_id`. |
| `loaded_documents` | `JSONB` (NULLABLE until fetch) | See JSON example below | Exact list of child PDFs/files loaded in memory during this run (exposes missing files or broken OCR). |
| `error_detail` | `JSONB` (NULLABLE) | `{"code":"DOCUMENT_NOT_FOUND","message":"...","retryable":false}` | Captures whole-request failures before taxonomies run (404, 409 still ingesting, 504 timeout). `NULL` otherwise. |
| `latency_ms` | `INT` (NULLABLE until finish) | `45120` | Total request duration in milliseconds for SLA tracking. |
| `created_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-20T15:50:00Z"` | UTC timestamp when request arrived (also used for 90-day archival). |
| `completed_at` | `TIMESTAMPTZ` (NULLABLE until finish) | `"2026-12-20T15:50:45Z"` | UTC timestamp when request finished. |

**`loaded_documents` example:**

```json
[
  {
    "source_doc_id": "DOC-1",
    "file_name": "notice.html",
    "file_hash": "sha256:111",
    "chunk_count": 5
  },
  {
    "source_doc_id": "DOC-2",
    "file_name": "Appendix_A.pdf",
    "file_hash": "sha256:222",
    "chunk_count": 19
  }
]
```

**Optional / Phase-2 pre-prod fields:** `attempt_seq` (`INT`), `caller_identity` (`VARCHAR`), `service_version` (`VARCHAR`), `correlation_id` (`VARCHAR`).

---

## 2. `classification_branch_results` (Runtime — Table 2)

**Granularity:** 1 row per requested taxonomy (`risk`, `product`, `gau`) per `request_id`.

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `request_id` | `VARCHAR(128)` (PK part 1, FK → Table 1) | `"req-100"` | Links this taxonomy result back to its parent request in `classification_requests`. |
| `taxonomy_type` | `VARCHAR(32)` (PK part 2, NOT NULL) | `"risk"` | Pillar name (`"risk"`, `"product"`, `"gau"`). Prevents parallel overwrites and avoids null columns for unrequested pillars. |
| `reginsight_document_id` | `VARCHAR(128)` (NOT NULL) | `"REG-9981"` | Copied here so domain-level reuse queries run on Table 2 in 1 fast lookup without joining Table 1. |
| `status` | `VARCHAR(32)` (NOT NULL) | `"SUCCESS"` | Outcome of this specific pillar (`"SUCCESS"` or `"FAILED"`). Distinguishes valid empty match from an error. |
| `error_detail` | `JSONB` (NULLABLE) | `{"code":"GUARDRAIL_INVALID_RISK_ID","invalid_ids":["L2-999"],"retryable":true}` | Captures branch-specific LLM timeouts, truncation, safety blocks, or caught hallucinated IDs. |
| `doc_content_hash` | `VARCHAR(128)` (NOT NULL) | `"sha256:9f8a71c3..."` | Copied from Table 1; part of the domain-level reuse lookup key. |
| `taxonomy_version_num` | `INT` (NOT NULL) | `2` | Integer `version_num` from `*_taxonomy_releases` loaded in RAM. Lets auditors reconstruct exact taxonomy rows later. |
| `taxonomy_content_hash` | `VARCHAR(128)` (NOT NULL) | `"sha256:BBB..."` | Full-table SHA-256 of active taxonomy rows in RAM; part of the reuse lookup key and tamper-proof audit. |
| `config_hash` | `VARCHAR(128)` (NOT NULL) | `"sha256:7c31f0..."` | SHA-256 of (`embedding_contract_id` + `retrieval_threshold` + `top_k` + prompt hashes + models + temperature + thinking budget). Stops stale reuse when prompts, models, or thresholds change. |
| `input_chunk_ids` | `TEXT[]` or `JSONB` (NOT NULL) | `["c_03", "c_14"]` | Exact chunk IDs hydrated into the LLM prompt (`[]` on 0-candidate short-circuit). Reconstructs exact LLM input without raw-text bloat. |
| `retrieval_candidates` | `JSONB` (NOT NULL) | See JSON example below | All shortlisted candidates sent to the LLM (`[]` on short-circuit). Rejected IDs = `retrieval_candidates` − selected IDs. |
| `taxonomy_result` | `JSONB` (NULLABLE on FAILED) | See JSON example below | Final validated matches returned to Reg Drafting (`[]` for valid 0-match). Official names enriched from RAM. |
| `needs_human_review` | `BOOLEAN` (NOT NULL) | `false` | Compliance flag set when confidence falls below calibrated threshold (for downstream analyst review). |
| `llm_calls` | `JSONB` (NOT NULL) | See JSON example below | Permanent audit trail of every LLM call in this branch (`[]` if reused or short-circuited). Outlives 14–30 day Datadog/Grafana TTLs. |
| `total_tokens` | `INT` (NOT NULL) | `2720` (or `0` on reuse) | Sum of tokens consumed across `llm_calls` during this request. Strictly `0` when reused so billing never double-counts. |
| `reused_from_request_id` | `VARCHAR(128)` (NULLABLE) | `"req-100"` (or `null`) | Points to the original `request_id` when this result was reused (`null` if freshly computed). |
| `created_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-20T15:50:44Z"` | UTC timestamp when this branch result was saved. |

**Optional:** `retrieval_config` (`JSONB`) to store human-readable `{"threshold": 0.65, "top_k": 3}` alongside `config_hash`.

**`retrieval_candidates` example:**

```json
[
  {
    "id": "L2-104",
    "max_score": 0.89,
    "matched_child_ids": ["L4-4012"],
    "matched_chunk_ids": ["c_03", "c_14"]
  }
]
```

**`taxonomy_result` example:**

```json
[
  {
    "risk_id": "L2-104",
    "name": "Intraday Liquidity Risk",
    "confidence_score": 0.93,
    "rationale": "Section 4...",
    "cited_chunk_ids": ["c_03"],
    "source_doc_id": "DOC-2",
    "file_name": "Appendix_A.pdf",
    "page_number": 12
  }
]
```

**`llm_calls` example:**

```json
[
  {
    "step": "risk_decision",
    "model": "gemini-2.5-pro",
    "provider_model_version": "gemini-2.5-pro-001",
    "llm_region": "northamerica-northeast1",
    "prompt_id": "risk_decision",
    "prompt_version": 2,
    "prompt_hash": "sha256:91c...",
    "temperature": 0.0,
    "thinking_budget": "medium",
    "attempt_count": 2,
    "errors": ["429_RATE_LIMIT"],
    "tokens": {
      "input": 2100,
      "output": 620,
      "cached": 1100
    },
    "latency_ms": 28400,
    "finish_reason": "STOP",
    "status": "SUCCESS"
  }
]
```

---

## 3. `prompt_registry` (Shared Prompts — Table 3)

**Granularity:** 1 row per immutable (`prompt_id`, `prompt_version`) across Risk, Product, and GAU.

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `prompt_id` | `VARCHAR(64)` (PK part 1, NOT NULL) | `"risk_decision"` | Identifies the specific LLM step/function using this prompt (supports multiple prompts per taxonomy). |
| `prompt_version` | `INT` (PK part 2, NOT NULL) | `2` | Immutable version number (`1`, `2`, `3`...). Old versions are never overwritten so historical `llm_calls` stay traceable. |
| `taxonomy_type` | `VARCHAR(32)` (NOT NULL) | `"risk"` | `"risk"`, `"product"`, or `"gau"`. Groups active prompts by taxonomy for Pod RAM loading. |
| `system_prompt` | `TEXT` (NOT NULL) | `"You are a senior regulatory risk analyst..."` | Static system instructions passed to Gemini (ideal for provider-side prefix caching). |
| `user_template` | `TEXT` (NOT NULL) | `"EXCERPTS:\n{chunks}\nCANDIDATES:\n{candidates}"` | Dynamic prompt template with placeholders hydrated from RAM at runtime. |
| `output_schema_version` | `VARCHAR(64)` (NOT NULL) | `"risk_decision_v1"` | Names the Pydantic JSON output schema Python expects — prevents activating a prompt incompatible with code. |
| `prompt_hash` | `VARCHAR(128)` (NOT NULL) | `"sha256:91cc..."` | SHA-256 of (`system_prompt` + `user_template` + `output_schema_version`). Logged in `llm_calls`, feeds `config_hash`, and drives Pod RAM refresh. |
| `is_active` | `BOOLEAN` (NOT NULL) | `true` | Only 1 row per `prompt_id` is `true` at a time. FastAPI pods cache `is_active = true` rows in RAM. |
| `eval_status` | `VARCHAR(16)` (NOT NULL) | `"PASSED"` | Golden-dataset evaluation status (`"PENDING"`, `"PASSED"`, `"FAILED"`). Gate before activating. |
| `eval_metrics` | `JSONB` (NULLABLE) | `{"dataset":"golden_v1","evaluated_model":"gemini-2.5-pro","precision":0.91,"recall":0.94}` | Bank MRM proof of accuracy and which model was evaluated against this prompt. |
| `created_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-18T11:00:00Z"` | UTC timestamp when this prompt version was created. |
| `created_by` | `VARCHAR(128)` (NOT NULL) | `"user_id"` | Author who created/uploaded this prompt version. |

**Optional nice-to-haves:** `change_notes` (`TEXT`), `activated_at` (`TIMESTAMPTZ`).

Model choice and temperature live in app config and are logged per-call in `llm_calls`, not here, so one prompt can be tested/used across multiple models without duplicating prompt rows.

---

## 4. Reference & Sync Tables

Shown for Risk. Product and GAU use the exact same 3-table structure.

### 4A. `risk_taxonomy_sync_runs` (Sync Pipeline Execution Log)

**Granularity:** 1 row per sync job run (never mixes row-level edits with `[null]` IDs).

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `run_id` | `UUID` (PK, NOT NULL) | `"81f9e16b-429d-452a-a86e-0aed5200e38c"` | Unique ID for each sync execution. |
| `mode` | `VARCHAR(16)` (NOT NULL) | `"DELTA"` | `"FULL_REFRESH"` (pull all rows) or `"DELTA"` (pull edited since last sync). |
| `is_dry_run` | `BOOLEAN` (NOT NULL) | `false` | Separates safe preview/test runs (`true`) from real production syncs (`false`). |
| `status` | `VARCHAR(32)` (NOT NULL) | `"PUBLISHED"` | Outcome: `RUNNING`, `NO_CHANGES`, `PUBLISHED`, `ABORTED_GUARDRAIL`, or `FAILED`. |
| `failed_stage` | `VARCHAR(32)` (NULLABLE) | `"FETCH_GRC"` | Where a failed run broke (`FETCH_GRC`, `DIFF`, `EMBED`, `PUBLISH`), or `NULL` on success. |
| `old_version_num` | `INT` (NULLABLE) | `1` | Active Risk `version_num` before this sync started (`NULL` on Day 1). |
| `new_version_num` | `INT` (NULLABLE) | `2` | New Risk `version_num` published by this run (`NULL` if `NO_CHANGES` / `FAILED` / dry run). |
| `counts_summary` | `JSONB` (NOT NULL) | See JSON example below | Exact audit summary of source rows fetched, filtered out, unchanged, and modified. |
| `error_message` | `TEXT` (NULLABLE) | `"GRC API request failed: SSLError"` | Exact error text for ops debugging (GRC SSL/timeouts, advisory lock held, safety check aborts). |
| `triggered_by` | `VARCHAR(32)` (NOT NULL) | `"SCHEDULER"` | `"SCHEDULER"` (cron) or `"MANUAL"`. |
| `started_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-20T10:00:00Z"` | UTC start time of the sync job. |
| `finished_at` | `TIMESTAMPTZ` (NULLABLE) | `"2026-12-20T10:00:12Z"` | UTC end time of the sync job. |

**`counts_summary` example:**

```json
{
  "fetched": 819,
  "skipped_ind_n": 25,
  "valid": 794,
  "unchanged": 792,
  "added": 1,
  "updated": 1,
  "deleted": 1
}
```

### 4B. `risk_taxonomy_data` (Versioned Risk Rows & Vectors)

**Granularity:** 1 row per (`risk_lib_id`, version) — old rows are never overwritten or physically deleted.

**Snapshot query for version V:**

```sql
from_version <= V AND (to_version IS NULL OR to_version > V)
```

#### Default Source Columns (From GRC)

| Column | Data Type | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `risk_lib_id` | `NUMERIC` / `VARCHAR(64)` (NOT NULL) | `4012` | Official leaf Risk ID from GRC (can repeat across versions when edited, so no longer PK). |
| `taxonomy_ind` | `CHAR(1)` (NOT NULL) | `'Y'` | Source eligibility flag (`'Y'`/`'N'`). Rows with `'N'` are skipped during sync. |
| `level1_id` / `name` / `description` | `VARCHAR` / `TEXT` | `10`, `"Liquidity Risk"`, `"..."` | Level 1 category fields from GRC. |
| `level2_id` / `name` / `description` | `VARCHAR` / `TEXT` | `104`, `"Intraday Liquidity & Funding Risk"`, `"..."` | Target output level. Every L1–L4 row carries `level2_id` for O(1) roll-up during retrieval. |
| `level3_id` / `name` / `description` | `VARCHAR` / `TEXT` | `401`, `"Intraday Reporting"`, `"..."` | Level 3 sub-category fields from GRC (used in retrieval & L2 scope context). |
| `level4_id` / `name` / `description` | `VARCHAR` / `TEXT` | `4012`, `"Intraday Liquidity Stress Reporting"`, `"..."` | Level 4 leaf fields from GRC (used in retrieval & L2 scope context). |
| `last_edited_date` | `DATE` (NULLABLE) | `"2026-12-18"` | Source edit date provided by GRC (used for DELTA fetch filtering). |

#### Extra Versioning & Embedding Columns (Maintained by Your Team)

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `record_id` | `BIGINT` / `UUID` (PK, NOT NULL) | `"rec-8891"` | Unique Primary Key per row version (required because `risk_lib_id` appears multiple times across edits). |
| `row_hash` | `VARCHAR(128)` (NOT NULL) | `"sha256:44fe..."` | SHA-256 of default L1–L4 text/hierarchy fields. Lets sync detect the exact 1–2 changed rows without re-embedding all rows. |
| `embedded_text` | `TEXT` (NOT NULL) | `"Intraday Liquidity Risk \| Failure to submit..."` | Exact formatted string passed into Gemini Embedding (for debugging low/high similarity scores). |
| `doc_embedding` | `VECTOR(1536)` / `HALFVEC(1536)` / `BYTEA` (NULLABLE if failed) | Binary float vector `[0.012, -0.045, ...]` | Pre-computed `RETRIEVAL_DOCUMENT` vector. Binary/pgvector avoids slow CSV text parsing and saves 2–3× storage. |
| `embedding_contract_id` | `VARCHAR(64)` (NOT NULL) | `"reginsight-gem2-1536-v1"` | Tracks which embedding recipe produced `doc_embedding` (identifies rows needing re-embedding on model upgrades). |
| `embedding_processing_status` | `CHAR(1)` (NOT NULL) | `'Y'` | `'Y'` (embedded) or `'N'` (pending/failed embedding retry). |
| `from_version` | `INT` (NOT NULL) | `2` | Integer version number when this row version became active. |
| `to_version` | `INT` (NULLABLE) | `null` (or `3` when closed) | Integer version number when this row version was superseded or deleted (`null` while active). |
| `change_type` | `VARCHAR(16)` (NOT NULL) | `"UPDATED"` | `"ADDED"` or `"UPDATED"` — shows at a glance why this row version was created. |
| `close_reason` | `VARCHAR(32)` (NULLABLE) | `"SUPERSEDED"` (or `"DELETED"`, `null`) | Clarifies whether a closed row was edited (`SUPERSEDED`) or removed in GRC (`DELETED`). |
| `created_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-20T10:00:11Z"` | Exact UTC time this row version became active. |
| `closed_at` | `TIMESTAMPTZ` (NULLABLE) | `null` (or `"2026-12-25T10:00:08Z"`) | Exact UTC time this row version was closed. |

### 4C. `risk_taxonomy_releases` (Published Version Registry)

**Granularity:** 1 row per published Risk version. Used by FastAPI Pod RAM cache and historical audit lookups.

| Column | Data Type & Key | Example Value | What It Is For & Why We Need It |
| --- | --- | --- | --- |
| `version_num` | `INT` (PK, NOT NULL) | `2` | Monotonic version number (`1`, `2`, `3`...) matching `from_version` / `to_version`. Handles rollbacks and readable logs cleanly. |
| `taxonomy_content_hash` | `VARCHAR(128)` (NOT NULL, Indexed) | `"sha256:BBB..."` | SHA-256 of all sorted active (`risk_lib_id`, `row_hash`) pairs in this version. Used for Pod RAM change checks & audit tamper verification. |
| `embedding_contract_id` | `VARCHAR(64)` (NOT NULL) | `"reginsight-gem2-1536-v1"` | Verified against incoming documents in FastAPI before running cosine scoring. |
| `sync_run_id` | `UUID` (FK → `risk_taxonomy_sync_runs.run_id`, NOT NULL) | `"81f9e16b-429d..."` | Direct link back to the sync execution that produced this version. |
| `is_active` | `BOOLEAN` (NOT NULL) | `true` | Only 1 row is `true` at any time. FastAPI pods load the `is_active = true` version into Shared Pod RAM. |
| `change_summary` | `JSONB` (NOT NULL) | `{"added":1,"updated":1,"deleted":1,"total_active":794}` | Quick audit diff summary & guardrail safety check (aborts publish if unexpected mass deletion occurs). |
| `rollback_of_version` | `INT` (NULLABLE) | `null` (or `1`) | Records if this release was created to revert back to an earlier version's rows. |
| `published_at` | `TIMESTAMPTZ` (NOT NULL) | `"2026-12-20T10:00:11Z"` | Exact UTC timestamp this version was committed and activated. |
| `published_by` | `VARCHAR(128)` (NOT NULL) | `"risk-sync-job"` | Service or user that published this release. |

---

## Product & GAU Reference Tables

Product and GAU maintain the exact same 3 tables independently:

| Taxonomy | Sync runs | Versioned data | Releases |
| --- | --- | --- | --- |
| Product | `product_taxonomy_sync_runs` | `product_taxonomy_data` (replace `risk_lib_id` + Risk L1–L4 with Product's source ID & hierarchy columns) | `product_taxonomy_releases` |
| GAU | `gau_taxonomy_sync_runs` | `gau_taxonomy_data` (replace with GAU's source ID & hierarchy columns) | `gau_taxonomy_releases` |
