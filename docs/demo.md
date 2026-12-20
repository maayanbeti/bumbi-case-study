# BumBI product demo

**Video:** BumBI product walkthrough, about 3 minutes (1920 x 1080).

<!-- VIDEO LINK: add the hosted link here after the publishing decision. The file itself is not stored in this repository. -->
**Link:** to be added.

The video is a walkthrough of how to use BumBI, recorded on the live product. Times below are approximate (within about 6 seconds).

## 1. Build a dashboard with the AI Builder (0:00 to 1:00)

| Time | What you see |
|---|---|
| 0:00 | Title card: "The AI-Native BI Platform. Build. Trust. Empower." |
| 0:06 | Home page: "Build with AI" prompt, recently viewed dashboards, business folders |
| 0:12 | AI Builder, **Discover**: the tables the viewer's governed identity may read, with column notes and a data preview |
| 0:24 | **Available KPIs**: verified KPI definitions with their SQL and the source they are documented in |
| 0:30 | A plain-language request for a daily performance dashboard, sent to the AI Builder |
| 0:36 | The dashboard appears: KPI cards and line charts, with the agent's explanation of every definition and assumption it used |
| 0:48 | Filters and grain added to the dashboard |
| 0:54 | Save as a draft in a personal workspace |
| 1:00 | Editing a chart in the inspector: line to bar |

## 2. From draft to production (1:12 to 1:54)

| Time | What you see |
|---|---|
| 1:12 | **Publish** opens a pull request in the dashboard repository; the live version is unchanged until it is merged |
| 1:18 | The dashboard shows "publishing pending" with a link to the pull request |
| 1:24 | The pull request, created by the platform |
| 1:30 | The automated reviewer's thread in chat: checks, query performance, decision |
| 1:42 | The review report: per-query execution time, rows and data scanned, findings, then approve and merge |
| 1:48 | Back in BumBI: waiting for the server to sync the merged version |

## 3. Build with an AI coding assistant (1:54 to 2:24)

| Time | What you see |
|---|---|
| 1:54 | Title card: "Build with Claude Code. Dashboards as code, in VS Code." |
| 2:00 | An editor session building and testing a dashboard package |
| 2:12 | Analysts' merged pull requests, each reviewed automatically |
| 2:18 | A review report with measured query cost and recommendations |

## 4. Trust and self-service (2:24 to 2:59)

| Time | What you see |
|---|---|
| 2:24 | A published dashboard with its approval status and refresh information |
| 2:30 | **View SQL**: read-only lineage of every query behind the page, labelled by origin (validated, inferred, exploratory) |
| 2:36 | **Version history**: compare, preview and restore versions |
| 2:42 | **Alerts**: describe an alert in plain words or set metric, condition, threshold and the chat destination |
| 2:54 | Closing card: "Build with AI. Trust your data. Work independently." |

See [the architecture](architecture.md) for how the pieces shown here fit together.
