# BumBI architecture

![BumBI architecture](bumbi-architecture.svg)

Status as of December 2026. Component names are generalized. **Shipped** means running in production. **Planned** means designed, and in some cases coded, but not deployed.

## 1. Authoring and governance

- **AI Builder.** A person describes a dashboard in plain language. A Claude-based agent reads the semantic layer, then writes the SQL and charts and checks each chart before it lands on the canvas. The semantic layer holds KPI definitions, table notes and validated "golden" queries. Results are labelled as validated definitions or inferred. **Shipped.**
- **Analysts with an AI coding assistant.** Analysts build packages in their own editor through a spec-driven workflow with explicit approval stops: spec and mockup, plan, each dataset, final preview, and pre-review. **Shipped.**
- **Dashboard packages in Git.** Each package holds a manifest, a layout spec and one read-only SQL file per query. Datasets declare their mode, storage format and a required fallback. One shared validator runs in authoring, in CI and in the platform. **Shipped.**
- **Pull-request review.** Schema and policy checks, query cost measured on the warehouse, and an LLM review. Eligible dashboard changes can be approved and merged automatically; protected areas always need a person. **Shipped.**
- **Catalog sync.** Every 2 minutes the service reads the merged packages, validates them, registers new versions and queues one refresh or first build. **Shipped.**

## 2. Query serving: live, snapshot and hybrid

| Mode | How it answers | Status |
|---|---|---|
| Live | The element's SQL runs on the warehouse per request. Filters are bound as parameters around the saved SQL; grain, breakdowns and measures are compiled by the platform. | Shipped |
| Snapshot | The dataset query runs once per refresh into Parquet. DuckDB answers every bound element on the server. | Shipped |
| Hybrid | A dashboard mixes snapshot-bound and live elements. A dataset with fallback `live` answers live while it is unavailable. | Shipped (a pattern, not a separate mode) |

**Live path:**

- **Request gate:** a gate in front of the warehouse.
- **Per-answer memory budget:** answers above it are refused, never truncated.
- **Shared execution:** identical statements wait on one running statement, and compatible charts in a tab share one statement.
- **Result cache:** keyed by data freshness, so a new day, refresh or version changes the key.

**Snapshot path:**

- DuckDB runs in a child process, never inside the API process.
- Default limits: 256 MB memory, 2 threads, 30 seconds per answer, 8 concurrent answers, 500,000 rows per answer (refused, never cut).
- The process is recycled above 512 MB resident memory. **Shipped.**

**Fallback rule:**

- It covers availability only: not built yet, expired, engine busy or off.
- A built dataset never sends a query back to the warehouse because of what was asked.

## 3. Refresh and storage pipeline

1. **Trigger.** A scheduled slot, the first build after a merge, a manual refresh by an editor, or the day rollover.
2. **Refresh lane.** One job at a time, and one build in flight per dashboard.
3. **Free-space check.** A build starts only if there is 1.25 times its last size free.
4. **Build.** Each dataset query runs once, as written, under the published identity. A server-side cursor writes one typed Parquet file (50,000-row groups, zstd, exact decimals). Smallest dataset first; finished files are kept so a restarted build resumes.
5. **Publish.** One atomic pointer switch for the whole set. A failed build publishes nothing, and the last good version stays. Current and previous versions are kept.
6. **Expiry.** A query that reads the clock expires at the UTC day change and is rebuilt once.

Default views are warmed at fixed times each day for dashboards that still run live.

## 4. Data access

- The platform reads a replica of production data on a separate warehouse cluster, so BI load stays off production compute.
- **Two service identities:**
  - The **governed** identity is limited to an approved table set, the same set the company's AI data agent uses.
  - The **explorer** identity covers the full analytics scope.
  - The viewer's group decides which identity runs the query. Published dashboards run under the identity they were published with.
- Every statement is tagged with trigger, dashboard and chart, so warehouse load can be attributed and audited.

## 5. Deployment

| Piece | Status |
|---|---|
| Single production service running every role (API, query serving, refresh, review) | Shipped |
| Scheduler container (refresh slots, publish sync, notifications) | Shipped |
| DuckDB as a memory-capped child process | Shipped |
| Separate API, refresh-worker and query-worker deployments | **Planned.** The code defines the roles and a database job queue with retries; production runs one process today. |
| Optional shared result cache across instances | Built; production use not confirmed |

## 6. How it was verified

| Check | Result | Environment |
|---|---|---|
| Engine parity against live | 217,750 values from 42 views and 472 element answers, 0 differences (worst relative difference 7.7e-13) | Local |
| Interaction latency, side-by-side browser test | One filter change: 124.5 s live, 0.43 s on the engine, 0 warehouse queries | Local |
| Engine vs warehouse benchmark | 13 viewer-style queries on an 8.4M-row aggregated table: median 12.7 s on the warehouse vs 46 ms on DuckDB | Local |
| Deployment verification | Each production start runs a tagged marker statement, so deployments can be confirmed from warehouse logs | Production |

The engine shipped to production on 2026-12-16, after these checks. Production timings are not published here because they came from manual browser QA, not from stored monitoring data.
