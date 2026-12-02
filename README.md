# RidePulse — Distributed Bike-Share Analytics

**CSCI 5253 – Datacenter Scale Computing | University of Colorado Boulder | Fall 2026**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://docs.python.org/3.12/)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/docs)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/16/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/docs/latest/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://docs.streamlit.io/)
[![Correctness tests](https://github.com/harshitharavi26/ridepulse/actions/workflows/tests.yml/badge.svg)](https://github.com/harshitharavi26/ridepulse/actions/workflows/tests.yml)


**Team:** Harshitha Ravishankar and Shivani Dilipkumar Patel

## Overview

RidePulse is a cloud-native, distributed data ingestion and analytics platform built on Google Cloud. It processes historical bike-share trips and near-real-time station availability data, serving insights through a REST API and an interactive dashboard.

The platform integrates NYC Citi Bike trip history and live station feeds from New York and Boulder BCycle to provide station rankings, popular routes, travel patterns, and bike and dock availability.

RidePulse demonstrates event-driven architecture, parallel data processing, fault-tolerant ingestion, idempotent transactions, version-aware caching, and containerized cloud deployment.

## Project Highlights

| Metric | Result |
|---|---:|
| Historical trips loaded | 3,860,371 |
| Station-status observations as of November 15, 2026 | 5,416,342 |
| Archived availability objects replayed without rejection | 4,067 |
| Cached API requests without errors or mismatches | 17,342 |
| Cached API median trial p95 latency at 20 users | 220 ms |
| Cached API median successful throughput at 20 users | 104.92 requests/s |
| Worker speedup on a 160,000-row workload | 1.56x |
| Automated correctness tests passed | 77 |

Performance figures are based on bounded experiments on the deployed system, not theoretical maximum capacity estimates.

## Table of Contents

- [Dashboard Preview](#dashboard-preview)
- [System Architecture](#system-architecture)
- [Key Features](#key-features)
- [Data Sources](#data-sources)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Local Development](#local-development)
- [Testing](#testing)
- [Deploy to Google Cloud Run](#deploy-to-google-cloud-run)
- [Performance Evaluation](#performance-evaluation)
- [Documentation](#documentation)

## Dashboard Preview

### NYC Trip Analytics

![RidePulse Trip Analytics](experiments/results/dashboard.png)

### Station Availability

![RidePulse Station Availability](experiments/results/availability.png)

The dashboard communicates exclusively with the FastAPI service and does not access the database directly.

## System Architecture

![RidePulse System Architecture](assets/ridepulse-architecture.png)

*RidePulse architecture deployed on Google Cloud in us-central1.*

- **Collection:** Cloud Scheduler triggers collectors that fetch station status every five minutes and station metadata daily.
- **Storage:** Cloud Storage preserves historical trip batches and raw station snapshots for replay.
- **Processing:** Pub/Sub distributes ingestion tasks to Cloud Run workers, which validate and load records into PostgreSQL using duplicate-safe transactions.
- **Serving:** FastAPI serves analytics using PostgreSQL and version-aware Redis caching.
- **Visualization:** Streamlit presents interactive charts, station availability, and travel patterns.
- **Operations:** Cloud Logging, Cloud Monitoring, Secret Manager, and Cloud Build support observability, security, and deployment.

The architecture separates data ingestion from analytics serving, allowing both workloads to scale independently within shared database constraints.

## Key Features

- Parallel ingestion of historical trip data.
- Scheduled collection of live station availability.
- Durable raw data archival and replay.
- Duplicate-safe processing using transactional inserts.
- Automatic retries and dead-letter forwarding.
- Version-aware Redis caching with SQL fallback.
- REST endpoints for stations, routes, temporal patterns, and availability.
- City-specific time zones and stale-data indicators.
- Authenticated cloud services and automated integration testing.

## Data Sources

| Source | Data | Usage |
|---|---|---|
| [NYC Citi Bike](https://citibikenyc.com/system-data) | April 2026 trip history | Historical trip analytics |
| NYC Citi Bike GBFS | Station information and status | Bike and dock availability |
| Boulder BCycle GBFS | Station information and status | Local availability analytics |

The NYC historical dataset contains 3,860,371 trips loaded across 80 CSV batches. Boulder provides availability observations only; historical Boulder trips are not imported.

Raw datasets are not included in Git.

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python 3.12 |
| Data Collection | Cloud Scheduler, Cloud Run Jobs, GBFS |
| Storage and Messaging | Cloud Storage, Google Pub/Sub |
| Processing | Cloud Run, Flask, Gunicorn, psycopg |
| Database and Cache | PostgreSQL 16, Memorystore Redis |
| API and Visualization | FastAPI, Pydantic, Streamlit, Plotly |
| Containerization | Docker, Docker Compose |
| Deployment | Cloud Build, Artifact Registry |
| Security and Monitoring | IAM, Secret Manager, Cloud Logging, Cloud Monitoring |
| Testing and CI | unittest, Streamlit AppTest, Pub/Sub Emulator, Locust, GitHub Actions |

## Repository Structure

```text id="ridepulse-tree"
ridepulse/
├── .github/workflows/       # Continuous integration
├── assets/                  # Architecture diagram
├── src/                     # Application services
│   ├── api.py
│   ├── worker.py
│   ├── analytics.py
│   ├── aggregates.py
│   ├── database.py
│   ├── gbfs_ingest.py
│   ├── query_cache.py
│   ├── dashboard.py
│   └── dashboard_views.py
├── scripts/                 # Ingestion, operations and verification
├── sql/                     # Database schema and migrations
├── infra/                   # Cloud Build and monitoring
├── experiments/             # Benchmarking tools and results
├── tests/                   # Unit and integration tests
├── Dockerfile.api
├── Dockerfile.collector
├── Dockerfile.dashboard
├── Dockerfile.worker
├── compose.yaml
├── requirements-*.txt
├── .env.example
├── API.md
├── EXPERIMENTS.md
├── RUNBOOK.md
└── README.md
```

## Local Development

RidePulse can run locally using Docker Compose without Google Cloud credentials.

### Prerequisites

- Python 3.12
- Docker and Docker Compose
- Git
- PostgreSQL client tools for optional migrations and administration

Google Cloud CLI and authorized project access are required only for cloud operations.

### 1. Clone and Configure

```sh id="ridepulse-setup"
git clone https://github.com/harshitharavi26/ridepulse.git
cd ridepulse

python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-test.txt

cp .env.example .env
```

Set your own `POSTGRES_PASSWORD` in `.env` before starting the application.

Do not use production credentials locally or commit `.env` to Git.

### 2. Start the Application

```sh id="ridepulse-start"
docker compose up -d --build --wait postgres redis api dashboard
```

This starts PostgreSQL, Redis, the FastAPI service, and the Streamlit dashboard.

| Service | Address |
|---|---|
| Dashboard | [localhost:8501](http://localhost:8501) |
| API Documentation | [localhost:8080/docs](http://localhost:8080/docs) |
| API Liveness | [localhost:8080/health/live](http://localhost:8080/health/live) |
| PostgreSQL | localhost:5433 |
| Redis | localhost:56379 |

### 3. Database Initialization

Docker Compose applies the following SQL files on the first initialization of a new PostgreSQL volume:

- `sql/001_create_tables.sql`
- `sql/008_dataset_versions.sql`
- `sql/010_serving_aggregates.sql`

Existing volumes are not automatically migrated. An object owner must review and apply missing migrations using `psql -v ON_ERROR_STOP=1`.

Do not apply guarded legacy migrations blindly.

### 4. Load Historical Data

The local database starts empty and does not automatically download the cloud dataset.

Download the April 2026 trip archive from [Citi Bike System Data](https://citibikenyc.com/system-data) and place it at:

```text id="ridepulse-data"
data/raw/202604-citibike-tripdata.zip
```

For a small local demonstration, import up to 1,000 valid records:

```sh id="ridepulse-small-import"
.venv/bin/python scripts/ingest_trips.py
```

To import a larger sample:

```sh id="ridepulse-sample-import"
.venv/bin/python scripts/ingest_all_trips.py --limit 10000
```

To import the complete archive:

```sh id="ridepulse-full-import"
.venv/bin/python scripts/ingest_all_trips.py --limit 0
```

These scripts connect to the local PostgreSQL instance using the password in `.env`.

Review and refresh serving aggregates as required after ingestion. See [API.md](API.md) for local data configuration, query semantics, and cache behavior.

Authorized team members may also use archived project Storage inputs.

### 5. Stop the Application

```sh id="ridepulse-stop"
docker compose down
```

This stops the local services while preserving named volumes.

## Testing

The verified correctness suite contains 77 tests covering ingestion validation, transaction recovery, concurrent duplicate delivery, aggregate consistency, cache behavior, time-zone handling, API responses, and dashboard states.

### Automated Correctness Tests

Run the tests against a separate disposable database:

```sh id="ridepulse-tests"
docker compose --profile test up -d --wait test-postgres redis

TEST_DATABASE_URL=postgresql://ridepulse_test:local_test_only@localhost:55433/ridepulse_test \
  TEST_REDIS_URL=redis://localhost:56379/15 \
  .venv/bin/python -m unittest discover -s tests -v
```

Integration fixtures use the guarded local `ridepulse_test` database and Redis database 15.

### Local Queue Pipeline

The optional queue profile uses Google's real Pub/Sub emulator and the normal worker without cloud credentials.

```sh id="ridepulse-queue"
docker compose --profile queue up -d --build --wait \
  test-postgres pubsub local-worker

.venv/bin/python scripts/verify_local_queue.py

# Stop queue resources after verification.
docker compose --profile queue stop local-worker pubsub test-postgres
```

The verification publishes and replays messages through an actual emulator push subscription, checking inserted records and unchanged dataset versions after duplicate delivery.

A read-only fixture directory substitutes for Cloud Storage. The emulator does not reproduce cloud IAM or Storage object-generation behavior and never writes production tables.

`POSTGRES_PASSWORD` must remain configured in `.env` for Compose interpolation.

### Continuous Integration

[GitHub Actions](https://github.com/harshitharavi26/ridepulse/actions/workflows/tests.yml) runs both the correctness suite and Pub/Sub emulator verification on each push.

## Deploy to Google Cloud Run

The following instructions deploy RidePulse into the existing team project.

Cloud operations require authorized access and can incur charges. Run the commands from the repository root using Bash or Zsh.

For a different Google Cloud project, provision equivalent resources and adapt the project constants in `scripts/cloud_support.py` before using the session helpers.

### Infrastructure and Permissions

The existing project has the following prerequisites. This repository is not a complete Terraform infrastructure provisioner.

| Resource | Required Configuration |
|---|---|
| Enabled APIs | Cloud Run, Cloud Build, Artifact Registry, Storage, Cloud SQL Admin, Memorystore Redis, Pub/Sub, Scheduler, Secret Manager, Logging and Monitoring |
| Container Registry | `ridepulse-containers` in `us-central1` |
| Raw/Build Storage | `ridepulse-dcs-2026-data-42502534899`; build sources under `build-source/` |
| PostgreSQL | Instance `ridepulse-postgres`, database `ridepulse`, login `ridepulse_app` |
| Database Secret | `ridepulse-db-password` in Secret Manager |
| Network/Cache | Regional `default` network and subnet; private Basic 1 GiB Redis instance `ridepulse-cache` |
| Queue | `ridepulse-tasks`, push subscription `ridepulse-worker-push`, dead-letter topic `ridepulse-dead-letter`, inspection subscription `ridepulse-dead-letter-dev` |
| Runtime Identity | `ridepulse-worker@ridepulse-dcs-2026.iam.gserviceaccount.com` |
| Push Identity | `ridepulse-pubsub-push@ridepulse-dcs-2026.iam.gserviceaccount.com` |
| Scheduled Jobs | Status collector every five minutes; metadata collector daily |

The PostgreSQL object owner must apply SQL migrations `001`, `008`, and `010` using `ON_ERROR_STOP` and refresh existing trip aggregates with `scripts/refresh_aggregates.py` after migration.

Required permissions:

- Deploying user: Cloud Run deployment, runtime service-account act-as, Cloud Build submission, source-upload access, and resource management for session start/stop.
- Build identity: Artifact Registry write access.
- Runtime identity: Cloud SQL Client, secret access, raw-object read access, and Run Invoker on the private API.
- Collector identity: Storage object-create and Pub/Sub Publisher access.
- Pub/Sub push identity: Run Invoker on the worker.
- Pub/Sub service agent: Token-creation and dead-letter forwarding permissions.
- Scheduler identity: Permission to execute collector jobs.

Retain the configured retry and dead-letter policies. Cloud IAM access does not grant PostgreSQL DDL ownership.

The benchmark schema is only required for experiments. See [RUNBOOK.md](RUNBOOK.md) for migration ownership and troubleshooting.

### 1. Authenticate and Configure

Use a Google account that has access to the existing project and matches `ACCOUNT` in `scripts/cloud_support.py`.

```sh id="ridepulse-auth"
RP_ACCOUNT=you@example.edu
gcloud auth login "$RP_ACCOUNT"

# Explicit flags leave unrelated gcloud defaults unchanged.
rp_gcloud() {
  gcloud --account="$RP_ACCOUNT" \
    --project=ridepulse-dcs-2026 \
    --billing-project=ridepulse-dcs-2026 "$@"
}

RP_PROJECT=ridepulse-dcs-2026
RP_REGION=us-central1
RP_BUCKET=ridepulse-dcs-2026-data-42502534899
RP_RUNTIME_SA="ridepulse-worker@${RP_PROJECT}.iam.gserviceaccount.com"
RP_SQL="${RP_PROJECT}:${RP_REGION}:ridepulse-postgres"
RP_IMAGES="${RP_REGION}-docker.pkg.dev/${RP_PROJECT}/ridepulse-containers"

# Use a new tag for each build.
RP_TAG="submission-$(date -u +%Y%m%dT%H%M%SZ)"
```

### 2. Start the Cloud SQL Auth Proxy

Install the official [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy) binary as `cloud-sql-proxy` on PATH.

In a second terminal, use the same account and keep the proxy running:

```sh id="ridepulse-proxy"
RP_ACCOUNT=you@example.edu

CLOUDSDK_CORE_ACCOUNT="$RP_ACCOUNT" cloud-sql-proxy \
  --gcloud-auth \
  --quota-project=ridepulse-dcs-2026 \
  --port=5434 \
  ridepulse-dcs-2026:us-central1:ridepulse-postgres
```

### 3. Resume the Existing Backend

Return to the first terminal:

```sh id="ridepulse-session-start"
.venv/bin/python scripts/session.py start

RP_REDIS_HOST=$(rp_gcloud redis instances describe ridepulse-cache \
  --region="$RP_REGION" --format='value(host)')
```

The helper starts SQL, creates Redis if absent, configures the API cache address, restores authenticated push delivery, and enables and runs collectors.

It expects existing services, jobs, and queue resources and does not reimport historical trips.

### 4. Build and Deploy Containers

```sh id="ridepulse-deploy"
rp_gcloud builds submit . --config=infra/cloudbuild.yaml \
  --substitutions="_TAG=$RP_TAG" \
  --gcs-source-staging-dir="gs://${RP_BUCKET}/build-source"

# Worker service
rp_gcloud run deploy ridepulse-worker \
  --image="$RP_IMAGES/ridepulse-worker:$RP_TAG" --region="$RP_REGION" \
  --service-account="$RP_RUNTIME_SA" --set-cloudsql-instances="$RP_SQL" \
  --set-secrets=DB_PASSWORD=ridepulse-db-password:latest \
  --set-env-vars="GOOGLE_CLOUD_PROJECT=$RP_PROJECT,RIDEPULSE_BUCKET=$RP_BUCKET,INSTANCE_CONNECTION_NAME=$RP_SQL,DB_NAME=ridepulse,DB_USER=ridepulse_app,RIDEPULSE_MAINTAIN_AGGREGATES=true" \
  --cpu=1 --memory=512Mi --concurrency=1 --timeout=300 \
  --min=0 --min-instances=0 --max-instances=8 --no-allow-unauthenticated

# API service
rp_gcloud run deploy ridepulse-api \
  --image="$RP_IMAGES/ridepulse-api:$RP_TAG" --region="$RP_REGION" \
  --service-account="$RP_RUNTIME_SA" --set-cloudsql-instances="$RP_SQL" \
  --set-secrets=DB_PASSWORD=ridepulse-db-password:latest \
  --set-env-vars="INSTANCE_CONNECTION_NAME=$RP_SQL,DB_NAME=ridepulse,DB_USER=ridepulse_app,DB_POOL_SIZE=1,DB_STATEMENT_TIMEOUT_MS=20000,REDIS_URL=redis://${RP_REDIS_HOST}:6379/0" \
  --network=default --subnet=default --vpc-egress=private-ranges-only \
  --execution-environment=gen2 --cpu=1 --memory=512Mi --concurrency=8 \
  --timeout=60 --min=0 --min-instances=0 --max-instances=10 \
  --no-allow-unauthenticated

# Retrieve private API URL
RP_API_URL=$(rp_gcloud run services describe ridepulse-api \
  --region="$RP_REGION" --format='value(status.url)')

# Dashboard service
rp_gcloud run deploy ridepulse-dashboard \
  --image="$RP_IMAGES/ridepulse-dashboard:$RP_TAG" --region="$RP_REGION" \
  --service-account="$RP_RUNTIME_SA" \
  --set-env-vars="API_BASE_URL=$RP_API_URL,API_AUTH_AUDIENCE=$RP_API_URL" \
  --cpu=1 --memory=512Mi --concurrency=10 --timeout=300 \
  --min=0 --min-instances=0 --max-instances=2 --no-allow-unauthenticated

# Update existing collector jobs without executing them.
for RP_JOB in ridepulse-status-collector ridepulse-metadata-collector; do
  rp_gcloud run jobs update "$RP_JOB" --region="$RP_REGION" \
    --image="$RP_IMAGES/ridepulse-collector:$RP_TAG"
done
```

Only enable incremental aggregate maintenance when the aggregate watermark is aligned. A new database with imported facts must refresh its aggregates first.

Keep the dashboard's API authentication audience identical to the private API URL. The dashboard receives no SQL password.

### 5. Verify and Access the Application

Wait for the collectors started by the session helper to finish.

```sh id="ridepulse-verify"
.venv/bin/python scripts/verify_serving.py --require-fresh

rp_gcloud run services proxy ridepulse-dashboard \
  --region="$RP_REGION" --port=8502
```

Open [localhost:8502](http://localhost:8502).

Verification checks SQL-backed analytics, fresh observations for both cities, and repeated Redis cache hits.

For an explicitly historical walkthrough that permits stale station observations, use:

```sh id="ridepulse-history"
.venv/bin/python scripts/verify_serving.py --require-cache
```

These verification commands do not start cloud resources.

For a newly provisioned monitoring environment:

```sh id="ridepulse-monitoring"
.venv/bin/python scripts/setup_monitoring.py
```

This requires Logs Configuration Writer and Monitoring permissions.

### 6. Pause the Cloud Backend

After closing the dashboard and proxy:

```sh id="ridepulse-session-stop"
.venv/bin/python scripts/session.py stop --delete-cache
.venv/bin/python scripts/session.py status
```

The helper disables publication, detaches push delivery, stops Cloud SQL, and deletes disposable Redis resources while preserving database facts and archived raw objects.

The last verified shutdown state on November 15, 2026 was:

- Cloud SQL stopped with activation policy `NEVER`.
- Redis instance deleted.
- Private Cloud Run deployments retained with minimum instances zero.
- Raw archival collection remains scheduled.

Do not enable delivery against a stopped database.

Cloud Run minimum instances zero does not automatically stop Cloud SQL or Redis. Retained storage and scheduled archival collection may continue to incur charges.

The project uses a USD 50/month account-level budget with alerts at 50%, 90%, 100%, and 150%. Budget alerts do not enforce a spending cap.

## Performance Evaluation

RidePulse was evaluated for worker scalability, Redis cache performance, and failure recovery.

The results demonstrate the benefits of caching and duplicate-safe ingestion while identifying shared database constraints that limit worker scalability. A separate 800,000-row pilot performed worse as worker concurrency increased.

Detailed experimental methodology, benchmark results, limitations, and visualizations are available in:

- [Experimental Evaluation](EXPERIMENTS.md)
- [Results Summary](experiments/results/summary.md)
- [Raw Experiment Results](experiments/results/)
- [Worker Scaling Chart](experiments/results/worker-scaling.png)
- [API Cache Comparison](experiments/results/api-cache-comparison.png)

## Documentation

| Document | Description |
|---|---|
| [API.md](API.md) | REST endpoints, query semantics, cache behavior and local configuration |
| [RUNBOOK.md](RUNBOOK.md) | Cloud operations, monitoring, troubleshooting and session management |
| [EXPERIMENTS.md](EXPERIMENTS.md) | Experimental methodology, benchmarks and reproducibility |
| [Experiment Results](experiments/results/) | Raw evidence, evaluation results, logs and visualizations |

