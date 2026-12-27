---
title: Architecture document index
scope: Reading order and source-commit identity for the architecture record
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - inventory.md
  - 02-entry-points.md
  - 05-containers.md
  - 06-config.md
  - 03-flows.md
  - 04-components.md
  - 01-overview.md
  - 07-coupling.md
  - 08-gaps.md
  - architecture.yaml
---

## Reading order

| Order | Document | Contents |
|---:|---|---|
| 1 | `inventory.md` | Tracked repository areas, languages, and sizes. |
| 2 | `02-entry-points.md` | Triggers, invokers, interfaces, side effects, and complexity. |
| 3 | `05-containers.md` | Images, Compose services, runtime commands, storage, networks, and lifecycle. |
| 4 | `06-config.md` | Environment, config files, secrets by name, defaults, and external services. |
| 5 | `03-flows.md` | Execution sequences and failure/retry behavior. |
| 6 | `04-components.md` | Module responsibilities, interfaces, dependencies, and state. |
| 7 | `01-overview.md` | System purpose, context, and runtime diagrams. |
| 8 | `07-coupling.md` | Evidence of Python-specific and language-neutral boundaries. |
| 9 | `08-gaps.md` | Ranked evidence-backed unknowns, risks, incomplete behavior, and owner questions. |
| 10 | `architecture.yaml` | Machine-readable components, entry points, containers, dependencies, and flows. |

All documents describe source commit `76dc56d7b84dc4cfd8a41db3d08c17b89aae5210`; corrections to document statements do not change that source baseline.

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R141 | Git commit metadata | n/a | source commit | Common baseline SHA recorded by the architecture documents |
