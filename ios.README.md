# NourishGenie for iOS

[Project overview](README.md) · [Android](android.README.md) · [User service](user_service.README.md)

NourishGenie for iOS is the native SwiftUI client of the platform. It shares backend services and product capabilities with Android while using native navigation, observable state and platform integrations.

## Technology and architecture

| Technology | Responsibility |
| --- | --- |
| Swift | Application language |
| SwiftUI | Native views and interaction |
| Observable state and view models | Screen state, loading and user actions |
| Swift concurrency | Asynchronous workflows |
| URLSession-based API client | Backend requests, decoding and error handling |
| Feature caches | Time-aware recommendation reuse |
| StoreKit 2 | Native purchase and transaction handling |
| Apple and Google identity flows | Supported identity integrations |
| UserNotifications | Notification permission and delivery-related workflows |

The supplied source includes the following application components. Names are representative of the source files; they are not a complete Xcode directory tree.

| Component | Responsibility |
| --- | --- |
| `NourishGenieApp` and `AppState` | Application entry point, shared state and lifecycle |
| `MainTabView` | Top-level tab navigation and capture entry point |
| `DashboardView` and `DashboardViewModel` | Daily nutrition and food diary |
| `MealsView`, `MealsViewModel`, `FoodSuggestionsCache` | Meal discovery and contextual cached suggestions |
| `AnalyticsView`, `AnalyticsViewModel` | Nutrition trends and reporting |
| `BadgesView`, `BadgesViewModel` | Achievement and engagement features |
| `ProfileView` and settings views | Account and preferences |
| `APIClient` and feature extensions | Shared transport and service-specific API operations |
| `StoreKitManager`, `SubscriptionManager` | Purchase and entitlement-related state |

```mermaid
flowchart LR
    UI["SwiftUI views"]
    STATE["App state / ViewModels"]
    CLIENT["Shared APIClient"]
    CACHE["Meal / feature caches"]
    GW["Shared API gateway"]
    UI --> STATE --> CLIENT --> GW
    STATE <--> CACHE
```

## Product experience

The application provides onboarding, a nutrition dashboard, photo-assisted food workflows, personalised Discover Meals, analytics, achievements and profile management. The main tab interface connects dashboard, meals, capture, analytics and badges.

### Meal discovery

The client uses server-issued recommendation eligibility and screening information. It selects the local meal period and requests the corresponding suggestions only when they are needed.

- Successful suggestions are cached while the meal context remains valid.
- Repeated navigation to the meal tab should not regenerate an existing batch.
- Changes to relevant preferences, policy context or meal period require revalidation.
- A shared screening notice communicates the limitations of AI-generated ideas without repeating the same lengthy explanation on every meal card.
- Nutrition values distinguish reference-based information from AI estimates when the corresponding provenance is supplied.

The app supports culturally relevant meal suggestions from the shared backend. Screening rejects detected conflicts and ambiguous candidates; it does not imply that the food is verified allergen-free.

### Allergy preferences

The iOS interface includes access to food allergy preferences from Discover Meals and the user's profile. It retrieves the backend reference catalogue and the user's saved preferences, rather than treating the list as a fixed client-only data structure. Edits trigger invalidation or revalidation of affected meal results.

The reference catalogue is a starting point; users may have allergies outside listed categories. The actual ingredients, labels and preparation must still be checked.

### Logging a suggested meal

Selecting a meal sends the entry through the user-service food-logging flow. After confirmed success, the selected card is removed from the current displayed suggestions, and the dashboard can reflect the logged entry. Remaining suggestions stay available without forcing regeneration of the batch. An error or uncertain result should be reconciled against the diary, rather than generating duplicate entries.

### Nutrition and engagement

The dashboard provides daily nutrition summaries and food entries. Analytics uses backend period-based reports; badges, streaks, goals and weekly challenges use the backend achievement-related data. The iOS views present these capabilities through native SwiftUI components.

## Account, networking and billing

A shared API client centralises authenticated requests, structured error decoding and access-token renewal. Account-specific operations and meal caches must remain isolated across logout and account changes.

StoreKit 2 provides native purchase-related functionality, while subscription state is handled through the shared subscription experience. Store product identifiers, signing, entitlement verification and environment settings must match the actual project and provider configuration.

## Configuration and build

Use the actual Xcode project or workspace on macOS, with the deployment target and Swift toolchain specified by that project.

1. Open the application project in Xcode and resolve its dependencies.
2. Configure the authorised API endpoint, bundle identifier, signing team, identity providers and capabilities.
3. Ensure the required StoreKit and notification settings match the selected development or release environment.
4. Build the application and run it on a simulator and a physical device as appropriate.
5. Run any existing test targets and verify the production configuration before archiving.

No iOS bundle identifier, deployment target or store link is asserted here because the current Xcode build settings and store metadata were not supplied with the documentation files.

## Verification checklist

- Onboarding, sign-in, token refresh, logout and account isolation.
- Camera permission, image submission, estimation source and confirmed diary write.
- Food allergy preferences from Meals and Profile; custom declarations and cache invalidation.
- Meal-period caching, repeat tab navigation and timezone changes.
- Distinct no-match and unavailable responses; preserve the screening notice.
- Selecting one meal removes only that card and updates the dashboard after success.
- Analytics periods, achievements and appropriate loading/error states.
- Dynamic Type, VoiceOver, dark mode and supported translations.
- StoreKit transaction handling, restore behaviour and backend subscription status using suitable test accounts.

## Scope and limitations

This guide documents the supplied iOS implementation and December 2026 integration work. It does not establish the current App Store publication state, device coverage or clinical accuracy. Confirm release identifiers, test results and any public installation links before publishing them as claims.

*Documentation baseline: 30 December 2026.*
