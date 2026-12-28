---
title: System overview
scope: Current purpose, operational context, and principal runtime components
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - inventory.md
  - 02-entry-points.md
  - 03-flows.md
  - 04-components.md
  - 05-containers.md
  - 06-config.md
---

## System

The repository combines Python jobs and libraries with a Docker/Compose harness. The runtime image uses Poetry and starts a CLI runner that imports a selected module and calls its `main` with parsed arguments. When local import resolution does not find a module, a MongoDB-backed Python importer can load and execute stored source. [R115, R117]

Compose declares Airflow and supporting services, including PostgreSQL, Redis, Vault, MongoDB, Kafka, and QuestDB. A publisher can upsert checked-in Python source into MongoDB. The `airflow_dags` gitlink is unpopulated in this checkout, so the scheduled task-to-runner connection is **UNKNOWN**. [R116, R118, R119]

## Context

```mermaid
flowchart LR
    Operator --> epStart["EP-INFRA-START"]
    epStart --> ComposeStack["Compose service stack"]
    Operator --> epRun["EP-SHELL-RUN"]
    epRun --> runtime["CT-RUNTIME"]
    GitRemote["Configured Git remote"] --> gitSync["CT-GITSYNC"]
    gitSync --> DagVolume["Airflow DAG volume"]
    DagVolume -.->|"task-to-wrapper link UNKNOWN"| epRun
```

Compose services, the runtime wrapper, and Git synchronization are separately configured; the dotted edge is not established by the checked-out DAG source. [R116, R119]

## Runtime components

```mermaid
flowchart LR
    epRun["EP-SHELL-RUN"] --> runtime["CT-RUNTIME"]
    runtime --> runner["C-RUNTIME-RUNNER"]
    runner --> localModules["Local Python modules"]
    runner --> importer["C-RUNTIME-IMPORTER"]
    importer --> mongo["CT-MONGODB"]
    publisher["C-PUBLISHER"] --> mongo
    scheduler["CT-AIRFLOW-SCHEDULER"] --> worker["CT-AIRFLOW-WORKER"]
```

The importer is a fallback for modules not found earlier in Python's import search; the publisher writes module content to the same configured collection. The Airflow scheduler/worker relationship is defined by the Compose service configuration, but the DAG-to-wrapper call is **UNKNOWN**. [R117, R118, R116, R119]

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R115 | `micap_infra/environment_runtime/Dockerfile`; `pyproject.toml` | 1-42; 1-46 | runtime image and project manifest | Python base image, Poetry install, project dependencies, and runner command |
| R116 | `micap_infra/environment_services/docker-compose.yaml` | 49-92, 93-220, 221-304, 305-380, 381-497 | Compose services | Airflow, supporting services, health/dependency configuration, and network |
| R117 | `source/micap_runtime/runner.py`; `source/micap_runtime/dynamic_import_lib.py` | 19-80; 1-180 | runner and Mongo importer | CLI dispatch, Python import-hook registration, and execution of stored source |
| R118 | `source/release_codebase.py` | 27-129 | publisher | Source traversal and MongoDB upserts |
| R119 | Git tree at source commit | n/a | `airflow_dags` gitlink | DAG checkout is not populated in this repository tree |
