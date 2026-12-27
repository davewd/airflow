---
title: Entry points
scope: Triggers declared by tracked scripts, runtime images, editor tasks, and Compose configuration
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - inventory.md
  - 03-flows.md
  - 05-containers.md
---

`airflow_dags` is an unpopulated gitlink in this checkout. DAG-defined triggers, schedules, routes, queue consumers, and their task operators are **UNKNOWN**. No tracked CI workflow, repository hook, Makefile, or application HTTP route was found at the source commit [R030].

| ID | Trigger | Who or what invokes it | Inputs | Outputs | Side effects | Complexity |
|---|---|---|---|---|---|---|
| EP-CLI-RUNNER | Python runner CLI | Runtime image or direct Python invocation | Required module name and run date; optional log level | Module execution result and logs; process exit status | Adds Mongo-backed importer to Python's import search hooks; imports the selected module; calls its `main` | complex — imports dynamically and delegates arbitrary job behavior [R006] |
| EP-SHELL-RUN | Shell runtime wrapper | Airflow task or operator, as claimed in the infrastructure README; also direct shell invocation | `--jobModule`, `--runDate`, optional `--logLevel` | Docker container output and exit status | Starts `micaprun:latest` on `micapnetwork` with `--privileged` and `PYTHONUNBUFFERED=1` | moderate — parses a small argument set, then delegates execution to Docker [R007] |
| EP-IMAGE-RUNTIME | Runtime image command | Docker | Runtime arguments forwarded to the runner | Runner logs and process status | Starts Python through Poetry in the container work directory | moderate — couples the image to Poetry, Python, and runner CLI [R010] |
| EP-IMAGE-TERMINAL | Terminal image command | Docker or VS Code task | Jupyter server options from the image command | Notebook server on port 8888 | Starts Jupyter bound to all container interfaces with root allowed | moderate — starts a long-running notebook service [R010] |
| EP-INFRA-BUILD | Image build script | Operator | Docker build context and Dockerfiles | `micaprun` and `micaprun_terminal` images | Builds two images; shell script does not enable fail-fast behavior | simple — runs two Docker builds [R008] |
| EP-INFRA-START | Infrastructure start script | Operator | Local Docker installation and repository-relative working directory | Running Compose services | Builds images; creates the external `micapnetwork` if absent; starts Compose services detached | complex — sequences build, network creation, and multi-service startup [R009] |
| EP-INFRA-STOP | Infrastructure stop script | Operator | Local Docker Compose project | Stopped and removed Compose containers | Runs Compose `down`; named volumes are not explicitly removed | simple — delegates teardown to Compose [R009] |
| EP-COMPOSE-SERVICES | Compose service declarations | Compose CLI; start script invokes `up -d` | Compose YAML, interpolated environment, external network, local files/volumes | Airflow webserver, scheduler, worker, triggerer, initialization and CLI services; PostgreSQL, Redis, Vault; git synchronization; MongoDB and Mongo Express; ZooKeeper, Kafka broker and Connect; Dozzle, Docker proxy, QuestDB, and optional Flower | Creates/starts containers, attaches configured ports/volumes/network, initializes Airflow metadata/user, and runs service commands | complex — multi-service lifecycle with health/dependency gates, host mounts, external network, and interpolated configuration [R011] |
| EP-VAULT-SETUP | Python Vault setup script | Operator invoking the file directly | `VAULT_ADDR`, `VAULT_TOKEN`, optional `ADMIN_PASSWORD`, `DEV_PASSWORD`, `READONLY_PASSWORD`, and other dotenv values | Vault policies, auth method, users, KV data; optional emergency-token file | Writes Vault configuration and user credentials; uploads non-Vault dotenv environment values; optionally creates a token file and revokes root token after interactive confirmation | complex — mutates Vault auth/policy/secrets and can revoke a token [R012] |
| EP-RELEASE-CODEBASE | Python codebase publishing script | Operator invoking the file directly | Source directory and MongoDB connection/configuration | MongoDB `dwdrun.codebase` documents | Constructs a MongoDB client at module import; the main path traverses source and upserts documents. Collection clearing is defined but not called [R013] | moderate — traverses source and writes collection documents [R013] |
| EP-ECB-DEMO | Legacy-named local Mongo script | Operator invoking the file directly | ECB API dates and network availability | Printed ECB FX data | Calls the ECB data API and prints the returned data; this script does not access MongoDB [R014] | simple — performs one external data fetch and display [R014] |
| EP-TEMPLATE | Template demo | Operator invoking the file directly | No CLI arguments declared | Demo result/logs | Executes the demo function [R015] | simple — one local demonstration path [R015] |
| EP-IP-SCAN | Network scan CLI | Operator invoking the file directly | Host network interfaces and configured scan inputs | Local-address scan results | Runs host-network discovery and a subprocess command [R016] | moderate — combines host discovery and an external process [R016] |
| EP-OFX-CONVERT | Interactive Brokers transaction converter | Operator invoking the file directly | Current-directory OFX files | No persisted output is evident; parsed data is converted to DataFrames | Changes the process working directory, reads OFX files, parses them, and converts their transaction data [R017] | moderate — parses files and transforms transaction structures [R017] |
| EP-IBKR-POSITIONS | Position-report script | Operator or importing application | Broker client configuration | Position report | Creates an HTTP session at import; main path requests and formats positions [R018] | moderate — performs authenticated external broker requests [R018] |
| EP-IBKR-EXAMPLE | Broker example script | Operator invoking the file directly | Broker API/client configuration | Example positions output | Calls the broker client; network and broker state may be accessed [R019] | moderate — delegates work to a network client [R019] |
| EP-TRIP-TEAM | AI trip-planning script | Operator invoking the file directly | AI provider configuration and prompt/task inputs | Generated trip-planning result | Calls AI-agent framework/provider code [R020] | complex — interactive prompts invoke a multi-agent workflow [R020] |
| EP-DERIBIT | Deribit API demo | Operator invoking the file directly | API parameters and remote service response | Market-data result/output | Makes HTTP requests to the external Deribit API; two main guards exist in the module [R021] | moderate — performs external HTTP calls and has duplicate main guards [R021] |
| EP-OFX-MODEL | OFX model demo | Operator invoking the file directly | Script-defined sample input | No runtime output | The module has a main guard but fails Python parsing due to an unterminated string, so its entrypoint cannot execute [R022] | simple — parsing fails before any model code runs [R022] |
| EP-PROMPT-ONE | Prompt-analysis demo 1 | Operator invoking the file directly | Prompt-analysis input and AI configuration | Analysis output | Invokes prompt-analysis logic and its configured external dependencies [R023] | moderate — combines local parsing and external model configuration [R023] |
| EP-PROMPT-TWO | Prompt-analysis demo 2 | Operator invoking the file directly | Prompt-analysis input and AI configuration | Analysis output | Invokes advanced prompt-analysis logic and its configured external dependencies [R024] | moderate — combines analysis logic and external model configuration [R024] |
| EP-ECB-JOB | ECB FX job | Airflow/runtime runner or direct Python invocation | Runner arguments; ECB service response | Printed FX data and logs | Performs external ECB data access; no persistence is shown in this entrypoint [R025] | moderate — requests and processes external time-series data [R025] |
| EP-NET-WORTH | Net-worth email job | Airflow/runtime runner or direct Python invocation | Runner arguments | Log output | Its `main` function logs the start of the job only; report generation and email delivery are **UNKNOWN** from this entrypoint [R026] | simple — current main body contains a log call only [R026] |
| EP-RUNTIME-IMPORTER | Importer module standalone block | Operator invoking the file directly | Process import state and MongoDB configuration | Importer setup logs | Registers a MongoDB-backed Python importer; does not run a job [R031] | simple — registers the runtime import hook only [R031] |
| EP-TESTS | Pytest / direct test module execution | Developer or test runner | Test files and Python environment | Test results | Runtime tests mock MongoDB; shell tests invoke Docker and the runtime wrapper [R027] | moderate — combines unit-level tests and Docker-dependent shell checks [R027] |
| EP-VSCODE-NOTEBOOK | VS Code Docker tasks | Developer selecting `docker-run: debug` | Workspace files and Docker daemon | Jupyter Notebook server on host port 8888 | Builds terminal image, starts removable container on `micapnetwork`, maps workspace, and exposes port 8888 [R028] | moderate — creates an interactive container and forwards a host port [R028] |
| EP-IMPORT-SCRIPTS | Direct execution/import of top-level demo modules | Developer or another Python module | Module-specific inputs and environment | Module-specific prints, requests, or returned objects | Some modules execute calls during import rather than behind a main guard; exact side effects are recorded with components [R029] | moderate — work can execute before a caller invokes a function [R029] |

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R006 | `source/micap_runtime/runner.py` | 19-80 | `main`, `__main__` | Runner CLI arguments, runtime module import and main dispatch |
| R007 | `micap_infra/environment_runtime/micap_run.sh` | 1-70 | argument parser and `docker run` | Shell argument handling and privileged runtime-container invocation |
| R008 | `micap_infra/environment_runtime/build_infra.sh` | 1-2 | `docker build` | Build commands for runtime and terminal images |
| R009 | `micap_infra/start_all_services.sh`; `micap_infra/stop_all_services.sh` | 1-21; 1-5 | start/stop scripts | Build/network/start and Compose teardown behavior |
| R010 | `micap_infra/environment_runtime/Dockerfile`; `micap_infra/environment_runtime/Dockerfile_terminal` | 1-35; 1-39 | `ENTRYPOINT` | Runtime and notebook image build/runtime commands |
| R011 | `micap_infra/environment_services/docker-compose.yaml` | 34-497 | `services`, `volumes`, `networks` | Declared service images, commands, dependencies, ports, volumes, and network |
| R012 | `micap_infra/environment_setup/vault/setup_vault.py` | 1-290 | `main`, setup functions | Vault configuration inputs, updates, optional token revocation, and output file |
| R013 | `source/release_codebase.py` | 27-129 | `MongoClient`, `traverse_directory`, `upsert_document`, `clear_collection`, `main` | Module import constructs a MongoDB client; main traverses and upserts documents; its collection-clear call is commented out |
| R014 | `source/run_mongo_locally.py` | 1-31 | `__main__` | Despite the filename, the executable block calls the ECB FX API and prints data; it does not access MongoDB |
| R015 | `source/template.py` | 1-59 | `main`, `__main__` | Template demo entrypoint |
| R016 | `source/utils/network/ip_scan.py` | 1-37 | `main`, `__main__` | Network scan behavior and subprocess call |
| R017 | `source/utils/tax/interactive_brokers.py` | 1-70 | `main`, `__main__` | OFX conversion entrypoint |
| R018 | `source/lib/ibkr/positions.py` | 1-158 | session and `main` | Position retrieval, formatting, and import-time session creation |
| R019 | `source/examples/ibkr/example_positions.py` | 1-19 | `main`, `__main__` | Broker example entrypoint |
| R020 | `source/lib/ai/trip_team/main.py` | 1-72 | `__main__` | Trip-team script entrypoint |
| R021 | `source/lib/market_data/crypto/derebit/api.py` | 1-155 | `main`, `__main__` | Deribit API calls and duplicate main guards |
| R022 | `source/lib/ofx/models.py` | 1-78 | `__main__` | Contains a main guard but has an unterminated string literal at the end, preventing import or execution |
| R023 | `source/lib/prompt/prompt_analysis_1.py` | 1-299 | `main`, `__main__` | Prompt-analysis demo entrypoint |
| R024 | `source/lib/prompt/prompt_analysis_2.py` | 1-327 | `main`, `__main__` | Advanced prompt-analysis demo entrypoint |
| R025 | `source/jobs/market_data/ecb/fx_api.py` | 1-19 | `main`, `__main__` | ECB job entrypoint |
| R026 | `source/jobs/reports/net_worth/email_current_net_worth.py` | 1-20 | `main`, `__main__` | Net-worth reporting/email entrypoint |
| R027 | `source/micap_runtime/tests/test_runner.py`; `micap_infra/environment_runtime/tests/test_micap_run.sh`; `micap_infra/environment_runtime/tests/test_docker_creation.sh` | 1-19; 1; 1 | test entrypoints | Runtime and shell/container test invocations |
| R028 | `.vscode/tasks.json` | 1-45 | `docker-build`, `docker-run: debug` | VS Code Docker tasks and notebook server mapping |
| R029 | `source/examples/crewai/scrape_website.py`; `source/examples/docker_test/test.py`; `source/lib/ai/anthropic/example_1.py`; `source/lib/ai/meetings/main.py`; `source/lib/derived_data/asx/get_rate_tracker.py`; `source/lib/home/dyson/functions.py`; `source/services/micap/secrets/functions.py` | 11; 8; 39; 3, 13-14, 52-55; 1; 27-29, 52-66; 16, 26 | top-level statements | Direct execution/import can execute top-level calls without a main guard |
| R030 | Git tree at source commit | n/a | `airflow_dags` gitlink and tracked paths | DAG contents are unavailable; no tracked CI, hook, Makefile, or application route files appear in the tree |
| R031 | `source/micap_runtime/dynamic_import_lib.py` | 179-180 | `__main__` | Standalone entrypoint installs the MongoDB-backed importer |
