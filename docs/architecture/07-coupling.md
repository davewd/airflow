---
title: Language coupling
scope: Evidence of Python-specific behavior and language-neutral interfaces in the current system
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 01-overview.md
  - 04-components.md
  - 05-containers.md
  - 06-config.md
  - 08-gaps.md
---

| Boundary | Python-specific evidence | Language-neutral evidence | Current characterization |
|---|---|---|---|
| Job dispatch | Python CLI, module import, and a call to the selected module's entry function with parsed arguments. The checked-in jobs are Python modules. [R120] | The wrapper passes string arguments to Docker. [R121] | **Python-specific** at the executed image interface; **INFERRED** generic shell argument transport. |
| Module discovery and code storage | Python's import-hook registry, module specifications and process module registry; retrieved Python source is executed in a module namespace. The publisher stores Python file content under module-like identifiers. [R122] | MongoDB document storage and network connection are **INFERRED** to be language-neutral interfaces. [R122] | **Python-specific** data semantics and execution, despite a general-purpose database. |
| Build and dependencies | Python base images, Poetry, a Python project manifest, and Python-version-constrained dependency groups. [R123] | Docker image build and registry mechanics are **INFERRED** to be container-level interfaces. [R123] | **Python-specific** build and dependency model inside an **INFERRED** language-neutral container format. |
| Orchestration | Docker Compose service declarations, environment variables, volumes, ports, health checks, and shell commands. [R124] | Compose and Docker CLI describe containers and networks rather than application-language modules. [R124] | **INFERRED language-neutral** orchestration, with service commands and images that may themselves be language-specific. |
| External protocols and data | Checked-in clients use Python libraries for HTTP, MongoDB, Vault, and provider interactions. [R125] | HTTP, MongoDB wire protocol, environment variables, and JSON/YAML data formats are **INFERRED** to be not Python-only. [R125] | **INFERRED mixed**: protocols/formats are neutral; checked-in clients and stored job code are Python. |
| Schedules and task contract | No populated DAG source or checked-in language-independent task contract is available. [R126] | **UNKNOWN** whether external DAGs invoke the shell wrapper or define another interface. [R126] | **UNKNOWN** beyond Compose's Airflow services and Git-sync configuration. |

**INFERRED:** the tracked implementation has Python-specific job execution and source semantics, even where its container, database, and network boundaries use general-purpose interfaces. This describes the checked-in system only; no alternative language design is specified here. [R120, R122, R123, R124]

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R120 | `source/micap_runtime/runner.py`; `source/jobs/market_data/ecb/fx_api.py` | 19-80; 1-19 | CLI and job entrypoints | Python module dispatch and checked-in job `main` signature |
| R121 | `micap_infra/environment_runtime/micap_run.sh`; `micap_infra/environment_runtime/Dockerfile` | 1-65; 1-42 | Docker invocation and image command | Argument forwarding and Python runtime entrypoint |
| R122 | `source/micap_runtime/dynamic_import_lib.py`; `source/release_codebase.py` | 88-180; 27-89 | importer and publisher | Python import internals, execution of stored content, and module-content storage |
| R123 | `pyproject.toml`; `micap_infra/environment_runtime/Dockerfile` | 1-46; 1-42 | dependency manifest and image | Python/Poetry dependencies and Python base image |
| R124 | `micap_infra/environment_services/docker-compose.yaml`; `micap_infra/start_all_services.sh` | 49-497; 1-23 | Compose and lifecycle script | Container/service orchestration, networks, mounts, health checks, and commands |
| R125 | `source/lib/market_data/ecb/fx_api.py`; `micap_infra/environment_services/kafka_connect/questdb-sink-btc.json` | 1-18; 1-15 | HTTP client and connector specification | Python HTTP client and language-independent JSON connector configuration |
| R126 | `micap_infra/environment_services/docker-compose.yaml`; Git tree at source commit | 324-341; n/a | Git-sync service and DAG gitlink | External DAG synchronization configuration and absent checked-out DAG content |
