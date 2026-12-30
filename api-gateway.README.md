# NourishGenie — API Gateway

**Unified API access, traffic management, service routing and cross-service observability.**

[System documentation](README.md) · [Android](android.README.md) · [iOS](ios.README.md) · [Auth Service](auth_service.README.md) · [User Service](user_service.README.md) · [Image Service](image_service.README.md) · [Subscription Service](subscription_service.README.md) · [Email Service](email_service.README.md)

The API Gateway is the shared public application entry point for NourishGenie's Android and iOS clients. It provides a consistent HTTP interface to the backend microservices, applies traffic policies, preserves request and response semantics across service boundaries and supplies operational context for tracing failures.

This document reflects the supplied gateway application, routing and metrics modules, together with the existing documentation and the December 2026 backend integration work. It supersedes descriptions in the August 2026 README where the current source differs. The gateway's separate error-helper implementation, package manifest, current Dockerfile and startup script were not included in the reviewed source set; their exact implementation and deployed versions are not asserted.

**Documentation updated: 30 December 2026.**

## Contents

- [Service overview](#1-service-overview)
- [Architecture and technology](#2-architecture-and-technology)
- [Routing and service discovery](#3-routing-and-service-discovery)
- [Authentication and service boundaries](#4-authentication-and-service-boundaries)
- [Rate limiting and client identity](#5-rate-limiting-and-client-identity)
- [Request handling and streaming](#6-request-handling-and-streaming)
- [Subscription webhooks and callbacks](#7-subscription-webhooks-and-callbacks)
- [Error handling and request correlation](#8-error-handling-and-request-correlation)
- [API reference](#9-api-reference)
- [Performance and reliability](#10-performance-and-reliability)
- [Configuration and deployment](#11-configuration-and-deployment)
- [Security and privacy](#12-security-and-privacy)
- [Observability and troubleshooting](#13-observability-and-troubleshooting)
- [Verification and regression testing](#14-verification-and-regression-testing)
- [Engineering evolution](#15-engineering-evolution)
- [Known limitations and roadmap](#16-known-limitations-and-roadmap)

## 1. Service overview

| Domain | Gateway responsibility |
| --- | --- |
| Client access | Shared public URL and service-prefixed API paths for native applications |
| Routing | Forward requests to configured Auth, User, Image and Subscription services |
| Traffic policy | Distinct rate limits for standard requests, authentication, OAuth, password recovery and image-service traffic |
| Identity-aware throttling | Derive rate-limit identities using signature-verified bearer tokens when applicable |
| Protocol preservation | Forward JSON, multipart uploads, streamed responses and raw webhook bodies without application-level body parsing |
| Request correlation | Generate a gateway request ID and propagate it to downstream services |
| Error handling | Use central error helpers for gateway-generated failures and preserve upstream domain responses |
| Internal boundaries | Exclude Email Service from public routing and protect gateway diagnostic endpoints |
| Observability | Collect request and dependency metrics, structured events and process telemetry |
| Lifecycle management | Provide liveness diagnostics, configurable timeouts and bounded graceful shutdown |

The gateway is a transport and policy layer, not a business-domain service. Account management, nutrition analysis, allergy screening, cultural and time-aware meal suggestions, subscriptions and notifications remain the responsibility of their respective services.

## 2. Architecture and technology

### 2.1. Logical architecture

```mermaid
flowchart TB
    C["Android / iOS clients"] --> Edge["Cloudflare / Railway ingress"]
    B["Billing provider callbacks"] --> Edge
    Edge --> G["API Gateway · Node.js / Express"]
    G --> A["Auth Service"]
    G --> U["User Service"]
    G --> I["Image Service"]
    G --> S["Subscription Service"]
    G --> R[("Redis · rate limiting")]
    A --> E["Email Service · private"]
    A --> DB[("PostgreSQL / PgBouncer")]
    U --> DB
    S --> DB
    I --> AI["OpenAI"]
    U --> F["Food reference data / USDA"]
    M["Prometheus"] --> G
    M --> V["Grafana"]
```

The diagram represents the logical service boundary and the infrastructure used in the NourishGenie project. It is not a physical network or deployment-replica inventory. Direct access restrictions, ingress configuration, TLS termination, scrape targets and the exact datastore topology must be verified in the deployed environment.

Four application service prefixes are publicly routed by the supplied gateway. Email delivery is intentionally not an additional public service prefix. Internal service calls, Redis communication and database access do not require a round trip through the public gateway.

### 2.2. Technology stack

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript server runtime |
| Express | Middleware sequencing, local endpoints and route mounting |
| http-proxy-middleware | HTTP reverse proxy and target/path configuration |
| express-rate-limit | Traffic policy and rate-limit responses |
| redis / rate-limit-redis | Optional shared rate-limit storage |
| jsonwebtoken | Signature verification for rate-limit identity derivation |
| Helmet | HTTP security response headers |
| cors | Browser-origin and preflight handling |
| compression | Selective compression of supported local responses |
| uuid / Node.js crypto | Request identifiers and secret-token comparison |
| prom-client | Prometheus registry, counters, gauges, histograms and runtime telemetry |
| dotenv | Environment-based local configuration |

The actual dependency versions are determined by the repository package manifest and lockfile, which were not supplied for this documentation revision.

### 2.3. Code organisation

```text
api-gateway/
├── app.js            # Application composition, local endpoints and lifecycle
├── routes.js         # Target resolution, traffic policies and proxy routing
├── metrics.js        # Prometheus metrics and request instrumentation
├── errors/           # Imported central error handling and logging interface
├── package.json      # Dependency/build manifest (verify current repository)
└── ...               # Container and deployment startup files
```

The supplied files were `app(3).js`, `routes(3).js` and `metrics.js`, corresponding to the gateway application, routing and telemetry modules. This document describes those implementations rather than guessing the contents of unprovided files.

## 3. Routing and service discovery

### 3.1. Configured service targets

The routing module constructs upstream targets from environment variables or their legacy aliases. Target normalisation adds an HTTP scheme when absent, supplies a default service port where needed and retains the origin rather than an arbitrary URL path. Missing or unusable target values fall back to the configured service-specific Railway private hostname.

| Service | Public prefix | Default private target |
| --- | --- | --- |
| Auth | `/auth-service` | Auth Service, port 8081 |
| User | `/user-service` | User Service, port 8082 |
| Image | `/image-service` | Image Service, port 8083 |
| Subscription | `/subscription-service` | Subscription Service, port 8084 |
| Email | None | Called privately by its authorised upstream services |

The configured service names and ports are environment-dependent. Use actual private service references for each deployment rather than relying on fallback names without checking them.

The proxy target is derived from deployment configuration, not from a user-supplied target URL. No generic arbitrary-destination forwarding API is registered.

### 3.2. Path and route ordering

Express-mounted service prefixes provide a stable public namespace while the downstream service receives its own route path. The generic service proxy configuration includes prefix rewriting. Dedicated Stripe and Google Play callback mounts use explicit destination-path functions to preserve the intended callback route after Express mount-path handling.

```mermaid
flowchart TD
    R["Incoming HTTP request"] --> L{"Gateway-local endpoint?"}
    L -- Yes --> H["Local handler"]
    L -- No --> A{"Auth prefix?"}
    A -- Yes --> AL["Applicable auth / OAuth / reset policy"]
    AL --> AP["Auth proxy"]
    A -- No --> O{"User or Image prefix?"}
    O -- Yes --> P["Standard or image traffic policy"]
    P --> U["Corresponding service proxy"]
    O -- No --> S{"Subscription prefix?"}
    S -- Yes --> C{"Dedicated provider callback?"}
    C -- Yes --> W["Explicit callback target path"]
    C -- No --> SL["Standard traffic policy"]
    W --> SP["Subscription proxy"]
    SL --> SP
    S -- No --> N["Structured route-not-found response"]
```

Specific middleware and local handlers are placed before generic service mounts where required. For example, OAuth health is handled locally before the Auth Service proxy; billing callback mounts precede the general Subscription Service proxy.

Route ordering is important because a generic proxy may consume a request before a later handler is reached.

### 3.3. Domain examples

| Incoming application request | Intended downstream destination |
| --- | --- |
| `GET /user-service/nutrition-summary` | User Service `/nutrition-summary` |
| `GET /user-service/food-allergies/recipe-eligibility` | User Service eligibility decision |
| `GET /user-service/food-suggestions` | User Service recommendations and cache workflow |
| `POST /image-service/analyze-food` | Image Service image recognition |
| `POST /image-service/generate-recipes` | Image Service recipe stream |
| `POST /auth-service/refresh` | Auth Service token renewal |
| `GET /subscription-service/status` | Subscription Service entitlement status |

These examples demonstrate routed domain endpoints, not independent handlers implemented in the gateway. Applicable methods, request schemas and domain authorisation are documented in the respective service READMEs.

## 4. Authentication and service boundaries

### 4.1. JWT handling at the gateway

For rate-limit policies that use a user identity, the gateway verifies a bearer JWT against its configured signing secret and the allowed HS256 algorithm. It derives a rate-limit identity from the token's user identifier where available.

This is **not** a universal authentication middleware or role-based access-control system at the edge. A request whose token cannot supply a verified rate-limit identity is assigned the applicable IP-based bucket. The downstream service is responsible for access-token validation, revocation, account ownership, entitlement and business-domain authorisation.

Do not confuse a successfully derived rate-limit identity with an authorised account, an active subscription or permission to access a specific record.

### 4.2. Service authority

| Concern | Authoritative implementation |
| --- | --- |
| Account identity and session issuance | Auth Service |
| Protected domain access | Receiving microservice |
| Subscription entitlement | Subscription Service and consuming protected endpoints |
| Personalised nutrition and allergy preferences | User Service |
| Recipe screening and reviewed delivery | User Service policy and cooperating Image Service |
| Image analysis and clarification | Image Service |
| Billing-provider callback verification | Subscription Service |
| Email dispatch | Email Service |
| Incoming traffic policy and transport correlation | API Gateway |

The gateway does not copy the allergy list, generate meal ideas, assess cross-contact, calculate calories or store the time-aware recommendation cache. It forwards those requests and the resulting response without independently overriding their domain decisions.

### 4.3. Internal-only services

The current routing source registers **no public Email Service proxy**. Password-reset events are handled through the Auth Service's Redis event publication and its supported private HTTP fallback; device security notifications use their downstream outbox workflow.

The gateway-specific internal credential is removed before forwarding proxied requests. The gateway diagnostic handler has a separate configured access check. Private networking and downstream permissions still require correct infrastructure configuration; an absent route is not a complete network-wide authorisation audit.

## 5. Rate limiting and client identity

### 5.1. Traffic policy

The gateway uses five separately configured rate-limit policies.

| Policy | Environment variable | Default requests | Window | Keying |
| --- | --- | ---: | --- | --- |
| Standard | `RL_STANDARD_MAX` | 300 | 15 minutes | Verified user identity or IP |
| Image | `RL_IMAGE_MAX` | 40 | 15 minutes | Verified user identity or IP |
| Authentication | `RL_AUTH_MAX` | 40 | 15 minutes | IP |
| OAuth | `RL_OAUTH_MAX` | 60 | 15 minutes | IP |
| Password reset | `RL_RESET_MAX` | 15 | 60 minutes | IP |

These are the source defaults, not measured production settings. Environment values can alter the request allowances.

The standard limiter instance is shared by User Service and ordinary Subscription Service traffic. The image limiter applies to the entire Image Service prefix, not only photograph recognition. The authentication limiter covers the login and registration mounts. The password-reset stages share their own limiter; OAuth login has a distinct bucket.

Auth Service applies additional credential-level lockout and reset policy. The edge reset limit does not replace the Auth Service's controls.

### 5.2. Proxy-aware identity

The infrastructure includes Cloudflare and Railway ingress. Depending on the actual proxy chain, an observed peer IP can represent the ingress infrastructure rather than the originating client.

The gateway makes Express proxy-hop trust configurable. It can also use the Cloudflare-provided client-IP header when explicitly configured to trust the ingress. That option is appropriate only when the deployment prevents untrusted direct access and verifies the header trust boundary. The fallback uses the Express-resolved IP. The configured IP key generator uses IPv6 subnet grouping.

Premium application traffic can be keyed by verified user identity, reducing the risk that unrelated users on a shared mobile-network or household IP consume one another's allowance.

The protected proxy diagnostic is intended for operators to confirm these assumptions. Proxy-trust settings must follow measured deployment topology, not guessed hop counts.

### 5.3. Distributed rate-limit storage

```mermaid
flowchart LR
    A["Incoming request"] --> I["Resolve policy and rate-limit identity"]
    I --> S{"Shared store configured?"}
    S -- Yes --> R[("Redis · separate policy namespaces")]
    S -- No --> M["Process-local memory store"]
    R --> D{"Allowed by active limiter?"}
    M --> D
    D -- Yes --> P["Forward request"]
    D -- No --> E["Structured 429 response"]
```

When `REDIS_URL` is supplied, the routing module creates a Redis client and uses separate rate-limit store prefixes for each policy. Multiple gateway replicas can share policy counters when they point at the same correctly configured Redis instance.

Without Redis configuration, the default in-process store is used. Its counters are not shared between replicas and do not survive process restarts.

The current limiter configuration prioritises availability during rate-limit-store errors. This is a deliberate fail-open traffic-control trade-off, separate from downstream authentication and session revocation. Review its abuse and upstream-cost implications before claiming that rate-limit enforcement is unconditional.

### 5.4. Rate-limit responses

The gateway delegates limit responses to the central error helper, selecting an applicable stable code:

- `AUTH_RATE_LIMITED`
- `PASSWORD_RESET_RATE_LIMITED`
- `IMAGE_RATE_LIMITED`
- `RATE_LIMITED`

The limiter enables standard rate-limit headers and disables legacy rate-limit headers. When a reset timestamp is available, the handler computes retry-after information and passes it to the error helper.

Clients should respect the returned cooldown and avoid automatic retry storms. The exact error envelope and header serialization depend on the imported error-helper implementation, which was not part of the supplied gateway source set.

## 6. Request handling and streaming

### 6.1. Middleware lifecycle

```mermaid
sequenceDiagram
    participant C as Mobile client
    participant G as API Gateway
    participant U as Upstream service
    C->>G: HTTP request
    G->>G: Generate request ID and start instrumentation
    G->>G: Apply applicable headers, CORS and traffic policy
    G->>U: Forward original request body and correlation header
    U-->>G: Domain response or streaming events
    G-->>C: Relay response
    G->>G: Finish metrics/logging once
```

The application deliberately omits global `express.json()` and URL-encoded body parsing. The gateway is not responsible for interpreting domain request bodies. Instead, it preserves the body stream for the upstream service.

This is important for:

- JSON POST, PUT, PATCH and DELETE requests, including profile updates and account operations.
- Multipart food-image and ingredient uploads.
- Raw billing webhook bodies required by signature verification.
- Long-running recipe generation streams.

Content validation, image limits, JSON schema validation and webhook signature processing belong to the receiving services.

### 6.2. Request headers

The proxy generates its own request correlation header, uses the configured upstream origin and enables forwarded-header propagation. The gateway-specific internal token is removed from the outgoing request.

Domain headers such as bearer credentials, content type and locale are passed through by the proxy rather than being reconstructed from a parsed body. The supplied gateway has no route-specific rewrite that removes the native clients' recipe-screening capability header.

The browser CORS allowlist includes content type, authorisation, request ID, user locale and metrics token. It does not currently explicitly list the screened-recipe capability header. Native Android and iOS requests are not subject to browser preflight; a future browser client using that header needs compatible CORS configuration.

### 6.3. Server-Sent Events

```mermaid
sequenceDiagram
    participant C as Mobile client
    participant G as API Gateway
    participant I as Image Service
    participant U as User Service
    C->>G: POST recipe-search request
    G->>I: Proxy request
    I->>U: Obtain eligibility / delegated search when applicable
    U-->>I: Policy decision or screened results
    I-->>G: SSE response
    G-->>C: Relay recipe data events
    I-->>G: Terminal or error event
    G-->>C: Relay terminal or error event
    Note over G,C: No gateway body parsing or AI policy override
```

The gateway avoids applying its compression middleware to proxied application paths. This prevents the gateway from intentionally buffering recipe events for compression. The upstream Image Service supplies the SSE content type, event framing and relevant stream control headers.

The gateway does not interpret recipe objects, validate allergy assessments or synthesise the terminal `[DONE]` event. It preserves the upstream response stream. A stream interrupted after headers are committed must be handled by the client as incomplete rather than silently treated as successful.

For dependent screened-mode search behaviour, see the Image Service and User Service documents.

### 6.4. Response caching

The local response-header middleware sets `Cache-Control: no-store` and `Pragma: no-cache` on paths outside the Image Service prefix. Image Service responses use their own upstream cache/header semantics, including private no-store SSE responses where implemented.

The supplied gateway does not implement a general response cache. User-specific meal suggestions are cached by User Service, and image-derived analysis is cached by Image Service. Do not claim that the gateway itself maintains those data caches or that one middleware header guarantees the absence of caching throughout all upstream and downstream layers.

## 7. Subscription webhooks and callbacks

### 7.1. Dedicated callback routes

| Gateway mount | Exact upstream path | Purpose |
| --- | --- | --- |
| `/subscription-service/webhook` | `/webhook` | Stripe webhook delivery |
| `/subscription-service/google-play/rtdn` | `/google-play/rtdn` | Google Play real-time developer notification delivery |

Both callback mounts are registered before the ordinary Subscription Service proxy and do not have the standard application limiter applied at these mounts. Their receiving service must validate provider authenticity and safely handle duplicate or invalid notifications.

The gateway preserves the incoming request bytes. It does not verify Stripe signatures, Google Play notification authenticity, purchase records, transaction state or webhook idempotency itself.

### 7.2. Why the raw-body design matters

```mermaid
sequenceDiagram
    participant P as Billing provider
    participant G as API Gateway
    participant S as Subscription Service
    P->>G: Provider callback and signature / authentication metadata
    G->>G: Select dedicated callback mount
    G->>S: Forward original body to explicit destination path
    S->>S: Validate provider message and process billing event
    S-->>G: Provider callback response
    G-->>P: Return downstream response
```

Re-parsing and reserialising a signed request before forwarding can change its bytes. Explicit callback routing and unconsumed body streams preserve the receiving service's ability to validate the provider request.

The wider project supports Apple subscription functionality, but the supplied gateway does not define a separate Apple-specific callback mount. Any Apple route exposed through the general Subscription Service namespace must be verified from that service's source and deployment configuration rather than invented here.

## 8. Error handling and request correlation

### 8.1. Centralised errors

The application and routing modules import the shared error helpers:

| Imported helper | Role visible at call sites |
| --- | --- |
| `sendError` | Generate structured local error responses |
| `errorHandler` | Handle application-level errors |
| `classifyProxyError` | Classify transport failures |
| `requestLogger` | Attach request logging middleware |
| `log`, `requestFields`, `exceptionFields` | Provide event logging and contextual fields |

The gateway installs a final route-not-found handler and error middleware. The exact internal error registry, sanitisation rules, complete response envelope and translation catalogue are outside the supplied files. This document lists only codes and behaviours visible at the gateway's call sites.

### 8.2. Correlation and service errors

The gateway creates a UUID for every incoming request and places it in the response as `X-Request-ID`. The proxy forwards the same identifier to the downstream service. Proxy telemetry uses stable logical service names rather than deployment hostnames.

A downstream domain response is ordinarily relayed by the proxy rather than being reclassified through the gateway error registry. This preserves error distinctions such as an expired session, unavailable recipe screening or a missing catalogue release when those are returned by the relevant backend.

The December mobile diagnostics demonstrated why preserving these distinctions matters: the clients were eventually able to recognise a specific catalogue-empty response rather than showing only a generic service-unavailable message.

### 8.3. Transport failure handling

```mermaid
flowchart TD
    A["Upstream request"] --> B{"Transport failure?"}
    B -- No --> C["Relay upstream HTTP response"]
    B -- Yes --> D["Classify and record dependency error"]
    D --> E{"Response already committed / closed?"}
    E -- No --> F{"Timeout classification?"}
    F -- Yes --> G["Structured 504 error"]
    F -- No --> H["Structured 502 error"]
    E -- Yes --> I["Log stream failure and close unfinished connection"]
```

The proxy handler explicitly preserves 504 for timeout classification and 502 for other transport failures before the response is committed. It records the relevant service's proxy-error counter and timeout counter where applicable.

After headers have already been sent, the gateway cannot replace the existing status with a new JSON error response. It logs the stream failure and closes a still-open unfinished response. Client SSE parsers must detect premature termination.

These handling paths are transport failures, not proof that the downstream service completed or did not complete a state-changing operation. Before retrying an unconfirmed mutation, reconcile the result or rely on a verified idempotency contract.

### 8.4. Gateway-local error codes

| Visible code | Context |
| --- | --- |
| `ROUTE_NOT_FOUND` | Unmatched local routes or unavailable protected diagnostics |
| `METRICS_UNAUTHORIZED` | Configured metrics credential rejected |
| `METRICS_UNAVAILABLE` | Error rendering metrics; explicit 500 override |
| `AUTH_RATE_LIMITED` | Login / registration or OAuth traffic threshold |
| `PASSWORD_RESET_RATE_LIMITED` | Password-reset traffic threshold |
| `IMAGE_RATE_LIMITED` | Image Service traffic threshold |
| `RATE_LIMITED` | Standard traffic threshold |
| `UPSTREAM_TIMEOUT` | Proxy timeout classification; explicit 504 |

Other proxy classifications are generated by the imported classifier; their exact code names should be documented only after reviewing that module.

## 9. API reference

The table describes the 17 distinct route/middleware path registrations found across the supplied `app.js` and `routes.js` in addition to the catch-all handling. A middleware mount accepts matching HTTP methods and subpaths; the receiving application determines which operation and method are valid. A prefix registration is not a claim that every downstream route is public or authorised.

### 9.1. Operational endpoints

| Method | Path | Implementation | Traffic / access policy |
| --- | --- | --- | --- |
| GET | `/health` | Gateway liveness | Local process probe |
| GET | `/metrics` (default, configurable) | Gateway Prometheus telemetry | Conditional registration and token policy |
| GET | `/__whoami` | Proxy-chain diagnostics | Configured gateway internal access credential |
| GET | `/auth-service/oauth/health` | Local OAuth capability metadata | Gateway-local health response |

The OAuth health response lists Google and Apple as supported providers; it does **not** contact their verification endpoints or test current provider configuration.

### 9.2. Proxied and policy paths

| Path / mount | Forwarding or middleware purpose | Gateway policy |
| --- | --- | --- |
| `/auth-service/login` | Auth login policy | Authentication limiter |
| `/auth-service/register` | Auth registration policy | Same authentication limiter |
| `/auth-service/forgot-password` | Password recovery policy | Password-reset limiter |
| `/auth-service/verify-reset-code` | Code verification policy | Same password-reset limiter |
| `/auth-service/reset-password` | Password reset policy | Same password-reset limiter |
| `/auth-service/oauth/login` | OAuth authentication policy | OAuth limiter |
| `/auth-service/oauth` | Metadata-only OAuth request logger | Logger before service proxy |
| `/auth-service/*` | Auth Service proxy | No additional blanket limiter in this mount |
| `/user-service/*` | User Service proxy | Standard limiter |
| `/image-service/*` | Image Service proxy | Image limiter |
| `/subscription-service/google-play/rtdn` | Dedicated Play notification forwarding | Separate callback mount |
| `/subscription-service/webhook` | Dedicated Stripe callback forwarding | Separate callback mount |
| `/subscription-service/*` | Subscription Service proxy | Standard limiter |

All protected operations remain subject to downstream authorisation. There is no gateway route for `/email-service/*`.

### 9.3. Request examples

The gateway public URL is configured in both mobile applications. Replace these shell placeholders with deployment-specific values and legitimate test credentials.

Check process liveness:

```bash
curl -fsS "${GATEWAY_URL}/health"
```

Check local OAuth capability metadata:

```bash
curl -fsS "${GATEWAY_URL}/auth-service/oauth/health"
```

Retrieve the authenticated user's domain data:

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "X-User-Locale: en" \
  "${GATEWAY_URL}/user-service/nutrition-summary"
```

Upload a test photograph through the gateway:

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F "image=@meal.jpg" \
  "${GATEWAY_URL}/image-service/analyze-food"
```

These examples test routing and compatibility, not independent nutritional or security assurance.

## 10. Performance and reliability

### 10.1. Timeout and connection lifecycle

| Control | Source default | Purpose |
| --- | --- | --- |
| Proxy timeout | 60000 ms | Configured proxy request/response timeout |
| HTTP server keep-alive | 72000 ms | Incoming persistent connection lifetime control |
| Header timeout | Keep-alive + 1000 ms | HTTP header timeout relationship |
| Shutdown deadline | 15000 ms | Bound process drain on termination |

The application sets both proxy timeout and timeout options from the same configured value. These are Node.js/proxy settings, not a measured end-to-end request deadline or guarantee that all work survives a slow dependency.

The server-side keep-alive interval is configured to accommodate the expected load-balancer idle interval. Validate this relationship against the actual ingress. The supplied proxy source does not define dedicated custom upstream HTTP agents, so do not claim explicitly tuned upstream connection-pool sizes or measured connection reuse.

### 10.2. Graceful shutdown

```mermaid
flowchart LR
    A["Termination signal / fatal process error"] --> B["Begin drain once"]
    B --> C["Close HTTP server"]
    C --> D{"Drain completes before deadline?"}
    D -- Yes --> E["Exit with appropriate status"]
    D -- No --> F["Forced non-zero exit"]
```

The gateway registers SIGTERM and SIGINT handlers and uses the same controlled shutdown entry point for uncaught exceptions and unhandled promise rejections. A guard prevents repeated shutdown entry. The HTTP server is closed and the process exits when draining completes or the configured timeout is exceeded.

Process-level exceptions produce a non-zero exit even when the HTTP server closes cleanly. The supplied code does not explicitly drain the Redis client; process termination should not be described as comprehensive shutdown of every dependency.

### 10.3. Scaling characteristics

The gateway holds little domain state; shared rate-limit storage is the principal cross-replica state visible in its routing module. This supports horizontal scaling as an architectural direction, subject to validated Redis capacity, upstream service capacity and ingress configuration.

Node.js runtime telemetry can help diagnose event-loop delay, CPU, memory and request concurrency. Carefully observe large uploads, long-lived recipe streams and billing callbacks during rollout. No benchmarked throughput, replica count, SLO or latency percentile is established by the supplied source alone.

## 11. Configuration and deployment

### 11.1. Core environment variables

| Variable | Purpose / source default |
| --- | --- |
| `PORT` | Gateway listening port; 8080 |
| `BIND_ADDRESS` | Listening address; IPv6 `::` |
| `NODE_ENV` | Environment mode; exact `production` activates production checks |
| `CORS_ORIGINS` | Comma-separated allowed browser origins; required in production mode |
| `TRUST_PROXY_HOPS` | Express proxy trust hop count; 1 |
| `TRUST_CF_CONNECTING_IP` | Explicit trust of Cloudflare identity header; off unless true |
| `JWT_SECRET` | Signing secret used to derive verified rate-limit identities |
| `INTERNAL_SERVICE_TOKEN` | Gateway diagnostic access credential |
| `REDIS_URL` | Shared rate-limit storage connection |
| `RL_STANDARD_MAX` | Standard 15-minute limit; 300 |
| `RL_IMAGE_MAX` | Image 15-minute limit; 40 |
| `RL_AUTH_MAX` | Authentication 15-minute limit; 40 |
| `RL_OAUTH_MAX` | OAuth 15-minute limit; 60 |
| `RL_RESET_MAX` | Password-reset hourly limit; 15 |
| `PROXY_TIMEOUT_MS` | Proxy timeout settings; 60000 |
| `KEEPALIVE_TIMEOUT_MS` | Server keep-alive timeout; 72000 |
| `SHUTDOWN_TIMEOUT_MS` | Drain deadline; 15000 |

`TRUST_PROXY_HOPS` is checked as a non-negative integer at startup. Numeric rate limits and timeout settings should also be supplied as valid, appropriately bounded deployment configuration.

### 11.2. Upstream configuration

| Primary variable | Legacy alias | Fallback service port |
| --- | --- | --- |
| `AUTH_SERVICE_URL` | `AUTH_BASE_URL` | 8081 |
| `USER_SERVICE_URL` | `USER_BASE_URL` | 8082 |
| `IMAGE_SERVICE_URL` | `IMAGE_BASE_URL` | 8083 |
| `SUBSCRIPTION_SERVICE_URL` | `SUBSCRIPTION_BASE_URL` | 8084 |

The gateway does not need an Email Service public routing target for the supplied implementation.

### 11.3. Metrics configuration

| Variable | Purpose / default |
| --- | --- |
| `METRICS_ENABLED` | Enabled unless set to false |
| `METRICS_PATH` | Metrics endpoint path; /metrics |
| `METRICS_AUTH_TOKEN` | Secret scrape credential |
| `SERVICE_NAME` | Metrics service label; api-gateway |
| `NODE_ENV` | Metrics environment label; development fallback |

Production-mode metrics requests are rejected when no token is configured. Deploy with the correct token and restrict the operational route to intended monitoring access.

### 11.4. Local development

From the existing gateway project directory, install the project's declared Node.js dependencies using its maintained package manager and lockfile. Configure reachable staging service targets, optional shared Redis, and environment-specific origin and secrets settings.

Start using the repository's existing script or direct application entry point where appropriate:

```bash
node app.js
```

Do not commit populated `.env` files or copy production credentials into test commands. The current package manifest and startup script are not reviewed here, so no unverified npm script name, build command or Node.js version is specified.

### 11.5. Railway deployment

The gateway uses environment-configured upstream targets and listens on the configured port/address. The supplied `app.js` does not wait for successful probes of every upstream before binding its listener. The older README describes a `start.sh` startup dependency wait, but its current contents and whether the deployed container uses it have not been verified.

Recommended deployment checks:

1. Confirm environment-specific private target URLs and ingress configuration.
2. Confirm successful startup and process health.
3. Check one authenticated route for each exposed application service.
4. Verify OAuth, refresh, multipart uploads and unbuffered recipe streams.
5. Validate billing callback integration in provider test environments.
6. Verify rate-limit storage and metrics access.
7. Retain rollback capability and watch correlated transport and domain errors after release.

The gateway's health check alone is not sufficient to establish full service readiness.

## 12. Security and privacy

### 12.1. Implemented controls

- Explicit service prefixes and deployment-configured destinations.
- Source-aware traffic limiting with optional shared state and signature-derived user identity.
- CORS configuration for browser-origin access; production requires a configured origin list.
- Helmet security headers including HSTS, MIME sniffing protection and framing restrictions.
- Gateway response headers that discourage caching for supported paths.
- Gateway-specific credential removal before proxy forwarding.
- Conditional, credential-protected operational diagnostics and metrics.
- No public Email Service proxy.
- No global body parsing or OAuth body logging in the supplied routing/application code.
- Stable request IDs and guarded telemetry/error paths.

The metrics endpoint is registered separately before the later security-header and CORS middleware; operational route protection should be assessed according to that actual middleware ordering, rather than assuming every handler receives identical headers.

### 12.2. Operational trust boundaries

Correct proxy trust depends on the real ingress topology. Configure Cloudflare header trust only within a verified network boundary and ensure that public access cannot circumvent it. The forwarded client identity should not be treated as authenticated account identity.

The gateway's user-key derivation is not a replacement for access-token type, revocation, ownership and entitlement checks at the receiving service. Public proxy prefixes are not a proof of authorised exposure of every downstream endpoint. Review internal and administrative routes at the receiving service and ingress boundary.

Protect Redis and service connection strings, the JWT secret and operational tokens. Do not place real bearer credentials, billing signatures, reset codes, food images, allergy records or other user-specific content in logs or metric labels.

These controls describe the supplied engineering implementation. They do not constitute a penetration test or establish legal compliance, comprehensive privacy coverage, clinical validity or complete defence against abuse.

## 13. Observability and troubleshooting

### 13.1. Request telemetry

The gateway installs request logging after correlation ID generation. Prometheus instrumentation begins before domain routing and ends once on the response finish or close event. It excludes health and metrics requests from normal request metrics. Instrumentation errors are guarded so they do not prevent normal request processing.

The imported metrics module registers the following application metrics.

| Metric | Type | Meaning |
| --- | --- | --- |
| `gateway_http_requests_total` | Counter | Observed HTTP requests completed/closed, labelled by method, route and status class |
| `gateway_http_request_duration_seconds` | Histogram | Gateway-observed request lifecycle duration |
| `gateway_http_requests_in_flight` | Gauge | Requests being processed |
| `gateway_authenticated_requests_in_flight` | Gauge | Requests carrying a non-empty bearer header |
| `gateway_http_errors_total` | Counter | Observed HTTP responses with error-class status, including upstream responses |
| `gateway_proxy_errors_total` | Counter | Proxy errors by logical service and accepted transport error code |
| `gateway_proxy_timeouts_total` | Counter | Proxy timeout events by logical service |

The metrics module also registers available default Node.js runtime metrics through `prom-client`, using a `nodejs_` prefix. Metrics are labelled by service and environment.

The authenticated-in-flight metric indicates bearer-header presence rather than a successful authentication check. The error counter measures observed status codes, not exclusively errors originating in the gateway. Interrupted streams may retain an already committed successful HTTP status; correlate with proxy failures and client completion signals.

### 13.2. Cardinality and data minimisation

For normal proxied traffic, route labels reflect stable service prefixes rather than raw URLs or user-specific path segments. The metrics module uses method, status class, logical service identity and bounded transport labels to limit the growth of time series.

This makes it practical to observe service-wide request volume, latency distribution, failures and concurrency without creating a metric per user or food entry.

### 13.3. Example monitoring queries

These are illustrative PromQL queries for the implemented metric names. They are not observed production dashboard values.

Gateway traffic rate:

```promql
sum by (route) (
  rate(gateway_http_requests_total[5m])
)
```

Estimated 95th percentile observed gateway request duration by route:

```promql
histogram_quantile(
  0.95,
  sum by (le, route) (
    rate(gateway_http_request_duration_seconds_bucket[5m])
  )
)
```

Observed 5xx request rate:

```promql
sum by (route) (
  rate(gateway_http_requests_total{status_class="5xx"}[5m])
)
```

Proxy timeout rate by service:

```promql
sum by (service) (
  rate(gateway_proxy_timeouts_total[5m])
)
```

Use these to distinguish elevated gateway-observed failures from specific transport problems. They do not alone identify which downstream database, AI provider or service dependency is responsible.

### 13.4. Liveness versus readiness

| Probe | Actual behaviour |
| --- | --- |
| `/health` | Returns a local healthy response with service name, timestamp and request ID |
| `/auth-service/oauth/health` | Returns local provider capability metadata |
| `/metrics` | Renders operational metrics when enabled and authorised |
| `/__whoami` | Provides protected proxy-chain diagnostic information |

None of the two health responses proves that all downstream services, Redis and provider APIs are ready. A separate synthetic request workflow is required for end-to-end assurance. The supplied gateway has no dedicated aggregate readiness endpoint.

### 13.5. Troubleshooting

| Symptom | Investigation |
| --- | --- |
| HTTP 502 | Correlate proxy error with private target config, upstream service health and deployment state |
| HTTP 504 | Examine downstream processing and dependency latency; do not blindly increase every timeout |
| HTTP 429 | Inspect the applicable limiter bucket, headers, environment settings and shared store |
| Multiple users hit limits unexpectedly | Verify client identity resolution and ingress trust configuration using protected diagnostics |
| Auth refresh fails | Distinguish access expiry, revocation and dependency failure in the Auth Service response |
| Domain-specific recipe error | Inspect User Service eligibility/screening events using the request ID; do not modify gateway routing to bypass policy |
| Webhook destination mismatch | Confirm dedicated callback mount ordering and explicit downstream path |
| Webhook signature rejected | Check original-body forwarding and receiving-service verification with test fixtures |
| Upload body missing | Confirm multipart content type and that no middleware prematurely consumes the request stream |
| SSE events stall or stream ends early | Inspect proxy timeout, upstream event framing, ingress buffering and transport error events |
| Metrics unavailable | Check metrics enablement, path, credential and registry errors |
| Health reports healthy but API fails | Test downstream dependencies and correlate logs; gateway liveness is not aggregate readiness |

For Railway investigations, compare timestamped gateway events with downstream service logs and the request ID returned to the client. Avoid copying sensitive diagnostic or credential data into public bug reports.

## 14. Verification and regression testing

### 14.1. Documentation verification

Node.js syntax checks passed on all three supplied JavaScript files during this documentation revision. This revision maps the route registrations and environment settings from the supplied `app.js`, `routes.js` and `metrics.js` to the documented contracts. It includes source-based observations, not a live network or security assessment.

### 14.2. Recommended acceptance checks

| Area | Expected result |
| --- | --- |
| Service routing | Auth, User, Image and Subscription prefixes reach the intended targets and methods |
| Mount ordering | OAuth health and dedicated billing callback paths reach their intended handlers |
| Missing route | Unmatched paths return the central route-not-found response |
| Internal routing | Email Service has no public gateway mount; gateway diagnostic access is restricted |
| Correlation | A gateway-generated request ID is forwarded to authorised upstream calls and returned to the client |
| JSON forwarding | POST, PUT and PATCH bodies survive gateway forwarding unchanged |
| Multipart upload | Upload data and content type survive to Image Service |
| Callback integrity | Test-provider callbacks retain the expected path, body and relevant signature/authentication headers |
| SSE | Successful event framing is relayed; client detects terminal, error and interrupted streams |
| Proxy failure | Pre-header transport errors preserve 502/504 classification; post-header failures do not attempt duplicate responses |
| Identity buckets | Shared network users with distinct verified identities are limited separately where applicable |
| Store sharing | Configured replicas share the correct Redis rate-limit counters |
| Store outage | Verify and document the availability/traffic-policy trade-off in staging |
| Downstream authorisation | Rate-limit identity is not mistaken for authentication or entitlement |
| CORS | Native client operations remain unaffected; trusted browser origins and required headers work as configured |
| Metrics | Request lifecycle increments once, stable route labels used, protected scrape endpoint behaves correctly |
| Lifecycle | Termination drains or exits within configured deadline in a controlled deployment |

The original JavaScript files should be checked for syntax and tested with the project's actual dependency versions. A static syntax check is not evidence that the Express proxy, Redis store, external webhooks or provider integrations function correctly at runtime.

Conduct integration and fault-injection tests in an isolated test environment. Do not interrupt production services to demonstrate that failure handling works.

## 15. Engineering evolution

| Previous documentation or behaviour | Updated architecture / implementation |
| --- | --- |
| Android-only architecture diagram | Shared API surface for Android and iOS |
| IP-only limiting caused shared-network contention | Signature-derived user identity where appropriate, proxy-aware IP fallback |
| Fixed older rate-limit defaults | Five environment-configurable traffic policies |
| Redis limiting described as future work | Optional implemented shared Redis rate-limit store |
| Earlier webhook rewrite issue | Explicit dedicated callback path functions before generic billing proxy |
| Body reconstruction described as gateway behaviour | No global body parsing; raw forwarding preserves uploads and signed webhooks |
| Email service public mount restricted by private-IP checks | No public Email Service proxy is registered |
| Metrics and structured logging described as future enhancements | Prometheus module, request-ID propagation and imported central error/logging interface |
| Generic transport errors | Explicit structured proxy classification and status preservation |
| Streaming failures could be confused with ordinary JSON failures | Separate post-header failure handling and protected stream lifecycle |
| Health described as full readiness | Local process liveness clearly distinguished from service readiness |
| Unbounded process exit behaviour | Configurable graceful HTTP drain and process-level failure handling |

The earlier webhook rewrite and shared-IP issues are documented in the preceding README as historical production defects. The source-visible architectural changes are recorded here without claiming that every deployment scenario has been independently reproduced.

The December integration work included coordinated gateway, authentication, downstream error and mobile-client recovery. These changes help explain how operational failures are diagnosed across service boundaries. Successfully restoring a single flow does not replace a complete test matrix.

## 16. Known limitations and roadmap

| Current scope or limitation | Future verification or optional enhancement |
| --- | --- |
| Gateway JWT check derives rate-limit identity, not universal access control | Verify service route exposure, access-token restrictions and ownership rules end to end |
| Rate-limit store errors prioritise availability | Review resilience versus traffic enforcement and upstream spend |
| Process-local limiting without shared Redis | Validate shared storage and concurrency before scaling |
| No aggregate dependency-readiness endpoint | Introduce a bounded internal readiness/synthetic monitoring strategy if needed |
| In-flight bearer metric does not verify authentication | Refine measurement if verified authenticated concurrency is required |
| Already committed status may not capture a failed stream | Improve stream completion and interruption telemetry |
| No explicit upstream agent tuning shown | Profile connection reuse and timeout behaviour before changing configuration |
| Browser CORS does not explicitly include screening capability header | Align browser contract if a web client adopts screened recipe delivery |
| Operational helper definitions not included in reviewed files | Verify schema, classifier mapping, logging redaction and access policy against actual helper source |
| Current Dockerfile/startup/dependency manifest not supplied | Confirm exact deployment commands, dependency versions and startup checks from the repository |
| Full trace system not demonstrated | Evaluate distributed tracing beyond shared request IDs when operationally useful |

The next infrastructure document can expand on actual Railway deployment topology, Cloudflare settings, monitoring configuration and service-level dependency budgets once the corresponding files are available.

---

*Original documentation created: 4 July 2025.*

*Documentation updated: 30 December 2026.*
