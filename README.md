# NourishGenie

**Culturally aware nutrition tracking and personalised meal discovery for Android and iOS.**

NourishGenie combines a mobile food diary, AI-assisted food recognition and visible quantity estimation, personalised nutrition goals, meal recommendations, analytics and achievement-based engagement. It is designed to make nutrition tracking useful across different cuisines, dietary preferences and daily routines, rather than treating every user's food habits as identical.

[Visit NourishGenie](https://nourishgenie.co.uk/) · [Android documentation](android.README.md) · [iOS documentation](ios.README.md) · [Backend documentation](#backend-services)

![Android](https://img.shields.io/badge/Android-Kotlin%20%26%20Compose-3DDC84?logo=android)
![iOS](https://img.shields.io/badge/iOS-Swift%20%26%20SwiftUI-147EFB?logo=apple)
![Python](https://img.shields.io/badge/Backend-Python-3776AB?logo=python)
![Node.js](https://img.shields.io/badge/Gateway-Node.js-339933?logo=nodedotjs)
![PostgreSQL](https://img.shields.io/badge/Data-PostgreSQL-4169E1?logo=postgresql)
![Redis](https://img.shields.io/badge/Cache-Redis-DC382D?logo=redis)

## Contents

- [Product overview](#product-overview)
- [Engineering highlights](#engineering-highlights)
- [System architecture](#system-architecture)
- [Mobile applications](#mobile-applications)
  - [Android application](#android-application)
  - [iOS application](#ios-application)
  - [Shared mobile API contract](#shared-mobile-api-contract)
  - [Mobile cache and food-entry lifecycle](#mobile-cache-and-food-entry-lifecycle)
- [Backend services](#backend-services)
  - [API gateway](#1-api-gateway)
  - [Authentication service](#2-authentication-service)
  - [User service](#3-user-service)
  - [Image service](#4-image-service)
  - [Subscription service](#5-subscription-service)
  - [Email service](#6-email-service)
  - [Scheduled food catalogue ingestion](#scheduled-food-catalogue-ingestion)
- [Visual food intelligence and feedback](#visual-food-intelligence-and-feedback)
- [Meal intelligence and allergy screening](#meal-intelligence-and-allergy-screening)
- [Nutrition data and provenance](#nutrition-data-and-provenance)
- [Reliability, privacy and security](#reliability-privacy-and-security)
- [Development and verification](#development-and-verification)
- [Roadmap](#roadmap)
- [Contact and licence](#contact-and-licence)

## Product overview

| Capability | What it provides |
| --- | --- |
| Food tracking | Photo-assisted identification, visible food-unit counting, mixed-plate component analysis, portion estimates and daily nutrition tracking |
| Personalised nutrition | Nutrition targets informed by onboarding information, preferences and goals |
| Discover Meals | Meal ideas informed by cuisine preferences, recent food history, dietary requirements and the user's local meal period |
| Allergy preferences | Declared allergens and consent managed by the user; preliminary screening of generated suggestions against the recorded requirements |
| Analytics | Nutrition trends, macro distribution, period-based summaries and detailed reporting |
| Achievements | Badges, streaks, goals and weekly challenges |
| Account experience | Onboarding, profile and settings, account recovery, subscription access and notification preferences |

The product is intended to support everyday food-related decisions. Food recognition, AI-generated meal suggestions and nutritional values are estimates or informational outputs, not clinical assessments, guaranteed allergen-free recommendations or a replacement for professional advice.

## Engineering highlights

- **Quantity-aware visual intelligence:** distinguishes visible edible units from food types, groups identical foods, separates mixed plates, and estimates nutrition for the pictured serving rather than assuming a single unit.
- **User-driven accuracy refinement:** structured clarification and correction workflows support evaluation and ongoing development of food intelligence.
- **Contextual recommendation pipeline:** integrates cultural preference, food history, nutrition goals, dietary requirements and the user's local meal period before generating meal candidates.
- **Independent screening:** separates AI generation from application-side ingredient and allergen checks; conflicting or ambiguous candidates are excluded rather than displayed to meet a target count.
- **Data provenance:** combines USDA FoodData Central reference data with explicitly labelled AI-estimated nutrition when a suitable reference is unavailable.
- **Time-aware caching:** successful meal batches are reused for the applicable meal period through client-side caching and Redis, reducing unnecessary generation and improving navigation consistency.
- **Cross-platform delivery:** native Kotlin/Compose and SwiftUI clients use a shared backend contract with structured errors and explicit recommendation status.
- **Operational separation:** database migrations, serving APIs and scheduled catalogue ingestion have distinct responsibilities.

## System architecture

```mermaid
flowchart TB
    A["Android · Kotlin / Compose"]
    I["iOS · Swift / SwiftUI"]
    E["Cloudflare · public edge"]
    G["Node.js / Express · API gateway"]
    AU["Auth · FastAPI"]
    U["User · Flask"]
    V["Image · Flask"]
    S["Subscription · Flask"]
    EM["Email · Flask"]
    W["Scheduled catalogue worker"]
    DB[("PostgreSQL")]
    R[("Redis")]
    M[("MinIO")]
    AI["AI providers"]
    FDC["USDA FoodData Central"]
    PAY["Native Apple / Google store billing"]
    MAIL["Cloudflare Email Sending"]

    A --> E
    I --> E
    E --> G
    G --> AU
    G --> U
    G --> V
    G --> S
    AU --> DB
    AU --> R
    U --> DB
    U --> R
    U --> M
    U --> AI
    V --> R
    V --> AI
    V -. reference lookup .-> DB
    S --> DB
    S --> PAY
    AU -. email events .-> R
    R -. events .-> EM
    EM --> MAIL
    W --> FDC
    W --> DB
```

This is a logical architecture, not a network topology or exhaustive integration contract. Internal event delivery, account synchronisation, provider callbacks and service-specific access controls are described in the service documentation.

The backend uses independently deployed Docker services on Railway. Cloudflare fronts the public domain. Android and iOS represent separate native client implementations connected to the same service architecture. PostgreSQL stores persistent application data; Redis supports caching and transient state; MinIO provides object storage. Scheduled tasks are separate from the request-serving lifecycle. The gateway exposes a common entry point for both mobile clients.

## Mobile applications

| | Android | iOS |
| --- | --- | --- |
| Language | Kotlin | Swift |
| Interface | Jetpack Compose, Material 3 | SwiftUI |
| Application architecture | ViewModels, repositories, Hilt | Observable state, view models, shared API client |
| Connectivity | Retrofit / OkHttp | URLSession-based API client |
| Local state | Room, DataStore and feature caches | Feature caches and platform-specific persistence |
| Native integrations | Google identity, Android billing dependencies | Apple sign-in, StoreKit 2, notification permissions |
| Guide | [Android](android.README.md) | [iOS](ios.README.md) |

Both clients are designed around the same core product experience: dashboard, meal discovery, food capture, analytics, achievements and profile. Platform-specific interaction patterns are kept native while the backend remains the source of truth for account data, dietary preferences and food entries.

### Android application

**Purpose:** Native Android client for food capture, nutrition tracking, personalised meal discovery and account management.

**Technology:** Kotlin, Jetpack Compose, Material 3, Navigation Compose, AndroidX ViewModels, Coroutines and StateFlow, Hilt, Retrofit, OkHttp, Gson, Room and DataStore.

**Architecture:** A ViewModel-and-repository approach separates presentation, application state, network requests and local persistence. Hilt supplies dependencies; Compose observes state and renders the associated loading, data and error states.

```mermaid
flowchart LR
    UI["Compose screens"] --> VM["ViewModels / StateFlow"]
    VM --> R["Repositories"]
    R --> API["Retrofit / OkHttp"]
    R <--> LOCAL["Local persistence / caches"]
    API --> G["API gateway"]
```

#### Android components

| Component | Responsibility |
| --- | --- |
| `AppNavHost` | Authenticated navigation and feature routes |
| `AuthRepository`, `TokenManager` | Authentication operations and session-token storage |
| `FoodTrackerApi` | Retrofit interface for the shared backend |
| `ApiResult` | Structured outcomes for requests, including error and loading states |
| `DashboardViewModel` | Nutrition summary, food diary and dashboard state |
| `CameraViewModel` | Photo capture and image-analysis workflows |
| `MealsViewModel` | Meal-period suggestions, search, selection and cache-related state |
| `FoodAllergiesViewModel` | Allergy preference management and eligibility-related state |
| `AnalyticsViewModel`, `BadgesViewModel` | Nutrition trends, reporting and achievements |
| Sage pull-to-refresh | Shared Material 3 refresh interaction for Analytics and Achievements |

These names identify representative source components rather than a complete package tree.

#### Android engineering features

- **Food capture:** camera-led entry with recognition and nutrition results from the image service, followed by user confirmation before logging.
- **Session management:** authenticated API requests, controlled access-token renewal, logout and account-scoped state handling. Google identity uses Android platform identity components.
- **Meal discovery:** time-aware recommendation batches, server-defined allergy eligibility, explicit no-match handling and cache reuse. Successful selection removes the logged suggestion from the active batch and updates the diary.
- **Native interface:** reactive Compose screens, reusable components, navigation and localisation resources. Analytics and Achievements share gesture-driven pull-to-refresh without redundant refresh buttons.
- **Platform services:** notification integration and permission handling, together with native subscription-related SDK dependencies. Production purchase configuration belongs to the release project.
- **Build and verification:** Android Studio, Gradle, debug and release variants, unit tests and device testing. Release signing and provider credentials are configured outside public documentation.

**Distribution:** Android is the released platform according to the project's release history. Application ID: `uk.co.nourishgenie.app`. Minimum SDK in the supplied Gradle configuration: 24. Current release identifiers and store availability should be checked against the actual release configuration.

**Detailed guide:** [Android documentation](android.README.md).

### iOS application

**Purpose:** Native iOS client providing the shared NourishGenie experience using SwiftUI and Apple platform integrations.

**Technology:** Swift, SwiftUI, observable application state and view models, Swift concurrency, URLSession, Codable, Keychain, StoreKit 2 and UserNotifications.

**Architecture:** SwiftUI views render observable state, while feature-specific view models and API-client extensions handle service requests. Shared application state coordinates the authentication and onboarding lifecycle. A dedicated secure storage component manages sensitive session data.

```mermaid
flowchart LR
    UI["SwiftUI views"] --> VM["Observable state / ViewModels"]
    VM --> API["APIClient and feature extensions"]
    VM <--> CACHE["FoodSuggestionsCache / feature state"]
    API --> SESSION["Authenticated URLSession"]
    API <--> STORE["SecureStore / Keychain"]
    SESSION --> G["API gateway"]
```

#### iOS components

| Component | Responsibility |
| --- | --- |
| `NourishGenieApp`, `AppState` | Application entry point, lifecycle and shared account state |
| `MainTabView` | Navigation among dashboard, meals, capture, analytics and achievements |
| `APIClient` and feature extensions | Transport, response decoding and domain-specific requests |
| `SecureStore` | Keychain-backed secure storage |
| `DashboardViewModel` | Nutrition summaries, goals and food entries |
| `CameraViewModel` | Image recognition and food-analysis workflows |
| `MealsViewModel`, `FoodSuggestionsCache` | Time-aware suggestion state, eligibility and cached batches |
| `MealsAllergyPreferencesView`, `ProfileView` | Access to user-specific allergy preferences |
| `AnalyticsViewModel`, `BadgesViewModel` | Trend data, reporting and engagement |
| `StoreKitManager`, `SubscriptionManager` | Native purchase-related operations and subscription state |

These are representative source components, not a definitive Xcode group or directory structure.

#### iOS engineering features

- **Session lifecycle:** secure local credential storage, shared authenticated networking and token renewal, with onboarding and logout coordinated through application state.
- **Food capture and logging:** native capture and image-analysis interface; successful food-entry persistence is reflected in dashboard state.
- **Recommendation delivery:** client-side caching during the active meal period, eligibility and policy revalidation, surfaced nutrition provenance, and a concise shared screening notice.
- **Allergy preferences:** retrieval and editing through Discover Meals and the profile interface, using the backend catalogue and recorded preferences rather than a client-only fixed list.
- **Native integrations:** identity flows, StoreKit 2 purchase and transaction handling, and notification permission workflows. Provider capabilities and production configuration require the actual project settings.
- **Build and verification:** Xcode-based development, simulator and physical-device testing, secure signing and appropriate native entitlement configuration.

**Distribution:** iOS is under development and integration testing according to the project history. This documentation does not imply that an App Store release is live. The current bundle identifier and deployment target should be taken from the Xcode project.

**Detailed guide:** [iOS documentation](ios.README.md).

### Shared mobile API contract

Both clients call the backend through the API gateway. They share the following representative route families; selection and interface details remain native to each platform.

| Capability | Gateway routes (examples) |
| --- | --- |
| Identity | `POST /auth-service/login`, `POST /auth-service/refresh` |
| User profile | `GET /user-service/profile`, `PUT /user-service/profile` |
| Food diary | `GET /user-service/food-entries`, `POST /user-service/food-entries` |
| Nutrition | `GET /user-service/nutrition-summary` |
| Food recognition | `POST /image-service/analyze-food`, `POST /image-service/analyze-ingredients` |
| Meal discovery | `GET /user-service/food-suggestions`, `POST /user-service/food-suggestions/search` |
| Allergy preferences | `GET /user-service/food-allergies`, `PUT /user-service/food-allergies` |
| Recommendation eligibility | `GET /user-service/food-allergies/recipe-eligibility` |
| Analytics | `GET /user-service/analytics/overview`, `GET /user-service/analytics/calorie-trend` |
| Achievements | `GET /user-service/badges`, `GET /user-service/streaks` |
| Subscription state | `GET /subscription-service/status` |

The API contract centralises nutrition data, entitlement status and screening decisions on the backend. The clients preserve platform-native presentation without duplicating the server's recommendation policy.

### Mobile cache and food-entry lifecycle

```mermaid
sequenceDiagram
    participant App as Mobile client
    participant Gateway as API gateway
    participant User as User service
    participant Cache as Redis
    App->>Gateway: Check recommendation eligibility
    Gateway->>User: Authenticated request
    User-->>App: Eligibility and policy context (via gateway)
    alt Valid local batch
        App->>App: Reuse current suggestions
    else Missing or invalid batch
        App->>Gateway: Request food suggestions
        Gateway->>User: Resolve current meal context
        User->>Cache: Look up contextual batch
        alt Cache hit
            Cache-->>User: Accepted batch
        else Cache miss
            User->>User: Generate and screen candidates
            User->>Cache: Store eligible result
        end
        User-->>App: Suggestions or explicit outcome (via gateway)
    end
    App->>Gateway: Submit selected food entry
    Gateway->>User: Persist entry
    User-->>App: Confirmed result (via gateway)
    App->>App: Update diary and remove selected card
```

Only a confirmed entry is treated as logged. Remaining suggestions are kept for the valid meal period; preference changes or a different meal context can invalidate the batch. This separation avoids triggering new AI generation simply because the user navigates back to Discover Meals.

## Backend services

| Service | Responsibility | Documentation |
| --- | --- | --- |
| API gateway | Routing, request controls and edge-to-service communication | [API gateway](api-gateway.README.md) |
| Authentication | Identity, access and refresh tokens, account lifecycle and recovery | [Auth service](auth_service.README.md) |
| User | Profile, onboarding, food entries, nutrition summaries, recommendation policy, analytics and achievements | [User service](user_service.README.md) |
| Image | AI-assisted visual recognition, food counting, portion estimation and nutrition refinement | [Image service](image_service.README.md) |
| Subscription | Entitlement and billing-related operations, payment integration | [Subscription service](subscription_service.README.md) |
| Email | Transactional email delivery and asynchronous email events | [Email service](email_service.README.md) |

### 1. API gateway

**Purpose:** Shared edge-to-service entry point for mobile requests.

**Technology:** Node.js, Express and HTTP proxy middleware.

**Responsibilities:**

- Route authorised requests to the appropriate backend service.
- Apply authentication-aware request controls, rate limiting and CORS configuration.
- Propagate structured errors and request identifiers for operational diagnosis.
- Keep internal-only service operations separate from the public client API.

The gateway coordinates transport and routing while service-specific business logic and authorisation remain within the corresponding service.

**Detailed guide:** [API gateway](api-gateway.README.md).

### 2. Authentication service

**Purpose:** Identity, account lifecycle, authentication and session management.

**Technology:** Python, FastAPI, PostgreSQL and Redis.

**Responsibilities:**

- Account registration, password login, OAuth identity verification and account resolution.
- Access-token issuance and refresh, session invalidation and logout.
- Password recovery, account security controls and account lifecycle operations.
- Service-to-service account synchronisation and transactional email events where applicable.

**Representative routes:** `POST /login`, `POST /register`, `POST /oauth/login`, `POST /refresh`, `POST /forgot-password`, `POST /reset-password`, `POST /logout`.

**Detailed guide:** [Auth service](auth_service.README.md).

### 3. User service

**Purpose:** Core nutrition and personalisation domain, including profiles, food logging, meal discovery, goals, analytics and achievements.

**Technology:** Python, Flask, PostgreSQL, Redis, MinIO, AI inference integration and USDA food-reference integration.

**Responsibilities:**

- Store onboarding information, user preferences, consent, declared allergies and food entries.
- Supply nutrition summaries, dashboard goals, macro trends, badges, streaks and weekly challenges.
- Evaluate eligibility and generate culturally and time-aware meal suggestions, applying independent screening.
- Serve food reference information and enrich nutritional estimates when a suitable match is available.
- Cache successful contextual meal batches and protect against delivery of an obsolete preference context.

| API area | Representative service-local routes |
| --- | --- |
| Profile and onboarding | `GET /profile`, `POST /onboarding` |
| Food tracking | `GET /food-entries`, `POST /food-entries`, `DELETE /food-entries/{entry_id}` |
| Nutrition and goals | `GET /nutrition-summary`, `PUT /nutrition-goals`, `GET /dashboard/goals` |
| Meal intelligence | `GET /food-suggestions`, `POST /food-suggestions/search` |
| Declared allergies | `GET /food-allergies`, `PUT /food-allergies`, `DELETE /food-allergies` |
| Reference and eligibility | `GET /food-allergies/catalogue`, `GET /food-allergies/recipe-eligibility` |
| Analytics | `GET /analytics/overview`, `GET /analytics/calorie-trend`, `GET /analytics/macro-distribution`, `GET /analytics/detailed` |
| Engagement | `GET /badges`, `GET /streaks`, `GET /challenges/weekly` |

The recommendation pipeline is described in [Meal intelligence and allergy screening](#meal-intelligence-and-allergy-screening).

**Detailed guide:** [User service](user_service.README.md).

### 4. Image service

**Purpose:** Quantity-aware visual food and ingredient recognition, portion estimation, nutrition analysis and correction workflows.

**Technology:** Python, Flask, Redis and vision AI.

**Responsibilities:**

- Receive and validate food or ingredient image submissions.
- Identify visible food types, count discernible pieces, slices and units, and separate mixed-plate components.
- Estimate serving mass using visual context, including dimensions, plate geometry and approximate food density; keep measured and inferred quantities distinct.
- Estimate energy and nutrients for the full pictured portion, and support quantity-based refinement where a numerical baseline is available.
- Process clarification and correction inputs, with feedback records maintained by the User Service.
- Enforce relevant access and usage controls before AI-assisted operations.
- Return structured analysis information, including limitations of estimated results.

**Representative routes:** `POST /analyze-food`, `POST /analyze-ingredients`, `POST /submit-qa`, `POST /analysis/corrections`, `POST /analysis/corrections/submit`. Legacy correction routes remain available for compatibility.

A food recognition confidence value is not proof that a nutritional estimate or allergy assessment is accurate.

**Detailed guide:** [Image service](image_service.README.md).

### 5. Subscription service

**Purpose:** Subscription lifecycle, account entitlement state and payment-related backend operations.

**Technology:** Python, Flask, PostgreSQL and native Apple / Google store billing integration.

**Responsibilities:**

- Provide account subscription status and available plan information.
- Support subscription lifecycle actions and promotional code operations.
- Process configured payment provider events, and maintain the corresponding backend entitlement state.

**Representative routes:** `GET /status`, `GET /plans`; see the Subscription Service guide for platform purchase verification and callback contracts.

Native purchase flows and provider callbacks depend on the relevant platform and environment. The presence of a client-side billing SDK does not itself establish that a production billing path has been enabled.

**Detailed guide:** [Subscription service](subscription_service.README.md).

### 6. Email service

**Purpose:** Transactional email delivery, separated from request-serving authentication operations.

**Technology:** Python, Flask, Redis Pub/Sub and Cloudflare Email Sending (direct API or optional Worker transport).

**Responsibilities:**

- Receive supported transactional email events from other services.
- Deliver password-recovery verification messages using the configured email provider.
- Report delivery failures and expose health status for operational monitoring.

This service is an internal infrastructure component, not a general-purpose public client API. Additional future email types should be documented when implemented and verified.

**Detailed guide:** [Email service](email_service.README.md).

### Scheduled food catalogue ingestion

The catalogue worker is a scheduled operational component rather than a mobile-facing microservice. It imports food reference material, manages versioned records and makes reference data available independently of user requests. The separate reviewed-recipe catalogue maintains evidence and review state; imported nutrient references are not treated as reviewed recipes.

The service-local route examples above are illustrative, not exhaustive. External requests use the gateway's service prefix and appropriate access controls; actual request schemas, provider routes and configuration are maintained in the source and individual service guides.

### Technology stack

| Layer | Technologies |
| --- | --- |
| API gateway | Node.js, Express |
| Python APIs | Python 3.11, FastAPI, Flask, Gunicorn (WSGI services) |
| Data | PostgreSQL, Redis, MinIO |
| AI and data integrations | AI-assisted meal generation, multimodal visual inference, USDA FoodData Central |
| Infrastructure | Docker, Railway, Cloudflare |
| Billing and email | Native Apple / Google store purchase flows, Cloudflare Email Sending |

The separate service guides provide configuration and endpoint detail. Consult the corresponding current source and deployment configuration for the definitive contract.

## Visual food intelligence and feedback

NourishGenie distinguishes the identity of a food from the number of visible edible units and the estimated mass of the pictured portion. The multimodal analysis instructions explicitly request counts for discernible items, including bakery products, fruit and individual protein pieces. Identical items are grouped under one food type; different foods on a mixed plate are represented as separate components.

| Analysis capability | Implementation |
| --- | --- |
| Food identification | Use appearance, texture, visible ingredients and regional food characteristics |
| Visual quantity recognition | Count separable pieces, slices or units where discernible |
| Mixed-plate recognition | Distinguish different food types and estimate each component |
| Portion intelligence | Estimate mass from count and visual dimensions, plate geometry and density where applicable |
| Nutritional estimation | Request nutrients for the full serving and aggregate complete component estimates |
| Clarification and feedback | Refine supported portion inputs and capture user assessment and corrections |

```mermaid
flowchart LR
    A["Food photograph"] --> B["Food identity and visible quantity"]
    B --> C["Component grouping and portion estimate"]
    C --> D["Nutritional estimation"]
    D --> E["Review and clarification"]
    E --> F["Confirmed diary entry"]
    E --> G["Structured feedback"]
    G -. authorised evaluation .-> H["Future model improvement"]
```

**Observed application behaviour (30 December 2026):** Android screenshots supplied by the developer show a banana result labelled “3 pieces, 360g” with an 89% confidence indicator, and a mixed plate identifying Scotch egg, roasted potatoes and steamed green beans as three items with an 80% confidence indicator. These are demonstrations of the displayed count, component grouping and feedback interface, not independently confirmed counts, weighed portions or accuracy benchmarks.

The banana example also displays 89 kcal despite the stated 360 g portion. That raises a possible per-100-g versus full-serving scaling discrepancy. Count recognition is a separate capability from accurate nutrient estimation; the current pipeline checks nutrient completeness but does not establish that every complete primary estimate is scaled correctly. See the [Image Service guide](image_service.README.md#34-visual-food-quantification-and-portion-intelligence) for implementation and evaluation details.

### Continuous improvement and model development

The application captures structured positive or negative feedback and user corrections, linked to the prediction and its model version. The User Service persists those records. This provides a foundation for analysing recurring recognition errors, evaluating serving-size and nutrition estimates, and developing a domain-specific food intelligence model.

The developer is pursuing independent model development. The current product uses a multimodal inference integration; the existing feedback collection is not evidence of automatic retraining or deployment of a proprietary trained foundation model. Future training and evaluation must use appropriately authorised data, with privacy safeguards, quality review and held-out test examples. A user confirmation is useful feedback but is not automatically objective nutritional ground truth.

## Meal intelligence and allergy screening

Meal discovery is a context-aware generation and filtering process, not a static global list of recipes.

```mermaid
flowchart TD
    P["Account preferences, declared allergies, consent"]
    C["Cuisine, recent food history, nutrition goals, local meal period"]
    E["Evaluate recommendation policy and cache context"]
    H{"Valid cached batch?"}
    G["Generate structured meal candidates"]
    S["Screen each candidate for conflicts and ambiguity"]
    R{"Fewer than 3 accepted and budget remains?"}
    F["One bounded refill; screen and deduplicate"]
    D["Recheck preferences; optionally enrich nutrition"]
    K["Cache accepted result for meal period"]
    O["Return accepted ideas and screening status"]
    N["If none qualify: explicit no-match result"]

    P --> E
    C --> E
    E --> H
    H -- Yes --> O
    H -- No --> G --> S --> R
    R -- Yes --> F --> D
    R -- No --> D
    D -- Accepted ideas --> K --> O
    D -- None --> N
```

### Personalisation and delivery

1. Retrieve user preferences and recorded allergy status from the user service.
2. Consider cuisine, food history, dietary restrictions, nutrition goals and meal-period context.
3. Generate structured candidates using the AI model.
4. Screen generated ingredient and recipe text against relevant allergy aliases and ambiguity rules. Reject conflicts and insufficiently specific ingredients as required by policy.
5. For scheduled recommendations, aim for three distinct accepted ideas; use at most one additional bounded generation batch when too few pass and time permits. Fewer than three may be returned, and zero accepted candidates produce a distinct no-match response.
6. Recheck the current preference state before serving results and optionally enrich nutrition with a matching food reference.
7. Reuse accepted results during the applicable meal period, subject to changes in user settings and policy.

### What the screening means

A screened AI idea has passed preliminary checks against the recorded preferences and available screening rules. This does **not** establish ingredient composition, absence of allergens, supplier controls or cross-contact conditions. Real ingredients, packaging and preparation still require checking.

The application includes the UK mandatory-allergen categories as a reference starting point, permits user-specific declarations, and does not represent the 14-category list as exhaustive worldwide. The reference registry and the separate reviewed-recipe catalogue serve different purposes. An empty reviewed-recipe catalogue does not turn an AI-generated idea into a reviewed recipe.

See the [UK government allergen information reference](https://www.gov.uk/food-allergies/information-businesses-provide).

## Nutrition data and provenance

The reference data pipeline retrieves and stores food information from [USDA FoodData Central](https://fdc.nal.usda.gov/). Persisted, versioned reference releases reduce the need for repeated external lookups. The application distinguishes reference-based nutrition from AI estimates and does not treat incomplete reference records as complete measurements.

The database is organised around distinct data responsibilities:

- User data: profile, onboarding, food entries, preferences and declared allergies.
- Food reference data: imported datasets, versions, nutrient records and allergen reference categories.
- Reviewed-recipe catalogue: recipes, evidence, assessments and release state, separate from food reference imports.
- Runtime caches: meal batches and transient service state.

For the 28 December 2026 development/deployment check, the reported database contained 13,649 USDA food reference records across three datasets and 14 entries in the Great Britain allergen reference registry. This is a dated import snapshot, not a guarantee of current record counts or allergen coverage.

## Reliability, privacy and security

- Authenticate protected requests using access tokens; support controlled token renewal and session invalidation.
- Validate request data and enforce account-scoped access to user-owned records.
- Store credentials outside the documentation and source configuration examples; use environment-managed secrets.
- Separate persistent records from short-lived caches and invalidate meal results when relevant preferences change.
- Return structured error codes and request identifiers to distinguish unavailable dependencies, policy failures and empty results.
- Keep ingestion and database migration work outside normal meal generation requests.
- Use health checks, structured operational logs and service monitoring to diagnose failures.

Health and operational monitoring includes structured logs and Prometheus-compatible instrumentation, with PostgreSQL connection pooling via PgBouncer where configured. See [Infrastructure and Observability](infrastructure.README.md) for deployment details and monitoring configuration that remains to be verified.

These measures describe implemented design mechanisms, not a claim that the entire system has been independently security-audited or certified. Allergy preferences and food histories are sensitive user data; limits on logging and access are especially important.

## Development and verification

This repository documents the NourishGenie system. It is not a standalone build of the product. Use the actual service source repositories and mobile projects for setup, dependencies, signing and deployment configuration.

### Development and deployment workflow

- **Android:** use the complete Android Studio Gradle project and its current version catalogue/build configuration; build and test the intended variant before signing.
- **iOS:** use the full Xcode project with the correct target, device or simulator, identity capabilities, signing and StoreKit test configuration.
- **Backend:** build and deploy each Docker service through its own configuration. Review migration state and health checks before serving traffic.
- **Data ingestion:** run scheduled imports separately from request-serving APIs; validate reference versions and record counts after import.
- **Environment separation:** keep signing keys, production credentials and provider secrets outside public documentation and source examples.

### Verification strategy

Recommended verification before releasing changes:

| Area | Checks |
| --- | --- |
| Authentication | Expired-token recovery, account isolation, OAuth and logout |
| Food tracking | Confirmed entry persistence, dashboard refresh, error and duplicate-write handling |
| Visual food intelligence | Visible unit counts, food-type grouping, mixed-plate separation, portion estimates, full-serving nutrient scaling and correction persistence |
| Meals | Relevant allergy conflicts, ambiguous ingredients, no-match response, cache hits, preference invalidation and local meal-period changes |
| Nutrition | Reference matching, incomplete data handling and estimate labels |
| Mobile experience | Native navigation, loading and refresh, accessibility, localisation, release build behaviour |
| Operations | Migrations, catalogue imports, service health, dependency failures and structured error tracing |

Automated tests and real-device or integration verification are complementary. A passing isolated unit test does not establish the behaviour of a deployed service or a mobile release.

## Roadmap

Areas for continued development, rather than promises of currently released features:

- Expand food-reference coverage across cuisines and regional ingredients.
- Improve ingredient terminology, multilingual screening coverage and evidence provenance.
- Develop professionally reviewed recipe coverage and a controlled evidence review workflow.
- Improve the accuracy feedback loop for food recognition, visual quantity estimation and nutritional estimates.
- Develop and evaluate a domain-specific food intelligence model using appropriately authorised, quality-controlled correction and evaluation data.
- Continue mobile accessibility, synchronisation and performance improvements.
- Evaluate integrations with external health and fitness ecosystems.

## Contact and licence

- Website: [nourishgenie.co.uk](https://nourishgenie.co.uk/)
- Product enquiries: contact@nourishgenie.co.uk
- Support: support@nourishgenie.co.uk
- Privacy: privacy@nourishgenie.co.uk
- Responsible security reporting: security@nourishgenie.co.uk
- Documentation feedback: use the documentation repository's issue tracker where available.

See the accompanying [LICENSE](LICENSE) for the terms covering this documentation repository. Separate source repositories and third-party services may have their own applicable terms.

---

*Documentation baseline: 30 December 2026. This guide describes the supplied implementation and project history; it is not a live deployment audit.*
