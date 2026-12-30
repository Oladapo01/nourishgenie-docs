# NourishGenie for Android

[Project overview](README.md) · [iOS](ios.README.md) · [User service](user_service.README.md)

NourishGenie for Android is the native Kotlin client of the nutrition and wellness platform. It combines a Compose-based interface with the shared NourishGenie backend for food tracking, culturally aware meal discovery, analytics and achievements.

## Technology and architecture

| Technology | Responsibility |
| --- | --- |
| Kotlin, Jetpack Compose, Material 3 | Native interface and interaction |
| Navigation Compose | Screen navigation and application flows |
| ViewModels, Coroutines and StateFlow | UI state and asynchronous actions |
| Hilt | Dependency injection |
| Retrofit, OkHttp and Gson | HTTP requests and response decoding |
| Room and DataStore | Local persistence and preferences |
| Android Credential Manager | Platform identity integration |
| Firebase dependencies | Platform service integrations |
| Android Billing and Stripe SDK dependencies | Purchase integration building blocks |

The supplied Android Gradle configuration identifies the application as `uk.co.nourishgenie.app`, with a minimum SDK of 24. The source namespace in that configuration is `com.example.foodtracker`. Obtain the current SDK targets, Gradle plugin versions, version code and release dependencies from the actual project rather than copying historical values into documentation.

```mermaid
flowchart LR
    UI["Compose screens"]
    VM["ViewModels / StateFlow"]
    REPO["Repositories"]
    API["Retrofit / OkHttp"]
    LOCAL["Local cache / persistence"]
    GW["Shared API gateway"]
    UI --> VM --> REPO --> API --> GW
    REPO <--> LOCAL
```

### Application surfaces

| Surface | Role |
| --- | --- |
| Dashboard | Daily intake, food diary and nutrition targets |
| Discover Meals | Current meal-period suggestions, search and ingredient-based discovery |
| Capture | Camera-assisted food and ingredient workflows |
| Analytics | Period-based trends, nutrient summaries and detailed reports |
| Achievements | Badges, streaks, goals and challenges |
| Profile and settings | User information, account management, preferences and subscription |

The app uses navigation, ViewModel state and repository boundaries to separate rendering from network and persistence operations.

## Meal discovery

The Android recommendation flow uses the same eligibility and screening contract as iOS.

1. Resolve the current user and meal-period context.
2. Retrieve the server's recipe eligibility status and screening capability.
3. Reuse a valid local suggestion batch, or request the backend when necessary.
4. Show the returned suggestions with their nutrition provenance and screening status.
5. Revalidate the batch when allergy preferences or other relevant eligibility context changes.

The backend can return fewer suggestions than requested or a no-match result; the client does not substitute unfiltered recipes. A concise shared notice explains the limits of preliminary screening. User-specific allergy preferences can be edited through the supported allergy-preferences UI.

The recommendation engine considers cuisine and time of day; it is not a generic list of dishes and does not establish that food is allergen-free.

### Logging a suggested meal

A successful selection saves a food entry, removes the selected suggestion from the displayed batch and returns the user to the dashboard. Other suggestions remain available during the same active batch. A failed or unconfirmed write does not automatically remove the card or trigger another write. The diary is the authoritative record.

The supplied Android implementation tracks selected IDs in session memory. A process restart can restore a backend-cached batch without the previous session's local removals; persistent consumed-ID reconciliation is a future improvement.

## Interface and refresh behaviour

The shared Sage pull-to-refresh component is used by Analytics and Achievements:

- Content follows the vertical gesture while navigation remains fixed.
- A partial pull below the threshold settles without a refresh request.
- An accepted gesture reveals a progress indicator and starts one refresh.
- The indicator remains visible while loading, then retracts.
- Existing analytics content can remain visible during a same-period refresh.
- The accessible refresh action is retained without a redundant on-screen refresh button.

The component uses Material 3 pull-to-refresh state and the screen's existing ViewModel loading state rather than creating a second data-fetching architecture.

## Configuration and build

Use the complete Android source project in Android Studio, including its Gradle wrapper and version catalogue.

1. Install the SDKs and Java toolchain required by the current Gradle configuration.
2. Supply the authorised environment configuration (API base URL, identity configuration, Firebase configuration where required and payment configuration) for the chosen build.
3. Store signing credentials and private configuration outside version control.
4. Gradle-sync, then build and test the intended variant.

From the Android project root, the standard Gradle tasks are:

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

Release signing, store configuration and provider credentials are environment-specific. Review release configuration, including billing mode and R8 rules, before distribution. The documentation repository itself does not contain an Android build.

## Verification checklist

- Authentication and expired-token renewal; logout and account switching.
- Allergy preferences, recognised aliases, ambiguous ingredients and no-match responses.
- Repeated tab navigation within the same meal period without unnecessary generation.
- Meal-period and timezone changes; invalidate cached results when preferences change.
- Confirmed meal selection, dashboard persistence and failed or uncertain writes.
- Analytics and achievements pull-to-refresh threshold, animation and single-flight behaviour.
- Dark mode, large fonts, TalkBack, localisation and release-build response decoding.
- Native purchase and subscription access using the appropriate test environment.

## Scope and limitations

This guide reflects the supplied Android source and December 2026 integration work. It does not assert that a specific store build has been approved, published or tested across all supported devices. The native app shares a recommendation policy with the backend; preliminary screening is not food safety certification.

*Documentation baseline: 30 December 2026.*
