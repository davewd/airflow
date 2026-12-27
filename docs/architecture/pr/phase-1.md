---
title: Phase 1 pull request description
scope: Repository inventory and entry points
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - ../inventory.md
  - ../02-entry-points.md
---

## Scope

Adds the repository inventory and entry-point catalog for source commit `76dc56d7b84dc4cfd8a41db3d08c17b89aae5210`.

## Key findings

- The tracked tree contains Python jobs, libraries, examples, a Mongo-backed Python runtime, and Compose-managed infrastructure.
- The Airflow DAG path is a gitlink whose content is not populated in this checkout.
- The runtime shell wrapper starts the job image with Docker privileged mode; Compose also exposes host Docker access.
- The inventory includes all tracked entrypoint blocks, scripts, runtime image commands, VS Code tasks, and Compose services.

## Open unknowns

- DAG code and its trigger/task behavior are unavailable through the checked-out gitlink.
- No tracked CI workflow, repository hook, Makefile, or application HTTP route is present.
- Runtime behavior depending on external environment configuration is deferred to the configuration and flow documents.

## Corrections made

- No earlier architecture document existed on this branch. The script labeled as a local Mongo helper was verified to call the ECB FX API instead.
- README assertions are treated as unverified claims until checked against implementation.
