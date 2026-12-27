---
title: Configuration
scope: Runtime arguments, environment variables, configuration files, secret names, defaults, precedence, and external dependencies
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 02-entry-points.md
  - 05-containers.md
  - 07-coupling.md
  - 08-gaps.md
---

## Runtime and build configuration

| Name | Defined or consumed by | Default / precedence |
|---|---|---|
| `--jobModule`, `--runDate` | Runner CLI | Both are marked required; their parser defaults do not remove the requirement. [R052] |
| `--logLevel` | Runner CLI and shell wrapper | Runner defaults to `ERROR`; wrapper initializes the value as `ERROR` when omitted. Other unrecognized levels are changed to `ERROR`. [R052, R053] |
| `DOCKER_CONTAINER` | Runtime image and Mongo importer | Image sets it to true; importer uses it to choose `mongodb` rather than `localhost` as Mongo host. [R053, R058] |
| `POETRY_HOME`, `POETRY_VIRTUALENVS_CREATE`, `PATH` | Both Python Dockerfiles | Defined in the images; Poetry virtualenv creation is disabled and the Poetry installation is added to `PATH`. [R053] |
| `PYTHONDONTWRITEBYTECODE`, `PYTHONUNBUFFERED` | Python Dockerfiles; wrapper also sets unbuffered output | Set by image; wrapper passes `PYTHONUNBUFFERED=1` to the job container. [R053] |
| `PYTHONPATH` | Terminal image | Set to the runtime directory in the terminal container; **INFERRED** to enable Python startup discovery of `sitecustomize`. [R053] |
| `AIRFLOW_IMAGE_NAME` | Compose common image | Compose interpolation falls back to `apache/airflow:latest`; the file comment instead claims a versioned default [R065]. |
| `AIRFLOW_UID`, `AIRFLOW_GID`, `AIRFLOW_PROJ_DIR` | Compose volumes/user mapping | The tracked Compose dotenv file defines UID/GID names; Compose also has fallback values. Project directory falls back to the current directory. The Airflow common container environment separately sets `AIRFLOW_UID` to a fixed value, so the container variable and interpolated user mapping can differ. Values are omitted [R054, R056]. |
| `_AIRFLOW_WWW_USER_USERNAME`, `_AIRFLOW_WWW_USER_PASSWORD` | Airflow initialization service | Compose interpolation permits environment/dotenv overrides; configuration includes fallback values, not reproduced here. [R055] |
| `_PIP_ADDITIONAL_REQUIREMENTS` | Airflow common environment | Optional startup-time installation; Compose defaults to empty. The Compose comment warns that startup installs occur whenever the container starts. [R054] |
| `GIT_SSH_KEY`, `REPO_URL`, `GIT_BRANCH`, `DIRECTORY_NAME`, `DESTINATION_PATH`, `INTERVAL` | Git synchronization service | Compose interpolation supports fallback key path, remote repository, branch, directory, destination, and polling interval. Values that could identify credentials are not reproduced. [R055] |
| `username`, `password` | Compose dotenv file, QuestDB config | Used to configure QuestDB PostgreSQL access. Values omitted. [R055, R056] |
| `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_INITDB_DATABASE`, `ME_CONFIG_MONGODB_ADMINUSERNAME`, `ME_CONFIG_MONGODB_ADMINPASSWORD`, `ME_CONFIG_BASICAUTH_USERNAME`, `ME_CONFIG_BASICAUTH_PASSWORD`, `ME_CONFIG_MONGODB_URL` | MongoDB and Mongo Express services | Set directly in Compose rather than sourced from a secret store; configured values omitted. [R055] |
| `VAULT_ADDR`, `VAULT_TOKEN` | Vault setup script | `VAULT_ADDR` defaults to loopback port 8200; missing `VAULT_TOKEN` causes exit. `load_dotenv()` does not request override of an already-set environment value; precedence is **INFERRED** from that call. [R057] |
| `ADMIN_PASSWORD`, `DEV_PASSWORD`, `READONLY_PASSWORD` | Vault setup script | Optional environment/dotenv inputs; source code has fallback values, not reproduced. These values create Vault user credentials and are excluded from the general secret upload. [R057] |
| `SERPER_API_KEY`, `OPENAI_API_KEY` | Meetings AI dotenv file; meetings startup loads dotenv | Secret names are present in the tracked file. Use by provider/tool dependencies is **INFERRED** from agent/tool setup; exact lookup is delegated to those packages. Values omitted. [R056, R064] |

The Compose file also sets these service-level variables directly. Values are omitted when they contain credentials; names and their consumer are retained.

| Consumer | Configured environment variable names |
|---|---|
| Airflow common services | `AIRFLOW__CORE__EXECUTOR`, `AIRFLOW__CORE__PARALLELISM`, `AIRFLOW__CORE__DAG_CONCURRENCY`, `AIRFLOW__SCHEDULER__PARSING_PROCESSES`, `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN`, `AIRFLOW__CELERY__RESULT_BACKEND`, `AIRFLOW__CELERY__BROKER_URL`, `AIRFLOW__CELERY__WORKER_CONCURRENCY`, `AIRFLOW__CORE__FERNET_KEY`, `AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION`, `AIRFLOW__CORE__LOAD_EXAMPLES`, `AIRFLOW__API__AUTH_BACKENDS`, `AIRFLOW_UID`, `AIRFLOW__SCHEDULER__ENABLE_HEALTH_CHECK`, `_PIP_ADDITIONAL_REQUIREMENTS` [R054] |
| Airflow initialization, worker, and CLI | `_AIRFLOW_DB_MIGRATE`, `_AIRFLOW_WWW_USER_CREATE`, `_AIRFLOW_WWW_USER_USERNAME`, `_AIRFLOW_WWW_USER_PASSWORD`, `DUMB_INIT_SETSID`, `CONNECTION_CHECK_MAX_COUNT` [R055] |
| PostgreSQL | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` [R055] |
| Vault service | `VAULT_ADR` [R055] |
| ZooKeeper | `ZOOKEEPER_CLIENT_PORT`, `ZOOKEEPER_TICK_TIME` [R055] |
| Kafka broker | `KAFKA_BROKER_ID`, `KAFKA_ZOOKEEPER_CONNECT`, `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP`, `KAFKA_ADVERTISED_LISTENERS`, `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR`, `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS`, `KAFKA_CONFLUENT_LICENSE_TOPIC_REPLICATION_FACTOR`, `KAFKA_CONFLUENT_BALANCER_TOPIC_REPLICATION_FACTOR`, `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR`, `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR`, `KAFKA_JMX_PORT`, `KAFKA_JMX_HOSTNAME` [R055] |
| Kafka Connect | `CONNECT_BOOTSTRAP_SERVERS`, `CONNECT_REST_ADVERTISED_HOST_NAME`, `CONNECT_REST_PORT`, `CONNECT_GROUP_ID`, `CONNECT_CONFIG_STORAGE_TOPIC`, `CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR`, `CONNECT_OFFSET_FLUSH_INTERVAL_MS`, `CONNECT_OFFSET_STORAGE_TOPIC`, `CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR`, `CONNECT_STATUS_STORAGE_TOPIC`, `CONNECT_STATUS_STORAGE_REPLICATION_FACTOR`, `CONNECT_KEY_CONVERTER`, `CONNECT_VALUE_CONVERTER` [R055] |
| QuestDB | `QDB_LOG_W_STDOUT_LEVEL`, `QDB_LOG_W_FILE_LEVEL`, `QDB_LOG_W_HTTP_MIN_LEVEL`, `QDB_SHARED_WORKER_COUNT`, `QDB_PG_USER`, `QDB_PG_PASSWORD`, `QDB_TELEMETRY_ENABLED` [R055] |

**INFERRED** from Compose interpolation: the shell environment takes precedence over dotenv values; `${NAME:-default}` uses its fallback when the value is unset or empty. Python Vault setup calls `load_dotenv()` before `os.getenv`; non-override behavior is **INFERRED** from calling it without an override option. Other modules or libraries may load configuration independently; no repository-wide configuration resolver exists. [R054, R055, R056, R057]

## Configuration files and defaults

| File or source | Purpose |
|---|---|
| Project manifest and lockfile | The `requires-python` value is the literal `3.13.2`; its intended range is **UNKNOWN**. The manifest declares core dependencies, an optional AI group restricted to Python `<3.13`, and a dev group. Both Python images install without AI; the terminal image also installs dev dependencies. [R059] |
| Compose YAML and its adjacent dotenv file | Local Airflow, infrastructure, service, port, volume, and interpolated configuration. [R054, R055, R056] |
| Vault setup script | Loads dotenv values, configures Vault endpoint/token, policies, user-password names, and the secrets upload behavior. [R057] |
| Meetings dotenv file | Contains AI-related secret names; values are intentionally excluded from this record. [R056, R064] |
| Jupyter/IPython configuration | Notebook and kernel UI, startup, and logging settings; the terminal image copies these files into its image. [R053, R062] |
| Test/lint configuration | Test discovery and Ruff style/lint settings. [R060] |
| Development-container and editor configuration | Development-container build/network and Jupyter task settings. [R061] |

The Vault setup script uploads all process environment variables other than those prefixed `VAULT_` and the three named Vault user-password inputs, partitioning other values into development, production, or general secret paths by name prefix. The files and documentation do not establish which values are present at invocation time. [R057]

## External services and persistence

| Service | Configuration and use |
|---|---|
| MongoDB | Compose service on the internal hostname `mongodb`; runtime importer chooses that hostname when the image flag is enabled and `localhost` otherwise. The importer uses a fixed connection identity in source; its values are omitted. It reads the `dwdrun.codebase` collection. [R055, R058] |
| Vault | Compose service publishes 8200/8201. The setup script reads `VAULT_ADDR` (default loopback) and `VAULT_TOKEN`. Compose sets `VAULT_ADR`, which does not match the script's `VAULT_ADDR` name. [R055, R057] |
| Airflow metadata and queue | PostgreSQL and Redis services are configured through Airflow environment keys in Compose. Credentials are embedded in the YAML and are not repeated here. [R054] |
| GitHub | Git synchronization pulls a configured remote using an SSH-key mount and configured branch/interval. The DAG repository contents are unavailable in this checkout. [R055] |
| Kafka and QuestDB | Kafka broker/ZooKeeper/Kafka Connect services are configured in Compose; QuestDB publishes HTTP, line-protocol, PostgreSQL, and health ports and consumes the lower-case `username`/`password` variables. [R055, R056] |
| ECB, Deribit, Interactive Brokers | ECB modules contain external-service calls; Deribit contains HTTP calls but the module has a Python syntax error and is not importable. Interactive Brokers code targets broker endpoints and a local Client Portal Gateway. The ASX-derived fetch module calls a name not defined in the module at import, and a separate RBA-market module has a Python syntax error, so runnable ASX/RBA/Deribit behavior is not established. Credentials and account configuration are not uniformly described by a repository-level resolver. [R063, R067, R068] |
| AI providers/tools | Optional CrewAI/LangChain/OpenAI dependencies and the meetings dotenv file provide AI-related configuration. Docker images omit the optional AI group. [R059, R064] |
| Email delivery | **UNKNOWN**: the net-worth job's current `main` only logs that it started; no active mail configuration or delivery call is evidenced there. [R066] |

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R052 | `source/micap_runtime/runner.py` | 64-80 | CLI argument parser | CLI defaults, required arguments, and log-level handling |
| R053 | `micap_infra/environment_runtime/Dockerfile`; `micap_infra/environment_runtime/Dockerfile_terminal`; `micap_infra/environment_runtime/micap_run.sh` | 2-17; 2-17, 30-32; 63-65 | image environment and wrapper argument values | Runtime environment variable definitions and log-level fallback |
| R054 | `micap_infra/environment_services/docker-compose.yaml` | 49-92 | Airflow common interpolation and environment | Compose common image, variables, volumes, and user mapping |
| R055 | `micap_infra/environment_services/docker-compose.yaml` | 93-497 | service environment/interpolation | Per-service configuration names, defaults, endpoints, and exposed ports |
| R056 | `micap_infra/environment_services/.env`; `source/lib/ai/meetings/.env` | 1-4; 1-2 | environment variable names | Config key names only; secret values are intentionally excluded |
| R057 | `micap_infra/environment_setup/vault/setup_vault.py` | 18-22, 85-98, 135-160, 182-222 | dotenv/env lookup and Vault setup | Vault variables, defaults, credential-name use, and upload filtering; values omitted |
| R058 | `source/micap_runtime/dynamic_import_lib.py` | 28-50 | Docker detection and Mongo URI setup | Host selection, Mongo database/collection, and connection setup; credential values omitted |
| R059 | `pyproject.toml` | 1-46 | project and dependency groups | Python requirement, runtime packages, optional AI constraints, and dev packages |
| R060 | `pytest.ini`; `ruff.toml` | 1-3; 1-34 | test and lint configuration | Pytest and Ruff settings |
| R061 | `.devcontainer/devcontainer.json`; `.vscode/tasks.json` | 1-32; 1-45 | dev-container and Docker tasks | Development network/build/task settings |
| R062 | `jupyter_server_config.py`; `ipython_kernel_config.py` | 1-1,874; 1-39 | Jupyter and IPython configuration | Notebook/kernel configuration; Docker copies these files into the terminal image |
| R063 | `source/lib/ibkr/positions.py`; `source/examples/ibkr/client.py`; `source/lib/market_data/crypto/derebit/api.py`; `source/lib/derived_data/asx/get_rate_tracker.py`; `source/lib/market_data/rba/ir_fut.py`; `source/lib/market_data/ecb/fx_api.py`; `source/examples/crewai/scrape_website.py` | 1-158; 1-1,854; 1-155; 1-12; 1-22; 1-18; 1-11 | external request endpoints | External data, broker, and example HTTP calls; only service names are recorded |
| R064 | `source/lib/ai/meetings/main.py`; `source/lib/ai/meetings/agents.py`; `source/lib/ai/meetings/tasks.py` | 1-55; 1-68; 1-86 | dotenv and AI agent setup | Meetings startup loads dotenv and invokes configured AI/agent code |
| R065 | `micap_infra/environment_services/docker-compose.yaml` | 23-29, 49-53 | `AIRFLOW_IMAGE_NAME` comment and interpolation | The documented image default and actual interpolation default differ |
| R066 | `source/jobs/reports/net_worth/email_current_net_worth.py` | 15-20 | `main` | Current entrypoint only logs job start; no mail call |
| R067 | `source/lib/market_data/rba/ir_fut.py`; `source/lib/derived_data/asx/get_rate_tracker.py` | 1-22; 1-12 | malformed Python module and top-level `fetch` call | RBA file has a syntax error; ASX-derived file invokes a name not defined in the module |
| R068 | `source/lib/market_data/crypto/derebit/api.py` | 1-155 | module syntax | Contains external request code but fails Python parsing at line 65 |
