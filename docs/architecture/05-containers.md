---
title: Containers
scope: Container images, Compose services, runtime commands, storage, network, permissions, resources, and lifecycle
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - 02-entry-points.md
  - 03-flows.md
  - 06-config.md
---

## Images built from this repository

| ID | Image | Base image | Build and runtime |
|---|---|---|---|
| CT-RUNTIME | `micaprun:latest` | `python:3.13.2` | Installs Poetry; installs project dependencies without the AI group; copies source, infra, and DAG directory; command runs the Python job runner. No `USER` instruction is declared; effective user is inherited from the base image. [R032] |
| CT-TERMINAL | `micaprun_terminal:latest` | `python:3.13.2` | Installs Poetry; installs dependencies without AI but with dev; copies source, infra, DAG directory, and notebook config; command starts Jupyter on port 8888 with root allowed. No `USER` instruction is declared. [R033] |
| CT-KAFKA-CONNECT | `cp-kafka-connect-questdb` | `alpine:latest` build stage; `confluentinc/cp-kafka-connect:7.3.0` runtime | Downloads the QuestDB Kafka connector archive from GitHub and copies its JARs into the Kafka Connect image. [R051] |

The runtime shell passes `--privileged` to the job container. It does not mount source files into that container; source is copied into the image at build time. [R034]

## Compose services

| ID | Service | Image / command | Ports and persistent data |
|---|---|---|---|
| CT-POSTGRES | PostgreSQL | `postgres:13` | Named volume `postgres-db-volume`; no published port |
| CT-VAULT | Vault | `hashicorp/vault`; Vault server entrypoint | Host ports 8200, 8201; local config/data/log/cert/file mounts; `IPC_LOCK` capability |
| CT-REDIS | Redis | `redis:latest` | Port 6379 exposed to Compose network; no host publication |
| CT-AIRFLOW-WEBSERVER | Airflow webserver | Common Airflow image; `webserver` command | Host 8080 to container 8080 |
| CT-AIRFLOW-SCHEDULER | Airflow scheduler | Common Airflow image; `scheduler` command | Internal health endpoint on 8974 |
| CT-AIRFLOW-WORKER | Airflow worker | Common Airflow image; Celery worker command | Airflow common volumes; Docker socket mounted through common configuration |
| CT-AIRFLOW-TRIGGERER | Airflow triggerer | Common Airflow image; `triggerer` command | Airflow common volumes |
| CT-AIRFLOW-INIT | Airflow initialization | Common Airflow image; Bash initialization command | Runs as `0:0`; creates source directories and runs Airflow entrypoint initialization |
| CT-AIRFLOW-CLI | Airflow CLI | Common Airflow image; debug-profile command | Starts only when the `debug` profile is selected |
| CT-FLOWER | Flower | Common Airflow image; Celery Flower command | Host 5555 to container 5555; Compose comments describe it as optional |
| CT-GITSYNC | Git synchronization | `databurst/git-sync:latest` | Mounts DAG destination and SSH-key path; polls configured remote at the configured interval |
| CT-MONGODB | MongoDB | `mongo:latest` | Host 27017; named `mongo-data` volume |
| CT-MONGO-EXPRESS | Mongo Express | `mongo-express:latest` | Host 8081; connects to MongoDB using configured environment |
| CT-ZOOKEEPER | ZooKeeper | `confluentinc/cp-zookeeper:7.3.0` | Host 2181 |
| CT-KAFKA-BROKER | Kafka broker | `confluentinc/cp-kafka:7.3.0` | Host 9092 and 9101 |
| CT-KAFKA-CONNECT-SVC | Kafka Connect service | Locally built connector image | Host 8083; depends on broker and ZooKeeper |
| CT-DOZZLE | Dozzle | `amir20/dozzle:latest` | Host 9090 to container 8080; mounts host Docker socket |
| CT-DOCKER-PROXY | Docker API proxy | `alpine/socat` | Host 2376 to container 2375; exposes host Docker socket over TCP |
| CT-QUESTDB | QuestDB | `questdb/questdb` | Host 9000, 9009, 8812, 9003; local QuestDB data directory |

Airflow services inherit common volumes for DAGs, logs, config, plugins, `/tmp`, and the host Docker socket; they also inherit a user mapping based on `AIRFLOW_UID` and `AIRFLOW_GID`. The initialization container overrides this to root. Postgres, Redis, Airflow services, Flower, git synchronization, MongoDB, Kafka services, Dozzle, the Docker proxy, and QuestDB share the external `micapnetwork`; Compose does not create it. [R035, R036, R037, R038, R039]

## Network, lifecycle, and limits

- The start script builds both Python images, creates `micapnetwork` if missing, then starts Compose in detached mode. The stop script runs Compose `down`; it does not request removal of named volumes. [R034]
- The Compose network is an externally managed bridge. The runtime wrapper joins it; VS Code's dev-container instead requests host networking, while its task-based Jupyter container joins `micapnetwork`. [R034, R050]
- Health checks are defined for PostgreSQL, Redis, Airflow webserver, scheduler, worker, triggerer, and Flower. The Airflow services depend on healthy Redis/PostgreSQL and successful Airflow initialization. Some services have `restart: always`; this is not configured uniformly. [R036, R037, R038, R039]
- No explicit per-service CPU or memory limits are defined. The Airflow init command checks host memory, CPU, and free disk and prints warnings; it does not enforce those limits. [R037, R038, R039]
- Compose publishes the ports listed above on host interfaces without an explicit bind-address restriction. Service-to-service ports not published on the host remain available on the Compose network. [R036, R037, R038, R039]
- The runtime Dockerfiles do not declare a non-root user. The job wrapper requests privileged mode. Airflow uses the configured UID/GID, initialization runs as root, and Vault adds `IPC_LOCK`. [R032-R035, R037]

## References

| ID | File | Lines | Symbol | What it shows |
|---|---|---:|---|---|
| R032 | `micap_infra/environment_runtime/Dockerfile` | 1-42 | build instructions and `ENTRYPOINT` | Runtime base, environment, dependency install, file copies, and Python command |
| R033 | `micap_infra/environment_runtime/Dockerfile_terminal` | 1-46 | build instructions and `ENTRYPOINT` | Terminal base, dev install, notebook config, exposed port, and Jupyter command |
| R034 | `micap_infra/environment_runtime/build_infra.sh`; `micap_infra/environment_runtime/micap_run.sh`; `micap_infra/start_all_services.sh`; `micap_infra/stop_all_services.sh` | 1-2; 63-65; 1-23; 1-6 | image build and lifecycle scripts | Image tags, privileged `docker run`, network creation, Compose startup, and teardown |
| R035 | `micap_infra/environment_services/docker-compose.yaml` | 49-92 | `x-airflow-common` | Common image, user, volume, dependency, and network configuration |
| R036 | `micap_infra/environment_services/docker-compose.yaml` | 93-220 | `postgres`, `vault`, `redis`, Airflow services | Images, commands, health checks, ports, volumes, and dependencies |
| R037 | `micap_infra/environment_services/docker-compose.yaml` | 221-304 | `airflow-init`, `airflow-cli` | Initialization resource warnings, root user, volumes, and debug profile |
| R038 | `micap_infra/environment_services/docker-compose.yaml` | 305-380 | `flower`, `gitSync`, Mongo services | Optional Flower, git-sync settings, Mongo ports, volumes, and environment |
| R039 | `micap_infra/environment_services/docker-compose.yaml` | 381-497 | Kafka, observability, QuestDB, volumes, networks | Images, commands, port publications, Docker-socket mounts, storage, and external bridge |
| R050 | `.devcontainer/devcontainer.json`; `.vscode/tasks.json` | 1-32; 1-45 | dev-container and Docker tasks | Host network, workspace build context, removable container, port mapping |
| R051 | `micap_infra/environment_services/kafka_connect/Dockerfile` | 1-5 | multi-stage image build | Connector download, Kafka Connect base, and JAR copy |
