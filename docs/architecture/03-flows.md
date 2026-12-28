---
title: Runtime flows
scope: Execution, provisioning, data access, import-time effects, and failure/retry behavior
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 02-entry-points.md
  - 04-components.md
  - 05-containers.md
  - 06-config.md
---

## F-SERVICE-LIFECYCLE

```mermaid
sequenceDiagram
    actor Operator
    participant Start as Start script
    participant Docker
    participant Compose
    participant DB as PostgreSQL / Redis
    participant Init as Airflow init
    Operator->>Start: invoke
    Start->>Docker: build two Python images
    Start->>Docker: create external network if absent
    Start->>Compose: start detached
    Compose->>DB: start and health-check
    Compose->>Init: migrate metadata and create UI user
    Compose->>Compose: start dependent and standalone services
    Operator->>Compose: stop script invokes down
```

1. The start script runs the image-build script, creates the bridge network only if its name is not found, then invokes Compose detached. [R069]
2. Airflow webserver/scheduler/worker/triggerer and Flower wait for healthy Redis/PostgreSQL and successful initialization; health checks retry according to the Compose `retries` values. [R070]
3. The stop script runs Compose `down` without volume removal, so named data volumes are retained. [R069]

**Failure/retry:** the shell scripts do not enable fail-fast mode. A failed build or network command is not explicitly trapped. Compose health checks and selected `restart: always` policies are the only repository-configured service retry/restart mechanisms; there is no global recovery handler. [R069, R070]

## F-JOB-EXECUTION

```mermaid
sequenceDiagram
    actor Caller as Airflow task or operator
    participant Shell as Runtime wrapper
    participant Docker
    participant Runner
    participant Importer as Python import hooks
    participant Mongo
    participant Job as Selected module
    Caller->>Shell: module, run date, log level
    Shell->>Docker: privileged container on micapnetwork
    Docker->>Runner: run Python CLI
    Runner->>Importer: register Mongo-backed importer
    Runner->>Job: import selected module
    Importer->>Mongo: lookup requested module/package
    Mongo-->>Importer: source content, package listing, or error
    Runner->>Job: call main with parsed arguments
    Job-->>Caller: output/logs and process status
```

1. The wrapper parses named arguments, defaults a missing log level, and starts the job image with unbuffered output and privileged mode. [R071]
2. The runner installs a Mongo-backed import hook, configures logging, imports the requested module, then calls its main function with the parsed namespace. [R071, R072]
3. Local filesystem importers precede the custom hook; if they do not resolve a module, the Mongo importer looks for a direct document or builds a package listing from child document identifiers. [R072]
4. The loader registers the module, executes the stored content in its namespace, and returns it to the runner. [R072]

**Failure/retry:** no job-level retry is implemented. A missing remote module raises an import error; importer lookup exceptions are logged at debug and return no spec, leaving normal import resolution to continue. Exceptions from module execution or its main function are not caught by the runner. Mongo query time limits are set in the loader; the shell does not remove the exited container. [R071, R072]

**Interface mismatch:** the checked-in ECB and net-worth job `main` functions take no arguments, while the runner always passes one. If these checked-in implementations are selected, invocation fails with an argument error. The contents currently stored in MongoDB are **UNKNOWN**. [R071, R077, R086]

## F-CODEBASE-PUBLISH

```mermaid
sequenceDiagram
    actor Operator
    participant Script as Publisher
    participant FS as Source tree
    participant Mongo
    Operator->>Script: invoke
    Script->>Mongo: construct client and select codebase collection
    Script->>FS: traverse configured directory
    loop each matching source file
        Script->>Mongo: upsert module identifier and content
    end
```

1. Importing the publisher constructs a Mongo client and selects its database and collection. [R073]
2. Its main function traverses the configured directory and writes source content through upsert operations. [R073]
3. A collection-clear function exists, but its call in main is commented out; current publishing therefore does not clear prior documents. [R073]

**Failure/retry:** no retry or exception handler is present around directory traversal or writes. MongoDB or filesystem errors propagate. The script does not provide a transactional boundary across the full traversal. [R073]

## F-AIRFLOW-GITSYNC

```mermaid
sequenceDiagram
    participant Remote as Configured Git remote
    participant Sync as Git-sync service
    participant Volume as Shared DAG directory
    participant Scheduler as Airflow scheduler
    participant Dag as DAG and task definitions
    participant Shell as Runtime wrapper
    Sync->>Remote: poll branch on configured interval
    Remote-->>Sync: repository contents
    Sync->>Volume: update checked-out DAG files
    Volume->>Scheduler: expose DAG directory
    Scheduler->>Dag: parse and schedule
    Dag-->>Shell: task/operator invocation (UNKNOWN)
```

1. The Git-sync container polls the configured repository/branch at the configured interval and mounts the checkout into the shared DAG directory. [R074]
2. Airflow mounts that directory and runs its scheduler, but the DAG repository gitlink is not populated in this checkout; its schedules, task definitions, and task-to-wrapper link are **UNKNOWN**. [R074]

**Failure/retry:** only the polling interval is configured in this repository. Git-sync retry/backoff semantics and task-level retry policies are **UNKNOWN** because the service image implementation and DAG source are external. Airflow service restart and health-check settings do not establish task retry behavior. [R070, R074]

## F-VAULT-BOOTSTRAP

```mermaid
sequenceDiagram
    actor Operator
    participant Setup as Vault setup script
    participant Env as Process environment / dotenv
    participant Vault
    participant TokenFile as Local token file
    Operator->>Setup: invoke
    Setup->>Env: load address and root token
    Setup->>Vault: authenticate
    Setup->>Vault: write policies, auth method, users, KV engine
    Setup->>Env: group selected environment values
    Setup->>Vault: write grouped KV secrets
    Setup->>Operator: ask whether to revoke root token
    opt affirmative answer
        Setup->>Vault: create admin token and revoke root
        Setup->>TokenFile: write token with restrictive mode
    end
```

1. The script loads dotenv values, constructs an authenticated client, and exits if the token is missing or authentication fails. [R075]
2. It creates or updates three policies, enables user/password authentication if absent, creates users, enables KV v2 if absent, and uploads eligible process environment values grouped by name prefix. [R075]
3. It prompts before root-token revocation; an affirmative response writes a new admin token to a local file and attempts revocation. [R075]

**Failure/retry:** policy, auth, engine, and upload exceptions are logged and terminate with a non-zero exit. There is no retry loop. Root-token revocation catches exceptions and logs failure without re-raising; main then reaches its success log even if revocation failed. [R075]

## F-NOTEBOOK-SESSION

```mermaid
sequenceDiagram
    actor Developer
    participant VSCode
    participant Docker
    participant Jupyter
    Developer->>VSCode: start debug task
    VSCode->>Docker: build terminal image
    VSCode->>Docker: run removable container on micapnetwork
    Docker->>Jupyter: start notebook on port 8888
    Jupyter-->>Developer: forwarded host port
```

1. The task builds the terminal image, maps the workspace into the container, and runs it on the application network with host port 8888 forwarded. [R076]
2. The image starts Jupyter bound to all container interfaces with root access allowed. [R076]

**Failure/retry:** no task retry or health-check policy is configured for this notebook task. Docker task completion/failure is the only visible outcome. [R076]

## F-ECB-FX

```mermaid
sequenceDiagram
    actor Caller
    participant Job as ECB job entry
    participant Client as ECB data client
    participant ECB as External statistical service
    participant Frame as In-memory DataFrame
    Caller->>Job: invoke
    Job->>Client: request configured currencies/date range
    Client->>ECB: request EXR data
    ECB-->>Client: response
    Client->>Frame: convert response
    Job-->>Caller: print result
```

1. The direct job entry creates date values, calls the ECB client, and prints the returned data. The library requests a fixed currency set and converts the response to a pandas DataFrame. [R077]
2. The ECB test calls the live client and checks response structure, dates, currencies, and values. [R077]

**Failure/retry:** the client code has no explicit retry or exception handling. Network, service, conversion, and live-test failures propagate through their callers. The checked-in job entry takes no argument, which is incompatible with the runner's one-argument call. [R071, R077]

## F-IBKR-POSITIONS

```mermaid
sequenceDiagram
    actor Caller
    participant Positions as Position module
    participant Gateway as Client Portal Gateway / broker API
    participant Files as Local output files
    Caller->>Positions: invoke positions report
    Positions->>Gateway: request account positions
    Gateway-->>Positions: positions response
    Positions->>Positions: format tabular result
    Positions->>Files: write CSV and JSON
    Positions-->>Caller: print/report
```

1. The position module creates an HTTP session and holds API configuration at module scope. [R078]
2. Its main path requests positions, formats them into a DataFrame, writes CSV and JSON files, and prints the report. [R078]
3. The separate broker client manages a local Client Portal Gateway process and sends HTTP requests to the gateway/API. [R078]

**Failure/retry:** the position path catches broad exceptions and prints an error; no retry loop is defined in that module. Broker gateway/authentication behavior is partly in the client library and external gateway. The example disables TLS certificate verification for requests. [R078]

## F-OFX-CONVERSION

```mermaid
sequenceDiagram
    actor Operator
    participant Converter
    participant FS as Current directory
    participant Parser as OFX parser
    participant Frames as In-memory DataFrames
    Operator->>Converter: invoke
    Converter->>FS: change directory and list files
    loop each OFX file
        Converter->>Parser: parse file
        Parser-->>Converter: account and transactions
        Converter->>Frames: convert transaction classes
    end
    Converter-->>Operator: local conversion result
```

1. The converter changes the process working directory, enumerates OFX files, parses each file, and builds DataFrames grouped by transaction type. [R079]
2. Conversion requires exactly one account per OFX file; otherwise it raises a value error. [R079]
3. The separate OFX model file contains model declarations and a main guard but is unparseable due to an unterminated string. [R079]

**Failure/retry:** no retry or parse-error recovery is present. File, parser, and account-shape errors propagate. The converter's main path does not persist the generated DataFrames. The model demo cannot start because parsing fails first. [R079]

## F-AI-MEETINGS

```mermaid
sequenceDiagram
    participant Importer as Python import
    participant Meeting as Meeting preparation module
    participant Env as Dotenv
    participant Agents as Agent/task constructors
    participant Provider as AI providers
    Importer->>Meeting: load module
    Meeting->>Env: load variables
    Meeting->>Agents: construct agents and tasks
    Meeting->>Provider: run crew kickoff
    Provider-->>Meeting: generated preparation
    Meeting-->>Importer: print result
```

1. Importing the module loads dotenv, constructs agents/tasks, creates a crew, invokes kickoff, and prints the result; this is not gated by a main guard. [R080]
2. Agent/tool setup depends on CrewAI, CrewAI tools, and OpenAI-compatible LangChain integration. [R080]

**Failure/retry:** no retry or exception handler is present in the module. Provider/tool errors propagate during import, potentially failing any caller that imports it. [R080]

## F-AI-TRIP

```mermaid
sequenceDiagram
    actor Operator
    participant Script as Trip-planning entry
    participant Input as Standard input
    participant Crew as Trip crew
    participant Provider as Configured AI providers
    Operator->>Script: run directly
    loop trip questions
        Script->>Input: prompt for trip details
        Input-->>Script: answers
    end
    Script->>Crew: run selected agents and tasks
    Crew->>Provider: request generation
    Provider-->>Crew: results
    Crew-->>Operator: print plan
```

1. The script prompts for trip inputs, creates its crew from agent/task classes, runs it, and prints output. [R081]
2. The AI modules use CrewAI and LangChain interfaces; no durable state store is defined in this flow. [R081]

**Failure/retry:** no retry or exception handling is visible in the entry module; invalid input, network, and provider errors propagate. [R081]

## F-ASANA

```mermaid
sequenceDiagram
    participant Importer as Python import
    participant Example as Asana example
    participant Secrets as Local credential file
    participant Asana as Asana API
    Importer->>Example: load module
    Example->>Secrets: read access token
    Example->>Asana: request user/project/tasks
    Example->>Asana: create subtask
    Asana-->>Example: API response
    Example-->>Importer: module globals
```

1. The example configures an Asana API client from a local secret source and calls user, project, task-list, and subtask-creation endpoints at module scope. [R082]
2. A separate data-access module also initializes an Asana client and user API object at module scope but exposes no callable accessor functions in the checked-in file. [R082]

**Failure/retry:** no retry or error handling is defined in these modules. The example can create remote task state on import; API and credential failures propagate. [R082]

## F-DYSON-DISCOVERY

```mermaid
sequenceDiagram
    participant Importer as Python import
    participant Module as Dyson discovery module
    actor Operator
    participant Device as Local network devices
    Importer->>Module: load module
    Module->>Operator: prompt for account region
    Operator-->>Module: region choice
    Module->>Device: start local discovery
    Module->>Module: wait and request account devices
    Module-->>Operator: print device fields
    Module->>Device: stop discovery
```

1. Importing the module prompts for a region, creates an account/discovery object from module-scope configuration, starts local discovery, waits, lists devices, prints device fields, then stops discovery. [R083]
2. The printed device fields include a credential field; no credential value is reproduced here. [R083]

**Failure/retry:** there is no retry loop or `finally` cleanup around discovery in the checked-in module. Exceptions before the stop call can leave discovery running. [R083]

## F-KAFKA-QUESTDB

```mermaid
sequenceDiagram
    actor Operator
    participant Compose
    participant Broker as Kafka broker
    participant Connect as Kafka Connect
    participant Spec as Sink connector JSON
    participant QuestDB
    Operator->>Compose: start service stack
    Compose->>Broker: start broker and ZooKeeper
    Compose->>Connect: start locally built connector service
    Compose->>QuestDB: start database service
    Note over Spec,Connect: No Compose mount or connector-registration step is configured
    Note over Broker,QuestDB: No tracked producer-to-sink execution is established
```

1. Compose starts ZooKeeper, Kafka, Kafka Connect, and QuestDB; a separate sink connector specification names a topic and QuestDB target. [R084]
2. The connector specification is not mounted or registered by Compose, and no producer path or connector-registration command is present in the tracked repository. [R084]

**Failure/retry:** service health/restart behavior is limited to Compose settings. Connector creation, message delivery, and sink retry behavior are **UNKNOWN** because no active registration/producer flow is configured. [R070, R084]

## F-BROKEN-MODULES

```mermaid
sequenceDiagram
    actor Caller
    participant Python
    participant Module as Selected checked-in module
    Caller->>Python: import or execute module
    alt parser encounters invalid Python syntax
        Python-->>Caller: SyntaxError before module execution
    else ASX-derived module
        Python->>Module: execute top-level call
        Module-->>Caller: unresolved-name error before service request
    end
```

1. The Deribit API, RBA market, and OFX model files each contain Python syntax errors; they fail before their declared functions or main guards can run. [R085]
2. The ASX-derived file parses but invokes a name not defined in the module at top level; no request is made unless an external environment supplies that name. [R085]

**Failure/retry:** no retry is possible in these modules before import/execution succeeds. No repository-level loader patches the missing name. [R085]

## F-NET-WORTH-ENTRY

```mermaid
sequenceDiagram
    actor Caller
    participant Runner
    participant Job as Net-worth job module
    alt direct invocation
        Caller->>Job: call main without arguments
        Job-->>Caller: log start only
    else runner invocation using checked-in module
        Runner->>Job: call main with argument namespace
        Job-->>Runner: argument-count error
    end
```

1. The checked-in main function logs a start message only; no report or email operation is called. [R086]
2. If the checked-in module is passed through the runner, the runner's one-argument call does not match the no-argument main signature. [R071, R086]

**Failure/retry:** direct invocation has no retry behavior. Runner invocation fails with an argument error; the checked-in job has no exception handling or email retry. [R071, R086]

## F-IP-SCAN

```mermaid
sequenceDiagram
    actor Operator
    participant Scanner
    participant Host as Local network interfaces
    participant Process as Host subprocess
    Operator->>Scanner: run directly
    Scanner->>Host: enumerate local addresses
    Scanner->>Process: run address lookup command
    Process-->>Scanner: command output
    Scanner-->>Operator: print/return scan result
```

1. The scanner reads host network information and invokes a subprocess with shell execution to resolve local network details. [R087]

**Failure/retry:** subprocess errors propagate from the command-output call; no retry loop is defined. [R087]

## F-IMPORT-TIME-EXAMPLES

```mermaid
sequenceDiagram
    actor Caller
    participant Module as Direct example module
    participant External as Tool/API
    participant Output as Process output
    Caller->>Module: execute or import
    Module->>External: run scrape or AI batch request
    External-->>Module: result
    Module->>Output: print result/logs
```

1. The website-scraping example invokes its tool and prints content at module scope. [R087]
2. The Anthropic example constructs a client and creates a message batch at module scope; the Docker arithmetic example also prints/logs at module scope. [R087]

**Failure/retry:** no repository retry or exception handling is present around these top-level calls. Importing the modules can trigger external work. [R087]

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R069 | `micap_infra/start_all_services.sh`; `micap_infra/stop_all_services.sh`; `micap_infra/environment_runtime/build_infra.sh`; `micap_infra/environment_runtime/micap_run.sh` | 1-23; 1-6; 1-2; 63-65 | lifecycle commands | Build, network creation, Compose up/down, and runtime Docker command |
| R070 | `micap_infra/environment_services/docker-compose.yaml` | 49-497 | Compose services | Service health, restart, dependency, volume, and network behavior |
| R071 | `source/micap_runtime/runner.py`; `micap_infra/environment_runtime/micap_run.sh` | 1-80; 1-65 | runner and wrapper | Argument parsing, hook registration, dynamic import, dispatch, and container arguments |
| R072 | `source/micap_runtime/dynamic_import_lib.py` | 20-180 | importer and loader classes | Mongo lookup, package discovery, dynamic execution, limits, and fallback behavior |
| R073 | `source/release_codebase.py` | 27-129 | publisher functions | Mongo client setup, traversal/upsert, and commented collection-clear call |
| R074 | `micap_infra/environment_services/docker-compose.yaml`; Git tree at source commit | 49-92, 143-220, 324-341; n/a | DAG volume, scheduler, GitSync, gitlink | Polling configuration and Airflow DAG directory; external DAG content absent |
| R075 | `micap_infra/environment_setup/vault/setup_vault.py` | 18-290 | setup and revoke functions | Vault flow, environment grouping, interactive confirmation, and failure handling |
| R076 | `.vscode/tasks.json`; `.devcontainer/devcontainer.json`; `micap_infra/environment_runtime/Dockerfile_terminal` | 1-45; 1-32; 30-46 | notebook task and image | Build/run mapping and Jupyter command |
| R077 | `source/jobs/market_data/ecb/fx_api.py`; `source/lib/market_data/ecb/fx_api.py`; `source/lib/market_data/ecb/tests/test_fx_api.py` | 1-19; 1-18; 1-51 | ECB job, client, test | Date handling, external ECB request, DataFrame conversion, live test |
| R078 | `source/lib/ibkr/positions.py`; `source/examples/ibkr/client.py`; `source/examples/ibkr/example_positions.py` | 1-158; 1-1,854; 1-19 | positions and broker client | Position retrieval/output, gateway process handling, request behavior |
| R079 | `source/utils/tax/interactive_brokers.py`; `source/lib/ofx/models.py` | 1-70; 1-78 | OFX conversion and model demo | File parsing/DataFrame conversion and invalid model module |
| R080 | `source/lib/ai/meetings/main.py`; `source/lib/ai/meetings/agents.py`; `source/lib/ai/meetings/tasks.py` | 1-55; 1-68; 1-86 | meeting workflow | Import-time dotenv, agent/task creation, crew kickoff |
| R081 | `source/lib/ai/trip_team/main.py`; `source/lib/ai/trip_team/trip_agents.py`; `source/lib/ai/trip_team/trip_tasks.py` | 1-72; 1-49; 1-95 | trip workflow | Interactive inputs and crew run |
| R082 | `source/lib/asana/example_1.py`; `source/lib/tasks/data_accessors.py` | 1-53; 1-32 | Asana API setup | Module-scope Asana client and API calls |
| R083 | `source/lib/home/dyson/functions.py` | 1-66 | discovery module | Module-scope input, device discovery, credential-field output, and cleanup order |
| R084 | `micap_infra/environment_services/docker-compose.yaml`; `micap_infra/environment_services/kafka_connect/questdb-sink-btc.json` | 381-497; 1-15 | Kafka/QuestDB services and sink spec | Services exist; connector JSON is not registered by Compose |
| R085 | `source/lib/market_data/crypto/derebit/api.py`; `source/lib/market_data/rba/ir_fut.py`; `source/lib/ofx/models.py`; `source/lib/derived_data/asx/get_rate_tracker.py` | 1-155; 1-22; 1-78; 1-12 | syntax errors and top-level call | Three files fail parsing; ASX-derived module calls an unresolved name |
| R086 | `source/jobs/reports/net_worth/email_current_net_worth.py`; `source/micap_runtime/runner.py` | 1-20; 19-80 | job main and runner dispatch | Logger-only job main signature and runner's argument passing |
| R087 | `source/utils/network/ip_scan.py`; `source/examples/crewai/scrape_website.py`; `source/lib/ai/anthropic/example_1.py`; `source/examples/docker_test/test.py` | 1-37; 1-11; 1-39; 1-10 | direct entrypoints and module-level calls | Host subprocess, scraping, AI batch creation, and print/log effects |
