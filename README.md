<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signal-hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/signal-hero-light.svg">
  <img src="assets/signal-hero-light.svg" alt="Akshat Mishra — Software developer and open-source contributor. Python, TypeScript and SQL." width="100%">
</picture>

I build full-stack apps and developer tools with Python and TypeScript. My recent projects cover offline collaboration, distributed tracing, and Git change analysis. In open source, I work on test infrastructure, data tooling, and CLI reliability.

[Merged contributions](#merged-contributions) · [Projects](#from-the-workbench) · [Open pull requests](#open-pull-requests) · [Portfolio](https://akshat-portfolio-woad.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/akshat-mishra-aksh/)

## Merged contributions

**15 merged pull requests across 8 public open-source projects** as of 29 December 2026.

| Project | What shipped | Pull requests |
| :--- | :--- | :--- |
| **pytest-xdist** | Keep surviving workers running when another worker crashes on its last test under `--dist each`. | [#1465](https://github.com/pytest-dev/pytest-xdist/pull/1465) |
| **cv-benchkit** | Validate bounding-box shapes in coordinate converters and metrics. | [#111](https://github.com/udayraj1238/cv-benchkit/pull/111) · [#85](https://github.com/udayraj1238/cv-benchkit/pull/85) |
| **Oribi** | Preserve source labels in Markdown reports, serialize NumPy durations and pandas missing values correctly, and count temporal gaps accurately. | [#341](https://github.com/oribi-oss/Oribi/pull/341) · [#340](https://github.com/oribi-oss/Oribi/pull/340) · [#311](https://github.com/oribi-oss/Oribi/pull/311) · [#245](https://github.com/oribi-oss/Oribi/pull/245) · [#139](https://github.com/oribi-oss/Oribi/pull/139) |
| **SQLFluff** | Add DuckDB `CREATE SECRET` and `DROP SECRET` parsing with regression fixtures. | [#9155](https://github.com/sqlfluff/sqlfluff/pull/9155) |
| **Novela** | Preserve Unicode export and backup filenames and run lint, type checks, tests, and builds in CI. | [#20](https://github.com/akadeepesh/Novela/pull/20) · [#21](https://github.com/akadeepesh/Novela/pull/21) |
| **GmailCleaner** | Add Ruff checks in CI and configure Dependabot for Python, the site, and GitHub Actions. | [#24](https://github.com/akadeepesh/GmailCleaner/pull/24) · [#25](https://github.com/akadeepesh/GmailCleaner/pull/25) |
| **Rowsetta** | Report the installed CLI version with `--version`. | [#4](https://github.com/intesarjawad/rowsetta/pull/4) |
| **Sklearn-genetic-opt** | Clarify cross-validation versus held-out test MAE in the beginner recipe. | [#401](https://github.com/rodrigo-arenas/Sklearn-genetic-opt/pull/401) |

I also added upstream regression coverage for CRLF line endings and quoted multiline CSV cells in Rowsetta. [Accepted commit](https://github.com/intesarjawad/rowsetta/commit/9f7f84605ebac37af62f12c50e36d24b7ddb52a6)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/build-trail-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/build-trail-light.svg">
  <img src="assets/build-trail-light.svg" alt="Build → Test → Contribute" width="100%">
</picture>

## From the workbench

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workbench-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/workbench-light.svg">
  <img src="assets/workbench-light.svg" alt="Animated illustrations of SyncForge reconnecting editors, RepoLens following dependencies, and IncidentLab tracing requests." width="100%">
</picture>

### [SyncForge](https://github.com/LuciferAksh/syncforge)

A collaborative Markdown editor with live cursors, cached offline documents, and concurrent edits that merge on reconnect. The local demo lets you disconnect one tab, edit from both, and see the edits converge.

**TypeScript · React · Yjs · IndexedDB · WebSocket · SQLite**

### [RepoLens](https://github.com/LuciferAksh/repolens)

A CLI and local dashboard that trace Git changes through TypeScript compiler references to the modules and tests they can affect. The demo shows the dependency path from a pricing change to an invoice test.

**TypeScript Compiler API · Node.js · React**

### [IncidentLab](https://github.com/LuciferAksh/incidentlab)

A local distributed-systems lab that injects controlled failures across HTTP services and uses OpenTelemetry traces to investigate them. It also includes an integration with the Django Oscar sandbox to reproduce a database lock and verify recovery.

**Python · FastAPI · React · OpenTelemetry · SQLite**

### More projects

- **AirShift** helps families and community organizers use hourly air-quality forecasts to plan activities around fixed commitments. The deterministic sample makes the planning flow easy to try. [TypeScript project](https://github.com/LuciferAksh/airshift)
- **SkillCheck** compares coding-skill versions on the same task using deterministic checks and reproducible HTML reports. [Evaluation tooling](https://github.com/LuciferAksh/skillcheck)
- **SEVA** is a disaster-relief coordination prototype built for the 2026 Google Solution Challenge with React, FastAPI, Firebase, and Vertex AI. [Project repository](https://github.com/LuciferAksh/seva-platform)
- **Gather** supports event planning, budgets, and collaboration. **LegalLens** explores AI-assisted document review. [Gather](https://github.com/LuciferAksh/Even-Planner) · [LegalLens](https://github.com/LuciferAksh/legallens-ai)

## Open pull requests

| Project | Work under review | Pull requests |
| :--- | :--- | :--- |
| **Rowsetta** | Reject directory inputs before loading the model. | [#19](https://github.com/intesarjawad/rowsetta/pull/19) |
| **Novela** | Preserve whitespace in long chapter diffs, share reader pagination, and test numbering and multilingual word counts. | [#27](https://github.com/akadeepesh/Novela/pull/27) · [#26](https://github.com/akadeepesh/Novela/pull/26) · [#25](https://github.com/akadeepesh/Novela/pull/25) · [#24](https://github.com/akadeepesh/Novela/pull/24) |
| **Stormfork** | Document a relocation dry run, test CLI diagnostics for missing inputs, and report invalid timestamps clearly. | [#14](https://github.com/intesarjawad/stormfork/pull/14) · [#13](https://github.com/intesarjawad/stormfork/pull/13) · [#4](https://github.com/intesarjawad/stormfork/pull/4) |
| **Claude Agent SDK for Python** | Handle malformed parent IDs when loading session history. | [#1511](https://github.com/anthropics/claude-agent-sdk-python/pull/1511) |

[Browse my repositories](https://github.com/LuciferAksh?tab=repositories)
