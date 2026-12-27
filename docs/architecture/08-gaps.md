---
title: Gaps and operational risks
scope: Evidence-ranked unknowns, incomplete behavior, test gaps, and security/operational exposure
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 02-entry-points.md
  - 03-flows.md
  - 04-components.md
  - 05-containers.md
  - 06-config.md
  - 07-coupling.md
---

Impact ranking is **INFERRED** from the repository-evidenced capabilities below; deployment context may change actual impact.

| Rank | Evidence-backed observation | Impact / limit of evidence |
|---|---|---|
| P1 | The job wrapper requests a privileged container. Airflow's common volumes include the host Docker socket; a separate Compose service publishes a TCP listener that forwards to that socket. [R127, R128] | These paths grant containers access to the host Docker API. Compose does not show listener authentication or TLS configuration. |
| P1 | The Mongo importer reads module content from a collection and executes it in the runner process. The publisher can write source content to that collection; no content-signature or approval check is present in these code paths. [R129] | MongoDB content is executable Python, not passive job metadata. The trust and update controls for the stored content are **UNKNOWN**. |
| P1 | Compose sets `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN` for Airflow/PostgreSQL, `POSTGRES_PASSWORD` for PostgreSQL, and `MONGO_INITDB_ROOT_PASSWORD`, `ME_CONFIG_MONGODB_ADMINPASSWORD`, `ME_CONFIG_BASICAUTH_PASSWORD`, and `ME_CONFIG_MONGODB_URL` for MongoDB/Mongo Express directly in service environments. Vault setup consumes `ADMIN_PASSWORD`, `DEV_PASSWORD`, and `READONLY_PASSWORD` for Vault users, and groups other process environment variables for upload. Secret values are intentionally omitted. [R130] | The checked-in configuration does not show a secrets-manager reference for those Compose entries. Deployment overrides and access controls are **UNKNOWN**. |
| P1 | The Interactive Brokers client disables HTTPS certificate verification for its request methods and changes Python's default HTTPS context when imported. [R131] | The checked-in client does not verify server certificates for those requests. |
| P2 | Compose publishes service ports without an explicit host bind-address restriction, including Airflow, MongoDB, Mongo Express, Kafka, Kafka Connect, QuestDB, Vault, and the Docker proxy. The stack also has no explicit per-service CPU or memory limits. [R128, R132] | Actual reachability depends on the host/network environment, which is **UNKNOWN**. |
| P2 | Vault root-token revocation catches and logs an exception; `main` proceeds to its success log after the call. [R133] | A failed revocation can leave the root token active while the script reaches its success message. |
| P2 | The runner reads camelCase argument attributes and always passes one namespace to `main`; runner tests use snake_case attributes, and a subprocess test targets a different runner path. [R134] | The checked-in runner test expectations do not match the current runner interface. Test execution results are not established by this architecture record. |
| P2 | The Deribit API, RBA market, and OFX model modules contain syntax errors; the ASX-derived module executes an undefined name at import. [R135] | Those checked-in modules cannot provide their apparent runtime behavior as written. |
| P2 | The git tree contains four Python test modules and two shell test scripts, but no tracked CI workflow. The ECB test calls the live service; runtime tests include stale runner expectations. [R134, R136] | Automated test execution in CI and coverage for most modules are **UNKNOWN**. |
| P2 | Compose starts Kafka Connect and QuestDB, but the sink specification is not mounted or registered there; no producer path is established in the tracked tree. [R137] | Connector and data-delivery behavior are **UNKNOWN**. |
| P3 | The net-worth job's checked-in entrypoint only logs that it started; the README's stated daily-quote goal and email task are not established by that code. The README also gives older infrastructure paths than the tracked tree. [R138] | The daily schedule, quote generation, and delivery implementation are **UNKNOWN**; the README is not runtime evidence. |
| P3 | The tracked word-frequency module is empty; document-generation methods return empty values; and the account-management service registry file is empty. [R139] | These files do not establish the described functionality or a runtime consumer. |
| P3 | The Compose Vault service sets `VAULT_ADR`, while the setup script reads `VAULT_ADDR`. [R130] | The Compose setting does not configure the script's address variable under the same name; whether another environment source supplies it is **UNKNOWN**. |
| P3 | The start/stop scripts do not enable shell fail-fast behavior, the job runner has no job-level retry, and task retry settings depend on the unavailable DAG checkout. [R140] | Recovery behavior is incomplete or **UNKNOWN** outside Compose health checks and selected restart policies. |

## Owner questions

| Rank | Unknown | Question |
|---|---|---|
| P1 | The contents and update path for the runtime's MongoDB code collection are not in the checkout. [R129] | Which publisher and review controls are authoritative for code loaded by the runtime? |
| P1 | The external DAG repository is configured but its gitlink is not populated here. [R138] | Which DAG revision defines schedules, task retries, and the relationship to the runtime wrapper? |
| P1 | Compose publishes Docker/API and data-service ports without an explicit bind address. [R128] | Are these services intended to be reachable beyond a local development host, and what controls are applied outside this repository? |
| P2 | Compose credentials and runtime environment values are configured in several places; the deployment values are not represented. [R130] | Which deployment-specific source overrides these defaults, and which values are supplied to Vault? |
| P2 | Kafka Connect's sink configuration is not active in Compose, and the repository has no established producer path. [R137] | Is Kafka-to-QuestDB delivery active outside the checked-in configuration? |
| P2 | The current job signatures conflict with runner dispatch. [R134] | Are the checked-in jobs expected to run through this runner, or are different MongoDB-stored versions authoritative? |

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R127 | `micap_infra/environment_runtime/micap_run.sh` | 63-65 | `docker run` | Job container starts with privileged mode |
| R128 | `micap_infra/environment_services/docker-compose.yaml` | 49-92, 93-220, 221-304, 305-380, 381-497 | mounts, ports, limits, Docker proxy | Host socket mounts, service port publications, proxy configuration, and absence of resource-limit keys |
| R129 | `source/micap_runtime/dynamic_import_lib.py`; `source/release_codebase.py` | 28-37, 88-120, 168-176; 27-89 | Mongo importer and publisher | Mongo connection setup, execution of retrieved code, and source upserts |
| R130 | `micap_infra/environment_services/docker-compose.yaml`; `micap_infra/environment_setup/vault/setup_vault.py` | 49-100, 112-119, 341-370; 135-160, 172-196 | service environment and Vault upload | Configured secret-variable names, Vault environment filtering/grouping, and the address-name discrepancy; values omitted |
| R131 | `source/examples/ibkr/client.py` | 18-34, 630-651 | TLS configuration and HTTP methods | Disabled certificate verification and request options |
| R132 | `micap_infra/environment_services/docker-compose.yaml` | 93-497 | published service ports and initialization checks | Host port mappings and initialization resource checks; service resource limits are not configured |
| R133 | `micap_infra/environment_setup/vault/setup_vault.py` | 238-267 | root-token revocation and `main` | Revocation exception handling and subsequent completion log |
| R134 | `source/micap_runtime/runner.py`; `source/micap_runtime/tests/test_runner_run.py`; `source/micap_runtime/tests/test_runner.py`; `source/jobs/market_data/ecb/fx_api.py`; `source/jobs/reports/net_worth/email_current_net_worth.py` | 36-72; 1-69; 1-19; 1-19; 13-20 | argument dispatch, test expectations, job entrypoints | Runner/test attribute mismatch, obsolete subprocess path, and checked-in job signatures |
| R135 | `source/lib/market_data/crypto/derebit/api.py`; `source/lib/market_data/rba/ir_fut.py`; `source/lib/ofx/models.py`; `source/lib/derived_data/asx/get_rate_tracker.py` | 1-155; 1-22; 1-78; 1-12 | malformed modules and top-level call | Syntax-invalid files and unresolved name during import |
| R136 | Git tree at source commit; `source/lib/market_data/ecb/tests/test_fx_api.py`; `source/micap_runtime/tests/test_runner_run.py` | n/a; 1-51; 1-69 | test-file inventory and tests | Tracked tests, live ECB call, and runner-test expectations; no tracked CI workflow |
| R137 | `micap_infra/environment_services/docker-compose.yaml`; `micap_infra/environment_services/kafka_connect/questdb-sink-btc.json`; Git tree at source commit | 381-497; 1-15; n/a | Kafka Connect, sink spec, and tracked files | Compose service configuration, separate connector specification, and no producer path identified in the tree |
| R138 | `README.md`; `source/jobs/reports/net_worth/email_current_net_worth.py`; `micap_infra/environment_services/docker-compose.yaml`; Git tree at source commit | 32-78, 160-174, 206-212; 13-20; 324-341; n/a | system diagram, goal/setup claims, job entrypoint, Git-sync configuration, and DAG gitlink | README-described goal and old paths versus checked-in job behavior and absent DAG code |
| R139 | `source/lib/language/word_frequency.py`; `source/lib/docs/models.py`; `source/services/micap/account_mgmt/service_register.json` | 0; 1-53; 0 | empty module, model methods, and registry | Empty or stub implementations; no service registry content |
| R140 | `micap_infra/start_all_services.sh`; `micap_infra/stop_all_services.sh`; `source/micap_runtime/runner.py`; Git tree at source commit | 1-23; 1-6; 36-72; n/a | shell lifecycle, runner, and DAG | No shell fail-fast/job retry and unavailable task retry configuration |
