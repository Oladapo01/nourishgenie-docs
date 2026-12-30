# NourishGenie — Auth Service

**Identity, authentication, account lifecycle and session security for NourishGenie.**

[System documentation](README.md) · [Android](android.README.md) · [iOS](ios.README.md) · [API gateway](api-gateway.README.md) · [User service](user_service.README.md) · [Subscription service](subscription_service.README.md) · [Email service](email_service.README.md)

The Authentication Service provides the common identity backend for NourishGenie's Android and iOS applications. It supports email/password registration, Google and Apple sign-in, JWT-based access and refresh sessions, password recovery, authenticated account operations and recording of recognised app installations.

This document reflects the supplied Auth Service implementation, the existing service documentation, the device-security modules and the December 2026 recovery changes. **Documentation updated: 30 December 2026.** It distinguishes implemented behaviour from observed integration results, operational requirements and future work.

## Contents

- [Service overview](#1-service-overview)
- [Architecture and technology](#2-architecture-and-technology)
- [Registration and password login](#3-registration-and-password-login)
- [Google and Apple sign-in](#4-google-and-apple-sign-in)
- [Token lifecycle and session revocation](#5-token-lifecycle-and-session-revocation)
- [Device recognition and security notifications](#6-device-recognition-and-security-notifications)
- [Password recovery and account management](#7-password-recovery-and-account-management)
- [Inter-service integration](#8-inter-service-integration)
- [API reference](#9-api-reference)
- [Database schema and migrations](#10-database-schema-and-migrations)
- [Configuration and deployment](#11-configuration-and-deployment)
- [Security and privacy](#12-security-and-privacy)
- [Observability and troubleshooting](#13-observability-and-troubleshooting)
- [Verification and regression testing](#14-verification-and-regression-testing)
- [Engineering evolution](#15-engineering-evolution)
- [Known limitations and roadmap](#16-known-limitations-and-roadmap)

## 1. Service overview

| Domain | Responsibility |
| --- | --- |
| Account identity | Create and identify accounts, retrieve the authenticated identity and manage its credentials |
| Authentication | Email/password and server-verified Google or Apple identity |
| Session management | Issue access and refresh tokens, check expiry and revocation, revoke presented access tokens |
| Credential recovery | Generate expiring reset codes, enforce request limits and coordinate password-reset delivery |
| Device recognition | Track authenticated installations and create security notification outbox events |
| Subscription coordination | Synchronise accounts and supplement login responses with subscription information |
| Dependency resilience | Manage database and Redis pools, bounded token revocation checks and profile reads |
| Client integration | Stable response fields, structured errors and request correlation |
| Operations | Startup schema preparation, health endpoint, protected metrics and structured logs |

Auth Service owns account identity, not the entire user profile. Nutrition goals, food entries, allergy preferences, analytics and engagement are maintained by the User Service. Subscription entitlement is owned by the Subscription Service.

## 2. Architecture and technology

```mermaid
flowchart TB
    M["Android / iOS"] --> G["API gateway"]
    G --> A["Auth Service · FastAPI"]
    A --> P[("PostgreSQL / PgBouncer")]
    A --> R[("Redis")]
    A --> O["Google / Apple identity providers"]
    A --> S["Subscription Service"]
    A --> E["Email Service"]
    R --> E
    U["User Service"] --> A
    P --> W["Security notification delivery workflow"]
```

### 2.1. Technology stack

| Technology | Purpose |
| --- | --- |
| Python 3.11 | Runtime |
| FastAPI / Pydantic | HTTP endpoints, dependency injection, request validation |
| Uvicorn | ASGI application server |
| PostgreSQL / asyncpg | Persistent identity records and user-device enrolment |
| PgBouncer | Deployment-level database connection pooling |
| psycopg2 | Existing schema initialisation support described by the original documentation |
| Redis / redis-py asyncio | Revocation state, password-reset codes, rate limiting and email events |
| PyJWT / PyJWKClient | JWT operations and provider public-key verification |
| bcrypt / Passlib | Password hashing and verification |
| httpx | Async inter-service HTTP requests |
| Docker / Railway | Service containerisation and deployment |
| Prometheus-compatible metrics | Authentication and dependency telemetry |

### 2.2. Responsibility boundaries

The gateway provides the mobile-facing routes. Auth Service validates identity and issues NourishGenie session credentials. Other services consume those credentials according to their own authentication and authorisation contracts.

The local revocation checks described here apply to the supplied Auth Service handlers; they do not by themselves establish that every other microservice performs the same checks.

## 3. Registration and password login

### 3.1. Email/password registration

Registration accepts a name, email address and password. The request model validates email syntax and applies password requirements: at least eight characters, upper- and lowercase letters, a digit and a special character.

The service normalises the email, checks existing accounts, hashes the password using bcrypt and stores the account in PostgreSQL. It coordinates subscription-account setup and returns the new identity with the `requiresSubscriptionSetup` field.

Registration returns identity information, not the normal login token pair. Subsequent sign-in establishes the session. The application must continue to use the appropriate onboarding and subscription flows.

### 3.2. Login

```mermaid
flowchart TD
    A["Email / password request"] --> B["Validate request and normalise identity"]
    B --> C{"Account lockout policy permits attempt?"}
    C -- No --> X["Structured rate-limit response"]
    C -- Yes --> D["Read account and validate credentials"]
    D --> E{"Valid credentials?"}
    E -- No --> F["Record eligible failed attempt / return error"]
    E -- Yes --> H["Clear failed-attempt state / record installation"]
    H --> J["Issue access and refresh tokens"]
    J --> I["Update login state"]
    I --> K["Obtain subscription context"]
    K --> L["Return authenticated response"]
```

The service applies failed-login checks before password verification. It uses a dummy password-hash verification path to reduce differences between absent-account and incorrect-password handling, and keeps failed-attempt tracking in PostgreSQL.

The default policy is five failed attempts in a 15-minute lockout window. Failed attempt records are subject to retention cleanup (default seven days). The successful login flow updates the account and records an installation if the client supplied validated device data.

Login returns a shared mobile session contract:

- `access_token` and `refresh_token`
- `expires_in`
- `user_id` and optional `name`
- Optional `subscription_status`

Subscription information is supplementary to identity; entitlement decisions remain the responsibility of the Subscription Service and protected resource endpoints.

## 4. Google and Apple sign-in

### 4.1. Provider identity verification

Both mobile applications use `POST /oauth/login` to exchange a supported provider identity for a NourishGenie session. Client-provided account information is not sufficient on its own to establish identity.

The server performs provider-specific verification using published JWKS and configured audiences.

| Verification | Google | Apple |
| --- | --- | --- |
| Signature and token expiry | Verified | Verified |
| Audience | Configured Google client identifiers | Configured Apple bundle identifier |
| Issuer | Accepted Google issuers | Apple issuer |
| Provider subject | Must match supplied provider user identifier | Must match supplied provider user identifier |
| Email | Must match verified token email | Compared with signed email when present |
| Email verification claim | Checked by the Google path | Not explicitly checked by the supplied Apple path |

The shared OAuth request model requires `id_token`. Although a Google access-token fallback branch exists internally, it should not be advertised as a supported access-token-only request because the current request model requires a non-empty ID token.

The legacy unverified-OAuth configuration variable is present in source, but the bypass is not active in the supplied verification function. Keep verification mandatory and provider credentials correctly configured.

### 4.2. Account resolution

```mermaid
flowchart TD
    A["Google / Apple identity token"] --> V{"Provider verification succeeds?"}
    V -- No --> X["Authentication or dependency error"]
    V -- Yes --> L["Resolve account in transaction"]
    L --> S{"Provider subject already linked?"}
    S -- Yes --> U["Use existing active account"]
    S -- No --> E{"Matching email account?"}
    E -- No --> N["Create provider-linked account"]
    E -- Yes --> C{"Supported legacy provider association?"}
    C -- Yes --> U
    C -- No --> F["Sign-in method conflict"]
    N --> T["Issue NourishGenie credentials"]
    U --> T
    T --> M["Return new-user indication and subscription context"]
```

Provider and subject are the primary association for existing OAuth identities. The transaction serialises relevant account resolution and checks existing records before creating a new account. A compatible legacy provider record without its subject can be associated; an incompatible email/password account or another provider association is treated as a sign-in-method conflict rather than silently merged.

New OAuth accounts have `is_new_user: true` in the OAuth response, enabling the client to route them through the existing onboarding flow. Existing users retain their account identity. New users are synchronised with Subscription Service on the supported path.

### 4.3. Identity handling limitations

Apple may return a private relay email, and the user's name is not necessarily available on subsequent provider authorisations. The client and backend need to preserve the correct account identity independently of display name.

The supplied Apple handler compares the email claim when present. The handling of tokens without an email claim and nonce/replay protection should be evaluated separately in a provider integration audit; this README does not claim that all possible OAuth edge cases have been audited.

## 5. Token lifecycle and session revocation

### 5.1. Token types

NourishGenie issues its own HS256-signed JWTs following successful authentication.

| Token | Purpose | Default lifetime |
| --- | --- | --- |
| Access token | Authenticate protected resource requests | 30 minutes |
| Refresh token | Request a replacement access token | 30 days |

Access validation requires expiry and user identity claims, verifies the configured signing secret and rejects inappropriate token types and service-purpose claims. Previously issued access tokens without an explicit access-type claim remain supported.

The refresh endpoint checks the refresh-token type, expiry and revocation status, looks up the associated account, and issues a replacement access token. It returns the existing refresh token rather than implementing refresh-token rotation.

### 5.2. Session lifecycle

```mermaid
sequenceDiagram
    participant M as Mobile client
    participant A as Auth Service
    participant R as Redis
    participant D as PostgreSQL
    M->>A: Login
    A->>D: Validate credentials and account
    A-->>M: Access token and refresh token
    M->>A: Protected profile request
    A->>R: Check access-token revocation
    A->>D: Read identity
    A-->>M: Profile
    M->>A: Refresh after access expiry
    A->>R: Check refresh-token revocation
    A->>D: Look up account
    A-->>M: Replacement access token and existing refresh token
    M->>A: Logout with access token
    A->>R: Persist access-token revocation
    A-->>M: Confirm logout when operation succeeds
```

### 5.3. Revocation and degraded operation

Logout records revocation for the presented access token for its remaining lifetime. A failed revocation write must not be represented as a confirmed server-side logout.

The December recovery implementation uses a bounded Redis operation for revocation checks. A revoked token remains rejected; an unavailable revocation dependency results in `AUTH_SERVICE_UNAVAILABLE` (503, with retry guidance) rather than accepting an unchecked token or incorrectly interpreting a dependency outage as invalid credentials.

This replaces the older fail-open behaviour described in the original Auth Service README.

### 5.4. Mobile session recovery

Android and iOS must differentiate:

| Condition | Intended client behaviour |
| --- | --- |
| Access token expired | Attempt the supported refresh workflow |
| Session revoked or refresh token expired | Require an appropriate new sign-in |
| Transient Auth Service dependency failure | Preserve local authentication state and allow bounded recovery |
| Invalid token or invalid credentials | Report the applicable structured authentication error |
| Logout unconfirmed | Do not claim successful server-side revocation |

The reported December integration logs showed successful access-token renewal and resumed dashboard and subscription calls after the recovery work. These observations demonstrate the restored client path; they are not a comprehensive test of all session-security conditions.

## 6. Device recognition and security notifications

### 6.1. Installation metadata

Both password and OAuth login accept an optional `device` object:

| Field | Purpose |
| --- | --- |
| `installationId` | UUID identifying the app installation |
| `platform` | Android, iOS or web; normalised by validation |
| `manufacturer`, `model` | Optional device information |
| `deviceName` | Optional display name |
| `osVersion`, `appVersion` | Optional version information |

This is application-installation recognition, not hardware identity attestation. Device metadata is supplied by the client and must not be treated as independent proof of ownership.

### 6.2. Enrolment lifecycle

```mermaid
flowchart TD
    A["Successful authentication"] --> B{"Installation metadata available?"}
    B -- No --> X["Continue without enrolment"]
    B -- Yes --> C["Derive account-scoped installation digest"]
    C --> D["Serialise enrolment in database transaction"]
    D --> E{"Previously recognised installation?"}
    E -- Yes --> F["Update last-seen / metadata"]
    E -- No --> G["Insert device record"]
    G --> H{"First enrolled device?"}
    H -- Yes --> I["Silent enrolment"]
    H -- No --> J["Insert security notification outbox event"]
    J --> K["Downstream notification workflow"]
```

The device modules derive an HMAC-SHA256 digest from the user identity and installation identifier using a deployment secret. The database stores the digest rather than the raw installation UUID. Account-scoped enrolment is serialised using a transaction-scoped PostgreSQL advisory lock. Device registration and outbox event creation are transactional.

- The first enrolled installation is recorded without a new-device notification.
- A subsequent unrecognised installation creates a security notification outbox event.
- Returning installations update their device metadata and last-seen information.
- A tracking failure is logged without failing otherwise successful authentication.

Auth Service does not send device-change emails directly inside this enrolment function. It records an event for downstream processing. The presence of an outbox row does not prove email dispatch or delivery. End-to-end notification delivery requires the configured downstream consumer.

### 6.3. Supporting modules

| Module | Responsibility |
| --- | --- |
| `device_login.py` | Coordinate device tracking after successful authentication |
| `device_security.py` | Validate installations, derive identifiers, persist device records and outbox events |
| `errors/logger.py` | Emit structured device events and dependency diagnostics |

## 7. Password recovery and account management

### 7.1. Password recovery workflow

```mermaid
sequenceDiagram
    participant M as Mobile client
    participant A as Auth Service
    participant R as Redis
    participant E as Email Service
    participant D as PostgreSQL
    M->>A: Forgot password request
    A->>R: Evaluate request limits
    A->>D: Look up account
    A->>R: Store expiring code for eligible account
    A->>E: Dispatch reset event / supported fallback
    A-->>M: Generic request acknowledgement
    M->>A: Verify reset code
    A->>R: Validate code and attempt state
    A-->>M: Verification result
    M->>A: Submit code and new password
    A->>R: Revalidate code
    A->>D: Update password hash
    A->>R: Consume code
    A-->>M: Password reset result
```

The flow intentionally uses a generic acknowledgement for known and unknown email addresses in an otherwise eligible request. It uses cryptographically generated six-digit verification codes with a configurable expiry (default 15 minutes).

A successful forgot-password response acknowledges the request; it does not guarantee that an email has reached the user's inbox.

### 7.2. Rate limiting

The recovery implementation separates short-window and daily reset-request accounting. Previously the two operations used incompatible Redis data representations under the same key, which could cause a dependency error.

The revised design uses separate counters, atomic Redis operations and unique request members for concurrent requests. The daily allowance survives successful password reset, and both known and unknown addresses are subject to request limits.

The default reset request allowances in this implementation are five per 15 minutes and five per 24 hours. The verification endpoint also maintains reset-code attempt state.

### 7.3. Email coordination

The reset workflow publishes an event to the Redis password-reset channel. If publishing cannot deliver to a subscriber, the supported fallback calls the Email Service under a short-lived service-purpose credential. Delivery operations use separate error and acknowledgement handling.

Redis Pub/Sub is not a durable delivery queue. An accepted publish or successful HTTP response should not be represented as proof of recipient delivery. Monitor the Email Service independently and verify arrival during integration testing.

### 7.4. Authenticated password change

`PUT /change-password` requires the current password and a new password meeting the request model's strength validation. The current credential is verified before writing the replacement bcrypt hash.

### 7.5. Account deletion

`DELETE /delete-account` requires a valid access token, password confirmation and the specified confirmation text. The supplied handler deletes the account identity record from `users`.

Actual deletion of related domain data depends on the deployed database constraints and cross-service deletion policy. This handler alone is not evidence that all downstream data, subscriptions or provider-held information have been erased. The password-confirmation flow also needs distinct testing for accounts registered only with OAuth.

## 8. Inter-service integration

| Dependency | Interaction |
| --- | --- |
| User Service | Authenticated identity/profile retrieval used by downstream workflows |
| Subscription Service | Account synchronisation and subscription context during supported registration/login flows |
| Email Service | Password-reset delivery via Redis events and direct HTTP fallback |
| PostgreSQL | Account lookup, credential storage, failed-login tracking and device enrolment |
| Redis | Session revocation, reset lifecycle, rate limits and event publication |
| Google / Apple | Published verification keys and provider identity validation |

### 8.1. Dependency budgets and reliability

The December recovery was designed to prevent a dependency check in Auth Service from consuming more time than downstream service callers allow.

The supplied recovery patch defines a reusable Redis client per worker with bounded command execution and one bounded retry for idempotent revocation reads. It avoids destroying shared connection pools during transient command failures. Profile retrieval uses bounded database checkout and query execution.

The nominal combined revocation/profile budgets were designed below an existing five-second upstream read deadline. They are application-level budgets, not a guaranteed end-to-end latency ceiling; scheduling, connection-pool cleanup and network overhead can still affect response time.

Connection pool sizing must be planned across all workers and replicas rather than treating each service's configured maximum as a global limit.

## 9. API reference

The following paths are registered in the supplied FastAPI source. Public mobile access uses the gateway's `/auth-service` prefix. Operational endpoints should be exposed only as needed by the deployment.

| Method | Service path | Purpose | Access |
| --- | --- | --- | --- |
| POST | `/register` | Register email/password account | Public, validated request |
| POST | `/login` | Sign in with credentials | Public, credential and lockout checks |
| POST | `/oauth/login` | Exchange verified provider identity | Public, provider identity verification |
| POST | `/refresh` | Renew access token | Valid refresh token |
| POST | `/forgot-password` | Initiate password recovery | Public, rate-limited |
| POST | `/verify-reset-code` | Verify code | Email and valid reset code |
| POST | `/reset-password` | Complete password recovery | Email and valid reset code |
| PUT | `/change-password` | Change current password | Access token and current password |
| DELETE | `/delete-account` | Delete identity account | Access token, password and confirmation |
| POST | `/logout` | Revoke presented access token | Access token |
| GET | `/profile` | Retrieve account identity | Access token |
| GET | `/admin/password-reset-status` | Password-reset operational diagnostics | Access token in supplied route; dedicated admin authorisation not demonstrated |
| GET | `/health` | Process liveness | Operational probe |
| GET | `/metrics` (default) | Operational metrics | Configured metrics protection |

### 9.1. Request conventions

Protected operations use:

```http
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json
```

Use the currently deployed API gateway URL in mobile clients and the private service URL for authorised internal calls. Keep all real credentials out of source control, examples and logs.

### 9.2. Registration and login

`POST /register`:

```json
{
  "name": "Example User",
  "email": "person@example.com",
  "password": "REPLACE_WITH_VALID_PASSWORD"
}
```

`POST /login`:

```json
{
  "email": "person@example.com",
  "password": "REPLACE_WITH_PASSWORD",
  "device": {
    "installationId": "00000000-0000-4000-8000-000000000001",
    "platform": "android",
    "appVersion": "example-version"
  }
}
```

The UUID and credentials above are placeholders for the client's real installation and user-entered credentials.

### 9.3. OAuth login

`POST /oauth/login`:

```json
{
  "provider": "google",
  "id_token": "PROVIDER_ISSUED_ID_TOKEN",
  "email": "person@example.com",
  "name": "Example User",
  "provider_user_id": "PROVIDER_SUBJECT"
}
```

For Apple, use the provider value `apple` and the actual Apple identity token and matching subject. Optional device metadata follows the shared installation model.

The response includes the same session credentials as password login, plus `email` and `is_new_user`.

### 9.4. Token renewal

`POST /refresh`:

```json
{
  "refresh_token": "EXISTING_REFRESH_TOKEN"
}
```

An illustrative successful token response:

```json
{
  "access_token": "NEW_ACCESS_TOKEN",
  "refresh_token": "EXISTING_REFRESH_TOKEN",
  "expires_in": 1800,
  "user_id": "ACCOUNT_ID",
  "name": "Example User",
  "subscription_status": null
}
```

The expiry value shown assumes the default configured access-token lifetime. Subscription context may be absent or null.

### 9.5. Password recovery and account operations

| Endpoint | JSON body fields |
| --- | --- |
| `/forgot-password` | `email` |
| `/verify-reset-code` | `email`, `code` |
| `/reset-password` | `email`, `code`, `new_password` |
| `/change-password` | `currentPassword`, `newPassword` |
| `/delete-account` | `password`, `confirmationText` (required confirmation: delete my account) |

The code and email must correspond to the actual recovery flow; a verification acknowledgement alone is not a substitute for revalidation at the reset endpoint.

### 9.6. Profile response

`GET /profile` returns account identity:

```json
{
  "id": "ACCOUNT_ID",
  "email": "person@example.com",
  "name": "Example User"
}
```

This is not the complete personalised nutrition profile. Use the User Service for preferences, onboarding and other domain-specific data.

## 10. Database schema and migrations

### 10.1. Persistent state

| Table | Purpose |
| --- | --- |
| `users` | Primary identity, email, password hash when applicable, display name, active status, provider association and timestamps |
| `failed_login_attempts` | Failed credential attempts and lockout tracking |
| `user_devices` | Account-scoped installation digest, platform metadata and last-seen information |
| `security_notification_outbox` | Durable new-device notification events for downstream handling |

The original schema documentation describes OAuth identities with a nullable password and a conditional constraint requiring passwords for non-OAuth accounts. The supplied runtime adds provider-related columns idempotently and ensures failed-login indexing/retention. The exact deployed constraint definitions should be verified against the migration scripts, not inferred from runtime SQL alone.

### 10.2. Startup sequence

The supplied Auth Service Dockerfile starts the process only after successful baseline database initialisation and migrations:

```mermaid
flowchart LR
    A["Container startup"] --> B["init_db.py"]
    B -- Success --> C["run_migrations.py"]
    C -- Success --> D["Uvicorn · main:app"]
    D --> E["Create DB / Redis clients and runtime checks"]
    B -- Failure --> F["Stop startup"]
    C -- Failure --> F
```

The original README describes versioned migrations protected by a PostgreSQL advisory lock. Keep baseline schema creation distinct from migrations that modify already-existing tables.

### 10.3. Redis state

Redis stores short-lived reset-code data, reset request limits and JWT revocation records. State expiry is determined by the corresponding token/code lifetime or configured rate-limit window. Email events are a distinct messaging use of Redis and do not share the reset-code lifecycle.

Redis availability is relevant to session security even when PostgreSQL is healthy. Do not flush security state as a generic troubleshooting step.

## 11. Configuration and deployment

### 11.1. Environment configuration

| Variable | Role / supplied default |
| --- | --- |
| `DATABASE_URL` | PostgreSQL/PgBouncer connection URL; secret |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Alternate database configuration |
| `DB_POOL_MIN_SIZE` / `DB_POOL_MAX_SIZE` | Async database pool size per worker; 2 / 10 |
| `DB_POOL_MAX_QUERIES` | Connection query limit; 50000 |
| `DB_POOL_MAX_INACTIVE_CONNECTION_LIFETIME` | Idle lifetime; 300 seconds |
| `REDIS_URL` | Redis connection URL; secret when credentials included |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Alternate Redis configuration |
| `JWT_SECRET` | Deployment signing/verification secret |
| `TOKEN_EXPIRATION_MINUTES` | Access lifetime; 30 |
| `REFRESH_TOKEN_EXPIRATION_DAYS` | Refresh lifetime; 30 |
| `GOOGLE_CLIENT_IDS` | Configured accepted Google OAuth audiences |
| `GOOGLE_WEB_CLIENT_ID` | Google web-client configuration |
| `APPLE_BUNDLE_ID` | Accepted Apple identity audience |
| `DEVICE_ID_HMAC_SECRET` | Account-scoped installation digest secret |
| `LOGIN_MAX_ATTEMPTS` | Login attempt threshold; 5 |
| `LOGIN_LOCKOUT_WINDOW_MINUTES` | Failed-login window; 15 |
| `FAILED_ATTEMPT_RETENTION_DAYS` | Failed-login retention; 7 |
| `RESET_CODE_EXPIRATION_MINUTES` | Reset-code lifetime; 15 |
| `EMAIL_SERVICE_URL` | Private Email Service address |
| `SUBSCRIPTION_SERVICE_URL` | Private Subscription Service address |
| `SERVICE_HTTP_MAX_CONNECTIONS` | HTTP connection limit; 100 |
| `SERVICE_HTTP_MAX_KEEPALIVE` | HTTP keep-alive pool limit; 20 |
| `SERVICE_HTTP_TIMEOUT_SECONDS` | HTTP timeout setting; 10 seconds |
| `METRICS_ENABLED`, `METRICS_PATH`, `METRICS_AUTH_TOKEN` | Metrics enablement, path and access configuration |
| `NODE_ENV` | Environment-sensitive metrics configuration; production by default |
| `PORT` | Container port; 8081 |

The runtime supports selected mounted secret files as well as environment variables. Supply real secret values via the deployment configuration, not by committing a populated environment file.

### 11.2. Local development

Within the existing Auth Service directory:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set up isolated PostgreSQL and Redis instances, configure test provider audiences and service URLs, and ensure the schema initialisers/migrations are available.

```bash
python init_db.py
python run_migrations.py
uvicorn main:app --host 127.0.0.1 --port 8081
```

Use a staging environment for provider sign-in, transactional email tests and recovery fault injection.

### 11.3. Container deployment

The supplied Dockerfile uses Python 3.11 slim, installs dependencies, copies the service build context and creates a non-root application user. Its startup chain uses conditional success checks before launching Uvicorn on IPv6, with two workers and the configured port.

The Docker health check tries IPv6 loopback and then IPv4. The process uses the existing Railway private-network configuration. Ensure the gateway and internal service URLs are aligned with the actual deployment.

Confirm:

- Database initialisation and migrations complete before server startup.
- Required dependencies and shared error modules exist in the service image.
- Redis, database and HTTP capacity are sized across workers/replicas and the shared PgBouncer deployment.
- Auth, User and Subscription Service timeout choices are compatible.
- Private proxy boundaries and forwarded-header trust match the infrastructure.
- Metrics credentials and provider audiences are configured before enabling related operations.

### 11.4. Project structure

```text
auth_service/
├── main.py                 # API and authentication orchestration
├── device_login.py         # Post-login installation enrolment
├── device_security.py      # Device persistence and outbox
├── errors/                 # Error handlers, catalogue and logging
├── metrics.py              # Operational telemetry
├── init_db.py              # Baseline schema initialisation
├── run_migrations.py       # Versioned schema updates
├── migrations/            # Schema migration definitions
├── requirements.txt
└── Dockerfile
```

The recovery patch also included a standalone mock-based regression harness. This is supporting validation material; do not imply the harness has been added to the live repository unless it has actually been committed.

## 12. Security and privacy

Implemented controls in scope include:

- Server-side provider identity verification.
- Bcrypt password hashing and request validation.
- Access/refresh token separation and expiry checking.
- Redis-based revocation with bounded fail-closed checks in revised Auth Service handlers.
- Failed-login lockout and password-reset rate limiting.
- Authenticated account changes and password confirmation.
- Account-scoped installation digests and transactional device enrolment.
- Secret configuration and structured error handling.
- Token-protected production metrics and non-root container execution.

Do not log passwords, bearer tokens, reset codes, signing secrets or unredacted provider credentials. Device metadata, authentication events, account identity and failed-attempt records are personal or security-sensitive data and require appropriate access and retention controls.

Use secure transport, private service networking where configured, minimal database privileges and restricted operational endpoint exposure. Review CORS and forwarded-header trust for the actual deployment boundary.

The service does not claim full session revocation across all devices after every password change or recovery. Account deletion, role-based administrative access, provider callback security, password-reset concurrency and cross-service revocation enforcement remain areas for end-to-end assurance.

These are implementation descriptions and engineering recommendations, not a third-party security certification or a legal compliance determination.

## 13. Observability and troubleshooting

### 13.1. Centralised error handling

The Auth Service installs the shared structured error system from its `errors` package. Stable codes enable the clients to map errors to localised messages and to distinguish a dependency failure from an authentication failure.

The revised logger includes timestamps, service identity, event name, severity and request correlation. Selected events include error codes, status, route, dependency, phase, attempt number and duration. Avoid logging raw request bodies or credential-bearing Redis keys.

### 13.2. Health and metrics

| Endpoint | Behaviour |
| --- | --- |
| `/health` | Returns a simple healthy service response; process liveness only |
| `/metrics` | Configurable Prometheus-compatible telemetry; production access requires metrics configuration/credential |
| `/admin/password-reset-status` | Operational password-reset diagnostics; restrict exposure to authorised operators |

The health endpoint does not probe database or Redis readiness. A container can be live while requests fail because of a dependency. Verify the real profile, login or refresh workflow in staging, alongside process metrics.

### 13.3. Error categories

| Error code | Meaning / diagnostic direction |
| --- | --- |
| `AUTH_ACCESS_TOKEN_EXPIRED` | Access credential expired; use the supported refresh flow |
| `AUTH_TOKEN_INVALID` | Invalid access credential or incompatible token claims |
| `AUTH_SESSION_EXPIRED` | Refresh session expired; re-authentication may be required |
| `AUTH_SESSION_REVOKED` | Session credential has been revoked |
| `AUTH_SERVICE_UNAVAILABLE` | Transient dependency failure in protected authentication operations |
| `AUTH_REFRESH_UNAVAILABLE` | Unable to confirm token renewal |
| `AUTH_OAUTH_UNAVAILABLE` | Provider verification configuration or service unavailable |
| `AUTH_SIGN_IN_METHOD_CONFLICT` | Existing account uses an incompatible sign-in method |
| `AUTH_RESET_RATE_LIMITED` | Reset-request allowance exhausted |
| `AUTH_RESET_CODE_INVALID_OR_EXPIRED` | Code missing, invalid or expired |
| `AUTH_RESET_ATTEMPTS_EXHAUSTED` | Reset-code attempts exhausted |
| `AUTH_PASSWORD_RESET_UNCONFIRMED` | Reset outcome could not be confirmed |
| `AUTH_LOGOUT_UNCONFIRMED` | Server could not confirm access-token revocation |
| `AUTH_PROFILE_LOAD_FAILED` | Identity lookup failed |

Investigate by correlating request IDs between the gateway, Auth Service and downstream caller. For reset delivery issues, inspect the Email Service rather than treating the Auth Service acknowledgement as proof of delivery. For new-device notification issues, inspect the associated device/outbox event and downstream dispatch.

## 14. Verification and regression testing

### 14.1. Documented recovery validation

The supplied December recovery artifact includes a recorded test run with **14 passing mock-based tests**, covering revocation, bounded Redis failure, client reuse, distinct reset-rate state, profile response compatibility, mutation retry discipline, logout failure semantics and refresh behaviour during dependency failure.

These tests extracted production routines and substituted mock dependencies; they did not start the complete service or exercise real Redis Lua execution, PostgreSQL/PgBouncer, provider identity verification or transactional email delivery.

### 14.2. Recommended integration checks

| Area | Acceptance check |
| --- | --- |
| Register and login | Valid account creation, duplicate-account behaviour and correct password validation |
| Login lockout | Threshold checked before credential authentication; normal recovery after reset window |
| OAuth | Actual Google and Apple sign-in, incorrect audience, invalid token, linked accounts and conflict response |
| Mobile session | Expired access token triggers supported renewal on both clients |
| Revocation | Revoked token rejected, logout failure accurately reported |
| Redis outage | Protected endpoint returns bounded dependency error; client does not incorrectly discard valid session locally |
| Database outage | Profile retrieval fails clearly without indefinite dependency wait |
| Device first enrolment | One recognised installation; no new-device event for initial enrolment |
| Device changes | Additional installation creates one event; recognised installation updates last seen |
| Parallel device login | Concurrency preserves enrolment/outbox consistency |
| Password reset | Known/unknown address handling, expiry, incorrect code, concurrent request limits and confirmed email arrival |
| Password update | New credential works; verify the intended session invalidation policy |
| Account deletion | Confirmation checks and complete downstream data lifecycle are verified |
| Observability | Correlated errors and metrics provide diagnostics without exposing secrets |
| Deployment | Schema failure prevents application startup; private networking and pool sizing function under realistic load |

Test dependency fault handling in an isolated staging environment. Do not intentionally interrupt production Redis or invalidate live user sessions to demonstrate recovery.

## 15. Engineering evolution

| Previous limitation | Documented change |
| --- | --- |
| OAuth identity trusted without sufficient server-side proof | Provider-token verification and account-resolution checks |
| Database initialisation and runtime could target different connections | Consistent configuration parsing described by earlier project documentation |
| IPv4-only startup resolution conflicted with deployment networking | Removal of the incompatible readiness check described by earlier documentation |
| Failed migrations could be followed by application startup | Conditional initialisation/migration chain in supplied Dockerfile |
| Login lockout checked too late | Failed-attempt policy evaluated before password verification |
| Raw internal errors reached clients | Centralised error catalogue and sanitised messages |
| Redis revocation outage disrupted downstream reads | Pooled, bounded revocation checking with explicit unavailable response |
| Auth profile lookup exceeded downstream timing expectations | Bounded checkout and query budget |
| Shared connection handling could disrupt concurrent requests | Reusable per-worker Redis client; no pool destruction for transient operation errors |
| Reset rate-limit data types collided | Separate atomic short-window and daily accounting |
| Mobile session recovery misclassified transient failures | Distinct token-expiry versus dependency-failure handling |
| Insufficient new-device visibility | Account-scoped device enrolment and transactional notification outbox |
| Metrics described as future work | Configurable metrics endpoint and structured events now present |

These changes demonstrate the evolution from basic identity authentication towards a more observable and resilient multi-client service. Historical fixes described in the earlier README are retained as project history, not as independently re-audited deployment findings.

## 16. Known limitations and roadmap

| Current limitation | Direction for future assurance or improvement |
| --- | --- |
| Account-activity checks differ between OAuth, password login and refresh paths | Review consistent disabled-account enforcement across authentication methods |
| Refresh returns existing refresh token | Evaluate rotation, reuse detection and an explicit session lifecycle |
| Logout revokes the presented access token | Evaluate device/session-wide logout and consistent enforcement across services |
| Password change/reset does not demonstrate all-session revocation | Define and verify the intended security policy |
| Reset-password request does not share the same explicit strength validator as registration/change-password | Unify credential policies and test consistency |
| Reset-code consumption spans Redis and database operations | Verify concurrent reset requests and partial-failure semantics |
| Provider-only account deletion uses password confirmation in the supplied handler | Design and verify provider re-authentication for account deletion |
| Apple identity edge cases are not fully audited | Review signed email/nonce requirements, repeat sign-in and replay resistance |
| Device tracking is best-effort, not attestation | Improve operational monitoring of notification outbox and device-management policy |
| Password-reset event publication is not delivery confirmation | Measure downstream dispatch and successful delivery separately |
| Password-reset diagnostic route has no demonstrated dedicated admin role guard | Restrict access according to the approved operational policy |
| Liveness does not check dependencies | Add separate readiness and synthetic authentication checks as appropriate |
| Recovery tests use mocked dependencies | Add full-service integration, concurrency and load testing |

This roadmap is a record of known source-level scope and potential improvement areas, not a commitment to rewrite the backend or a claim that planned controls are already implemented.

---

*Original documentation created: 4 July 2025.*

*Documentation updated: 30 December 2026.*
