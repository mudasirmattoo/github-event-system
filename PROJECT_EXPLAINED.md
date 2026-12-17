# GitHub Event Processing System

## Project Overview

I built a distributed GitHub event-processing system that receives webhook events, queues them for asynchronous processing, retries transient failures, moves permanently failed events to a dead-letter queue, stores lifecycle information, and exposes the event pipeline through a real-time dashboard.

This project demonstrates event-driven architecture and concepts commonly used in CI/CD platforms, deployment automation, GitHub integrations, audit platforms, and distributed microservices.

## 60-Second Interview Explanation

> I built an event-driven GitHub webhook processing system using Go. GitHub sends events to an API endpoint, where the delivery metadata is validated and stored in PostgreSQL. The API then serializes the event and publishes it to a Redis queue. A pool of Go worker processes consumes those events concurrently and applies retries with exponential backoff.
>
> Successfully processed events are marked as complete and stored in PostgreSQL. Failed events are retried three times and then moved to a Redis dead-letter queue. Redis also stores processed GitHub delivery IDs so duplicate deliveries can be detected and ignored.
>
> A dashboard built with HTML and JavaScript polls the API every five seconds to show event statistics, pipeline state, status filtering, retry counts, and timestamped logs. The application runs with Docker Compose locally or can be deployed to AWS EKS using Kubernetes, Terraform, ECR, and an Application Load Balancer.

## Main Use Cases

GitHub can send webhooks for events such as:

- Code pushes
- Pull requests
- Issue creation or updates
- Releases
- Branch deletion
- Repository activity

Instead of processing an event synchronously inside the webhook request, this system accepts it quickly and delegates processing to a queue. This provides:

- Faster webhook responses
- Independent API and worker scaling
- Backpressure handling
- Automatic retries
- Duplicate-event protection
- Auditable processing history
- Separation of ingestion and processing

In a real environment, the system could trigger:

- CI/CD pipelines
- Slack or email notifications
- Jira ticket creation
- Audit-log updates
- Deployment status updates
- Workflows in downstream services

## Architecture

```mermaid
flowchart LR
    G[GitHub] -->|POST /webhook| A[Go API]
    A -->|Store pending event| P[(PostgreSQL)]
    A -->|LPUSH event JSON| R1[(Redis main queue)]
    R1 -->|BRPOP| W[Go workers]
    W -->|Success| P
    W -->|Retry| R2[(Redis retry queue)]
    R2 -->|Worker consumes| W
    W -->|Maximum retries reached| D[(Redis dead-letter queue)]
    W -->|Append logs| P
    F[HTML dashboard] -->|GET /events| A
    F -->|GET event logs| A
```

| Component | Responsibility |
|---|---|
| GitHub | Generates webhook events |
| Go API | Receives, normalizes, stores, and queues events |
| PostgreSQL | Stores event state and lifecycle logs |
| Redis main queue | Decouples ingestion from processing |
| Go workers | Process events and handle retries |
| Redis retry queue | Stores events awaiting retry |
| Redis DLQ | Stores events that exceeded retry limits |
| Redis processed set | Stores successfully processed delivery IDs |
| Frontend | Displays event statistics and processing history |
| Docker Compose | Runs the complete system locally |
| Kubernetes/EKS | Orchestrates containers in AWS |
| Terraform | Provisions AWS infrastructure |

## End-to-End Request Flow

### 1. GitHub Sends a Webhook

GitHub sends an HTTP `POST` request to:

```text
/webhook
```

Relevant headers include:

- `X-GitHub-Event`: Event type, such as `push`
- `X-GitHub-Delivery`: Unique delivery identifier

Example payload fields used by the application include:

```text
repository.name
repository.full_name
ref
pusher.name
commits[0].id
commits[0].message
commits[0].timestamp
compare
```

The API converts a branch reference such as:

```text
refs/heads/main
```

into:

```text
main
```

### 2. API Receives and Normalizes the Event

The API uses:

- Go
- Gin
- PostgreSQL SQL driver
- Redis Go client
- CORS middleware

It performs the following steps:

1. Reads the raw JSON body.
2. Parses the JSON payload.
3. Extracts repository, branch, pusher, commit, and timestamp information.
4. Reads the event type and delivery ID from headers.
5. Creates a normalized event object.
6. Inserts the event into PostgreSQL with `pending` status.
7. Appends lifecycle logs.
8. Publishes the event to Redis.
9. Returns HTTP 200 to GitHub.

The webhook response is:

```json
{
  "message": "Webhook received"
}
```

Returning 200 quickly tells GitHub that delivery was accepted. Processing occurs asynchronously after the webhook response.

### 3. Event Is Stored in PostgreSQL

The `events` table stores the event as the durable system of record.

| Column | Purpose |
|---|---|
| `delivery_id` | Unique GitHub delivery identifier |
| `event_type` | Push, pull request, issue, and so on |
| `repo` | Short repository name |
| `branch` | Branch name |
| `message` | First commit message |
| `status` | `pending`, `retry`, `success`, or `failed` |
| `retry_count` | Number of retry attempts |
| `logs` | Timestamped processing history |
| `created_at` | Initial receipt time |
| `updated_at` | Last status or log update |

The `delivery_id` is the primary key. Repeated database inserts use:

```sql
ON CONFLICT (delivery_id) DO NOTHING
```

Indexes exist for:

- Status
- Repository
- Creation time

A PostgreSQL trigger automatically updates `updated_at` when a row changes.

### 4. Event Is Published to Redis

The API serializes the normalized event as JSON and performs:

```text
LPUSH github_events_queue eventJSON
```

Redis is suitable for the queue because it:

- Has low latency
- Supports atomic list operations
- Decouples the API from workers
- Allows multiple workers to consume work
- Supports separate retry and dead-letter queues

### 5. Workers Consume the Event

The worker service starts a configurable number of Go goroutines:

- Default: 5 workers
- Kubernetes deployment: 3 worker replicas
- Kubernetes could provide up to 15 internal worker goroutines

Workers use Redis blocking pop:

```text
BRPOP github_events_queue retry_queue
```

The main worker loop sends events into a buffered Go channel, and worker goroutines process events concurrently:

```text
Redis → worker loop → jobs channel → worker goroutines
```

The worker unmarshals the JSON and extracts the retry state, delivery ID, commit message, repository, and event details.

### 6. Duplicate Events Are Detected

Before processing a new event, the worker checks:

```text
SISMEMBER processed_events delivery_id
```

The Redis `processed_events` set contains delivery IDs that completed successfully.

- If present, processing is skipped.
- If absent, processing begins.

After success, the worker executes:

```text
SADD processed_events delivery_id
```

This provides delivery-ID-based idempotency for GitHub webhooks.

### 7. Processing Can Succeed, Retry, or Fail

#### Success

On success, the worker:

1. Appends a success log.
2. Updates PostgreSQL status to `success`.
3. Adds the delivery ID to the processed set.
4. Appends a final completion log.

#### Retry

When processing fails:

- The retry count increments.
- `is_retry` becomes true.
- The updated event is pushed to `retry_queue`.
- PostgreSQL status becomes `retry`.
- A timestamped log is added.

Current delays use exponential backoff:

| Attempt | Delay |
|---|---|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |

The project also intentionally fails commit messages containing `fail`. Random failure simulation is used for demonstrations:

- 75% failure chance on the initial attempt
- 70% failure chance on retry attempts

In a real system, this simulated failure logic would be replaced with actual downstream processing or external API calls.

#### Dead-Letter Queue

After three failed retry attempts:

1. The event is serialized.
2. It is pushed to `dead_letter_queue`.
3. PostgreSQL status becomes `failed`.
4. The log records that the maximum retry count was reached.

DLQ events can support manual investigation, replay, alerting, or recovery.

## Database and Redis Responsibilities

### PostgreSQL

PostgreSQL is the durable system of record. It stores:

- Event metadata
- Status
- Retry count
- Lifecycle logs
- Timestamps

### Redis

Redis handles transient processing state:

- Main queue
- Retry queue
- Dead-letter queue
- Processed delivery IDs

This separates durable event history from asynchronous work.

## Dashboard

The frontend is a static HTML application styled with Tailwind CSS and JavaScript.

It provides:

- Total event count
- Success count
- Failed count
- Retrying count
- Status filtering
- Repository and branch information
- Commit message
- Retry count
- Delivery ID
- Timestamp
- Pipeline visualization
- Timestamped log modal
- Automatic refresh every five seconds

The dashboard uses HTTP polling rather than WebSockets or Server-Sent Events.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/webhook` | Receive GitHub webhook events |
| `GET` | `/events` | List events for the dashboard |
| `GET` | `/events/:id/logs` | Retrieve logs for a delivery |
| `GET` | `/` | Serve the dashboard |

## Docker Compose Setup

Docker Compose runs:

- PostgreSQL
- Redis
- Go API
- Go worker
- Nginx frontend

| Service | Local Address |
|---|---|
| Frontend | `localhost:3000` |
| API | `localhost:8081` |
| PostgreSQL | `localhost:5433` |
| Redis | `localhost:6380` |

Named Docker volumes preserve PostgreSQL and Redis data. Health checks ensure dependent services are healthy before applications start.

The SQL initialization script creates:

- The events table
- Status, repository, and time indexes
- The `updated_at` trigger
- Sample records

## Kubernetes Setup

### API

- 1 replica
- NodePort service on port 8080
- Environment variables sourced from Kubernetes Secrets
- Container image stored in Amazon ECR

### Worker

- 3 replicas
- Each replica starts five internal goroutines
- Environment variables sourced from Kubernetes Secrets
- Container image stored in Amazon ECR

### PostgreSQL

- 1 deployment
- SQL initialization supplied through a ConfigMap
- Cluster-internal service on port 5432

### Redis

- 1 deployment
- Cluster-internal service on port 6379

### Frontend

- 1 Nginx deployment
- Serves static HTML and JavaScript
- NodePort service on port 80

## AWS Load Balancer and Ingress

The Kubernetes Ingress uses the AWS Load Balancer Controller and provisions an internet-facing Application Load Balancer.

Routing is:

```text
/webhook  → API
/events/* → API
/         → Frontend
```

The same public endpoint can therefore serve:

- GitHub webhooks
- Dashboard API requests
- The static dashboard

The health check uses `/events`, and target mode is IP-based, allowing the ALB to route directly to pod IP addresses.

## Terraform Infrastructure

The Terraform project creates AWS infrastructure for EKS.

It includes:

- AWS provider in `us-east-1`
- VPC module
- Security group module
- EKS module
- ECR repository
- ECR repository policy

The EKS configuration uses:

- Kubernetes 1.31
- Amazon Linux 2023 managed nodes
- `t3.medium` instances
- 1 minimum node
- 2 desired nodes
- 3 maximum nodes
- Public and private endpoint access
- VPC CNI addon

Docker images are pushed to Amazon ECR and referenced from Kubernetes manifests.

## Design Decisions

### Why Redis?

Redis provides a low-latency queue and supports separate retry and dead-letter queues. It also provides a straightforward location for processed delivery IDs.

### Why PostgreSQL?

PostgreSQL provides durable event history, relational querying, primary-key constraints, and timestamped status updates.

### Why Separate API and Workers?

The API can scale for webhook traffic while workers scale according to processing demand. Slow downstream processing does not block webhook receipt.

### Why Delivery ID for Idempotency?

GitHub supplies `X-GitHub-Delivery`, allowing repeated deliveries of the same webhook to be identified reliably.

### Why Exponential Backoff?

Repeated immediate retries can overload a failing dependency. Backoff gives the dependency time to recover and spreads retry traffic over time.

### Why a Dead-Letter Queue?

After a fixed retry count, continuing retries can waste resources. The DLQ preserves events for manual recovery or alerting.

## Potential Interview Questions

### What was the biggest challenge?

> The biggest challenge was modeling asynchronous failures correctly. It required keeping state consistent across PostgreSQL and Redis while preserving event history and retry information. I used GitHub delivery IDs as deduplication keys and recorded a timestamped log for every processing stage.

### How would the system scale?

> The API is stateless and can scale horizontally. Redis can distribute work across workers. Worker replicas and goroutines can increase according to queue depth and processing demand. Database and Redis capacity become the next bottlenecks. In AWS, I would use RDS and ElastiCache or replace Redis queues with Amazon SQS or Kafka for stronger delivery guarantees.

### How does idempotency work?

> GitHub's `X-GitHub-Delivery` header is used as an idempotency key. The worker checks whether the ID exists in a Redis set before processing and adds it after successful processing. Repeated deliveries are therefore skipped.

### How does retry work?

> Initial processing failures increment the retry count and push the event to a retry queue. A worker processes retries with 1-second, 2-second, and 4-second delays. After the third failed retry, the event moves to the dead-letter queue and receives `failed` status.

### What would you change for production?

> I would verify GitHub signatures, use typed payload validation, implement acknowledgment-based queues, add an outbox pattern, move backoff to a dedicated scheduler, make deduplication atomic, use managed PostgreSQL and Redis, add metrics and distributed tracing, and deploy through CI/CD using Helm or Kustomize.

## Production Limitations

### GitHub Signature Verification

The API does not validate `X-Hub-Signature-256`. A production implementation should compute an HMAC-SHA256 signature over the raw body and reject invalid signatures.

### Database/Outbox Pattern

The API separately writes PostgreSQL and Redis. A failure between those operations can leave state inconsistent. A transactional outbox or durable broker would improve reliability.

### Queue Reliability

Redis lists do not provide acknowledgment and visibility timeout semantics. Worker crashes can result in lost work. Amazon SQS, RabbitMQ, Kafka, or a replicated Redis configuration could improve delivery guarantees.

### Retry Blocking

A worker calls `time.Sleep()` inside a processing goroutine. This means it cannot process other jobs during the delay. Retries should instead be scheduled by a dedicated retry queue or delayed-job mechanism.

### Payload Validation

The API uses direct type assertions on `map[string]interface{}` values. Malformed payloads could cause panics. Typed Go structures and required-field validation would be safer.

### Stateful Infrastructure

PostgreSQL and Redis do not currently use:

- PersistentVolumeClaims
- StatefulSets
- Replication
- Backup policies
- Resource requests and limits

Production deployments could use RDS and ElastiCache or persistent Kubernetes stateful workloads.

### Security

The current database password and Kubernetes credential examples are not suitable for a real production environment. A secret manager, least-privilege RBAC, secret rotation, TLS, and network policies should be used.

## Strong Project Summary

> This project demonstrates event-driven architecture, asynchronous processing, queue-based decoupling, horizontal worker scaling, retries, exponential backoff, dead-letter handling, idempotency, PostgreSQL persistence, Redis queues, Docker containerization, Kubernetes orchestration, Terraform infrastructure, AWS ECR, EKS, and Application Load Balancer routing.
