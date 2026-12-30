# NourishGenie — Infrastructure and Observability

**Containerised microservices, private networking, data lifecycle management, reliability and operational diagnostics.**

[System documentation](README.md) · [API Gateway](api-gateway.README.md) · [Auth Service](auth_service.README.md) · [User Service](user_service.README.md) · [Image Service](image_service.README.md) · [Subscription Service](subscription_service.README.md) · [Email Service](email_service.README.md) · [Android](android.README.md) · [iOS](ios.README.md)

NourishGenie uses independently deployed backend services on Railway, a shared API gateway for its native mobile applications, PostgreSQL for persistent records, Redis for transient state and caching, and a separate scheduled food-reference worker. The architecture separates request processing from scheduled ingestion so that importing nutrition reference data does not become part of the mobile request path.

**Documentation updated: 30 December 2026.**

**Evidence and scope:** This document is based on the supplied Dockerfiles, service applications, gateway and metrics modules, database recovery patches, catalogue and cache implementation packages, earlier system documentation, and December 2026 deployment logs and database query results. Configured defaults are not necessarily production overrides. The live Railway project, complete PgBouncer configuration, Prometheus scrape configuration, Grafana dashboards, Nginx configuration, backup policy and network access rules have not been independently inspected.

## Contents

- [1. Deployment architecture](#1-deployment-architecture)
- [2. Service inventory](#2-service-inventory)
- [3. Container lifecycle and migrations](#3-container-lifecycle-and-migrations)
- [4. PostgreSQL and connection management](#4-postgresql-and-connection-management)
- [5. Redis and meal-period caching](#5-redis-and-meal-period-caching)
- [6. Scheduled food-reference pipeline](#6-scheduled-food-reference-pipeline)
- [7. External integrations](#7-external-integrations)
- [8. Configuration and security boundaries](#8-configuration-and-security-boundaries)
- [9. Health and availability](#9-health-and-availability)
- [10. Structured logging and error correlation](#10-structured-logging-and-error-correlation)
- [11. Metrics and monitoring](#11-metrics-and-monitoring)
- [12. Operational troubleshooting](#12-operational-troubleshooting)
- [13. Deployment, rollback and recovery](#13-deployment-rollback-and-recovery)
- [14. Verification and engineering evidence](#14-verification-and-engineering-evidence)
- [15. Known limitations and roadmap](#15-known-limitations-and-roadmap)

## 1. Deployment architecture

### 1.1. Logical architecture

```mermaid
flowchart TB
    IOS["iOS · SwiftUI"] --> EDGE["Public domain / Cloudflare edge"]
    AND["Android · Jetpack Compose"] --> EDGE
    EDGE --> GW["API Gateway · Node.js"]
    subgraph R["Railway · application environment"]
        GW --> AUTH["Auth Service"]
        GW --> USER["User Service"]
        GW --> IMG["Image Service"]
        GW --> SUB["Subscription Service"]
        AUTH --> EMAIL["Email Service · internal"]
        AUTH --> PG[("PostgreSQL")]
        USER --> PG
        SUB --> PG
        AUTH --> REDIS[("Redis")]
        USER --> REDIS
        GW --> REDIS
        IMG --> REDIS
        EMAIL --> REDIS
        CRON["Catalogue worker · scheduled"] --> PG
        IMG --> OBJ[("MinIO / object storage")]
    end
    USER --> AI["OpenAI"]
    IMG --> AI
    CRON --> USDA["USDA FoodData Central"]
    SUB --> STORE["Apple / Google store services"]
    EMAIL --> MAIL["Cloudflare Email Sending"]
```

This is a logical dependency diagram, not a physical network inventory. It does not assert the number of replicas, public visibility of individual services, the precise proxy chain, or where a connection pooler sits in each service's database path. The original system documentation identifies Cloudflare as the public edge and Railway as the application platform.

### 1.2. Deployment principles

- Each request-serving microservice has its own application lifecycle.
- Native clients use a common service-prefixed API rather than calling internal infrastructure directly.
- Internal service and datastore connections use configured private network addresses.
- Persistent application records remain separate from transient cache state.
- Database migrations occur before application startup where configured.
- Scheduled catalogue ingestion has its own execution lifecycle and privileges.
- Monitoring and recovery must preserve authentication, allergy-policy and entitlement boundaries.

The historical local Docker Compose configuration is not evidence of the production Railway topology. No Kubernetes, Docker Swarm or additional cloud platform is required by the reviewed deployment approach.

## 2. Service inventory

| Component | Runtime | Default port | Operational responsibility |
| --- | --- | ---: | --- |
| API Gateway | Node.js / Express | 8080 | Routing, traffic policy, request correlation and gateway metrics |
| Auth Service | Python / FastAPI / Uvicorn | 8081 | Authentication, token lifecycle, account recovery and account security |
| User Service | Python / Flask / Gunicorn | 8082 | User data, meals, goals, analytics, achievements and allergy policy |
| Image Service | Python / Flask / Gunicorn | 8083 | AI-powered image and food analysis |
| Subscription Service | Python / Flask / Gunicorn | 8084 | Native store purchase verification and subscription entitlements |
| Email Service | Python / Flask | 8085 | Internal transactional email processing |
| Catalogue worker | Python, user-service image | None | Scheduled USDA import, draft ingestion and catalogue audit |
| PostgreSQL | Relational datastore | Configured | Durable application and reference data |
| Redis | In-memory datastore | Configured | Cache, rate limiting, transient coordination and Pub/Sub |
| MinIO | Object storage | Configured | Supported object/image storage integration |

Ports are source defaults, not a declaration that the ports are exposed to the internet. PgBouncer is part of the project’s documented database connection architecture; the precise routing and pooling configuration need deployment verification.

The catalogue worker uses the user-service build context. It is a separate Railway service, not a second HTTP application embedded in the user-service Gunicorn workers.

## 3. Container lifecycle and migrations

### 3.1. Container implementation

The supplied Python service Dockerfiles use Python 3.11 slim images, install dependencies from requirements files, copy service-local application code, and run as a non-root application user. The services bind on IPv6-compatible addresses, matching the private-network deployment approach described in the existing project documentation.

| Service | Source runtime defaults | Startup behaviour in supplied Dockerfile |
| --- | --- | --- |
| Auth | Uvicorn, two workers | Initialise database, apply migrations, start server |
| User | Gunicorn gthread, four workers × eight threads | Initialise database, apply migrations, start server |
| Subscription | Gunicorn gthread, two workers × sixteen threads | Initialise database, apply migrations, start server |
| Image | Gunicorn, four workers × two threads | Start server; no database migration chain in its shown CMD |

The Gateway and Email Service runtime settings are described in their individual READMEs. Their current Dockerfiles were not supplied for this revision.

The Python Dockerfiles include HTTP health checks using IPv6 loopback with an IPv4 loopback fallback. The shown settings use a 30-second interval, five-second timeout, 30-second initial grace period and three retries. Railway's selected healthcheck configuration is a separate deployment setting and must be checked independently.

### 3.2. Web service startup

```mermaid
flowchart TD
    A["Container starts"] --> B["Initialise database where required"]
    B --> C["Run versioned migrations"]
    C --> D{"Migration successful?"}
    D -->|Yes| E["Start application server"]
    D -->|No| F["Exit; investigate startup failure"]
    E --> G["HTTP health probe and application traffic"]
```

The user-service startup command uses an explicit success chain between database initialisation, migration execution and Gunicorn. Its migration runner acquires a PostgreSQL advisory lock, checks the migration ledger, skips applied migrations and releases the lock. This reduces concurrent execution of the same migrations during overlapping starts.

The December deployment logs showed migrations completing successfully, including the reviewed recipe catalogue and presentation migrations. Later reference-catalogue changes introduced a separate versioned food-reference migration. Schema creation alone does not populate recipe or nutrition records.

### 3.3. Concurrency and resource management

The worker/thread combinations are defaults, not measured capacity. Each process can maintain its own connection pool and client sessions; increasing application workers, threads or Railway replicas has a corresponding effect on database demand, memory and outbound concurrency.

Capacity changes should be reviewed against database pool limits, PgBouncer limits if used, provider quotas, Redis latency and measured request durations. A longer server timeout is not a substitute for bounded dependency timeouts.

## 4. PostgreSQL and connection management

### 4.1. Data separation

| Schema or domain | Responsibilities |
| --- | --- |
| `public` | Application data, including user preferences, user food allergies, food entries, analytics and subscription-related tables |
| `meal_catalog` | Reviewed recipe releases and evidence; separate allergen registry and versioned food-reference datasets |
| `meal_catalog_draft` | Unreviewed USDA discovery jobs, candidates and reference snapshots |
| Migration ledger | Records applied schema migrations |

The shared database design does not require treating all tables as equally accessible. Users' declared allergies belong in their account-specific records. Regulatory reference categories, nutrition datasets and reviewed recipe assessments have different meanings and lifecycles.

### 4.2. Connection ownership

The project uses PostgreSQL connection pools rather than creating a fresh connection for every request. The supplied recovery implementation includes bounded acquisition waits, cleanup of failed connections and transaction rollback/return behaviour. Auth uses its own asynchronous database connection path; the user-service recovery pool uses psycopg2.

For the supplied user-service recovery implementation, the source defaults are `DB_POOL_MIN=2`, `DB_POOL_MAX=20` and `DB_POOL_ACQUIRE_TIMEOUT=5` seconds. Actual Railway values may override these, and other services use different pool implementations.

A planning bound for application-side connections is:

```text
per-service connection ceiling ≈ replicas × processes per replica × pool maximum
```

This is not the number of active SQL statements or backend PostgreSQL sessions. Include other pools, migrations and maintenance connections in capacity planning. PgBouncer, when configured, has its own client/server connection limits and pooling semantics.

### 4.3. Recovery behaviour

The December recovery work targeted stale connections, pool saturation and read failures. Retry only operations whose semantics permit retrying; writes with an uncertain commit outcome must not be blindly repeated. Pool exhaustion should return a controlled temporary error rather than leak connections or expose internal exception details.

Connection recovery must not bypass a failed allergy record lookup, authentication decision or subscription verification. During dependency unavailability, services should return an accurate domain error rather than a fabricated successful result.

## 5. Redis and meal-period caching

### 5.1. Shared infrastructure, separate uses

Redis is used for multiple supported purposes across the application:

- Gateway rate-limit coordination where configured.
- Authentication and account-recovery transient state.
- Personalised meal-suggestion caching and single-flight generation.
- Food-reference/API lookup caching in the relevant integration.
- Internal notification Pub/Sub and temporary delivery status.

Cache entries are not durable user records. Redis Pub/Sub is not a durable delivery queue, and a successful publication does not prove an email arrived.

### 5.2. Time-aware meal caching

The December meal cache upgrade prevents reopening a screen from unnecessarily requesting new OpenAI generations. The backend stores successful meal batches using a scoped Redis key; native clients can retain valid results during navigation.

| Meal | User-local period | Expiry boundary |
| --- | --- | --- |
| Breakfast | 05:00–10:59 | 11:00 |
| Lunch | 11:00–15:59 | 16:00 |
| Dinner | 16:00–21:59 | 22:00 |
| Snack | 22:00–04:59 | 05:00 next day |

The expiry is tied to the requested meal period in the user's IANA time zone. Preloading an upcoming meal uses its relevant future boundary. Reading a cached batch does not extend its lifetime. In the supplied implementation an absent or invalid time zone can bypass this cache rather than assuming a user's location.

```mermaid
flowchart TD
    A["Authenticated meal request"] --> B["Resolve current preferences and eligibility"]
    B --> C["Build scoped cache identity"]
    C --> D{"Valid Redis result?"}
    D -->|Yes| E["Return cached suggestions after current checks"]
    D -->|No| F["Acquire single-flight lease"]
    F --> G["Generate, screen and enrich candidates"]
    G --> H["Recheck current preference and policy state"]
    H --> I{"Valid results?"}
    I -->|Yes| J["Store until meal boundary; return batch"]
    I -->|No| K["Return appropriate domain error"]
```

Cache identity incorporates account scope, meal period, time zone, delivery mode, policy revision, preferences, language, model and relevant configuration. It does not put the raw allergy list or user ID into the key. Cached output nevertheless contains personalised information and must receive the appropriate access and retention protections.

The single-flight coordination limits duplicate model calls across workers. The reviewed implementation allows followers to wait up to 35 seconds, with a 110-second lease. Only the lease owner can publish its generated batch. Redis outages can cause an uncached generation path or a retryable coordination error; exact behaviour depends on the failure phase. Failed or empty batches are not cached.

Cached suggestions are not allergy verification. Current profile and policy checks still apply. A preference change or policy revision changes the cache identity; a new meal period naturally expires the previous batch. Normal food logging does not have to regenerate all other suggestions in the same window.

### 5.3. Operational benefit

On 30 December 2026 the inspected logs showed a breakfast batch stored in Redis and a subsequent Android cache hit at 09:06 GMT. The user also confirmed that the cache worked. This is observed application behaviour, not a quantified cost-saving or latency benchmark.

## 6. Scheduled food-reference pipeline

### 6.1. Separate reference and recipe lifecycles

The scheduled worker imports nutrition-reference data and maintains unreviewed discovery records. It does not automatically authorise recipes for allergy-sensitive use. The GOV.UK allergen registry defines a set of declaration categories; USDA FoodData Central supplies reference food composition data. Neither source establishes that an arbitrary AI-generated recipe is safe for an individual with allergies.

```mermaid
flowchart LR
    U["USDA archives"] --> W["Scheduled bulk importer"]
    W --> V["Validate structure, IDs and nutrition"]
    V --> P["Atomic reference release"]
    P --> F[("Active food-reference data")]
    F --> M["Nutrition lookup / enrichment"]
    G["GOV.UK category source"] --> R[("Allergen registry")]
    R --> A["Allergy taxonomy"]
    D["Unreviewed candidates"] --> Q["Independent review required"]
    Q -.-> C[("Reviewed recipe catalogue")]
```

Existing reviewed-recipe release tables remain available for future evidence-backed recipes. The current screened AI idea delivery mode does not require pretending those tables contain approved records; it remains distinct from a reviewed recipe release.

### 6.2. Railway worker configuration

The supplied deployment approach uses a dedicated Railway catalogue-worker service, built from the existing user-service Dockerfile, with a worker-specific start command:

```bash
python -m tools.catalogue_pipeline
```

The configured schedule shown in the deployment screenshot was `0 3 * * *` (03:00 UTC daily). The setup guidance specifies a one-shot job, restart policy Never and no HTTP healthcheck or public domain for the worker. Confirm these settings in the actual worker environment. Do not override the user-service web application's start command with a diagnostic or worker command.

The worker uses separate read and ingestion credentials; reviewed catalogue publishing requires a separate authorised review workflow. It can discover supported USDA archives, validate data and publish a nutrition dataset atomically. Identical active versions do not require reimport; failed imports should preserve the previous active version.

### 6.3. Observed database population

The database query results supplied on 28 December 2026 recorded the following:

| Dataset | Imported version | Records | Complete nutrition | Incomplete nutrition |
| --- | --- | ---: | ---: | ---: |
| Foundation | 2026-10-29 | 424 | 364 | 60 |
| SR Legacy | 2018-04 | 7,793 | 7,793 | 0 |
| Survey | 2024-10-31 | 5,432 | 5,431 | 1 |
| **Total** | **3 active datasets** | **13,649** | **13,588** | **61** |

The database also contained 14 GB allergen registry categories. At the same snapshot the reviewed recipe releases, recipes, ingredients and assessment tables contained zero records. These results demonstrate populated reference data, not reviewed recipe coverage. The presence of a food record does not mean its nutrition fields are complete or appropriate to apply to any preparation or serving.

Reference sources:

- [USDA FoodData Central](https://fdc.nal.usda.gov/)
- [GOV.UK — food allergy information businesses provide](https://www.gov.uk/food-allergies/information-businesses-provide)

The UK registry is a jurisdiction-specific baseline, not a comprehensive international allergen list or proof of regulatory compliance. Nutrition estimates and preliminary dictionary screening have separate provenance and limitations.

## 7. External integrations

| Integration | Responsibility | Operational consideration |
| --- | --- | --- |
| OpenAI | Generate meal ideas and analyse food/images | Validate returned content, bound retries and timeouts, cache appropriate results |
| USDA FoodData Central | Nutrition reference import and optional API-backed lookup | Version data; distinguish incomplete and ambiguous matches |
| Apple and Google store services | Native subscription purchase and entitlement lifecycle | Verify provider state, authenticate notifications and handle redelivery |
| Cloudflare Email Sending | Transactional email submission | Separate acceptance by provider from actual inbox delivery |
| Cloudflare public edge | Public domain architecture described in project documentation | Verify actual DNS, TLS and origin access configuration |

Stripe is no longer part of NourishGenie's active subscription payment design, as confirmed by the developer. Older source snapshots and README sections may still contain Stripe identifiers, metrics or comments; they are historical and should not be represented as currently active payment integrations. The current product uses native store billing, not a separate Stripe checkout.

## 8. Configuration and security boundaries

### 8.1. Selected configuration groups

| Configuration | Purpose |
| --- | --- |
| `PORT`, `WEB_CONCURRENCY`, `GUNICORN_THREADS` | Service runtime configuration where applicable |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL connection settings where used |
| `DB_POOL_MIN`, `DB_POOL_MAX`, acquisition/connection timeouts | Pool capacity and bounded waits |
| `REDIS_URL` | Private Redis connection |
| `MEAL_SUGGESTION_CACHE_ENABLED` | Meal generation cache feature flag |
| `AI_SCREENED_RECIPE_DELIVERY_ENABLED` | Screened AI idea delivery policy |
| `USDA_FDC_API_KEY` | Server-side USDA API credential |
| `CATALOG_DRAFT_DATABASE_URL` | Restricted ingestion login |
| `CATALOG_READ_DATABASE_URL` | Read-only audit connection |
| `USDA_FDC_LOCAL_DATABASE_URL` | Optional local reference lookup connection |
| `CATALOG_FDC_PINNED` | Optional pinned archive discovery behaviour |
| `EMAIL_DELIVERY_TRANSPORT` | Direct provider or optional Worker transport |
| Gateway metrics access settings | Restrict diagnostic access |

Names above are drawn from supplied source/configuration guidance; not every variable applies to every service. Store actual values in the relevant deployment environment, never in the README. Use private service references and separate role credentials.

### 8.2. Security controls and review boundaries

- Keep API keys, JWT signing material, store credentials and database passwords on the server.
- Preserve account-scoped authentication and authorisation across gateway and downstream services.
- Separate ingestion access from reviewed recipe publication and user data access.
- Treat allergy records as sensitive personal information; avoid placing their contents in operational logs.
- Restrict metrics, internal administration and provider callbacks according to their intended access policy.
- Avoid logging authorisation headers, full request bodies, payment tokens, reset codes or database connection strings.

The supplied source implements several of these controls, but a source review is not a security audit. Verify production role grants, secret rotation, TLS, network access and data retention separately. One older shared database helper includes a development credential fallback; confirm that it is not reachable in the production path.

## 9. Health and availability

### 9.1. Liveness versus readiness

A healthy process is not proof that every business operation is available. The gateway's local health route reports its own liveness; downstream service checks vary by their actual implementation. The worker is a finite job and should be observed through execution result, logs and freshness of its datasets rather than an HTTP health endpoint.

| Check | What it establishes | What it does not establish |
| --- | --- | --- |
| HTTP `/health` | Process responds; dependency health where explicitly checked | All features work end-to-end |
| Database migration completion | Expected schema changes applied | Catalogue has usable data |
| Redis ping/connectivity | Cache dependency reachable | Correct cache identity or expiry |
| Catalogue worker success | Job completed its configured steps | All recipes are independently reviewed |
| Authenticated smoke request | Selected user-facing route responds | All users or regional cases work |
| Store verification test | Selected billing path behaves as tested | All purchase and renewal cases succeed |

The supplied logs demonstrated successful nutrition-summary and food-entry requests during a period when the meal eligibility route still failed. This is a concrete example of partial service functionality.

### 9.2. Failure isolation

Temporary dependency failures should produce specific, recoverable outcomes where possible. A catalogue outage should not disable unrelated analytics or profile reads. An unavailable meal period should not invalidate other valid meal-period results. An unresolved allergy conflict must not be hidden by returning arbitrary meal suggestions.

## 10. Structured logging and error correlation

The service logs include structured JSON events and request identifiers. Railway exposes the event content inside log attributes even when the main message field is empty. Gunicorn access logs provide a separate request/status record.

```mermaid
sequenceDiagram
    participant M as Mobile client
    participant G as API Gateway
    participant S as Domain service
    participant D as Dependency
    M->>G: Authenticated request
    G->>S: Forward with request context
    S->>D: Database / Redis / provider operation
    D-->>S: Result or failure
    S-->>G: HTTP status and stable error code
    G-->>M: Response and request identifier
    Note over G,S: Correlate structured events and access logs
```

### 10.1. Diagnostic fields

| Field | Purpose |
| --- | --- |
| `service`, `event` | Locate the owning service and operation |
| `request_id` | Correlate the app response and backend logs |
| `route`, `method`, `status` | Identify the HTTP action and outcome |
| `duration_ms` | Measure elapsed request time |
| `error_code` | Preserve a stable application-specific failure reason |
| `phase`, `dependency` | Identify the failing pipeline stage |
| `exception_type`, sanitised frames | Locate implementation failures without exposing secrets |

These are representative fields observed across the supplied logs; individual events use a subset.

### 10.2. Meal diagnostics

| Event | Example phase or signal |
| --- | --- |
| `meal_catalog_diagnostic` | `catalog_empty` |
| `meal_recipe_policy_decision` | `policy_rejected` |
| `meal_screened_generation_contract` | `structured_schema` |
| `meal_screening_completed` | Candidate counts, accepted counts and rejection categories |
| `meal_screening_refill` | `started`, `completed`, or generation failure |
| `meal_screening_delivery` | `selected` and accepted count |
| `meal_suggestion_cache` | `miss`, `stored`, `hit`, or a dependency/coordination failure |
| `CATALOG_DB_CONNECTED` | Worker database connection established |
| `CATALOG_EMPTY` | Reviewed catalogue audit found no releases |
| `FDC_BULK_ACTIVATED` | A reference dataset has been activated |
| `FDC_BULK_ALREADY_CURRENT` | Supported dataset version did not change |

The log level attached by the deployment platform can reflect its output stream rather than the application's actual event level. For example, INFO startup messages emitted on stderr were labelled error by Railway. Inspect the embedded structured severity and the actual event before deciding that a service failed.

## 11. Metrics and monitoring

### 11.1. Implemented instrumentation

The supplied gateway uses `prom-client` and exposes a configurable metrics path. Auth and Subscription Service metrics modules contain Prometheus-compatible counters, histograms and gauges; other service instrumentation is described in their respective READMEs. Protected metrics access is supported in the gateway source.

Examples verified in the supplied metric definitions:

| Metric | Type | Observability purpose |
| --- | --- | --- |
| `gateway_http_requests_total` | Counter | Gateway traffic |
| `gateway_http_request_duration_seconds` | Histogram | Request latency distribution |
| `gateway_http_requests_in_flight` | Gauge | Concurrent requests |
| `gateway_proxy_errors_total` | Counter | Upstream proxy errors |
| `gateway_proxy_timeouts_total` | Counter | Upstream timeouts |
| `auth_http_requests_total` | Counter | Authentication service traffic |
| `auth_error_codes_total` | Counter | Stable authentication failure codes |
| `auth_db_pool_used` | Gauge | Checked-out authentication connections |
| `auth_db_pool_idle` | Gauge | Idle authentication connections |
| `auth_redis_connected` | Gauge | Last reported Redis connectivity |
| `subscription_http_request_duration_seconds` | Histogram | Subscription request latency |
| `subscription_db_connection_errors_total` | Counter | Subscription database failures |
| `subscription_google_play_operations_total` | Counter | Google Play API outcomes |

The supplied gateway excludes health and metrics probes from its application traffic instrumentation. Legacy Stripe metric names in the subscription snapshot do not indicate active Stripe usage.

### 11.2. Monitoring architecture and verification

```mermaid
flowchart LR
    A["Gateway and service metric endpoints"] -.-> P["Prometheus · verify scrape setup"]
    P -.-> G["Grafana · verify dashboards"]
    P -.-> N["Alert routing · verify configuration"]
    S["Service stdout / stderr"] --> R["Railway logs"]
    C["Catalogue job results"] --> R
```

Prometheus-compatible instrumentation is evidenced in code and Railway logging is evidenced by actual deployment logs. The current Prometheus targets, Grafana datasource/dashboard configuration, alert routing and Nginx role are not available in the reviewed materials. The dashed links represent the monitoring architecture to verify or complete, not confirmed live connections.

Where Python services use multiple Gunicorn or Uvicorn processes, validate that scraping and aggregation represent all workers and replicas. A single worker's counters or pool gauges cannot automatically be interpreted as the service-wide total. Keep labels low-cardinality: route templates, service, outcome and stable error codes, not user IDs or free-text health information.

### 11.3. Suggested dashboard and alert contract

The following is a recommended monitoring checklist, not a statement that these alerts are already deployed.

| Dashboard | Indicators | Suggested response |
| --- | --- | --- |
| API health | Request rate, 5xx ratio, p50/p95 latency, proxy timeouts | Inspect owning service and correlated request IDs |
| Data layer | Pool utilisation, acquisition failures, DB connectivity | Investigate saturation, slow transactions and connection lifecycle |
| Redis | Connectivity, memory/evictions, cache hits/misses | Check TTL behaviour and dependency pressure |
| AI recommendations | Accepted candidate count, no-match rate, model latency, cache hits | Diagnose ambiguity or prompt quality without weakening screening |
| Catalogue | Last successful import, release versions, counts, incomplete records | Investigate job failure or stale reference data |
| Billing | Verification outcomes, callback failures and entitlement inconsistencies | Reconcile provider state and retry safely |
| Email | Provider acceptance, rejection and uncertain outcomes | Inspect internal delivery path and provider state |

Set alert thresholds using measured traffic, baseline latency, data freshness expectations and the service's agreed availability targets. No measured production SLA, p95 latency or uptime percentage is claimed in this document.

## 12. Operational troubleshooting

### 12.1. Diagnostic workflow

1. Identify the failing endpoint and stable error code in the mobile console.
2. Copy the request ID and time; correlate it with gateway and domain logs.
3. Identify the failing phase (authentication, database, policy, generation, cache, provider or transport).
4. Compare deployment revision and configuration with the expected version.
5. Make the smallest relevant change, verify in a controlled environment and retest the original request.

| Observed signal | Interpretation / remediation |
| --- | --- |
| `AUTH_ACCESS_TOKEN_EXPIRED` followed by successful 200 | Normal refresh recovery when refresh succeeds; investigate only if it loops or fails |
| `USER_RECIPE_CATALOG_EMPTY` | Reviewed catalogue unavailable under the selected delivery mode; distinguish from populated nutrition reference datasets |
| `USER_RECIPE_SCREENED_NO_MATCH` | No candidate passed current screening; inspect rejection category counts and input contract |
| Worker `CATALOG_EMPTY` | Audit found no reviewed release; not necessarily a broken USDA importer |
| `No module named tools.check_usda_fdc` | Module unavailable in built image or incorrect start command/build context; restore correct service command |
| Worker database `OperationalError` | Check restricted credential, private address, target database and connection permissions |
| Cache `timezone_missing_or_invalid` | Verify client time zone forwarding and server zoneinfo data |
| Cache `redis_unavailable` / `write_failed` | Check dependency connection and storage; successful delivery may not be persisted |
| Repeated suggestions requests on tab navigation | Verify shared mobile state, policy checks and meal-specific expiry |

Do not flush all Redis data or seed synthetic recipe approvals as a shortcut. The documented breakfast diversity change retains valid candidates and uses at most one bounded additional generation batch when needed. It does not guarantee a minimum number of accepted recipes.

### 12.2. Data verification

The following read-only operational query distinguishes nutrition reference releases from reviewed recipe releases:

```sql
SELECT 'Reviewed recipe releases' AS category, COUNT(*) AS total
FROM meal_catalog.releases
UNION ALL
SELECT 'Active reviewed recipe releases', COUNT(*)
FROM meal_catalog.active_release
UNION ALL
SELECT 'Allergen registry', COUNT(*)
FROM meal_catalog.allergen_registry
UNION ALL
SELECT 'Food reference releases', COUNT(*)
FROM meal_catalog.food_reference_releases
UNION ALL
SELECT 'Food reference records', COUNT(*)
FROM meal_catalog.food_reference_records
UNION ALL
SELECT 'Active food reference datasets', COUNT(*)
FROM meal_catalog.food_reference_active;
```

Execute against the correct database and environment, using a read-only connection where possible. Compare counts over time and inspect dataset versions; the totals alone do not demonstrate recipe eligibility or nutrition quality.

## 13. Deployment, rollback and recovery

### 13.1. Change procedure

- Review the repository diff and keep unrelated services untouched.
- Run relevant service tests and migration checks before deployment.
- Deploy the user-service migration before running a new catalogue importer that depends on its schema.
- Keep the web service startup command and worker start command separate.
- Verify health, migration status, authenticated endpoints and error propagation.
- Test both native clients for meal caching, preference updates, logging and subscription state where affected.
- Retain the previous application release and check rollback compatibility with schema changes.

### 13.2. Rollback boundaries

The supplied meal cache supports a feature flag to disable that cache without dropping tables. New screened-policy revisions change cache identity rather than requiring a global Redis flush. Disabling screened delivery is a product-policy decision, not a way to bypass allergy restrictions; the reviewed-mode availability requirements still apply.

Data imports are versioned. Preserve previous active data on import failure. A database restore or destructive migration rollback requires a reviewed procedure, backup and confirmation of the recovery objective. No automated restore test or specific backup frequency is claimed here.

### 13.3. Environment isolation

Use separate staging data, secrets, native-store test accounts and provider configuration when testing disruptive changes. Do not point a development worker at production simply to test ingestion. For a controlled production smoke test, minimise personal data exposure and avoid unnecessary generation or purchase operations.

## 14. Verification and engineering evidence

The following records describe actual project evolution and the limits of the available evidence.

| Date | Evidence | Engineering outcome |
| --- | --- | --- |
| 22 December 2026 | Service recovery patches and isolated regression tests | Bounded pool acquisition and clearer recovery/error paths |
| 26–27 December 2026 | Migration and Gunicorn startup logs | Reviewed-catalogue schema and presentation migrations applied |
| 27 December 2026 | Worker connection diagnostics; empty catalogue audit | Distinguished database connectivity from catalogue population |
| 28 December 2026 | Database count and nutrition completeness queries | 13,649 reference records across three active datasets; 14 GB declaration categories |
| 28–29 December 2026 | iOS eligibility and meal suggestion responses; user confirmation | Screened AI idea delivery and meal-period caching working in tested flows |
| 30 December 2026 | Breakfast screening counts and Android cache-hit logs | Confirmed restrictive ambiguity rejection and cache reuse; motivated bounded refill improvement |

The 29 December cache package records 13 passing fake-Redis regression tests and Python syntax validation. The 30 December meal-variety package records 21 passing mock/structural tests using a test-only identity lemmatiser and Python compilation. The latter must also be tested with the actual service dependency installed; the test shim is not a production substitute. These are historical package test results, not a fresh end-to-end test or production load test for this documentation revision.

Suggested end-to-end verification before declaring a deployment ready:

- [ ] Both native clients authenticate, refresh access tokens and load core views.
- [ ] Allergy preferences are loaded and updated correctly.
- [ ] Meal suggestions retain culture and user-local time context.
- [ ] Matching meal requests reuse valid cache results; changed preferences invalidate eligibility.
- [ ] Unverified screened ideas display appropriate limitations.
- [ ] Reference import succeeds and preserves prior versions on failure.
- [ ] Native billing verification and callback handling work in appropriate test environments.
- [ ] Request IDs can be correlated across gateway and downstream logs.
- [ ] Monitoring targets, alert delivery and data recovery are verified.

## 15. Known limitations and roadmap

| Area | Current evidence / next verification |
| --- | --- |
| Operational visibility | Structured logs and metric definitions are present. Confirm the live Prometheus scrape setup, Grafana dashboards and alert routes. |
| Production topology | Confirm Railway service settings, exact private links, replica counts, Nginx role and PgBouncer pool mode/limits. |
| Backups and recovery | Document actual database backup policy, restore tests, recovery time and recovery point objectives. |
| Allergy coverage | Maintain jurisdiction-specific taxonomies and explicit handling of unsupported or ambiguous ingredients. Reviewed approval must remain separate from preliminary screening. |
| Reference accuracy | Monitor incomplete nutrients, dataset versions, food preparation distinctions and local match quality. |
| AI generation | Continue measuring model adherence, screening outcomes, variety and cache efficiency. |
| Billing | Reconcile legacy Stripe references in historical documents and source snapshots with the native-store-only product design. |
| Release assurance | Expand full integration, concurrency, load and mobile regression testing; preserve evidence of completed checks. |

This infrastructure supports the application's ongoing development without conflating available reference data with recipe safety, or infrastructure design with measured operational guarantees. The next priority is verifying the live deployment configuration and maintaining this document alongside the individual service and mobile READMEs.

