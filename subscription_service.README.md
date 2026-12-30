# NourishGenie — Subscription Service

**Premium entitlement management, provider-aware billing, promotional access and resilient subscription status.**

[System documentation](README.md) · [Android](android.README.md) · [iOS](ios.README.md) · [Auth Service](auth_service.README.md) · [User Service](user_service.README.md) · [Image Service](image_service.README.md) · [Email Service](email_service.README.md)

The Subscription Service manages premium access for NourishGenie, separating the billing lifecycle from the nutrition, meal recommendation and account-management domains. It supports backend trials, promotional access and a consistent subscription-status contract consumed by the native applications. NourishGenie now uses native store billing exclusively for mobile subscriptions: Google Play Billing on Android and the App Store through StoreKit 2 on iOS. Stripe has been removed as a customer-facing subscription purchase option, as confirmed by the project owner.

This document reflects the supplied Subscription Service application and Dockerfile, the December 2026 recovery patch, the original service documentation and the available mobile integration files. It distinguishes implemented backend functions from client-side behaviour and future improvements. The latest product clarification supersedes the historical Stripe checkout model. The reviewed backend snapshot still contains Stripe code; its physical removal from the deployed backend has not been verified. Historical routes, configuration and tests are separated below rather than represented as current subscriptions.

**Documentation updated: 30 December 2026.**

## Contents

- [Service overview](#1-service-overview)
- [Architecture and technology](#2-architecture-and-technology)
- [Entitlements and subscription status](#3-entitlements-and-subscription-status)
- [Registration and trial provisioning](#4-registration-and-trial-provisioning)
- [Native billing model](#5-native-billing-model)
- [Google Play Billing](#6-google-play-billing)
- [iOS and StoreKit](#7-ios-and-storekit)
- [Promotional access](#8-promotional-access)
- [API reference](#9-api-reference)
- [Data persistence and provider reconciliation](#10-data-persistence-and-provider-reconciliation)
- [Configuration and deployment](#11-configuration-and-deployment)
- [Security and privacy](#12-security-and-privacy)
- [Reliability, error handling and observability](#13-reliability-error-handling-and-observability)
- [Verification and regression testing](#14-verification-and-regression-testing)
- [Engineering evolution](#15-engineering-evolution)
- [Known limitations and roadmap](#16-known-limitations-and-roadmap)

## 1. Service overview

| Domain | Responsibility |
| --- | --- |
| Premium access | Return subscription, trial, coupon and lifetime status |
| Trial provisioning | Create a backend trial during Auth Service account synchronisation |
| Native billing | In-app digital subscriptions purchased and managed through the relevant platform store |
| Google Play | Server-side verification of purchase tokens, product and base-plan mapping, acknowledgement and notification reconciliation |
| iOS integration | Supply backend status and coupon information to the native StoreKit-aware subscription manager |
| Promotional access | Generate, validate, redeem and deactivate coupon codes |
| Provider reconciliation | Detect overlapping paid subscriptions and supersede eligible trial or stale subscription rows |
| Data integrity | Persist subscription records, provider identifiers, payment history and event-processing state |
| Operational reliability | Bound database connections and distinguish unavailable status from genuine access decisions |
| Observability | Correlate requests, record dependency failures and expose protected metrics |

The service owns the billing and entitlement data it maintains. It does not generate meals, calculate nutritional targets, perform allergy screening or store food-reference data. The mobile applications use entitlement status to decide how to present premium features; authorisation of protected backend operations remains a separate server-side responsibility.

## 2. Architecture and technology

### 2.1 Logical architecture

```mermaid
flowchart TB
    A["Android · Google Play Billing"] --> G["API Gateway"]
    I["iOS · StoreKit 2"] --> G
    G --> S["Subscription Service · Flask"]
    U["Auth Service"] -->|Internal account sync| S
    S --> D[("PostgreSQL")]
    S --> R[("Redis · coupon attempt limits")]
    S --> P["Google Play Developer API"]
    P -->|Pub/Sub RTDN| G
    A -->|Native subscription purchase| GP["Google Play Store"]
    I -->|Device purchase and restore| AP["Apple App Store"]
    M["Prometheus · protected scrape"] --> S
```

This is a logical integration diagram rather than a claim about the exact deployed ingress or database topology. The retired Stripe checkout is deliberately excluded from the current architecture diagram. The Apple relationship is client-side in the reviewed code; no Apple-to-backend notification path is asserted.

### 2.2 Technology stack

| Technology | Application |
| --- | --- |
| Python 3.11 / Flask | HTTP endpoints and domain logic |
| Gunicorn | Threaded production WSGI workers |
| PostgreSQL / psycopg2 | Durable billing records and bounded threaded connection pooling |
| Redis | Per-user coupon attempt controls |
| Google Play Billing / StoreKit 2 | Native mobile subscription purchasing and management |
| Google Auth / Google Play Developer API | Server credentials and purchase-state retrieval |
| PyJWT | Bearer access-token verification |
| Prometheus-compatible metrics | Request, dependency, billing and event monitoring |
| Docker / Railway | Container deployment and managed configuration |

The supplied Dockerfile uses the slim Python 3.11 image, a non-root application user and port 8084. The application can work with a PostgreSQL connection pooler; actual database connection routing and deployment limits need to be checked in the environment.

## 3. Entitlements and subscription status

### 3.1 Status evaluation

The backend's `format_subscription_status(user_id)` reads active coupon access and the latest subscription record. Coupon access takes precedence in the returned status. The recovery implementation releases the coupon-query connection before making the subscription read.

```mermaid
flowchart TD
    Q["Authenticated GET /status"] --> C["Read coupon redemption"]
    C --> R["Release connection"]
    R --> S["Read latest subscription"]
    S --> B{"Active coupon access?"}
    B -->|Yes| L["Coupon or lifetime status"]
    B -->|No| E{"Subscription record?"}
    E -->|No| N["Default inactive status"]
    E -->|Yes| P["Map paid or trial state"]
    L --> O["Return status JSON"]
    P --> O
    N --> O
    C -->|Dependency failure| X["Retryable service error"]
    S -->|Dependency failure| X
```

| State | Backend status representation |
| --- | --- |
| Paid active | `isSubscribed: true` |
| Unexpired trial | `isInTrialPeriod: true`, `isSubscribed: false` |
| Active time-limited coupon | `hasCouponAccess: true`, subscribed, expiry reported |
| Lifetime coupon | `isLifetime: true`, subscribed, no expiry |
| Inactive / no subscription | Neither paid nor trial entitlement |
| Cancellation scheduled | Auto-renewal disabled; access may continue while the stored subscription remains active |
| Verification unavailable | Structured service error, not an invented inactive status |

The client gate must consider both paid and trial flags. The backend deliberately does not represent a trial as a paid subscription. The status formatter maps only `MONTHLY` and `ANNUAL` into the client plan enum; the internal trial sentinel and coupon access are not exposed as plan values.

### 3.2 Response contract

| Field | Meaning |
| --- | --- |
| `isSubscribed` | Active paid or coupon entitlement |
| `isInTrialPeriod` | Unexpired backend trial |
| `currentPlan` | MONTHLY, ANNUAL or null |
| `startDate` | Recorded subscription start |
| `trialEndDate` | Recorded trial end |
| `nextBillingDate` | Next billing date, or coupon expiry in the coupon response |
| `autoRenewEnabled` | Stored renewal setting |
| `canceledDate` | Recorded cancellation date |
| `trialDaysRemaining` | Rounded remaining trial days; legacy field also carries coupon duration |
| `showSubscriptionPrompt` | Backend trial reminder decision |
| `hasCouponAccess` | Active redeemed coupon |
| `isLifetime` | Lifetime promotional access |
| `couponExpiresAt` | Expiry of time-limited promotional access |
| `provider` | Optional provider indicator, including PLAY_STORE, COUPON or LIFETIME; STRIPE may occur in historical records |

Lifetime access uses a legacy remaining-days sentinel internally in the response; clients should use `isLifetime`, not display a countdown. The inactive response may omit `provider`, so a client should tolerate null or missing provider values.

Dates are serialised as ISO-formatted timestamps. The status formatter uses UTC for entitlement calculations. It is a read of persisted backend state, not a fresh store API call on every mobile screen appearance.

### 3.3 Plans and pricing

The service defines monthly and annual plan metadata and exposes it through `GET /plans`. Google Play uses the verified product's base-plan identifier. Apple purchase presentation uses StoreKit product data.

Provider pricing, currencies, regional offers and renewal terms should be obtained from the applicable checkout provider; backend plan metadata is not a universal price guarantee. Live prices are intentionally not asserted in this README.

## 4. Registration and trial provisioning

The Auth Service invokes the private `POST /sync-user` endpoint with internal-service authentication. It upserts the minimal user record and attempts to provision a trial in a transaction. The supplied implementation uses an active/trial conflict constraint to avoid inserting an additional concurrent active or trial row.

```mermaid
sequenceDiagram
    participant A as Auth Service
    participant S as Subscription Service
    participant D as PostgreSQL
    A->>S: Internal account synchronisation
    S->>S: Validate internal authentication and user ID
    S->>D: Upsert user and insert trial if allowed
    D-->>S: Transaction result
    S-->>A: Success or structured error
```

The default trial duration is 14 days and is configurable through `SUBSCRIPTION_TRIAL_DAYS`. The registration trial does not require a payment method and is created with auto-renewal disabled. The internal plan sentinel is `TRIAL`.

The older backend snapshot contains a separate subscription-start flow; the current documented registration trial is the Auth Service-provisioned trial. Repeated account synchronisation after a previous trial has expired requires separate eligibility testing; the conflict clause alone is not proof of a once-per-lifetime trial policy.

## 5. Native billing model

NourishGenie has moved away from direct Stripe checkout for subscriptions. Paid subscriptions are purchased through the platform's own in-app billing system. The backend continues to manage the entitlement states it can establish, including application trials and promotional or lifetime access.

### 5.1 Platform responsibilities

| Platform | Purchase mechanism | Verification evidenced by supplied code |
| --- | --- | --- |
| Android | Google Play Billing | Backend purchase-token verification against Google |
| iOS | App Store In-App Purchase / StoreKit 2 | Native verified StoreKit entitlements merged with backend status |
| Backend trial | Auth Service synchronisation | PostgreSQL trial record |
| Promotional access | Coupon redemption | PostgreSQL redemption and entitlement records |

App Store In-App Purchase is distinct from Apple Pay. StoreKit provides the native in-app subscription workflow; no generic Apple Pay checkout is claimed here.

```mermaid
flowchart TD
    U["NourishGenie premium access"] --> A["Android"]
    U --> I["iOS"]
    A --> P["Google Play Billing"]
    I --> S["App Store · StoreKit 2"]
    P --> V["Server verifies purchase token"]
    S --> L["Device verifies StoreKit entitlement"]
    V --> E["Backend status"]
    E --> G["Client entitlement presentation"]
    L --> G
```

### 5.2 Subscription management

Users purchase, restore where supported and manage renewals through their platform store's appropriate mechanisms. Pricing and subscription terms are presented using store product data. The application does not offer a separate Stripe card entry or checkout flow for mobile subscriptions. Backend trials and coupon access remain separate from store billing.

### 5.3 Historical integration boundary

The previously supplied Python snapshot still contains direct Stripe routes, startup configuration, webhook handlers and payment tables. Their presence establishes historical implementation, not current product availability. No claim is made that the deployed backend has already deleted these functions, retired callback registrations or removed all Stripe dependencies. Verify the latest application, environment variables, gateway routes and migrations before documenting a complete backend retirement. Do not delete historical billing records merely because a purchase option has been removed.

## 6. Google Play Billing

### 6.1 Server-authoritative verification

Android submits a purchase token through `POST /google-play/verify`. Product, base plan and subscription state are obtained from Google rather than trusted from the client. Google service-account credentials stay on the server.

The supplied service:

1. Checks configuration and validates the submitted token.
2. Requests the purchase from the Google Play Developer API.
3. Checks the account identifier when Google supplies one and detects an existing token bound to another account.
4. Checks conflicting paid entitlements before granting a new one.
5. Maps Google product and base plan into NourishGenie's internal plan representation.
6. Persists or updates the subscription using the purchase token as its identity.
7. Supersedes eligible trial or stale rows after the new row is persisted.
8. Attempts acknowledgement after persistence if the purchase is pending acknowledgement.
9. Returns the refreshed subscription-status response.

```mermaid
sequenceDiagram
    participant C as Android client
    participant S as Subscription Service
    participant P as Google Play API
    participant D as PostgreSQL
    C->>S: Submit purchase token
    S->>P: Retrieve subscription state
    P-->>S: Product, base plan, account and state
    S->>D: Check ownership and provider conflicts
    S->>D: Persist verified subscription
    S->>P: Acknowledge when required
    S-->>C: Subscription status
```

The configured default product is `nourishgenie_premium`, with monthly and annual base plans. A single product can contain both base plans. The service stores verified Play records with provider `PLAY_STORE`.

### 6.2 Provider state mapping

| Google state | Internal status | Renewal flag from mapping |
| --- | --- | --- |
| ACTIVE | active | true |
| IN_GRACE_PERIOD | active | true |
| CANCELED | active | false |
| ON_HOLD | past_due | false |
| PAUSED | paused | false |
| EXPIRED | expired | false |
| Unrecognised state | expired | false |

The cancellation mapping retains access until the provider's subsequent expiration state is reconciled. The formatter relies on stored status; independent expiry enforcement and missed-notification reconciliation should be reviewed before claiming that all stale entitlements are automatically removed.

### 6.3 Real-time Developer Notifications (RTDN)

`POST /google-play/rtdn` receives Pub/Sub notifications after verifying the configured callback credential. It decodes the envelope and fetches authoritative provider state using the purchase token. Existing token ownership or the provider account identifier supports reconciliation.

- Test notifications and unprocessable or irrelevant messages are acknowledged as appropriate.
- Transient Google API and database errors return a retryable failure.
- Unknown tokens without attributable accounts are logged for manual reconciliation instead of assigned arbitrarily.
- RTDN updates reuse the same subscription upsert logic as client verification.

The supplied implementation uses a configured shared callback token, not a demonstrated Pub/Sub OIDC validation flow. Production configuration should be reviewed separately. No Apple notification integration is implied by this endpoint.

## 7. iOS and StoreKit

The available iOS implementation uses StoreKit 2 to load products, initiate purchases, restore purchases, inspect verified entitlements and listen for transaction updates. The backend provides its existing subscription status, plans and coupon endpoints.

```mermaid
flowchart LR
    SK["StoreKit · verified entitlement"] --> M["iOS SubscriptionManager"]
    B["Backend /status · trial or coupon or provider status"] --> M
    M --> UI["Premium presentation and access gate"]
    SK -->|Transaction updates| M
```

The iOS subscription manager refreshes StoreKit and backend status concurrently, merges an active local StoreKit entitlement with backend data, and may use a verified local entitlement when the backend status is unavailable. It preserves coupon and lifetime information when merging. Session-generation checks prevent a canceled or previous-session fetch from replacing the current state.

The method named `syncWithStoreKit()` in the supplied Swift source refreshes and merges local StoreKit state; it does not submit an Apple transaction to the server. The provided Subscription Service does not expose an Apple purchase-verification endpoint or App Store Server Notifications handler. Consequently:

- The current evidence supports native iOS StoreKit entitlement handling, not server-side Apple receipt or signed-transaction verification.
- Cross-platform recognition of an Apple purchase, Apple refund reconciliation and Apple/Play double-billing prevention are not confirmed by the reviewed backend.
- The backend status should not be described as incorporating Apple purchase records unless a separate, newer integration is supplied and verified.

Keep native StoreKit handling documented separately in the iOS README rather than presenting it as a server implementation.

## 8. Promotional access

Coupons grant premium access independently of a payment-provider subscription.

| Coupon type | Access duration |
| --- | --- |
| `DAYS_30` | 30 days |
| `DAYS_365` | 365 days |
| `LIFETIME` | No expiration date |

The administrator can generate individual or batch codes, list coupons and deactivate them. The authenticated user can validate and redeem a code.

Redemption checks the active flag, validity dates, redemption limits and whether the same user already redeemed it. A new time-limited coupon can extend existing time-limited access. Lifetime redemptions use a null expiration date. `coupon_redemptions` records entitlement independently from the coupon's future availability.

Deactivating a coupon prevents new eligible redemptions; it does not automatically revoke already-granted access in the supplied status query. Revocation would need its own explicit policy.

Redis limits validation and redemption attempts per user within a bounded window. The current implementation fails open if Redis is unavailable; it does not promise abuse prevention during a Redis outage. Concurrent redemption and maximum-use enforcement should be verified with database integration tests.

## 9. API reference

The paths below refer to the Flask service. Mobile requests through the public gateway are prefixed with `/subscription-service`, for example `GET /subscription-service/status`. Internal routes and admin operations should not be exposed as unrestricted publicly callable operations.

### 9.1 Subscription status and plans

| Method | Service path | Authentication | Purpose |
| --- | --- | --- | --- |
| GET | `/plans` | User bearer token | Return plan metadata |
| GET | `/status` | User bearer token | Return entitlement status |

### 9.2 Coupons and operations

| Method | Service path | Authentication | Purpose |
| --- | --- | --- | --- |
| POST | `/coupons/validate` | User bearer token | Validate submitted coupon |
| POST | `/coupons/redeem` | User bearer token | Redeem coupon |
| POST | `/admin/coupons/generate` | Admin credential | Generate individual coupon |
| POST | `/admin/coupons/batch` | Admin credential | Generate batch |
| GET | `/admin/coupons` | Admin credential | List coupons |
| POST | `/admin/coupons/<coupon_id>/deactivate` | Admin credential | Deactivate coupon |
| GET | `/admin/subscription-conflicts` | Admin credential | Administrative reconciliation report |

### 9.3 Callbacks, internal endpoints and health

| Method | Service path | Authentication | Purpose |
| --- | --- | --- | --- |
| POST | `/google-play/verify` | User bearer token | Verify Play purchase |
| POST | `/google-play/rtdn` | Configured callback credential | Reconcile Google notifications |
| POST | `/sync-user` | Internal-service secret | Account synchronisation and trial |
| GET | `/health` | Service health probe | Dependency diagnostics |
| GET | Configured metrics path (default `/metrics`) | Metrics token | Prometheus scrape |

**Route inventory:** 14 non-Stripe route registrations evidenced in the reviewed snapshot, including the metrics route. The source snapshot registered 24 routes in total, including the 10 historical routes below. The live route count after retirement is not independently verified.

### 9.4 Historical routes — not the current mobile purchase API

The older source also registered the following direct billing endpoints. They are retained in this inventory only to document the change in architecture, not as recommended client integrations. Their current deployment status is unverified.

| Method | Service path | Historical authentication | Historical purpose |
| --- | --- | --- | --- |
| POST | `/start` | User bearer token | Start trial or Stripe subscription |
| POST | `/create-setup-intent` | User bearer token | Create Stripe SetupIntent |
| POST | `/start-subscription-with-setup` | User bearer token | Start Stripe subscription using setup |
| POST | `/create-payment-intent` | User bearer token | Create Stripe PaymentIntent |
| POST | `/payment-method` | User bearer token | Update payment method |
| POST | `/cancel` | User bearer token | Schedule cancellation |
| POST | `/auto-renewal` | User bearer token | Update auto-renewal |
| GET | `/config` | Public | Stripe publishable configuration |
| POST | `/webhook` | Stripe signature | Process Stripe event |
| POST | `/subscription-service/webhook` | Stripe signature | Legacy direct callback |

### 9.5 Example status request

```http
GET /subscription-service/status HTTP/1.1
Authorization: Bearer ACCESS_TOKEN
```

Illustrative lifetime response:

```json
{
  "isSubscribed": true,
  "isInTrialPeriod": false,
  "currentPlan": null,
  "startDate": null,
  "trialEndDate": null,
  "nextBillingDate": null,
  "autoRenewEnabled": false,
  "canceledDate": null,
  "trialDaysRemaining": 9999,
  "showSubscriptionPrompt": false,
  "hasCouponAccess": true,
  "isLifetime": true,
  "couponExpiresAt": null,
  "provider": "LIFETIME"
}
```

Use authenticated test accounts for examples. Never include live tokens, provider secrets or purchase identifiers in documentation or logs shared publicly.

## 10. Data persistence and provider reconciliation

### 10.1 Runtime table responsibilities

The supplied application references the following PostgreSQL tables. This is a logical inventory, not complete DDL or a claim about the current production migration version.

| Table | Purpose |
| --- | --- |
| `users` | Minimal billing account identity |
| `user_payment_profiles` | Historical Stripe customer association; current usage unverified |
| `payment_methods` | Historical direct-billing payment-method references |
| `subscriptions` | Plan, status, trial, renewal, provider and dates |
| `subscription_payments` | Historical invoice/payment history |
| `processed_webhook_events` | Historical Stripe event identity, processing status and attempts |
| `coupons` | Promotional code definitions, validity and usage |
| `coupon_redemptions` | User-specific promotional entitlements |

```mermaid
erDiagram
    USERS ||--o{ SUBSCRIPTIONS : holds
    USERS ||--o{ USER_PAYMENT_PROFILES : associates
    USERS ||--o{ PAYMENT_METHODS : uses
    SUBSCRIPTIONS ||--o{ SUBSCRIPTION_PAYMENTS : records
    USERS ||--o{ COUPON_REDEMPTIONS : receives
    COUPONS ||--o{ COUPON_REDEMPTIONS : grants
```

The diagram expresses logical relationships, not exact database constraint cardinalities. The event-processing table is separate from the user-subscription relationship.

The table inventory and relationship diagram include historical data structures; the current post-retirement schema has not been supplied. The supplied source uses `coupons` and `coupon_redemptions` rather than assuming every older promotional table in the historical README still serves the runtime paths.

### 10.2 Cross-provider conflict handling

Google Play verification checks existing paid subscription rows, including historical provider records if present, before granting a Play entitlement. It can supersede existing application trial rows and eligible stale subscription rows. The admin conflict report assists operational reconciliation.

A database migration helper adds `provider` and `play_purchase_token` columns to the subscriptions table and creates a partial unique index on non-null Play tokens. The helper is invoked during application startup and retried before Play writes when necessary. These changes are additive and intended to preserve existing subscription records, including any historical Stripe data.

The status read selects the latest subscription row rather than reconciling all provider records at read time. Administrative reconciliation remains important for overlapping or stale rows. This is not a guarantee of globally atomic purchase processing, especially across distinct provider systems.

## 11. Configuration and deployment

### 11.1 Required configuration

Use Railway service variables or mounted secret files according to the existing deployment pattern. Do not commit credentials.

| Variable | Responsibility |
| --- | --- |
| `DATABASE_URL` | Application PostgreSQL connection |
| `DATABASE_UNPOOLED_URL` | Direct migration connection when configured |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Alternative database settings |
| `REDIS_URL` | Redis connection configuration |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Alternative Redis settings |
| `JWT_SECRET` | Access-token verification |
| `INTERNAL_SERVICE_SECRET` | Internal Auth Service synchronisation |
| `ADMIN_API_KEY` | Administrative coupon and conflict operations |
| `SUBSCRIPTION_TRIAL_DAYS` | Trial length (default 14) |
| `ANDROID_PACKAGE_NAME` | Google Play app identity |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Google API credentials |
| `PUBSUB_VERIFICATION_TOKEN` | RTDN callback authentication |
| `PLAY_PRODUCT_ID` | Google Play product identifier |
| `PLAY_BASE_PLAN_MONTHLY`, `PLAY_BASE_PLAN_ANNUAL` | Base plan mapping |
| `METRICS_AUTH_TOKEN`, `METRICS_PATH` | Protected metrics configuration |

The reviewed code validates critical authentication configuration at startup and warns when Google Play configuration is incomplete. Some secrets can be read from mounted files with environment-variable fallback; deployment should use explicit credentials rather than development defaults.

**Historical startup dependency:** The older source still validates Stripe credentials and price IDs, and its health check includes Stripe configuration. These are legacy dependencies, not requirements of the current native billing model. Verify the current `app.py`, requirements and deployment configuration before removing those variables from Railway; an old binary that still validates them may fail to start. This documentation change does not alter the running service.

### 11.2 Connection and worker configuration

| Setting | Supplied default |
| --- | --- |
| `PORT` | 8084 |
| `WEB_CONCURRENCY` | 2 |
| `GUNICORN_THREADS` | 16 |
| `DB_POOL_MIN` | 2 |
| `DB_POOL_MAX` | 10 |
| `DB_CONNECT_TIMEOUT` | 5 seconds |
| `DB_POOL_ACQUIRE_TIMEOUT` | 5 seconds |
| `DB_STATEMENT_TIMEOUT_MS` | 30,000 |
| Gunicorn request timeout | 120 seconds |
| Gunicorn graceful timeout | 30 seconds |

These are source and Dockerfile defaults, not measured production settings. Each worker has its own local pool; two workers with a maximum of ten connections each can permit twenty local pooled application connections per replica, excluding direct migration connections. Actual PostgreSQL server-side usage depends on the pooler and all other services.

### 11.3 Local development and Docker lifecycle

From the actual subscription-service directory in the repository, install the service's pinned requirements and configure a disposable test database, Redis and provider test environment. Keep the existing schema initialisation and migration scripts.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python init_db.py
python run_migrations.py
```

For a container build with the supplied Dockerfile:

```bash
docker build -t nourishgenie-subscription-service .
```

Supply environment variables securely when running the image. The Dockerfile starts the service through the following sequence:

```text
init_db.py
    -> run_migrations.py
        -> Gunicorn
```

The shell uses conditional chaining so an unsuccessful initialisation or migration prevents Gunicorn from starting. It runs as a non-root user, binds IPv6, and probes the local health route over IPv6 or IPv4.

Do not rerun destructive setup, wipe billing tables or change live provider settings to troubleshoot read-path failures. Validate migrations and provider configuration in staging first.

## 12. Security and privacy

| Control | Reviewed behaviour |
| --- | --- |
| User authentication | Verify signed JWT bearer tokens and check the corresponding database account |
| Token handling | Reject refresh tokens at protected user endpoints and distinguish expired access tokens |
| Internal synchronisation | Separate shared-secret check for the internal endpoint |
| Admin operations | Separate admin credential with constant-time comparison |
| Native store purchasing | Use platform billing interfaces; server-side Play verification and verified local StoreKit handling are distinct |
| Play purchases | Retrieve authoritative state from Google and enforce available account binding |
| RTDN | Separate callback credential and authoritative provider-state retrieval |
| Data separation | Persist provider references rather than requiring raw card payloads in the service API |
| Error reporting | Return structured codes and avoid provider payloads or secrets in the structured error helper |
| Deployment | Non-root service container and environment/secret configuration |

The account, payment-method and purchase-token records are sensitive operational data. Restrict database and logging access and keep secrets out of public repositories, screenshots and diagnostic exports. The structured logging boundary is not proof that every infrastructure log or external provider SDK has been audited.

The reviewed recovery patch does not introduce a new shared session-revocation check. Redis rate-limiting failures are not equivalent to invalid user credentials. Verify revocation behaviour and gateway/private-service access policy in the deployed system.

This documentation describes engineering controls; it does not certify PCI DSS, data-protection compliance or App Store / Google Play policy compliance.

## 13. Reliability, error handling and observability

### 13.1 December 2026 read-path recovery

The supplied recovery patch addresses connection checkout and cleanup weaknesses affecting status availability without redesigning billing operations.

- Registered routes, existing billing functions and client success contracts were preserved.
- Coupon and subscription reads release their connections sequentially.
- The account lookup, coupon lookup and latest-subscription lookup use a bounded read helper.
- A probable stale connection can cause one retry of a fixed SELECT operation.
- Pool acquisition failures and known non-connection database errors are not replayed.
- Billing mutations, commits, provider webhooks and whole HTTP handlers are not automatically retried.
- Failed connections are discarded rather than silently returned to the pool.
- Health probes release their connection even when the query fails.

```mermaid
flowchart TD
    R["Fixed SELECT"] --> A["Acquire bounded pool slot"]
    A -->|Timeout| T["503 pool unavailable"]
    A -->|Acquired| Q["Execute read"]
    Q -->|Success| S["Release and return"]
    Q -->|Probable stale connection| D["Discard failed connection"]
    D --> B{"Retry already attempted?"}
    B -->|No| A
    B -->|Yes| F["Return dependency error"]
    Q -->|Other database error| F
```

This is targeted read recovery, not a blanket promise to eliminate pool saturation. Some existing billing routes still hold connections during other operations and remain candidates for integration/load testing.

### 13.2 Structured error contract

The error helper uses service-specific and shared authentication codes. It propagates or generates a request ID, includes the HTTP status and retains selected legacy response fields. Failed responses include `Cache-Control: no-store`; authentication failures include `WWW-Authenticate: Bearer`.

| Representative code | Meaning |
| --- | --- |
| `AUTH_ACCESS_TOKEN_EXPIRED` | Access token needs renewal |
| `AUTH_TOKEN_INVALID` | Token is not acceptable |
| `SUB_ACCOUNT_UNAVAILABLE` | Required billing account record is unavailable |
| `SUB_STATUS_UNAVAILABLE` | Status cannot currently be read |
| `DATABASE_POOL_SATURATED` | Database pool acquisition timed out |
| `SUB_ALREADY_ACTIVE` | Existing active or trial subscription |
| `SUB_PROVIDER_CONFLICT` | Paid-provider overlap detected |
| `SUB_PLAY_ACCOUNT_CONFLICT` | Purchase account binding conflict |
| `SUB_PLAY_VERIFICATION_UNAVAILABLE` | Play verification dependency unavailable |
| `SUB_COUPON_RATE_LIMITED` | Coupon attempt limit reached |

| `SUB_RTDN_RETRY` | Notification processing should be retried |
| `SUB_REQUEST_FAILED` | Unexpected request failure |

The actual HTTP status and stable error code should be interpreted together. Certain legacy coupon-validation failures use HTTP 200 with a negative validity result; clients must inspect the body. A 409 can contain an existing subscription status object in the legacy `status` field, hence `http_status` is the unambiguous numeric status field.

For targeted status pool-acquisition failures the patch returns HTTP 503 with `Retry-After: 1`. Do not equate a dependency failure with loss of entitlement, and do not interpret a recoverable read failure as permission to retry a purchase or redemption.

### 13.3 Request correlation and metrics

Structured events provide service, request ID, route, method, status, duration and error code. Selected dependency events include phase, retry attempt, exception type and SQLSTATE when available. The error helper excludes raw exception text, tokens and request/provider bodies.

The application imports optional metrics for:

- HTTP request counts, duration, errors and in-flight requests.
- Database connection errors.
- Redis connectivity and errors.
- Google Play operations (the older snapshot also exports historical Stripe operation metrics).
- Subscription status checks, purchase verification and subscription events.
- Historical Stripe event metrics exist in the reviewed snapshot; current collection is unverified.
- Google RTDN outcomes and provider operation latency.

The metrics endpoint is disabled or unavailable when its required configuration is absent and requires the configured metrics credential when enabled. The exact scrape topology and dashboard alert thresholds belong in the infrastructure documentation.

### 13.4 Health and troubleshooting

`GET /health` in the supplied historical snapshot performs a PostgreSQL query and reports Redis ping status. That snapshot also requires a configured Stripe API key for overall health; this is a legacy dependency and is not assumed to exist in the current deployment. Redis status is diagnostic rather than a mandatory health condition in that implementation. Review the updated health implementation to confirm that a retired provider cannot make the native subscription service unhealthy.

| Symptom | Diagnostic direction |
| --- | --- |
| 401 followed by success | Confirm normal access-token refresh |
| 503 from status | Correlate the request ID, dependency phase and SQLSTATE; distinguish DB lookup from authentication |
| Pool acquisition timeout | Inspect worker concurrency, database connections, checkout duration and pooler capacity |
| Status succeeds but purchase fails | Inspect provider-specific errors and reconcile provider state before another purchase |
| Coupon unavailable | Check validity, redemption constraints and Redis availability |
| Provider overlap | Use administrative conflict report and reconcile existing billing records |
| iOS StoreKit failure | Check StoreKit account and local transaction state separately from backend status |
| Google notification failures | Inspect authenticated callback delivery, Google API state and database update result |

The supplied December logs include successful mobile status reads showing **Lifetime Access** after access-token renewal. This confirms observed success for that tested status request, not every billing or recovery path.

## 14. Verification and regression testing

### 14.1 Existing patch verification

The December recovery bundle contains `tests/test_recovery.py`, a regression suite exercising extracted production functions with mocked dependencies. It targets stale reads, resource cleanup, pool timeouts, authentication failures, preserved lifetime status and historical Stripe status and the absence of whole-handler replay. It is not a live payment-provider or database integration suite.

Run from the reviewed recovery bundle:

```bash
python tests/test_recovery.py
python -m py_compile app.py errors/__init__.py
```

### 14.2 Recommended staging acceptance matrix

| Area | Acceptance criterion |
| --- | --- |
| Registration | User synchronisation and trial provisioning do not create conflicting active rows |
| Entitlement | Active, inactive, unexpired/expired trial, coupon and lifetime states decode correctly |
| Billing retirement | Verify that native purchases work without direct Stripe checkout and that retired routes and provider configuration are handled safely |
| Google Play | Verify valid test purchase, reject conflicting ownership, reconcile RTDN and expiry |
| iOS | Verified purchases and restores function; local/backend status merge remains consistent |
| Coupons | Expiry, exhaustion, duplicate redemption, lifetime access and concurrent redemption are tested |
| Recovery | Controlled connection fault yields bounded read retry or meaningful service error |
| Concurrency | Pool load remains bounded without connection leakage |
| Error UX | Client distinguishes unavailable status from inactive entitlement |
| Security | Invalid credentials and callbacks fail without exposing sensitive data |

Use provider test environments or test accounts. Do not create real charges to verify engineering behaviour. Confirm the current production deployment against the tested revision before treating results as production evidence.

## 15. Engineering evolution

| Engineering change | Outcome |
| --- | --- |
| Dedicated billing service | Separates premium access and payments from food-tracking logic |
| Native billing transition | Retired Stripe as a mobile subscription purchase option; Google Play and StoreKit 2 now handle native purchases |
| Native client support | Android store billing and local iOS StoreKit entitlement handling |
| Promotional entitlement support | Time-limited and lifetime access independently of payment-provider subscriptions |
| Internal trial provisioning | Auth Service synchronisation with database-backed trial records |
| Event-processing state | Google Play notification reconciliation; historical Stripe event records documented separately |
| Central error contract | Stable error codes and request correlation across the API and native applications |
| December database recovery | Targeted bounded read retry, sequential checkout and clearer status failure diagnostics |

The changes demonstrate engineering attention to integration boundaries, failure handling and consistency rather than requiring the mobile clients to interpret raw provider errors.

## 16. Known limitations and roadmap

The following are improvement opportunities, not claims of completed functionality:

- Verify whether a newer Apple backend exists; otherwise design signed Apple transaction verification, App Store Server Notifications and cross-device reconciliation before advertising universal server-side entitlement synchronisation.
- Confirm complete backend retirement of Stripe using the latest source, runtime configuration and callback inventory; preserve historical billing data if required.
- Strengthen provider-aware lifecycle reconciliation for expired or stale records.
- Review trial eligibility after expiration, coupon concurrency, webhook crash recovery and cross-provider race conditions.
- Evaluate explicit purchase-operation idempotency and reconciliation for ambiguous provider/database outcomes.
- Review session revocation alignment and Redis failure policy across services.
- Add integrated PostgreSQL, pooler, Redis and provider-sandbox regression coverage alongside the existing isolated tests.
- Validate regional pricing, provider-specific management UX and the deployment's actual billing configuration.
- Confirm health, metrics and alerting behaviour against the current Railway environment.

The documentation does not certify production security, provider compliance, or full cross-platform purchase parity. It accurately separates verified source behaviour, observed status success and proposed improvements. The current Stripe-free mobile purchase model is confirmed by the project owner. The latest backend removal status, Apple server integration, exact database migration schema, deployed configuration and external provider dashboards were not independently reviewed here.

---

**NourishGenie engineering documentation · Subscription Service · December 2026**
