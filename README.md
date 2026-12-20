# BumBI: an AI-native BI platform, from first commit to production in five weeks

**Maayan Batit** · Head of Data, Beach Bum (a Voodoo mobile games studio) · 2026

This repository is a case study only: documentation and a diagram, no company code or data.

**[Watch the 3-minute product demo](docs/demo.md#watch-the-3-minute-product-demo)**: a product walkthrough that shows how users build dashboards with AI and interact with live dashboards.

- [Architecture](docs/architecture.md)
- [Architecture diagram (SVG)](docs/bumbi-architecture.svg)
- [Demo guide](docs/demo.md)

![BumBI architecture](docs/bumbi-architecture.svg)

## The problem

- **Slow, ownerless dashboards.** Analysts maintained dashboards in a commercial BI tool, on top of a cloud data warehouse. Heavy dashboards took minutes to load or filter, and every interaction re-ran large queries against a shared warehouse.
- **No version control or review.** Dashboard logic lived in the BI tool, not in version control, so nothing was reviewed and nothing was reproducible.
- **No reuse of what the team already knew.** The company also wanted an AI-native way to build dashboards that drew on its own KPI definitions and validated queries.

## What BumBI is

BumBI is an internal BI portal with the following properties:

- **Dashboards are code.** Each one is a package in Git: a manifest, a layout spec, and one read-only SQL file per query.
- **Two ways to author.** People build dashboards by asking the AI Builder in plain language, or analysts write packages with an AI coding assistant. Either way, a change becomes a pull request that is validated and reviewed before it goes live.
- **Governed data access.** Viewers see data through governed warehouse identities and folder permissions.

## My role

- **Designed and led.** I designed the product, the dashboard package standard, the data access model, the execution architecture and the release policy. I approved every production release and ran production QA myself.
- **Built with AI coding agents.** I implemented the platform by directing parallel AI coding agents (Claude Code), then reviewing, testing and releasing their work.
- **Built with the team.** A DevOps engineer built the cloud hosting, single sign-on and the deploy pipeline; another added a shared cache. Analysts migrated their own dashboards onto the platform.

| Milestone | Date |
|---|---|
| First commit (the working prototype was built that day) | 2026-11-11 |
| First release to the analytics team | 2026-11-30 |
| Snapshot dataset engine (Parquet + DuckDB) live in production | 2026-12-16, five weeks after the first commit |

## The technical story: live queries to versioned snapshots, without giving up correctness

**The constraint.** Interactive dashboards ran their SQL live on the warehouse for every chart and filter change. I measured this before changing anything: per-statement timings from warehouse logs, a SQL investigation and browser benchmarks. The SQL was heavy but sound, so tuning alone could not get interactions to a few seconds.

**The design.**

- **Snapshot datasets.** A dashboard package can declare snapshot datasets. On each refresh, BumBI runs each dataset query once and writes a typed Parquet file. A failed build publishes nothing, and the previous version stays.
- **DuckDB answers on the server.** DuckDB serves every chart and filter that is bound to a dataset. It runs in a separate child process with hard default limits (256 MB memory, 2 threads, 30 seconds, 500,000 rows), so heavy analytics can never take down the API.
- **Hybrid by element.** A dashboard can mix snapshot-bound charts with live charts.

**Correctness rules I set before building.**

- Every dataset must declare a fallback: either `live`, or a clear message instead of a number.
- A built dataset never goes back to the warehouse because of what a viewer asked.
- Distinct counts stay exact; no approximations.
- A snapshot is served only while its stored SQL hash matches the package's query.
- Answers that are too large are refused, never silently truncated.

**Results** (from local benchmarks: same warehouse and test harness, raw results kept):

| Measurement | Before | After |
|---|---|---|
| One filter change on the largest migrated dashboard, headless browser, cold cache | 124.5 s on live queries | 0.43 s on the snapshot engine, 0 warehouse queries |
| 13 viewer-style queries on an 8.4M-row aggregated table, median | 12.7 s on the warehouse | 46 ms on DuckDB over Parquet |
| Parity of engine answers against live answers (42 views, 472 element answers) | | 217,750 values, 0 differences |

The engine went to production on 2026-12-16. By 2026-12-20, eight dashboards declared 72 snapshot datasets, all with a live fallback.

**Decisions made with data.**

- **Push the date filter down into the queries.** Built and measured at about a 20% gain, then switched off because it risked changing business logic.
- **Default-view cache warm-up.** It made first views fast, but left them hours stale and interactions still slow. So the goal became "fast regardless of cache", which led to snapshots.
- **Isolate heavy work.** After a production out-of-memory incident caused by an unbounded feature, the rule became: heavy computation runs outside the API process, with an explicit memory budget.

## What shipped, and what is planned

- **Shipped:**
  - The AI Builder and agentic editing.
  - Dashboards as code with pull-request publishing and version history.
  - Folder permissions, and governed vs explorer data access chosen by the viewer's group.
  - Scheduled refreshes and self-service alerts to chat.
  - Shared execution of identical live statements.
  - The snapshot engine with live fallback.
- **Planned:** splitting the single production service into separate API, refresh-worker and query-worker deployments. The code already supports these roles; production runs one process today.

More detail in [docs/architecture.md](docs/architecture.md). A walkthrough of the product is described in [docs/demo.md](docs/demo.md).
