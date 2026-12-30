# NourishGenie — Image Service

**Quantity-aware visual food recognition, portion intelligence, nutrition estimation and interactive refinement.**

[System documentation](README.md) · [Android](android.README.md) · [iOS](ios.README.md) · [API gateway](api-gateway.README.md) · [User service](user_service.README.md)

The Image Service is the visual intelligence component of NourishGenie. It converts user-submitted food photographs into structured nutritional estimates, enables users to clarify or correct those estimates, recognises ingredients for recipe discovery and coordinates with the User Service to persist food entries and feedback.

This document describes the supplied implementation and changes through **30 December 2026**. This revision reviews the Image Service and User Service application files supplied on 30 December, together with two Android analysis screenshots and the previous shared backend and mobile integration work. Implementation details are distinguished from reported deployment behaviour and planned improvements.

## Contents

- [Service overview](#1-service-overview)
- [Architecture and technology](#2-architecture-and-technology)
- [Image intake and food recognition](#3-image-intake-and-food-recognition)
  - [Visual food quantification and portion intelligence](#34-visual-food-quantification-and-portion-intelligence)
  - [Observed mobile results](#35-observed-mobile-results)
- [Nutrition estimation and provenance](#4-nutrition-estimation-and-provenance)
- [Interactive clarification](#5-interactive-clarification)
- [Feedback and corrections](#6-feedback-and-corrections)
- [Ingredient discovery and recipe generation](#7-ingredient-discovery-and-recipe-generation)
- [USDA FoodData Central integration](#8-usda-fooddata-central-integration)
- [Caching and performance](#9-caching-and-performance)
- [API reference](#10-api-reference)
- [Configuration and deployment](#11-configuration-and-deployment)
- [Security and privacy](#12-security-and-privacy)
- [Observability and troubleshooting](#13-observability-and-troubleshooting)
- [Verification and regression testing](#14-verification-and-regression-testing)
- [Engineering evolution](#15-engineering-evolution)
- [Known limitations and roadmap](#16-known-limitations-and-roadmap)

## 1. Service overview

| Domain | Responsibilities |
| --- | --- |
| Visual recognition | Interpret food images and identify visible dishes, components and ingredients |
| Nutrition estimation | Produce estimated energy, macronutrients and serving information; preserve unavailable values explicitly |
| Interactive refinement | Ask bounded clarification questions and recompute estimates from the original baseline |
| Correction feedback | Generate correction options and forward feedback and corrections to the User Service |
| Ingredient discovery | Recognise ingredients for recipe search |
| Recipe search | Stream general recipe ideas or delegate allergy-sensitive requests to the authoritative User Service policy |
| Nutrition references | Optionally enrich generated recipes with USDA ingredient-level nutrition estimates |
| Persistence | Coordinate optional food entry creation with the User Service |
| Entitlement | Enforce subscription status on primary food-analysis and recipe-generation routes |
| Reliability | Validate uploads, cache analysis, manage clarification sessions, classify errors and observe dependencies |

The service does not identify allergens from appearance with certainty, measure food mass from a photograph, or establish laboratory-verified nutritional values. Its purpose is to reduce friction in food logging while keeping estimates, unknown information and user input distinguishable.

## 2. Architecture and technology

```mermaid
flowchart TB
    A["Android / iOS"] --> GW["API gateway"]
    GW --> I["Image Service · Flask"]
    I --> R[("Redis")]
    I --> O["AI inference · vision / text"]
    I --> S["Subscription Service"]
    I --> U["User Service"]
    U --> P[("PostgreSQL · user data / feedback")]
    I --> F["USDA FoodData Central · optional recipe enrichment"]
    I --> L[("Local food reference dataset · optional")]
```

### 2.1. Technology stack

| Technology | Purpose |
| --- | --- |
| Python 3.11 / Flask | HTTP API, request orchestration and validation |
| Gunicorn | Containerised WSGI application serving |
| Pillow | Image parsing, format validation, resizing and conversion |
| Multimodal inference integration | Multimodal food recognition and text-based generation or recovery |
| Redis / redis-py | Analysis caching, Q&A state, subscription status caching and operational counters |
| Requests | Pooled HTTP requests to upstream services |
| PyJWT | Access-token validation |
| Tenacity | Bounded retry policies on selected external operations |
| USDA FoodData Central | Optional ingredient-level nutrient reference source |
| PostgreSQL | Optional locally imported food reference lookup; user data and feedback remain owned by the User Service |
| Docker / Railway | Container build and service deployment |

### 2.2. Service ownership

The camera and photo-selection experience resides in the mobile applications. The Image Service owns analysis and clarification; the User Service owns the canonical food diary, allergy preferences, personalised meal recommendation policy and persisted feedback. The Subscription Service determines entitlement. The API gateway provides the mobile-facing service routing layer.

Time-aware, culturally personalised recommendations on the Meals tab are primarily generated by the User Service, not by the photo-analysis endpoint. The Image Service contributes ingredient-based recipe discovery without replacing that workflow.

## 3. Image intake and food recognition

### 3.1. Request lifecycle

```mermaid
flowchart TD
    U["Authenticated multipart upload"] --> E{"Entitled?"}
    E -- No --> X["Structured entitlement error"]
    E -- Yes --> V{"Valid image?"}
    V -- No --> Y["Structured upload error"]
    V -- Yes --> C{"Analysis cache hit?"}
    C -- Yes --> N["Reuse analysis"]
    C -- No --> P["Resize / encode image"]
    P --> AI["Vision analysis"]
    AI --> F{"Food detected?"}
    F -- No --> NF["Non-food response / strike handling"]
    F -- Yes --> Q["Normalise nutrition and questions"]
    Q --> N
    N --> S{"Clarification required?"}
    S -- Yes --> R["Create user-bound Redis session"]
    S -- No --> A["Return analysis and optional save"]
    R --> A2["Return analysis, questions and session"]
```

### 3.2. Upload validation

- The primary endpoint accepts a multipart form containing an `image` file.
- Authentication and entitlement checks run before the main analysis handler.
- Pillow validates the underlying image bytes rather than trusting the supplied filename or MIME type.
- Empty, malformed, unsupported or oversized files receive distinct errors.
- The supplied configuration defaults limit file size to 12 MiB and decoded dimensions to 50 million pixels; the configured format allowlist contains JPEG, PNG, WEBP, HEIF and HEIC (actual decoding support depends on the installed image libraries).
- Resizing and encoding reduce the amount of image data passed to the model.
- Non-food classification is handled separately from food analysis, with per-user strike accounting to discourage repeated non-food uploads.

These checks reduce invalid work and upstream spend. They do not authenticate the content of a photograph or guarantee correct identification.

### 3.3. Structured visual recognition

The recognition pipeline interprets the dish and visible ingredients, estimates portions and nutrients, and may describe multiple components rather than collapsing all visual evidence into a single item. Comprehensive analysis can include item identities, attributes, confidence information and clarification questions. The compatibility formatter exposes the aggregate analysis expected by the mobile clients.

Image evidence is inherently limited: hidden ingredients, cooking oil, sauces, precise serving weights, recipe substitutions and cross-contact conditions cannot reliably be inferred from appearance.

### 3.4. Visual food quantification and portion intelligence

The Image Service uses a quantity-aware multimodal recognition prompt in `analyze_food_image()`, shared by its standard and comprehensive analysis modes. The goal is to recognise the pictured food and its visible quantity rather than defaulting to a single serving regardless of the image.

| Capability | Current implementation |
| --- | --- |
| Discrete unit recognition | Instructs the model to count separate visible edible units, including breads, fruit and protein pieces. |
| Identical food grouping | Two identical buns are one food type with two pieces, not a two-component dish. |
| Mixed-plate analysis | Different foods are represented as separate components; their complete nutrient estimates are aggregated. |
| Visual portion estimation | Model instructions consider plate diameter, fill fraction, mound height, familiar reference objects and approximate density; handheld items may use direct dimensional estimates. |
| Quantity representation | `servingSize` contains a count and estimated combined weight where possible; comprehensive attributes can include `portionSize` and confidence. |
| Nutrition scaling | Both analysis prompts request nutrients for the full pictured serving using the supported identity, count and estimated mass. |
| Interactive refinement | When the user supplies a changed portion with parseable gram values, supported nutrient values are recomputed from the original baseline and the ratio of new to original mass. |

```mermaid
flowchart TD
    A["Food photograph"] --> B["Visual recognition and disambiguation"]
    B --> C["Count visible separate units"]
    B --> D["Identify different food types"]
    C --> E["Group identical units; estimate total mass"]
    D --> E
    E --> F["Estimate full-serving nutrients"]
    F --> G["Completeness checks and component aggregation"]
    G --> H["Mobile analysis: serving, confidence, nutrition"]
    H --> I["Optional clarification / baseline-based refinement"]
    H --> J["Feedback and correction records"]
```

For example, two bagels should be represented as two units of one food type; four discernible bacon rashers should be represented as four rashers. On a plate with eggs, bacon and toast, the different food types should retain separate component estimates. These are intended behaviours, not asserted test results for those particular foods.

The prompt supplies a geometric approximation for piled food on a plate: volume in millilitres is estimated from plate area, fill fraction, mound height and a shape factor; approximate density can convert that volume to mass. These calculations are requested of the model, not an independently calibrated depth sensor or measured weighing mechanism.

This implementation is prompt-guided visible counting, not a separate verified object-detection/counting model. Occluded, overlapping, cut or visually indistinguishable units may remain ambiguous. A count does not establish edible mass, and a mass estimated from a photograph is not a measured weight. The mixed-plate compatibility summary counts food components rather than necessarily counting every individual piece on the plate.

**Source traceability:** `analyze_food_image()` (shared visual disambiguation and count instructions, standard/comprehensive prompts); `retry_nutrition_estimation()` (portion-aware estimate recovery); `apply_comprehensive_answers_to_analysis()` (baseline-based gram-ratio refinement); `finalize_food_analysis_nutrition()` (completeness and aggregate checks); and `convert_comprehensive_to_legacy_format()` (mobile-compatible food/component representation).

### 3.5. Observed mobile results

The following observations come from Android screenshots supplied by the developer on 30 December 2026. They are recorded as application-output evidence, rather than validated food-composition measurements.

| Screen | Displayed recognition / quantity | Displayed confidence |
| --- | --- | --- |
| Banana | Banana; 3 pieces, 360 g; one grouped food type | 89% |
| Mixed plate | Scotch egg + roasted potatoes + steamed green beans; mixed plate (3 items) | 80% |

Both screenshots show nutritional output and the positive/negative accuracy-feedback controls. The banana screenshot also shows a diary-saving action, while the mixed plate shows an Improve Accuracy entry point.

**Open validation finding:** the banana result displays 89 kcal and 23 g carbohydrate for a serving described as 360 g. Those values resemble a per-100-g reference rather than the stated full serving. The previously supplied USDA raw-banana record (FDC ID 173944) lists 89 kcal per 100 g; if 360 g were the edible mass of the same raw food, the corresponding reference calculation would be approximately 320 kcal (89 × 360 / 100). The image alone cannot establish edible mass or the actual value. This is a suspected serving-basis mismatch, not a confirmed root cause or a resolved defect.

The current finaliser accepts complete positive-energy primary model estimates without independently reconciling them against the serving mass. Trace the initial response, nutrition finalisation, compatibility transformation and mobile rendering before attributing the discrepancy to a particular layer. Do not use these screenshots as proof of measured nutritional accuracy.

## 4. Nutrition estimation and provenance

### 4.1. Estimate lifecycle

The service attempts to preserve valid primary vision estimates. Incomplete or invalid nutrient results may trigger a separate text-based recovery estimate with available dish, ingredient, portion and preparation context. Recovery is not a reference-database lookup.

`finalize_food_analysis_nutrition` is responsible for preparing the model result for downstream delivery:

1. Establish a consistent item and question structure where comprehensive analysis is enabled.
2. Retain finite, non-negative nutrient values when the estimate satisfies completeness checks.
3. Attempt recovery for missing or invalid primary nutrition where applicable.
4. Mark nutrition unavailable if recovery fails to produce a usable estimate.
5. Aggregate compatible estimates for mobile responses without fabricating a complete total from an incomplete component.

Zero grams of a particular macronutrient can be legitimate. Missing values and invalid results are not treated as equivalent to zero. Completeness validation is distinct from serving-basis validation; a complete estimate can still be inconsistent with the stated quantity.

### 4.2. Mobile response semantics

| Field | Meaning |
| --- | --- |
| `analysis.name` / `foodName` | Recognised food name |
| `analysis.servingSize` | Estimated serving description, including visible count and combined mass where available |
| `analysis.ingredients` | Recognised or model-estimated ingredients |
| `analysis.calories` | Estimated energy in kcal, or null if unavailable |
| `analysis.protein`, `carbs`, `fat` | Estimated macronutrients in grams, or null if unavailable |
| `analysis.confidence` / `confidenceScore` | Model/pipeline confidence signal; not calibrated clinical accuracy |
| `analysis.nutritionStatus` | `estimated` or `unavailable` |
| `analysis.nutritionSource` | Provenance such as `ai_estimate` or `ai_retry_estimate`; null when unavailable |
| `requiresQA`, `sessionId`, `questions` | Clarification workflow metadata |
| `warnings` | Structured warnings when applicable, including unconfirmed optional persistence |

The response includes compatibility names used by the Android schema. The iOS and Android clients should respect explicit nutrition status rather than inventing a zero-calorie meal or assuming every successful HTTP response contains complete nutrition.

### 4.3. Food entry persistence

The optional `save=true` parameter on `POST /analyze-food` requests a food entry creation when the handler returns a completed analysis. The service forwards the entry to the User Service under the authenticated user context. Unavailable nutrition cannot be persisted through this helper. A save failure can produce a warning while preserving the analysis response; the client must not interpret an unconfirmed save as a successful diary mutation.

The supplied automatic-save helper currently assigns `mealType: lunch` rather than deriving the time-aware meal period. Also, the compatibility formatter does not expose the saved entry ID directly. Prefer the explicit mobile diary logging flow where meal type and persistence confirmation matter; these are limitations to review before relying on automatic save.

Interactive Q&A returns a refined analysis; its endpoint is not an implicit food diary save. The mobile workflow can review and log the final result using the existing User Service contract.

## 5. Interactive clarification

The Q&A system is intended to make uncertain observations more useful, not to present the model as a measuring instrument. It asks questions about attributes that the photograph alone cannot resolve.

### 5.1. Session lifecycle

```mermaid
sequenceDiagram
    participant M as Mobile client
    participant I as Image Service
    participant R as Redis
    participant O as Inference provider
    M->>I: Analyze image with enableQA=true
    I->>O: Structured visual analysis
    O-->>I: Items, estimates, questions
    I->>I: Validate nutrition and questions
    I->>R: Store baseline and user-bound session
    I-->>M: Analysis, sessionId, questions
    M->>I: Submit question responses
    I->>R: Read session and validate ownership
    I->>I: Rebuild from baseline and cumulative answers
    I->>R: Atomic session update
    I-->>M: Refined finalAnalysis or structured error
```

A cache hit requiring clarification also creates a fresh user-bound session. The cached observation is not itself a user's active Q&A state.

The default session lifetime is 1,800 seconds. The question budget and confidence threshold are configurable and the handler enforces bounded question input. Redis optimistic transactions protect concurrent updates, and the service rejects sessions belonging to another user, invalid question IDs, duplicate answers and completed or expired sessions.

### 5.2. Deterministic refinement

| User clarification | Treatment in the supplied implementation |
| --- | --- |
| Portion size | Recompute from the original estimate when baseline and revised mass are established |
| Cooking method or appliance | Record the clarified method; do not apply a blanket speculative fat multiplier |
| Added cooking fats | Adjust by the difference from a confirmed baseline only when the relevant quantities are established |
| Other attributes | Record the answer and preserve uncertainty where there is no supported quantitative adjustment |
| Skip remaining questions | Complete the session using available observations and answers |

Each update reconstructs the result from the immutable starting estimate and cumulative answers. Reapplying a portion change to an already-adjusted estimate would otherwise compound the adjustment. When required information is missing, warnings explain why a numerical change was not made.

### 5.3. Client interaction

Submit the exact question IDs and option values returned by the API. The client should not invent options, resubmit already committed answers, or treat session expiry as permanent failure. If the user skips clarification, preserve the estimate's limitations.

A response with `nutritionStatus: unavailable` must not be represented as a measured zero. The refined `finalAnalysis` carries the same distinction between an estimate and missing nutrition.

## 6. Feedback and corrections

The Image Service supports two complementary workflows:

- **Clarification:** resolve missing context for the current analysis.
- **Correction:** record a disagreement with the recognition result and give the user a way to select or describe a better interpretation.

```mermaid
flowchart LR
    A["Food analysis"] --> B["User identifies an issue"]
    B --> C["Request correction options"]
    C --> D["Record feedback event in User Service"]
    D --> E["Return feedbackId and candidate options"]
    E --> F["User selects option / enters correction"]
    F --> G["Submit correction"]
    G --> H["User Service persists confirmed feedback"]
```

### 6.1. Current correction contract

`POST /analysis/corrections` accepts the analysis result and optional session/image references. If the supplied analysis does not have a feedback ID, the Image Service requests a feedback event from the User Service, then generates correction options. It returns `feedbackId` and `options`.

`POST /analysis/corrections/submit` forwards the feedback ID and correction type, with `selectedOption` or `freeText` as appropriate, to the User Service. The response distinguishes confirmed success from an unconfirmed upstream outcome.

The older `/submit-correction` and `/get-corrections` routes remain registered for compatibility. They are not separate model-training systems. Feedback persistence is associated with the User Service; option generation and persistence confirmation should be assessed separately. The analysis response can also emit a locally generated feedback identifier, which by itself is not proof that a corresponding database event exists. Verify the end-to-end feedback association when testing both clients.

### 6.2. Feedback loop and future learning

Structured feedback provides material for evaluating recognition errors, understanding recurring corrections and improving future models or prompts. The developer is pursuing a domain-specific food intelligence model, with feedback and correction records forming a potential source of evaluation and training examples.

The supplied User Service implements authenticated `POST /feedback/submit`, `POST /feedback` and `POST /feedback/corrections`. Its `food_feedback_events` records can include account and session association, image hash, model version, original prediction, feedback type, correction, optional taxonomy/error metadata and creation time. Correction updates are scoped to the authenticated account. Deduplication is implemented, with different key construction across the two creation routes.

The mobile feedback controls and database persistence provide a foundation for future model evaluation; they do not demonstrate an automated training pipeline. The existing free-text handler uses basic pattern-based redaction, which is not comprehensive anonymisation. Prediction records and image hashes remain potentially identifiable or linkable. Retaining feedback for product operation is distinct from authorisation to reuse it for model development.

Recommended development stages are to curate properly authorised examples, review labels and uncertainty, separate quantity/identity/nutrition errors, evaluate on held-out examples and version the resulting model or prompt changes. Positive user feedback is not equivalent to measured nutrition or a verified count. Model training, dataset governance and deployment of a custom model should be documented as separate milestones when evidenced.

For future evaluation, retain a clear distinction between the original prediction, the user correction, independent ground truth where available, and any subsequently deployed model or prompt version.

## 7. Ingredient discovery and recipe generation

### 7.1. Ingredient recognition

`POST /analyze-ingredients` detects visible ingredients from an uploaded image. It validates the upload, checks Redis for a cached result, invokes ingredient detection when needed, and returns an ingredient list for discovery.

Unlike full meal analysis, its primary output is ingredient identity rather than a complete nutrition estimate. This supports the user who wants ideas for food already available at home.

### 7.2. Authoritative recipe policy

Before generating recipes, the Image Service requests a fresh eligibility decision from the User Service. This prevents independent recipe-generation paths from contradicting the user's stored allergy preferences and policy state.

```mermaid
flowchart TD
    A["Authenticated recipe search"] --> S{"Entitled?"}
    S -- No --> E["Structured error"]
    S -- Yes --> U["User Service: fresh eligibility"]
    U --> M{"Explicit recipe mode"}
    M -- general --> O["Image Service: general AI stream"]
    O --> N["Optional USDA enrichment"]
    M -- screened --> D["User Service: screened search"]
    M -- reviewed --> D
    D --> V["Validate returned mode / provenance"]
    V --> R["SSE recipe events"]
    N --> R
    M -- unavailable --> E
    V -- invalid --> E
```

| Mode | Delivery behaviour |
| --- | --- |
| General | Image Service generates recipe ideas and may add USDA nutrient references |
| Screened | Compatible clients opt in; User Service applies its screening policy and returns explicitly unverified results |
| Reviewed | User Service supplies eligible reviewed-catalogue results when configured and available |
| Unavailable | Return a structured policy or dependency error; no unfiltered AI fallback |

The screening capability is communicated through `X-NG-Recipe-Screening: v1`. This is a contract negotiation signal, not a claim of verification. Screened recipe delivery is enabled and governed by the User Service. Older or incompatible clients may be restricted to the reviewed mode according to that service's policy.

The reviewed catalogue is separate from the food reference data. An imported USDA dataset or the 14-category UK registry does not establish the existence of a reviewed recipe release. The User Service's screening implementation can deliver eligible AI ideas without requiring that empty reviewed catalogue to be populated.

### 7.3. Recipe streams

`POST /generate-recipes` accepts ingredients and optional dietary restrictions. For general generation the service emits recipe JSON objects as they become available. For screened or reviewed results it obtains and validates the delegated response before emitting those objects.

The content type is `text/event-stream`. Each successful recipe is sent as a `data:` event; a successful stream concludes with `data: [DONE]`. An error after streaming has started is communicated in an error event rather than changing the original HTTP status.

The response applies private, no-store caching and disables proxy buffering where supported. Clients must distinguish an error event, a successful terminal event and an interrupted connection.

### 7.4. Macro-aware suggestions

`POST /macro-suggestions` is a distinct subscription-gated AI suggestion route that accepts a macro budget, optional buffers, dietary constraints and available ingredients. The response includes suggestions and a budget analysis. This route is not equivalent to the screened-recipe policy workflow: its supplied handler passes constraints to generation, but does not call the same authoritative recipe-eligibility and screening functions.

Do not use this endpoint as a substitute for allergy-screened recipe delivery. Its outputs are AI estimates, not individually validated dietary or allergy advice.

## 8. USDA FoodData Central integration

The food reference integration separates nutritional evidence from allergy screening.

### 8.1. Reference lookup

The supplied `services/usda_fdc.py` and `services/food_reference_lookup.py` modules implement optional ingredient-level enrichment for generated recipes. Depending on configuration, lookup can consult a locally imported dataset, cached reference records and bounded FoodData Central API requests.

The supplied local lookup queries active Foundation and SR Legacy records; it does not use all three imported datasets for exact matching. Reference matching requires an interpretable ingredient quantity in grams, a usable food record and required nutrient fields. Ambiguous, incomplete or unmatched ingredients do not produce falsely complete nutrient totals.

### 8.2. Calculation and source labelling

For each matched ingredient, the reference nutrient quantity is estimated by multiplying the per-100 g value by ingredient grams divided by 100. If all ingredients are matched, the total is divided by the number of servings.

The returned `nutrition_reference` metadata records match coverage, FDC identifiers, descriptions, data types, energy nutrient IDs and the displayed source. Its possible coverage states are `complete`, `partial` and `unavailable`.

- By default the displayed nutrition remains the original AI estimate.
- If `USDA_FDC_APPLY_ESTIMATES=true`, complete eligible matches may replace the displayed values with the reference-derived estimate; the original AI values are retained in provenance.
- Partial totals are never silently mixed with the AI totals to claim a complete reference-based result.
- Recipe reference enrichment does not assess allergens, preparation-related nutrient retention, or actual cross-contact.
- The optional reference path can degrade without preventing otherwise permitted general recipe suggestions.

Photographic estimates and their recovery remain AI-derived in the supplied photo-analysis pipeline. The optional USDA recipe enrichment is not evidence that an individual photographed meal has been matched to a USDA record.

### 8.3. Shared reference data

The User Service documentation describes the imported Foundation, SR Legacy and Survey releases and the separate regulatory allergen registry. The reported December 28 database import contained 13,649 food reference records across three active releases. That is shared reference-data coverage, not a count of verified recipes or the number of photographs the Image Service can recognise.

Source: [USDA FoodData Central](https://fdc.nal.usda.gov/). See the [User Service documentation](user_service.README.md) for release management, allergen registry ownership and recommendation policy.

## 9. Caching and performance

| State | Cache design |
| --- | --- |
| Food analysis | Image-content hash, versioned analysis key and locale; comprehensive mode includes clarification parameters |
| Ingredient detection | Image-content hash under an ingredient-analysis namespace |
| Q&A | Per-session Redis record with authenticated owner, baseline, answers and completion state |
| Subscription | Per-user entitlement cache with short freshness and bounded stale-data policy |
| Non-food strikes | Per-user counter over a configured interval |
| USDA reference lookup | Cached usable reference results, optional local lookup and budgeted external calls |

Analysis-result caching and user-specific state have different lifecycles. Shared image-derived data must not carry another user's session or diary information. The entitlement gate occurs before cached analysis is served. The supplied entitlement implementation includes a fail-open availability policy during dependency outages; this is a deliberate trade-off rather than a guarantee of fail-closed enforcement. Review the outage policy and test its cost and entitlement implications before describing enforcement as unconditional.

The default analysis cache TTL is 3,600 seconds. The Q&A TTL is separately configurable. The service avoids caching certain missing/zero-confidence results and recreates clarification sessions where necessary.

The time-aware Meals-tab cache is owned by the User Service. Navigation between tabs should not be described as a feature of the Image Service's image-hash cache.

Additional performance controls include image resizing, pooled HTTP requests, selected bounded retries and configurable upstream latency budgets. These mechanisms reduce unnecessary work; no latency percentile or cost-saving percentage is claimed without measurement.

## 10. API reference

The paths below are registered by the Image Service Flask application. Through the system gateway they use the `/image-service` prefix. The table describes route decorators in the supplied source; it does not imply that every protected route has identical entitlement rules.

| Method | Service path | Purpose | Access |
| --- | --- | --- | --- |
| POST | `/analyze-food` | Analyse uploaded food image, optionally start Q&A or save completed analysis | JWT + subscription |
| POST | `/submit-qa` | Submit clarification answers to an existing session | JWT, session ownership |
| POST | `/analyze-ingredients` | Recognise ingredients in a photo | JWT + subscription |
| POST | `/generate-recipes` | Ingredient-based recipe search, SSE response | JWT + subscription + eligibility policy |
| POST | `/macro-suggestions` | Generate macro-aware suggestions | JWT + subscription |
| POST | `/analysis/corrections` | Initialise feedback and generate correction options | JWT |
| POST | `/analysis/corrections/submit` | Forward feedback correction | JWT |
| POST | `/get-corrections` | Legacy correction option generation | JWT |
| POST | `/submit-correction` | Legacy correction submission | JWT |
| GET | `/health` | Liveness and dependency diagnostics | Operational probe |
| GET | `/readiness` | Readiness assessment | Operational probe |
| GET | `/metrics` (default) | Configurable operational metrics endpoint | Deployment-configured protection |

### 10.1. Analyse a food image

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F "image=@meal.jpg" \
  -F "enableQA=true" \
  -F "questionBudget=4" \
  -F "confidenceThreshold=0.7" \
  "${IMAGE_SERVICE_URL}/analyze-food"
```

The following illustrates a completed response with unavailable nutrient information; it is not an observed model result.

```json
{
  "analysis": {
    "name": "Example meal",
    "foodName": "Example meal",
    "servingSize": null,
    "ingredients": [],
    "calories": null,
    "protein": null,
    "carbs": null,
    "fat": null,
    "confidence": 0.4,
    "confidenceScore": 0.4,
    "nutritionStatus": "unavailable",
    "nutritionSource": null
  },
  "source": "api",
  "requiresQA": false,
  "sessionId": "example-session",
  "questions": null,
  "qaMode": null,
  "questionBudget": null
}
```

### 10.2. Submit clarification responses

```json
{
  "sessionId": "session-id-from-analysis",
  "responses": [
    {
      "questionId": "question-id-from-analysis",
      "selectedOptions": ["actual-option-value-from-analysis"]
    }
  ],
  "skipRemaining": false
}
```

Send this body to `POST /submit-qa` with a bearer token. Replace the illustrative IDs and option with actual response values. A skip-only request can use an empty responses array and `skipRemaining: true`.

The response contains `finalAnalysis`, `success`, `message` and a compatibility `improvements` field.

### 10.3. Discover ingredients

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -F "image=@ingredients.jpg" \
  "${IMAGE_SERVICE_URL}/analyze-ingredients"
```

### 10.4. Stream recipes

```bash
curl -N -X POST \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -H "X-NG-Recipe-Screening: v1" \
  -d '{"ingredients":["rice","chicken"],"dietary_restrictions":[]}' \
  "${IMAGE_SERVICE_URL}/generate-recipes"
```

The supplied ingredients are an illustrative request, not an allergy recommendation. Stored preferences and current eligibility determine the actual delivery mode. The streaming response is not an array wrapped in a single JSON document.

### 10.5. Macro suggestions and correction input

Macro suggestions accept a `macroBudget` object with `caloriesRemaining`, `proteinRemaining_g`, `carbsRemaining_g` and `fatRemaining_g`. Optional fields include `safetyBuffer`, `dietaryConstraints` and `availableIngredients`. These are request field definitions, not prescribed nutritional targets.

For the current correction submission route:

```json
{
  "feedbackId": "feedback-id-from-correction-options",
  "correctionType": "freetext",
  "freeText": "The dish was identified incorrectly."
}
```

Use `correctionType: option` with the actual `selectedOption` when selecting a returned option.

## 11. Configuration and deployment

### 11.1. Runtime configuration

| Variable | Purpose / supplied default |
| --- | --- |
| Inference credential | Required provider credential; secret (see private deployment configuration) |
| Inference model identifier | Configurable model selection; exact identifier omitted from public documentation |
| `JWT_SECRET` | JWT verification secret; configure a strong deployment-specific value |
| `INTERNAL_SERVICE_SECRET` | Authenticated internal service communication; secret |
| `REDIS_URL` | Redis connection URL; secret when credentials included |
| `USER_SERVICE_URL` | Reachable private User Service URL |
| `SUBSCRIPTION_SERVICE_URL` | Reachable private Subscription Service URL |
| `CACHE_TTL_SECONDS` | Image analysis cache TTL; 3600 |
| `SESSION_TTL` | Q&A session TTL; 1800 |
| `CONC_THRESHOLD` | Clarification confidence threshold; 0.7 |
| `MAX_QUESTIONS` | Default question budget; 4 |
| `MAX_UPLOAD_BYTES` | Maximum upload bytes; 12582912 |
| `MAX_IMAGE_PIXELS` | Maximum image pixel count; 50000000 |
| `SUBSCRIPTION_CACHE_TTL` | Entitlement cache freshness; 90 seconds |
| `SUBSCRIPTION_STALE_TTL` | Stale entitlement window; 86400 seconds |
| Inference API timeout | Configured timeout; 40 seconds in supplied source |
| Inference connection and read timeouts | Upstream HTTP timeout controls |
| `IMAGE_LATENCY_BUDGET_MS` | Image processing latency budget; 45000 |
| `RECIPES_LATENCY_BUDGET_MS` | Recipe generation latency budget; 45000 |
| `SERVICE_HTTP_POOL_CONNECTIONS`, `SERVICE_HTTP_POOL_MAXSIZE` | HTTP connection pool sizing |
| `NON_FOOD_STRIKE_LIMIT`, `NON_FOOD_STRIKE_WINDOW` | Non-food strike policy; 5 and 3600 seconds |
| `METRICS_ENABLED`, `METRICS_PATH`, `METRICS_AUTH_TOKEN` | Metrics enablement, route and access configuration |

Provider-specific environment variable names and model identifiers are intentionally omitted from this public guide. These descriptions are configuration categories, not replacement environment variables; consult the private source and deployment settings for exact names.

### 11.2. Optional USDA reference configuration

| Variable | Purpose |
| --- | --- |
| `USDA_FDC_ENABLED` | Enable optional enrichment; false by default |
| `USDA_FDC_API_KEY` | FoodData Central credential |
| `USDA_FDC_REDIS_URL` | Optional dedicated Redis URL; otherwise use `REDIS_URL` |
| `USDA_FDC_LOCAL_DATABASE_URL` | Optional private connection to the imported food reference data |
| `USDA_FDC_MAPPING_FILE` | Optional explicit ingredient-to-record mappings |
| `USDA_FDC_HOURLY_BUDGET` | Configured upstream request budget; default 600 |
| `USDA_FDC_APPLY_ESTIMATES` | Opt in to displaying estimates from complete ingredient matches; false by default |

`AI_SCREENED_RECIPE_DELIVERY_ENABLED` belongs to the User Service policy configuration. Do not treat it as an independent Image Service switch. Both services and compatible mobile clients must agree on the screened contract.

### 11.3. Local development

From the Image Service directory in the existing repository:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Configure secrets through the local environment or supported secret-loading mechanism, and start reachable Redis, User Service and Subscription Service instances. Include the repository's shared modules, error catalogue and reference modules in the deployment build context.

For development only:

```bash
python app.py
```

The direct Flask launch binds on port 8083. Use the repository's existing Docker/Gunicorn startup configuration for deployed environments rather than the development server.

### 11.4. Railway deployment

- Keep the Image Service as its own web-service process.
- Use Railway private networking and the correct environment-specific references for backend dependencies.
- Ensure required shared modules and service files are present in the container image.
- Configure secrets without committing credentials or connection strings to the repository.
- Align gateway and upstream timeouts with image processing and SSE behaviour.
- Verify readiness and an authenticated test request after deploying.
- Keep catalogue imports and scheduled ingestion in their intended worker/service, not in the Image Service request handler.

Example operational checks:

```bash
curl -fsS "${IMAGE_SERVICE_URL}/health"
curl -fsS "${IMAGE_SERVICE_URL}/readiness"
```

## 12. Security and privacy

- Verify user JWTs before protected operations and scope user-specific actions to the authenticated identity.
- Enforce entitlement before returning primary AI-powered analysis or generation, including cache hits.
- Validate file content, dimensions and size before sending images to the model.
- Treat model-generated strings and structured responses as untrusted input; validate the expected shape.
- Use authenticated private service-to-service communication and protect secret material.
- Keep the allergy decision authoritative in the User Service, with no silent transition from a rejected screened request to general generation.
- Do not store user-specific Q&A or feedback state in an unscoped image-result cache.
- Use private, no-store streaming responses for personalised recipe content.
- Minimise logged information: use contextual events, request IDs, error codes and timings rather than images, tokens, credentials or detailed allergy records.

Uploaded images are sent to an external AI provider for analysis. Privacy documentation should describe that processing, relevant storage and retention practices based on actual deployed configuration. Redis TTLs are not equivalent to a complete deletion or retention policy across all infrastructure.

This architecture describes engineering controls, not a completed penetration test, medical certification or legal compliance determination.

## 13. Observability and troubleshooting

### 13.1. Probes and diagnostics

| Endpoint | Behaviour |
| --- | --- |
| `/health` | Redis connectivity and JSON round-trip, inference credential presence, optional User Service health diagnostic; returns HTTP 200 with a healthy/unhealthy payload |
| `/readiness` | Checks Redis, configured inference credentials and User Service health response; returns 200 when ready or 503 when dependencies fail |
| `/metrics` | Operational telemetry when enabled and configured |

A successful liveness response is not proof that all upstream dependencies are ready. Neither probe performs a real inference recognition request. Use an authenticated integration smoke test to verify end-to-end functionality.

Structured logs and errors support request correlation across the gateway and participating services. Capture the request ID and examine corresponding upstream dependency events rather than relying solely on a mobile error message.

### 13.2. Common failure categories

| Symptom / code | Investigation |
| --- | --- |
| `IMAGE_UPLOAD_MISSING`, `IMAGE_UPLOAD_INVALID` | Verify multipart field and actual image content |
| `IMAGE_UPLOAD_TOO_LARGE`, `IMAGE_DIMENSIONS_TOO_LARGE` | Compare image size/dimensions with configured limits |
| `IMAGE_SUBSCRIPTION_REQUIRED` | Check authenticated entitlement in the Subscription Service |
| `IMAGE_NUTRITION_UNAVAILABLE` | Preserve unknown values and let the user review or reanalyse |
| `IMAGE_QA_STORAGE_UNAVAILABLE` | Inspect Redis connectivity and session persistence |
| `IMAGE_QA_SESSION_MISSING` | Check expiry and ownership; start a new analysis if needed |
| `IMAGE_QA_ALREADY_ANSWERED`, `IMAGE_QA_CONCURRENT` | Avoid duplicate submissions; reconcile the current session state |
| `IMAGE_MEAL_SAVE_UNCONFIRMED` | Check User Service persistence before retrying to avoid duplicate entries |
| `IMAGE_CORRECTION_UNCONFIRMED` | Check downstream feedback/correction result using request correlation |
| `USER_RECIPE_CATALOG_EMPTY` | Reviewed delivery lacks a populated release; inspect mode and catalogue separately from USDA food records |
| `USER_RECIPE_SCREENED_NO_MATCH` | No eligible screened result; examine generation and screening diagnostics without reducing safeguards |
| `USER_SUGGESTIONS_UNAVAILABLE` | Investigate the fresh eligibility response and service configuration |
| Stream stalls or ends early | Inspect gateway buffering, connection lifecycle and stream error events |

## 14. Verification and regression testing

The following acceptance checks are recommended before a production release. They are a verification plan, not a report of newly executed tests.

| Area | Expected result |
| --- | --- |
| Authentication and entitlement | Unauthenticated requests fail; known unentitled callers cannot receive primary AI-paid output; outage behaviour is tested separately |
| Upload validation | Invalid file, empty upload, oversized image and unsupported format return distinct errors |
| Food recognition | Representative single- and multi-component food images return compatible analysis fields |
| Visible counting | Compare predicted counts with independently labelled images of distinct and overlapping pieces, including bagels, bacon rashers, fruit and mixed plates |
| Serving-basis verification | Compare stated count/mass with full-serving nutrients; include the 360 g banana discrepancy as a regression case |
| Nutrition recovery | Valid initial estimates survive; incomplete estimates recover or become unavailable |
| Q&A | New session ownership, valid/invalid answers, duplicate answers, skip, expiry and concurrent submissions behave correctly |
| Deterministic computation | Repeated refinement does not compound portion adjustments or add speculative cooking fats |
| Persistence | Optional save succeeds only with confirmed downstream storage; failed saves produce appropriate warnings |
| Feedback | Feedback ID and correction options can be returned, correction submission reaches the User Service |
| Cache | Repeated eligible requests reuse valid analysis; a new user's clarification session remains isolated |
| Recipe policy | General, screened and reviewed modes maintain distinct delivery and provenance semantics |
| Screened search | No match, unsupported mode, upstream failure or changed policy does not fall back to an unfiltered stream |
| USDA enrichment | Complete, partial, unavailable and ambiguous matches remain distinguishable |
| SSE | Recipe events, terminal event, error event and interrupted connection are handled correctly |
| Mobile parity | Android and iOS display unknown nutrients, correction states and screened recipe limitations consistently |
| Monitoring | Readiness, logs and metrics reflect dependency failures and request outcomes |

Use synthetic fixtures for automated tests and consented, independently assessed examples for recognition evaluation. Include culturally diverse meals, composite dishes, different lighting, portion presentations and relevant language cases. Track exact-count agreement, food-type recognition, portion-mass estimation error, nutrient estimation error and question usefulness separately. Do not report a model confidence score as an empirical accuracy percentage.

## 15. Engineering evolution

| Earlier issue or limitation | Documented change |
| --- | --- |
| Text retry overwrote usable vision estimates | Conditional recovery protects complete initial estimates |
| Missing values could become misleading zeros | Explicit nutrition availability and nullable compatibility fields |
| Repeated clarification could compound adjustments | Baseline-based deterministic recomputation and atomic updates |
| Speculative fat changes | Quantitative correction limited to established baseline quantities |
| Duplicated ingredient detection work | Single detection call on cache miss |
| Mismatched ingredient cache keys | Consistent read/write key and usable cache-hit response |
| Streaming response headers set too late | Headers applied before return; terminal/error events defined |
| Duplicate correction route registrations | One registered handler per path; legacy helper not represented as an active API |
| Recipe-generation access inconsistencies | Protected generation route and fresh authoritative eligibility decision |
| Generic recipe path could diverge from allergy policy | Delegated screened/reviewed search and result-mode checks |
| AI-only recipe nutrition | Optional USDA reference enrichment with coverage and provenance |
| Opaque failure handling | Structured error categories and request-correlated diagnostics |

The December integration work reported successful screened meal recommendations and time-aware caching in the shared Meals experience. Those reports primarily establish User Service/mobile progress and are not evidence of independently measured Image Service recognition accuracy.

## 16. Known limitations and roadmap

| Current limitation | Proposed direction |
| --- | --- |
| Visible counts are predictions; image-derived weight is uncertain | Evaluate manually labelled counts and measured edible portions separately |
| Nutrient completeness does not guarantee full-serving scaling | Reconcile serving basis and validate against independent food reference and measured-portion examples |
| Hidden ingredients and cross-contact cannot be verified from images | Preserve explicit unverified status, use independently sourced evidence and improve review workflows |
| Automatic-save meal type is fixed to lunch in the supplied helper | Derive meal type from the approved user-selected or time-aware context and expose confirmed entry identity |
| General macro suggestions use AI-provided constraints rather than the screened policy | Align allergy-sensitive uses with the authoritative User Service contract |
| Confidence is not a measured accuracy percentage | Build an independently labelled evaluation dataset and calibrate confidence |
| Some cultural food terms are absent from reference datasets or ambiguous | Expand curated mappings and representative evaluation across cuisines |
| USDA recipe totals depend on ingredient matching and assumptions | Improve mapping quality and distinguish ingredient-weight estimates from measured prepared-food values |
| Feedback capture does not train a model automatically | Build controlled feedback evaluation and versioned model/prompt improvement |
| Ingredient cache key does not include locale in the supplied handler | Evaluate localisation-aware cache versioning before changing compatibility |
| Health only checks configured inference credentials | Add separate bounded synthetic provider checks and alerting |
| Entitlement dependency outage policy permits fail-open behaviour | Review the availability versus entitlement enforcement trade-off |
| Entitlement and correction routes have different guard patterns | Review entitlement, rate limiting and abuse controls across every generation surface |

The long-term objective is a culturally inclusive, transparent and increasingly useful food recognition experience across Android and iOS. Improvements should be demonstrated through regression testing and measured evaluation rather than unsupported claims of precision.

---

*Original documentation created: 4 July 2025.*

*Documentation updated: 30 December 2026.*
