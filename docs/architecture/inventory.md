---
title: Repository inventory
scope: Tracked repository areas and their purpose, implementation language, and size
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 02-entry-points.md
  - 04-components.md
  - 05-containers.md
---

| Area | Purpose | Language / format | Size |
|---|---|---|---:|
| Repository configuration | Python dependency, test, lint, editor, and development-container settings | TOML, INI, JSON, Python | 12 tracked files |
| Infrastructure | Container images, local service orchestration, shell helpers, Vault setup, and infrastructure tests | YAML, Dockerfile, shell, Python, JSON | 17 files; 1,064 text lines |
| Jobs | Callable market-data and reporting jobs | Python | 9 files; 39 lines |
| Libraries | Market-data, AI, finance, document, home-automation, and utility modules | Python, JSON | 43 files; 2,153 lines |
| Runtime | Dynamic import hook, command-line runner, and runtime tests | Python | 8 files; 773 lines |
| Examples | Interactive Brokers, CrewAI, and container examples | Python | 5 files; 1,894 lines |
| Reference data | Central-bank rates, equity/crypto market lists, and related reference inputs | JSON | 42 files; 1,156 lines |
| Service modules | Account/service registry and secret-related functions | Python, JSON, Markdown | 3 files; 59 lines |
| Other source utilities | ECB demo in a legacy-named module, codebase publisher, template, and utility package roots | Python | 6 files; 327 lines |
| All tracked files | Complete tracked tree at the recorded commit; includes one unpopulated gitlink | Mixed | 147 files |

Counts and line totals exclude binary content. Python package `__init__` files are counted in their containing area. The repository also has ignored or untracked runtime state; it is not part of this inventory.

The repository README describes an Airflow-oriented system. The checked-out repository contains an Airflow Compose configuration and a gitlink named `airflow_dags`, but that gitlink's content is not populated in this checkout; the DAG implementation is therefore not inventoried here. The README's service and runtime descriptions are claims, not evidence of implementations in this tree.

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R001 | Git commit metadata | n/a | `HEAD` | Source commit SHA used for this inventory |
| R002 | `git ls-files` at R001 | n/a | tracked-file enumeration | Tracked paths and the unpopulated `airflow_dags` gitlink |
| R003 | `pyproject.toml` | 1-30 | project metadata and dependency groups | Python project metadata and declared runtime/development dependencies |
| R004 | `micap_infra/environment_services/docker-compose.yaml` | 1-30 | Compose header and common configuration | Airflow-oriented local service configuration is present |
| R005 | `README.md` | 1-50 | System Overview | README system and infrastructure assertions, which must be checked against implementation |
