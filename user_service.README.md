# NourishGenie — User Service

**The nutrition, personalisation, food diary and engagement domain of NourishGenie.**

[System documentation](README.md) · [Android](android.README.md) · [iOS](ios.README.md) · [API gateway](api-gateway.README.md) · [Image service](image_service.README.md)

The User Service is a Python microservice responsible for the user's nutrition profile, food history, goals, meal recommendations, allergy preferences, analytics and achievements. Both native mobile applications use its shared backend contract through the API gateway. The service also coordinates nutritional reference data and the policy governing recipe delivery.

This document describes the supplied implementation and changes through **30 December 2026**. It distinguishes deployed behaviour reported during integration testing, source-level implementation and future work.

## Contents

- [Service overview](#1-service-overview)
- [Architecture and technology](#2-architecture-and-technology)
- [User profile and food tracking](#3-user-profile-and-food-tracking)
- [Personalised meal intelligence](#4-personalised-meal-intelligence)
- [Allergy preferences and recipe policy](#5-allergy-preferences-and-recipe-policy)
- [USDA FoodData Central and data provenance](#6-usda-fooddata-central-and-data-provenance)
- [Time-aware caching and concurrency](#7-time-aware-caching-and-concurrency)
- [Analytics achievements and feedback](#8-analytics-achievements-and-feedback)
- [API reference](#9-api-reference)
- [Database schema and migrations](#10-database-schema-and-migrations)
- [Configuration and deployment](#11-configuration-and-deployment)
- [Security and privacy](#12-security-and-privacy)
- [Observability and troubleshooting](#13-observability-and-troubleshooting)
- [Verification and regression testing](#14-verification-and-regression-testing)
- [Engineering evolution](#15-engineering-evolution)
- [Known limitations and roadmap](#16-known-limitations-and-roadmap)

## 1. Service overview

| Domain | Responsibilities |
| --- | --- |
| Account data | User profile, onboarding, preferences and eligible account actions coordinated with Auth Service |
| Nutrition | Food entry persistence, nutrition goals, daily summaries and macro information |
| Recommendations | Culturally and time-aware meal generation, ingredient search, policy evaluation and candidate screening |
| Allergy preferences | User-declared allergy status, consent, reference catalogue and eligibility |
| Nutrition reference | Versioned USDA food information, conditional reference matching and provenance |
| Analytics | Period-based nutrition reports, macro distribution, detailed data and CSV/PDF export |
| Engagement | Badges, streaks, goals, recent achievements and weekly challenges |
| Feedback | Capture of supported feedback events and correction options |
| Mobile support | Structured errors, locale-aware requests, notification preferences and device-token registration |

The service is a domain backend, not a medical diagnostic or food safety verification system. AI meal ideas and nutrient estimates are informational. The service does not establish actual product composition or cross-contact conditions.

## 2. Architecture and technology

```mermaid
flowchart TB
    A["Android / iOS"] --> GW["API gateway"]
    GW --> U["User Service · Flask"]
    U --> AUTH["Auth Service"]
    U --> DB[("PostgreSQL / connection pool")]
    U --> R[("Redis")]
    U --> M[("MinIO")]
    U --> AI["OpenAI · meal generation"]
    U -. optional reference lookup .-> FDC["USDA FoodData Central API"]
    WORKER["Scheduled catalogue worker"] --> ARCHIVES["USDA dataset archives"]
    WORKER --> DB
    U --> METRICS["Structured logs / metrics"]
```

The diagram shows logical dependencies, not network addresses or a complete access-control topology. The scheduled catalogue worker is separate from the API process; it manages reference ingestion rather than answering mobile requests.

| Technology | Responsibility |
| --- | --- |
| Python 3.11, Flask, Gunicorn | API implementation and WSGI request serving |
| PostgreSQL, psycopg2 | Persistent domain records and transactional queries |
| Connection pooling | Reuse database connections and bound resource demand; PgBouncer where configured |
| Redis | Private meal-batch caching, generation coordination and food-reference lookup caching |
| MinIO | S3-compatible object storage for supported image workflows |
| PyJWT | JWT-based request authentication |
| OpenAI | Structured or prompted meal-candidate generation |
| USDA FoodData Central | Nutritional reference datasets and optional API lookups |
| simplemma | Lexical normalisation used by the allergen screening implementation |
| Docker, Railway | Independent container deployment and scheduled ingestion |
| Prometheus-compatible metrics, Grafana | Service monitoring and operational diagnosis |

### Representative implementation modules

These are source paths from the supplied implementation and associated patches, not an exhaustive directory tree.

| File or module | Responsibility |
| --- | --- |
| `app.py` | Flask routes, account-scoped policy, nutrition workflows, meal generation, analytics and feedback |
| `pooled_db.py` | Database pool and transaction helpers |
| `services/allergen_validator.py` | Allergy-record validation, allergen terminology and independent lexical checks |
| `services/screened_recipes.py` | Screened candidate schema, normalisation, ambiguity rules, screening and result merging |
| `services/meal_suggestion_cache.py` | Contextual Redis cache, fixed local expiry and single-flight generation |
| `services/reviewed_recipe_catalog.py` | Reviewed catalogue records, evidence and release validation |
| `services/reviewed_recipe_delivery.py` | Reviewed recipe selection and delivery |
| `services/usda_fdc.py` | USDA lookup, nutrition enrichment and provenance |
| `services/food_reference_lookup.py` | Optional read-only local food-reference lookup |
| `services/export_service.py` | Analytics export generation |
| `errors/`, `metrics.py` | Structured responses, request logging and metrics |
| `init_db.py`, `run_migrations.py`, `migrations/` | Database initialisation and versioned schema evolution |
| `tools/catalogue_pipeline.py`, `tools/catalogue_bulk.py`, `tools/catalogue_ingest.py`, `tools/catalogue_worker.py` | Scheduled imports, draft ingestion, audit and separately controlled reviewed-release publication |

## 3. User profile and food tracking

### Profile and onboarding

Profile and onboarding records supply personalisation inputs such as dietary restrictions, nutrition goals, activity level and other supported account preferences. The authenticated user identity is resolved from the request, not accepted as an arbitrary client-selected account.

The profile and dedicated nutrition-goals update paths share validation of goal fields. The service rejects unsupported profile fields, invalid types and invalid numeric input rather than implicitly treating it as valid data.

### Food diary transaction

```mermaid
sequenceDiagram
    participant C as Mobile client
    participant U as User Service
    participant P as PostgreSQL
    C->>U: POST /food-entries
    U->>U: Authenticate and validate input
    U->>P: Insert account-scoped food entry
    U->>P: Update daily nutrition summary
    U->>P: Update badges, streaks and goals
    U->>P: Commit transaction
    U-->>C: HTTP 201, saved entry
    C->>C: Update diary and remove selected meal card
```

The mobile food-analysis workflow is handled by the Image Service; the User Service persists the food entry once the client submits it.

The food-entry insert, daily summary update and engagement update occur in the same transaction in the supplied `add_food_entry` handler. The confirmed response includes the assigned entry ID. The clients should use that confirmation rather than treating selection of a suggestion as successful storage in itself.

If a write fails or its outcome is uncertain, the error contract distinguishes an unconfirmed save. The diary should be reconciled before a retry. A general client-provided idempotency key is not established by the supplied food-entry contract.

## 4. Personalised meal intelligence

Meal suggestions are generated from account context rather than a static list of common meals. The recommendation implementation combines:

- The user's nutrition goals and dietary preferences.
- The meal type: breakfast, lunch, dinner or snack.
- Onboarding context such as fitness goal and activity level.
- Up to 50 recent food entries within a 30-day window, used for cuisine detection.
- A recent-meal context to encourage variety and avoid repeated ideas.
- The applicable allergy policy and supported delivery mode.
- Locale context, subject to the supported language of the screening implementation.

Cuisine preferences are inferred from recorded food history using a cuisine keyword dictionary. A confidence signal influences prompt guidance. This infers food preferences, not a user's ethnicity or nationality.

### Recommendation flow

```mermaid
flowchart TD
    START["Authenticated request"] --> P["Read profile, allergy status and consent"]
    P --> POLICY{"Recipe policy"}
    POLICY -- "Invalid / unavailable" --> ERR["Specific error response"]
    POLICY -- "Reviewed" --> REV["Select from eligible reviewed release"]
    POLICY -- "General or screened" --> CACHE{"Valid contextual cache?"}
    CACHE -- "Yes" --> CHECK["Recheck current preference context"]
    CACHE -- "No" --> GEN["Generate candidates using meal and cuisine context"]
    GEN --> MODE{"Screened mode?"}
    MODE -- "No" --> GENERAL["Apply applicable general-mode policy"]
    MODE -- "Yes" --> SCREEN["Validate schema and screen candidates"]
    SCREEN --> REFILL{"Fewer than target and budget remains?"}
    REFILL -- "Yes" --> SECOND["One smaller refill, screen and deduplicate"]
    REFILL -- "No" --> ACCEPT["Retain accepted candidates"]
    SECOND --> ACCEPT
    ACCEPT --> HAS{"Any accepted?"}
    HAS -- "No" --> ERR
    HAS -- "Yes" --> NUTRITION["Optional USDA enrichment"]
    GENERAL --> NUTRITION
    NUTRITION --> CHECK
    CHECK --> RESULT["Return result; cache eligible generated batch"]
    REV --> RESULT
```

### Structured candidate generation and independent screening

For screened recommendations, the model is asked for explicit ingredients, quantities, units, preparation instructions, servings and estimated nutrients. Compatible model configurations support a strict structured-output schema; local validation remains necessary even when a schema is used.

Model-supplied ingredient items carry a name, a positive numeric amount and a supported unit (`g` or `ml`). The service normalises valid entries to the recipe response format. It rejects malformed candidates, rather than removing invalid ingredients, silently substituting ingredients or inventing missing amounts.

Screening checks the recipe against recognised declared-allergen aliases and detects ambiguity, such as vague seasoning mixtures, unspecified oils or ingredients whose composition cannot be determined from the text. Explicit single-source ingredient names can reduce needless ambiguity rejections, but do not bypass conflict checking.

The screening baseline uses English recipe text. Screened output is labelled as such; multilingual allergy-term coverage should not be assumed.

### Bounded variety improvement — 30 December

The variety refinement separates **candidate count** from **accepted recommendation count**.

| Setting | Supplied implementation |
| --- | --- |
| Initial screened candidates | Up to 8 |
| Target for scheduled recommendations | 3 distinct accepted ideas |
| Maximum delivered | 5 screened ideas |
| Additional generation | At most one refill of up to 4 candidates, only when needed and sufficient time remains |
| Deduplication | Exact normalised recipe names and IDs across accepted batches |
| Empty result | Explicit no-match error; never pad with rejected candidates |

The prompt encourages specific ingredients and different suitable preparation methods. When the first batch is too small, the refill uses the same local validation and screening mechanism. If the refill fails, retains fewer results or is skipped for time budget, original accepted ideas remain available. Ingredient search uses its own single-generation flow rather than the scheduled-meal refill.

The supplied implementation uses a bounded generation budget to decide whether to start a refill; provider/network timeouts are not a strict end-to-end wall-clock guarantee. No minimum accepted recommendation count is promised.

## 5. Allergy preferences and recipe policy

### Declaration and consent

The `user_food_allergies` table records the account's declaration separately from the general dietary-preferences record.

| Status | Meaning in the application |
| --- | --- |
| `declared` | One or more recorded allergen names, with explicit consent required |
| `none` | User reports no known allergies; explicit consent is required to save this status |
| `unsure` | User is unsure; the record does not represent a verified absence of allergies |
| `skipped` | Declaration not supplied; no consent recorded |

The API normalises and deduplicates declaration names, validates payload type, bounds the list and individual string lengths, and records update and consent timestamps. The declaration model is not equivalent to an assessment of food safety.

### Registry and user-specific allergies

The initial `meal_catalog.allergen_registry` uses the 14 declaration categories from the [UK government reference](https://www.gov.uk/food-allergies/information-businesses-provide). It is tagged with jurisdiction `GB` and is explicitly non-exhaustive. User-specific declarations are not limited to these categories.

A recorded preference may be valid even if the screening dictionary cannot reliably interpret it. The service separates recording of allergies from eligibility to receive screened ideas. Unsupported declarations cause a specific policy outcome rather than being silently ignored.

### Distinct delivery modes

| Mode | Basis | Output semantics |
| --- | --- | --- |
| General | The current allergy-record policy permits general recommendations | Informational AI ideas; no verified allergy safety |
| Screened | Declared allergies, valid consent/context, supported terminology and compatible client capability; screened delivery enabled | Generated ideas that pass preliminary independent lexical and ambiguity screening |
| Reviewed | Reviewed delivery policy and eligible records from an active, valid reviewed release | Evidence-linked reviewed recipes, subject to their assessment and preparation scope |

The server first validates the stored allergy record. For a valid declared-allergy account, screened delivery is separately feature-gated and capability-negotiated; otherwise the reviewed route is evaluated. An absent or invalid catalogue, unsupported declaration, changed preferences or insufficient matching results produces its appropriate error. A client capability header is not a substitute for account authentication, nor a mechanism to override policy.

Eligibility returns the delivery decision and opaque revision information, not the underlying allergy list. The dedicated preferences endpoint is the place to read the account's declaration. The catalogue endpoint supplies reference categories without claiming comprehensive global coverage.

### Screening is not verification

`ALLERGY_SCREENED_UNVERIFIED` is the explicit assessment reason associated with preliminary screened AI ideas. These ideas have **not** been verified for ingredient composition, actual packaging, supplier processing or cross-contact. A dictionary match and an AI prompt cannot establish absence of an allergen. Users must check actual ingredients, labels and preparation.

The service includes a separate reviewed-recipe catalogue with evidence, assessments, release revisions and revocation state, but the USDA import does not populate or approve reviewed recipes. Publication requires a separate authorised evidence-review workflow and a valid active release.

## 6. USDA FoodData Central and data provenance

The USDA integration is a nutrition-reference layer, not a replacement for cultural meal generation and not an allergen-verification database. Its purpose is to reduce dependence on unconstrained nutritional estimates when reliable matching reference data is available.

### Reference datasets

The scheduled import supports Foundation Foods, SR Legacy and Survey (FNDDS). Branded products are not part of this bulk import. The reference archives are downloaded and parsed separately from the normal request cycle.

The worker validates dataset structure, record identities, duplicates and nutrient completeness. A version is activated atomically per dataset after successful ingestion; a failed new import does not replace an existing active version. Previous versions remain available for provenance. Identical versions are not automatically re-imported or used to downgrade the active dataset.

```mermaid
flowchart LR
    F["USDA archives"] --> JOB["Scheduled import"]
    JOB --> VALID{"Validate dataset / record identities"}
    VALID -- "Invalid" --> ERROR["Record failure; retain previous active version"]
    VALID -- "Valid" --> DB[("Versioned food-reference records")]
    DB --> ACTIVE["Active dataset version"]
    ACTIVE --> LOOKUP["Read-only optional reference lookup"]
    LOOKUP --> ENRICH["Recipe or image nutrition enrichment"]
```

### Dated import evidence

The operator reported the following database results on 28 December 2026. These are historical import counts, not a live database query or a promise of total FDC coverage.

| Dataset | Version | Records | Complete nutrition records |
| --- | --- | ---: | ---: |
| Foundation | 2026-10-29 | 424 | 364 |
| SR Legacy | 2018-04 | 7,793 | 7,793 |
| Survey | 2024-10-31 | 5,432 | 5,431 |
| **Total** | | **13,649** | **13,588** |

The same check reported 14 GB allergen registry entries and three active food-reference releases. The reviewed-recipe tables had no active reviewed release at that time. Food-reference completeness is not an allergy assessment.

### Reference matching and enrichment

When enabled and correctly configured, the nutrition lookup can use the local read-only catalogue before its existing Redis/API lookup. It prefers explicit mappings or unambiguous reference matches rather than arbitrarily selecting a loosely similar food. Missing or incomplete nutrients are not silently treated as zero. Survey records are retained for reference but were intentionally excluded from applying calorie totals in the supplied integration until food-form and portion semantics are verified.

Applying reference-based nutrient estimates is independently configurable. Where matching or enrichment is unavailable, the appropriate original AI estimate remains labelled as an estimate. A reference match does not establish ingredient identity or nutritional precision for a prepared dish.

Official dataset reference: [USDA FoodData Central downloads](https://fdc.nal.usda.gov/download-datasets/).

## 7. Time-aware caching and concurrency

Meal caching was added to avoid repeated AI generation when users return to Discover Meals or switch between their devices during the same meal period.

| User-local time | Meal context | Closing boundary |
| --- | --- | --- |
| 05:00–10:59 | Breakfast | 11:00 |
| 11:00–15:59 | Lunch | 16:00 |
| 16:00–21:59 | Dinner | 22:00 |
| 22:00–04:59 | Snack | 05:00 next morning |

The client supplies an IANA time zone for this cache path. Upcoming meal preloading can use the next appropriate closing boundary. Redis expiry is computed from the absolute local boundary, rather than extended on every navigation or cache read. Older clients without a valid time zone use the existing uncached generation path.

### Cache identity and invalidation

The cache identity incorporates the account scope, meal period, time zone, delivery mode, allergy-policy revision, relevant preferences, language, model and generation configuration. Direct allergy lists and raw user identifiers are not stored in the cache key.

- Current database eligibility is checked before using the cache and revalidated before delivery.
- Changing relevant preferences, consent, policy revision or model context changes the eligible cache identity.
- Logging an ordinary meal does not regenerate the current batch; updated food history informs later generation.
- Screened output revisions prevent older, incompatible cached batches from reappearing after a contract change.
- Failed or empty responses are not stored as successful recommendation batches.
- The reviewed recipe path is catalogue-backed and is not served through this generated-batch cache.

The server cache contains personalised results. It is private infrastructure; public HTTP caching of recipe and allergy decisions is disabled. A cache hit is not independent allergy verification.

### Concurrent requests

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant U as User Service workers
    participant R as Redis
    participant AI as AI provider
    A->>U: Request meal batch
    U->>R: Find cache entry
    R-->>U: Miss
    U->>R: Acquire generation lease
    U->>AI: Generate candidates
    B->>U: Same eligible meal context
    U->>R: Wait for existing generation
    AI-->>U: Candidate batch
    U->>U: Screen and revalidate current preferences
    U->>R: Publish eligible result (lease owner)
    U-->>A: Accepted batch
    R-->>U: Cached result
    U-->>B: Same eligible batch
```

A bounded, single-flight Redis lease coordinates ordinary concurrent requests across Gunicorn workers. A request that cannot safely join or acquire an in-flight generation receives a retryable outcome rather than indiscriminately launching another AI call. If Redis is unavailable at the initial cache read, the supplied code can continue uncached; duplicate-generation reduction is not guaranteed in that failure mode.

The clients keep additional local state. After a successful food-entry save they can remove the selected card from the displayed batch without requesting a new model result. Client navigation and local consumed-card state are separate concerns from server-side cache expiry.

## 8. Analytics achievements and feedback

### Nutrition analytics

The current implementation exposes dedicated period-based endpoint families rather than only embedding statistics in a profile response:

- Overview and calorie trend.
- Macronutrient distribution.
- Detailed analytics.
- CSV and PDF exports through `AnalyticsExportService`.

The analytics period options include `week`, `month`, `three_months` and `year`. The export request validates period and format, and the response includes the generated filename, content type and Base64-encoded content. Reports represent existing food-entry and summary records; inaccurate source entries can affect the results.

### Engagement system

Food entries update relevant daily summaries and engagement state. Separate endpoints expose badges, recent achievements, streaks, daily goals, weekly challenges and badge statistics. Goal completion and challenge claiming have their own write operations. These are backend operations, not merely static UI counters.

### Feedback and device preferences

The service exposes `/feedback/submit`, `/feedback/corrections` and `/feedback` for supported feedback interactions. The feedback-event table supports capturing information about model output and corrections. Capturing feedback does not itself mean that a model is retrained, automatically improved or clinically validated.

Device-token and notification-preference endpoints support the clients' notification-related workflows. Notification provider delivery and platform permission behaviour depend on the corresponding deployed integrations.

## 9. API reference

### Request convention

The routes below are service-local paths in the Flask application. Mobile requests use the gateway prefix `/user-service`, for example `GET /user-service/nutrition-summary`. Protected routes require a valid access token; service-internal operations have separate authorisation requirements.

```http
GET /user-service/food-suggestions?meal_type=lunch&timezone=Europe%2FLondon
Authorization: Bearer <access-token>
```

Use the compatible mobile request contract for capability negotiation and localised messages. The authoritative schemas and error definitions belong to the actual service source and shared error catalogue.

### Profile and account management

| Method | Service-local path | Purpose |
| --- | --- | --- |
| GET | `/profile` | Read profile and supported preference data |
| PUT | `/profile` | Update validated profile fields |
| GET | `/onboarding/status` | Read onboarding completion state |
| POST | `/onboarding` | Record onboarding information |
| PUT | `/change-password` | Forward authorised password change |
| DELETE | `/account` | Account deletion workflow |
| POST | `/logout` | Account session logout workflow |

### Food tracking and nutrition

| Method | Service-local path | Purpose |
| --- | --- | --- |
| POST | `/food-entries` | Create a validated food entry |
| GET | `/food-entries` | List entries, optionally using date/range and meal-type filters |
| DELETE | `/food-entries/{entry_id}` | Delete an account-scoped entry |
| PUT | `/nutrition-goals` | Update contextual nutrition goals |
| GET | `/nutrition-summary` | Retrieve nutrition summary for a date range |
| GET | `/dashboard/summary` | Retrieve dashboard summary |
| GET | `/dashboard/goals` | Retrieve goal progress |

Example request body for `POST /food-entries` (synthetic API example, not a verified nutrition calculation):

```json
{
  "name": "Example meal",
  "mealType": "lunch",
  "servingSize": "1 serving",
  "calories": 350,
  "protein": 16,
  "carbs": 44,
  "fat": 12,
  "notes": ""
}
```

The create handler requires `name`, `calories` and meal type; it accepts the existing camelCase and snake_case aliases for meal type and serving size. A confirmed create returns HTTP **201** and the persisted entry ID. The entry list supports `date`, `startDate`, `endDate` and `mealType` query parameters.

### Allergy preferences and discovery

| Method | Service-local path | Purpose |
| --- | --- | --- |
| GET | `/food-allergies` | Read the current account's declaration |
| PUT | `/food-allergies` | Validate and persist declaration and consent |
| DELETE | `/food-allergies` | Delete stored declaration |
| GET | `/food-allergies/catalogue` | Read the jurisdiction-tagged reference categories |
| GET | `/food-allergies/recipe-eligibility` | Evaluate recommendation policy and return opaque revision context |
| GET | `/food-suggestions` | Retrieve suggestions for the supplied meal type and time zone |
| POST | `/food-suggestions/search` | Ingredient-based discovery under the applicable recommendation policy |

Example declaration payload (a fictitious account preference):

```json
{
  "allergy_status": "declared",
  "allergens": ["peanuts"],
  "consent_given": true
}
```

The eligibility success payload contains `eligible`, `recipe_mode`, `cache_revision` and `preferences_revision`, plus screened notice fields when applicable. The catalogue includes `jurisdiction`, `exhaustive` and `allergens`. These fields describe capability and context, not a declaration that meals are safe.

The ingredient-search endpoint accepts an array of ingredient strings or the supported legacy delimited string format. All inputs remain subject to validation and the applicable allergy policy. Search orchestration can use a separate authenticated internal endpoint; it is not a public API to invoke directly.

### Analytics and engagement

| Method | Service-local path | Purpose |
| --- | --- | --- |
| GET | `/analytics/overview` | Period overview |
| GET | `/analytics/calorie-trend` | Calorie trends |
| GET | `/analytics/macro-distribution` | Macro distribution |
| GET | `/analytics/detailed` | Detailed analytics |
| POST | `/analytics/export` | Generate CSV or PDF export |
| GET | `/badges` | Badge definitions and account progress |
| GET | `/achievements/recent` | Recent achievements |
| GET | `/statistics/badges` | Badge statistics |
| GET | `/streaks` | Streak information |
| GET | `/challenges/weekly` | Weekly challenge state |
| POST | `/goals/complete` | Goal completion action |
| POST | `/challenges/claim` | Challenge claim action |

Example export request: `{"format":"csv","period":"month"}`.

### Feedback, settings and service support

| Method | Service-local path | Purpose |
| --- | --- | --- |
| POST | `/feedback/submit` | Record feedback |
| POST | `/feedback/corrections` | Retrieve supported correction information |
| POST | `/feedback` | Supported feedback operation |
| POST | `/device-token` | Register/update a device token |
| DELETE | `/device-token` | Remove a device token |
| GET | `/notification-preferences` | Read notification settings |
| PATCH | `/notification-preferences` | Update notification settings |
| GET | `/images/{bucket}/{filename}` | Supported object-storage image retrieval |
| GET | `/health` | Service process health response |

Administrative tools, internal recipe search and service-to-service usage tracking are intentionally not presented as mobile client endpoints. Metrics exposure is separately configured. See actual route decorators and access controls before exposing any service endpoint.

## 10. Database schema and migrations

### User-domain data

| Record family | Role |
| --- | --- |
| `users`, `user_preferences`, `user_onboarding_data` | Account-linked profile and contextual inputs |
| `food_entries`, `daily_nutrition_summaries` | Food diary and aggregates |
| `user_food_allergies` | Declaration, consent and update revision |
| Badge definitions, user badges, goals, streaks and challenge data | Engagement state |
| `food_feedback_events`, correction options | Supported feedback capture |
| Notification preferences and registered devices | Account-scoped delivery preferences |

Exact column types and constraints are defined by the migrations and source, rather than duplicated as an independent schema in this README.

### Catalogue separation

| Schema/table family | Role |
| --- | --- |
| `meal_catalog.allergen_registry` | Jurisdiction-specific reference taxonomy |
| `meal_catalog.food_reference_releases` | Dataset version, source URL, digest, import counts and metadata |
| `meal_catalog.food_reference_records` | Versioned FDC IDs, descriptions and available nutrient data |
| `meal_catalog.food_reference_active` | One active reference version per dataset |
| Reviewed catalogue releases, recipes, ingredients, evidence, assessments, aliases, release events and revocations | Independently assessed recipe inventory and its publication lifecycle |
| `meal_catalog_draft` | Draft discovery jobs, candidates and snapshots; not active reviewed recipes |

Nutrition reference ingestion and reviewed recipe publication have separate permissions and purposes. Do not populate a reviewed release from bulk nutrition records as a substitute for actual review.

### Migration history in supplied runner

| Version | Purpose |
| --- | --- |
| v1 | Badges |
| v2 | Locale |
| v3 | Notifications |
| v4 | User notifications |
| v5 | Database modifications |
| v6 | Date of birth |
| v7 | Food allergy declaration records |
| v8 | Reviewed recipe catalogue |
| v9 | Reviewed recipe presentation |
| v10 | Food-reference catalogue and jurisdiction registry |

The migration runner records completed versions and uses an advisory lock to serialise cooperating migration processes. Initial database setup and migration application are distinct steps. Never rewrite migration history or run ad hoc production DDL solely to make a recipe eligibility request succeed.

## 11. Configuration and deployment

Use the complete User Service source project, not this documentation repository, for the actual runnable application. The production service uses a Docker image and a Gunicorn process independently deployed on Railway.

### Local development

1. Obtain the authorised application repository and select the `user-service` project.
2. Provision isolated PostgreSQL, Redis and supporting dependencies.
3. Create a Python environment and install the repository's dependency file.
4. Configure authorised development credentials, network endpoints and intended feature settings.
5. Initialise the database, run the migration runner and start the service.

Example commands from the actual service directory:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python init_db.py
python run_migrations.py
gunicorn --bind 127.0.0.1:8082 --workers 1 --threads 2 app:app
```

Run database setup only against the intended development database. Configure connection details and secrets through the environment or supported secret mounts first. Do not commit real credentials or use production databases for ordinary local testing.

### Configuration groups

| Setting | Purpose |
| --- | --- |
| `DATABASE_URL` or supported PostgreSQL connection settings | Serving database connection |
| JWT, internal-service and object-storage credentials | Authenticated service access through authorised secret configuration |
| `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_API_TIMEOUT` | AI provider configuration |
| `REDIS_URL`, `MEAL_SUGGESTION_CACHE_ENABLED` | Private generation cache |
| `AI_SCREENED_RECIPE_DELIVERY_ENABLED` | Explicit screened-idea rollout setting |
| `REVIEWED_RECIPE_DELIVERY_ENABLED` | Reviewed recipe delivery rollout setting |
| `USDA_FDC_ENABLED`, `USDA_FDC_API_KEY` | USDA reference integration |
| `USDA_FDC_LOCAL_DATABASE_URL` | Optional read-only local reference access |
| `USDA_FDC_MAPPING_FILE` | Optional exact reference mappings for API lookup |
| `USDA_FDC_APPLY_ESTIMATES` | Controls application of eligible FDC-based nutritional estimates |
| `METRICS_ENABLED`, `METRICS_PATH`, metrics access configuration | Observability |
| `MEALS_DIAGNOSTICS_ENABLED` | Additional bounded meal-policy diagnostics |

Variable names are documented for maintainers, not their values. Feature flags must match the intended product policy; an unset flag or inaccessible reference source should be diagnosed, not bypassed.

### Web service lifecycle

The supplied Docker startup configuration runs database initialisation and migrations before starting Gunicorn. Keep the ordinary HTTP serving process separate from one-off catalogue import or review commands. Use the intended private database, cache and service networking. Gunicorn worker/thread and connection-pool settings should be tuned together to avoid exceeding the available database capacity.

### Scheduled catalogue worker

The supplied worker configuration uses the same service source/Docker build with a separate scheduled start command:

```bash
python -m tools.catalogue_pipeline
```

The reported deployment schedule was daily at 03:00 UTC; confirm the actual Railway schedule in production. The job should terminate after work completes. It requires its separately restricted ingestion and audit database access, authorised USDA configuration and any supported reference-cache settings.

The nutrition import worker must not have unrestricted reviewed-release publication privileges. A reviewed recipe requires an independently approved evidence manifest, validation and a separately authorised publish operation. The regular nutrition cron must never activate unreviewed recipes.

Use `sql/check_food_reference.sql` to inspect imported dataset versions and record counts; confirm schema grants and active releases with the intended read-only audit role. Store secrets in Railway configuration, not in command-line snippets or public documentation.

## 12. Security and privacy

The supplied implementation uses several complementary mechanisms:

- JWT-based access for protected account operations, account identity resolved from the authenticated request.
- Shared input validation, allowlisted profile fields, type checks and parameterised SQL values.
- Separate user declarations, explicit consent and bounded allergy input validation.
- Independent policy checks and opaque revisions before delivering cached or newly generated suggestions.
- Private Redis access, restricted catalogue ingestion/read roles and independently controlled reviewed publication.
- Structured error responses instead of exposing raw exceptions to mobile users.
- Configured service-to-service authorisation for internal operations and secret-managed provider credentials.
- Account-scoped database queries and controlled account-deletion flows.

Do not log access tokens, DSNs, API keys, raw allergy declarations, food histories or generated recipes as routine diagnostics. Apply appropriate retention and deletion controls to personalised caches, historical data and feedback. These mechanisms are not proof of a formal independent security or regulatory compliance assessment.

## 13. Observability and troubleshooting

### Structured error contract

The error catalogue separates invalid input, missing prerequisites, unavailable dependencies, no matching result, changed preference context and unconfirmed writes. API and mobile logs can correlate a request identifier without disclosing the user's sensitive contents.

Representative codes from the supplied routes and associated error contract:

| Code | Interpretation |
| --- | --- |
| `USER_ALLERGY_INFORMATION_INCOMPLETE` | Required record information/revision unavailable |
| `USER_RECIPE_SCREENING_UNSUPPORTED` | Declared preferences not supported by screening terminology |
| `USER_RECIPE_SCREENING_UNAVAILABLE` | Screening reference/policy dependency unavailable |
| `USER_RECIPE_CATALOG_EMPTY` | No relevant reviewed catalogue release/recipe data |
| `USER_RECIPE_CATALOG_INACTIVE` | No active reviewed release |
| `USER_RECIPE_CATALOG_INCOMPLETE` | Reviewed catalogue presentation incomplete |
| `USER_RECIPE_SCREENED_NO_MATCH` | No generated candidates pass preliminary screening |
| `USER_RECIPE_PREFERENCES_CHANGED` | Preference state changed while preparing or serving results |
| `USER_MEAL_SAVE_UNCONFIRMED` | Entry write did not return confirmed success |

The client must respect the status and code defined by the shared catalogue, not replace failures with unfiltered meals. Exact HTTP mappings and localised wording belong to the current deployed error catalogue.

### Operational events

| Event | Use |
| --- | --- |
| `meal_recipe_policy_decision` | Distinguish allowed/rejected mode decisions |
| `meal_catalog_diagnostic` | Diagnose catalogue state without logging recipe contents |
| `meal_screening_completed` | Candidate and acceptance/rejection counts |
| `meal_screening_rejection`, `meal_screening_ambiguity` | Aggregate reasons for candidate rejection |
| `meal_screening_refill` | Whether bounded refill was attempted and its outcome |
| `meal_screening_delivery` | Count of chosen results |
| `meal_suggestion_cache` | Cache miss, hit, store, bypass or coordination failure |
| `FDC_BULK_ACTIVATED`, `FDC_BULK_ALREADY_CURRENT`, `FDC_BULK_FAILED` | Scheduled dataset import outcomes |

A low acceptance count is a signal to inspect aggregate rejection reasons, improve ingredient specificity and validate regression tests. It is not evidence that the rejected dishes were actually allergen-free, nor a reason to weaken the policy.

### Health and monitoring

The supplied current `GET /health` handler returns a simple healthy/service JSON acknowledgement. It is a process-level liveness response, **not a comprehensive database, Redis, MinIO or AI-provider readiness probe**.

Monitor dependency connectivity separately through operational logs, pool metrics, Redis and PostgreSQL monitoring, import audit results and controlled integration requests. The implementation exposes configurable Prometheus-compatible metrics; deploy appropriate access control and inspect dashboards in the authorised monitoring environment.

## 14. Verification and regression testing

### Suggested verification matrix

| Area | Cases |
| --- | --- |
| Authentication | Expired-token renewal, unauthenticated requests, account boundaries |
| Profile and diary | Invalid input, unknown fields, committed food entry, correct summary, deletion and uncertain write handling |
| Allergy preferences | Declaration/consent consistency, unknown terms, custom preferences, unavailable registry |
| Screening | Detected conflicts, ambiguous ingredients, invalid units/quantities, no-match and notice metadata |
| Variety | Short first batch, one limited refill, duplicates, failed refill and partial result |
| Cache | Repeated navigation, same meal/time zone, expiry boundary, preference modification, account switch and Redis failure |
| USDA | Import versions, duplicates, incomplete nutrition, ambiguous matching and optional fallback |
| Engagement | Food entry updates, goals, badges, streaks, challenge state and analytics |
| Mobile integration | Same shared contract on Android and iOS; successful logging removes only selected card, dashboard reflects committed entry |
| Operations | Migrations, scheduled worker, dependency failure, request correlation and metrics |

Run the actual project's test suite in its dependency-complete environment, for example:

```bash
python -m unittest discover -s tests -v
```

### Evidence and limitations of earlier checks

- The 28 December USDA reference package reported **13 focused tests** using synthetic archive data and mocked database operations.
- The 30 December meal-variety package reported **21 mock/structural regression tests** and Python compilation checks; the screening tests used an explicitly test-only identity lemmatiser because the real dependency was unavailable in that test environment.
- Those test results do not establish live USDA, Redis, PostgreSQL, OpenAI or mobile integration correctness. Do not deploy the test-only shim.
- The operator reported successful reference imports and subsequent functioning meal suggestions and caching. Cache/storage and screen behaviour must still be verified on the intended production version.

## 15. Engineering evolution

The original implementation provided core user profile, onboarding, food tracking and cuisine-aware meal suggestions. Subsequent changes expanded the service and addressed observed failures.

| Period / change | Engineering problem and resulting design |
| --- | --- |
| Earlier hardening | Share nutrition-goal validation between write paths, reject invalid numeric values, allowlist profile updates and parameterise SQL values. |
| December 2026: error handling | Replace ambiguous generic errors with structured codes and request identifiers across backend/mobile contracts. |
| 26–28 December: allergy catalogue | Separate declared preferences, reference taxonomy, eligibility and independently reviewed recipe releases. Diagnose empty catalogue state rather than treating a stored allergy as an automatic reason to block all recommendations. |
| 28 December: USDA import | Create separate versioned reference tables and scheduled ingestion; preserve reviewed catalogue independence, coverage limits and provenance. |
| 28 December: screened generation | Introduce a distinct, capability-negotiated preliminary screened AI idea mode, with explicit uncertainty and no safety certification. |
| 28–29 December: cultural and time context | Retain history-based cuisine preference and meal-period inputs through the screened generation pipeline. |
| 29 December: cache and contract | Add contextual Redis caching, concurrency coordination, preference revalidation and consistent screened result metadata across clients. |
| 30 December: variety | Improve ingredient precision and add a bounded, independently screened refill without promising three accepted results or weakening conflict checks. |

The 30 December production diagnosis identified a breakfast batch with eight candidates, of which one was accepted and seven were rejected for ambiguous ingredient categories. A later request hit the cached batch. The variety change addressed that behaviour by increasing opportunity for sufficiently specified candidates rather than treating ambiguity as safe. This is a recorded engineering diagnosis, not a quantified nutrition-accuracy improvement.

## 16. Known limitations and roadmap

- Expand regional food-reference coverage and supported ingredient vocabulary while preserving clear provenance.
- Extend screened terminology and language support with reviewed reference material and regression testing.
- Build evidence-backed reviewed recipe inventory and controlled publication/revocation procedures.
- Improve estimate correction and feedback evaluation. Capture measured outcomes before claiming improvements to recognition accuracy or nutrition accuracy.
- Improve persisted consumed-suggestion reconciliation and duplicate-write handling across sessions.
- Verify feature configuration, deployment status, full dependency readiness and real-device integration before claiming release-wide behaviour.

The system aims to improve relevance, consistency and the usefulness of nutrition data without misrepresenting an AI-generated idea as a verified allergen-safe recipe.

---

*Originally documented from 4 July 2025. Technical documentation baseline updated: 30 December 2026. Based on supplied implementation snapshots, patch notes and user-reported operational results; not a new independent audit of the running service.*
