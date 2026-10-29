# Table of contents
- [Implemented Features](#implemented-features)
- [Business Questions](#business-questions)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi---threading-strategies)
- [Caching Strategies](#caching-strategies)
- [Sprint 2 Corrections](#sprint-2-corrections)

# Implemented Features

## Jeronimo Vasquez — Kotlin / Backend contributions

CampusEats is an Android application for exploring food options around campus. My work spans the Kotlin client and the FastAPI backend. This includes the section-usage Business Question, analytics instrumentation, the migration to a shared PostgreSQL database, data-driven restaurants and configuration, authentication and API integration, and contributions to the sensor, smart-feature and context-aware functionalities. For Sprint 3, I also worked on the client's persistence, caching, concurrency and eventual-connectivity strategies.

The current intended architecture separates presentation, application services and data persistence:

**[IMAGE HERE — Overall architecture: Kotlin / Jetpack Compose → repositories and HTTP client → HTTPS FastAPI on Railway → PostgreSQL on Supabase; Room as a local database; outbox for pending requests.]**

### Features and implementation evidence

| Functionality | My contribution | Main implementation evidence |
|---|---|---|
| Android views | Restaurant details, filters, crowding UI, onboarding survey, write/read reviews and login | `ui/DetailView.kt`, `ui/FilterSheet.kt`, `ui/CrowdingModal.kt`, `ui/CrowdingBadge.kt`, `ui/SurveyView.kt`, `ui/WriteReviewView.kt`, `ui/ReviewsListView.kt`, `ui/LoginView.kt` (verify exact path in current tree) |
| Authentication | Registration, login, session restoration, logout, client validation and Bearer token requests | `AuthRepository`, `AuthViewModel`, `AuthValidation`, `SessionStore`, `LoginView`, `net/ApiClient.kt` |
| External backend service | API client and repositories for profile, saved restaurants, restaurants, catalog, reviews and occupancy | `AppServices.kt`, `net/ApiClient.kt`, `data/remote/*Repository.kt` |
| Sensor | Device location permission and GPS updates, distance to restaurants, lifecycle-aware location handling | `sensor/UserLocation.kt` |
| Smart feature | Restaurant recommendation scoring using preferences, ratings, occupancy, distance and time | `data/Recommender.kt` |
| Context-aware | Meal-related suggestions according to time; opening/closing status derived from schedules | `data/MealContext.kt`, `data/OpeningHours.kt` |
| Analytics | Nonblocking event collection, HTTP transport, section-usage tracking and backend analytics endpoints | Kotlin `analytics/`; Backend `app/routers/section_usage.py` |
| Shared database | Replaced local server-side SQLite with PostgreSQL; schema migrations, import and connection settings | Backend `app/database.py`, `alembic/versions/`, `scripts/import_sqlite.py` |
| Server-driven content | Restaurant/catalog information, menus, filters, survey options, reviews and occupancy from the API rather than hardcoded records | Backend `GET /restaurants`, `GET /catalog`; Kotlin repositories and UI consumers |
| Deployment integration | Public backend URL configured in Kotlin for Railway; production launch configured in Backend | `app/build.gradle.kts`, Backend `Dockerfile` and README |

**[IMAGE HERE — Screenshots from Kotlin: home, map with location, restaurant details, survey, filters, reviews, saved restaurants, login.]**

### Architecture rationale

The Kotlin client handles user interaction, device APIs and immediate presentation. The backend validates requests, applies authentication and business rules, and accesses PostgreSQL through SQLAlchemy and psycopg. Clients never receive database credentials. Room is a separate SQLite database on the Android device: it is not a replacement for Supabase, but a persistent local read copy plus an outbox used when connectivity is interrupted. Keeping the HTTP contract between mobile and server also allows server-side data to change without embedding restaurant records and configuration choices in the APK.

**[IMAGE HERE — Architecture/sequence diagram showing a user action in Compose, ViewModel/repository, HTTP request, FastAPI, PostgreSQL, and local Room fallback.]**


# Business Questions
## Business questions implemented on Sprint 2
- Juan Felipe Ochoa: On average, how many times does a user open the app during a typical academic week? - Type 1
- Alejandro Franco: How often do users check or inquire about a restaurant’s occupancy level before deciding to go? - Type 2
- Kevin Hernandez: Which filters (diet, budget, distance, available time) are most commonly used when searching for a place to eat? - Type 2
- Camilo Tellez: What percentage of users complete the food preferences survey during onboarding? - Type 2
- Jeronimo Vasquez: How often do users go back and edit their saved dietary preferences after their first use? - Type 3
- Sofía Alcalá: What categories of food or restaurants do users search for without getting any results (gaps in the listed offerings)? - Type 3

## Business questions implemented on Sprint 3

### Jeronimo Vasquez

#### Which sections of the prototype (map, filters, details, favorites) receive the least interaction and could be redesigned or removed? — Sprint 3 BQ

**Question and purpose.** This BQ evaluates whether users actually interact with the four major sections of CampusEats and identifies sections requiring further UX investigation. It is a usage and engagement comparison, not a direct instruction to delete a low-use feature. A section may have few visits but be valuable to the smaller group of users who need it.

**Responsibility.** I implemented the section-tracking mechanism in Kotlin and the corresponding event ingestion and analytics endpoints in FastAPI. The implementation uses the existing JWT authentication and shared PostgreSQL database. The BQ is distinct from my Sprint 2 question about editing dietary preferences. **BQ type: verify against the approved Sprint 1 BQ list before publishing; the current supporting documents do not consistently establish its formal type.**

**Instrumentation in Android.** The common `AppSection` catalog defines `map`, `filters`, `details` and `favorites`. `SectionAction` restricts the supported actions, while `SectionEvent` carries `event_id`, `visit_id`, section, event type, optional action and client timestamp. `MainActivity` calculates actual section visibility from navigation state (tabs and overlays), avoiding false visits caused by Compose recomposition. `SectionAnalyticsViewModel` passes events to `SectionAnalyticsTracker`; the tracker records one view when a section becomes active, associates subsequent interactions with the active visit, and sends batches through `HttpAnalyticsTransport` using a Bearer token. The tracker uses a bounded in-memory queue (up to 100), batches of up to 50 and up to three delivery attempts with increasing waits. The Sprint 3 eventual-connectivity extension subsequently added a persistent Room outbox for failed network sends.

| Section | View recorded when | Examples of interaction events |
|---|---|---|
| Map | User enters the Map tab | `marker_selected`, `restaurant_selected`, `filter_chip_changed` |
| Filters | User opens the filter panel | `filters_applied`, `filters_cleared` |
| Details | User enters restaurant details; related review screens are included in the same visit | `directions_opened`, `reviews_opened`, `review_write_opened` |
| Favorites | User enters the Saved tab | `favorite_added`, `favorite_removed`, `saved_item_selected` |

The tracker avoids counting an interaction without an active section visit. For `favorite_added` and `favorite_removed`, the action is confirmed by the server but can occur while the Details screen is visible. As a result, these events contribute to the count of favorites interactions but may not contribute to the favorites **interaction rate**, which requires a matching visit for that same section. This is an acknowledged measurement limitation.

**[IMAGE HERE — Screenshot of map markers, filter panel, restaurant details and saved tab, annotated with the events each interaction triggers.]**

**Analytics pipeline.**

1. A user enters a screen or performs a tracked action in Kotlin.
2. The tracker produces an event with a stable `event_id` and the current `visit_id`.
3. The client submits up to 50 events using `POST /analytics/sections/events`.
4. FastAPI authenticates the caller and derives `user_id` from the JWT, rather than trusting an arbitrary user identifier in the payload.
5. Pydantic validates valid section/action combinations, timestamps, bounded metadata and batch sizes.
6. SQLAlchemy persists the records to the PostgreSQL `section_events` table. `ON CONFLICT (event_id) DO NOTHING` prevents duplicate inserts when an identical event is delivered again.
7. An authorized administrator queries `GET /analytics/sections/usage` or `GET /analytics/sections/least-used` to evaluate the usage of the four sections.

**[IMAGE HERE — BQ analytics pipeline diagram with Android tracker, HTTP event batch, FastAPI validation, section_events and reporting endpoints.]**

**Database design.** The `section_events` table was introduced by Alembic migration `0003_section_events`. Its primary key is `event_id` (UUID). It also stores `event_type`, `section`, optional `action`, `visit_id` (UUID), `user_id` (foreign key), `client_timestamp`, `received_at` and optional JSON `extra`. Indexed access supports lookups by visit, user and `(section, event_type, client_timestamp)`.

**[IMAGE HERE — Database Inspector / Supabase table structure for section_events, with identifying values and secrets obscured.]**

**Metrics and interpretation.** The reporting endpoints calculate:

| Metric | Meaning | Calculation |
|---|---|---|
| Views / visits | How often the section was entered | Count of `section_view` events |
| Interactions | Number of actions within a section | Count of `section_interaction` events |
| Unique users | Breadth of use | Distinct `user_id` per section |
| Interactions per visit | Average activity volume | Interactions / visits |
| Interaction rate | Proportion of visits leading to at least one tracked action | Visits with a matching same-section interaction and `visit_id` / total visits |
| View share | Relative exposure | Section views / views across four sections |
| Interaction share | Relative action volume | Section interactions / interactions across four sections |

The ratios return `null` rather than zero when no visits exist, because no rate can be estimated with a zero denominator. The `/least-used` endpoint returns rankings for views, interactions and interaction rate; it also identifies the least-visited and lowest-interaction-rate sections. For classification, at least **30 views per section** are required before a section can be considered statistically sufficient by the implementation's heuristic. Sections with insufficient observations are labeled `insufficient_data`. The classification compares section activity to averages among sections with enough data, using a factor of 0.5:

| Classification | Interpretation | Potential product follow-up |
|---|---|---|
| `low_use` | Low visitation and low interaction | Investigate relevance and discoverability; consider simplification or relocation |
| `niche_high_engagement` | Low visitation but high engagement when used | Improve discoverability rather than removing a valuable niche feature |
| `low_engagement` | Relatively high visitation but little action | Review UX and interaction affordances; consider redesign |
| `healthy` | No low-use signal under current rules | Monitor over time |
| `insufficient_data` | Not enough visits to support classification | Collect more observations before drawing conclusions |

**Example (illustrative, not observed production results).** If filters receive many visits but few tracked actions, the data could suggest a usability issue or that visitors inspect options but do not need to change them. If favorites has few visits but most of those visits lead to an interaction, it may be a specialized yet valuable feature. The recommendation must therefore be validated with qualitative UX investigation and not treated as a definitive feature-removal decision.

**Security.** Event submission requires authentication. Analytics reports require an administrator email listed in `ANALYTICS_ADMIN_EMAILS`; the project does not have a complete roles model. If that variable is absent, report requests are denied. Event validation rejects invalid action combinations, excessive metadata, excessively old timestamps (over seven days), timestamps far in the future (over five minutes), and oversized batches.

**Tests and status.** The original change introduced 10 Kotlin tracker tests and 18 backend section-usage tests, plus a local end-to-end test that checked acceptance, duplicate submissions, authorization errors and persisted data. The test events were synthetic and do not constitute evidence of real user behavior. Subsequent Kotlin test totals increased as other Sprint 3 blocks were added. Before publishing results, verify migration deployment, admin configuration, use in a physical device and enough real visits. Do not label a hypothetical screenshot as empirical data.

**[IMAGE HERE — Screenshot of /docs containing the three analytics endpoints.]**

**[IMAGE HERE — Screenshot of a real authorized /analytics/sections/least-used response (only after collection and verification). If only synthetic data is available, label it TEST DATA.]**

**Why it matters.** This BQ creates evidence for product decisions by joining navigation exposure with meaningful action signals. Its main technical contributions are stable event identity, visit-level grouping, asynchronous transmission, backend validation, duplicate protection, and an explicit minimum-data threshold that reduces overconfident conclusions.

### Sofia Alcalá
#### What places are saved as favorites but rarely viewed in detail again? - Type 3
To answer the Type 3 business question “What places are saved as favorites but rarely viewed in detail again?”, I implemented an analytics pipeline that connects the app to the FastAPI backend and combines two sources of data. The first is the list of saved restaurants: when a user taps the bookmark icon on a restaurant’s detail screen, the app now stores it in the backend (PUT /me/saved/{restaurant_id}) instead of keeping it only on the phone, so each saved place is recorded together with the user, taken from the session token, and the moment it was saved. The second is the detail views: every time a user opens a restaurant’s detail screen, the app sends an event to a new endpoint (POST /analytics/restaurant-view), which stores the user, the restaurant and a timestamp in the SQLite database. A third endpoint (GET /analytics/saved-rarely-viewed) crosses both tables: for every saved place, it counts how many times that same user opened its detail after saving it, and marks the save as “rarely viewed” when that number is at or below a threshold (by default, once or less). It then groups the results by restaurant and returns the places ordered from most to least forgotten, together with the overall percentage of saved places that are rarely revisited. The threshold can be adjusted with the max_views parameter, and the min_days_saved parameter excludes very recent saves, which naturally have not had time to be revisited yet. This answers the business question by showing which restaurants users save “just in case” but then ignore. For example, if many users save a place but almost none open it again, the team could remind users about it on the Home screen when it is open, or review whether its information in the app is useful enough. The results can also be exported as a CSV report (GET /analytics/saved-rarely-viewed/export), with one row per saved place and the number of times it was viewed afterwards.

An example of the response and how to read it:  

<img width="500" height="320" alt="image" src="https://github.com/user-attachments/assets/c4638d3c-4fef-4a87-aaee-99d4bcc1b1eb" />

Overall summary (top of the response):
- max_views: 1 is the rule used: a saved place counts as “rarely viewed” if its detail was opened once or less after saving it.
- min_days_saved: 0 means all saves are included, even the ones made today.
- saves_analyzed: 3 means there are 3 saved places in total, across all users.
- rarely_viewed: 2 means 2 of those 3 saved places were barely revisited.
- rarely_viewed_pct: 66.7 is the overall answer: 66.7 % of saved places end up forgotten.

Per restaurant (places), ordered from most to least forgotten:
- La Puerta (id 4) and Cosechas (id 3) were each saved by one user and never opened again after saving (avg_views_after_saving: 0), so 100 % of their saves are “rarely viewed”. These are the places users save and then forget.
- Starbucks (id 1) was saved by one user who opened it 3 more times afterwards, so 0 % of its saves are “rarely viewed”. This is a favorite that is actually used.

# Eventual Connectivity Strategies

## Kotlin — Jeronimo Vasquez

### Eventual connectivity strategy: persistent outbox and offline-first feedback

The Android app uses **Room as durable local storage** and a **persistent outbox** for requests that cannot reach the server. It distinguishes two needs: (1) previously downloaded information should remain readable without network access, and (2) user actions should not be silently lost during a disconnection. The implementation also uses `ConnectivityObserver`, backed by Android's `ConnectivityManager.NetworkCallback`, to expose network availability as a `StateFlow`.

| Scenario | App behavior |
|---|---|
| Offline with previously downloaded data | Displays restaurants, filters, details and other cached information; shows an offline banner |
| First launch offline without saved content | Shows a connection error view and **Try again** rather than an unexplained blank screen |
| Save or remove a favorite offline | Updates the local UI optimistically, writes the request to the outbox and syncs later |
| Submit an occupancy report offline | Reflects the action locally and queues the request |
| Submit a review offline | Queues the review and informs the user it will be published after reconnecting; pending review is not yet in the public list |
| Edit the profile offline | Saves the profile in Room with `pendingSync = true` |
| Send analytics events without connectivity | Failed submissions are persisted for later delivery |
| Network returns / app resumes | Flushes pending requests in creation order, then refreshes affected stale data |
| Close and reopen app | Pending requests survive because the queue is stored in Room |

**Implementation.** `data/outbox/Outbox.kt` defines request types, serializable HTTP method/path/body, records and store interfaces. `OutboxFlusher.kt` sends requests in insertion order and protects the operation with a `Mutex` so simultaneous reconnection and resume callbacks do not start duplicate flushes. `net/ConnectivityObserver.kt` reports connectivity, and `ui/OfflineBanner.kt` provides visible user feedback. The Room database moved from version 1 to version 2 with migration `Migration(1, 2)` to add the outbox table; it stores at most 1,000 entries.

| Outcome | Queue behavior |
|---|---|
| Success | Removes entry and proceeds |
| No network / timeout | Stops and preserves queue; does not treat connectivity loss as a bad payload |
| HTTP 401 | Preserves queue and stops because reauthentication may be necessary |
| Other HTTP 4xx except 408/429 | Drops the rejected entry to prevent permanently blocking later entries |
| HTTP 5xx, 408 or 429 | Stops and increments retry count; drops after five failed attempts |

`MainActivity` schedules flushing at startup, when a new queued action occurs and connectivity exists, after reconnection, on resume and before logout when online. The client delays remote favorites refresh until the outbox is empty so that older remote data does not overwrite an unsynchronized local favorite. A successful flush leads to refresh of the relevant saved restaurants, occupancy or review/rating information.

**[IMAGE HERE — Eventual connectivity sequence: offline user action → optimistic UI → Room outbox → reconnect → OutboxFlusher → FastAPI → Supabase → refresh.]**

**[IMAGE HERE — Android screenshots of "You're offline", pending-change banner and the updated UI after reconnection.]**

**Limitations.** The current solution does not run background transfers while the app is terminated because WorkManager was intentionally excluded. The server does not provide general idempotency keys for all queued writes; after a server-side success followed by an app crash, some operations could be resent. If the user logs out while offline, the local pending requests are cleared. A network callback indicating connectivity is not proof that the internet/backend can actually be reached. The implementation includes unit tests but must still be tested on a physical Android device, including Room's version 1→2 migration.


# Local Storage Strategies

## Kotlin — Jeronimo Vasquez

### Local storage strategy: Room and migration from SharedPreferences

Our local-storage layer uses **Room (SQLite on the Android device)** as a persistent database. PostgreSQL on Supabase remains the system's shared source of truth. Room allows the app to start from saved data, makes offline reads possible, and provides durable storage for subsequent caching and synchronization strategies. `LocalStore` is a facade over the Room DAOs, reducing direct database coupling in screens and repositories. The authenticated session is retained separately in `SessionStore` (SharedPreferences).

| Room table | Stored information | Purpose |
|---|---|---|
| `cache_documents` | JSON for restaurants/catalog and time of successful retrieval | Reuse network resources and track staleness |
| `reviews` | Downloaded reviews in display order | Offline review reading |
| `crowding_reports` | Occupancy reports | Last-known occupancy offline |
| `saved_restaurants` | User favorites | Persistence across restarts |
| `recent_searches` | Last five searches | Device-local convenience |
| `profile` | User preferences and `pendingSync` | Offline profile and safe synchronization |
| `outbox` | Pending HTTP requests, creation order and attempts | Durable eventual connectivity; added in Room version 2 |

Room DAOs expose `suspend` functions and writes of complete lists use transactions to avoid half-updated datasets. Restaurant and catalog documents are stored as JSON rather than fully normalized device tables so the app can reuse the parsers it already uses for server responses. Other data is represented in relational entities. `LegacyPreferencesMigration` imports previous SharedPreferences records once, then removes superseded values. Existing restaurant/catalog entries imported from legacy storage receive `fetchedAt = 0` so the subsequent caching layer treats them as expired.

**[IMAGE HERE — Room Database Inspector showing the local tables, including cache_documents, profile and outbox, with no personal data exposed.]**

**Example.** After an initial connected session, a user may reopen CampusEats in airplane mode and see previously saved restaurants, favorites and profile preferences. If the phone has never loaded any data and is offline, the app displays a retryable connection error instead of inventing or bundling live restaurant data.

**Testing and limitations.** The local storage implementation was unit-tested as part of the Kotlin suite; testing on a phone is required to verify app restart, offline access, logout isolation, one-time legacy migration and database version 1→2 migration. Local Room data is not encrypted, so it should not be described as encrypted-at-rest.

## Flutter
#### Saved and Search screens (Sofía Alcalá)
Before this sprint, my features depended entirely on the backend: if there was no internet, the Saved screen appeared empty, and the searches without results that should be counted for my BQ were simply lost. To fix this, I store data on the phone using three different tools, choosing each one according to the type of data it keeps: a relational database for the saved restaurants, a key-value preference for a single small value, and a key-value database for the events that could not be sent.

##### Strategy 1: sqflite (relational database) for saved restaurants

The class `LocalDb` creates a SQLite database inside the phone with a table called `saved_restaurants`, where `restaurant_id` is the primary key and `saved_at` stores when it was saved. When the app opens, `SavedService.load()` first reads this table and shows the saved restaurants immediately, even without internet, and then asks the backend for the updated list: if the backend answers, both the screen and the table are refreshed. When the user saves or removes a restaurant, the change is written to the table only after the backend accepts it, so the local copy never differs from the server. When replacing the whole list, the delete and the inserts run inside a transaction, so the table is never left half updated, and the table is cleared on logout so the next user does not see someone else's saved places.

I chose a relational database because saved restaurants are structured records that are inserted and deleted one by one.

An example would be:

The user saves Cosechas and Starbucks and later opens the app without internet:

- The app opens the local database and reads the `saved_restaurants` table.
- The Saved screen shows Cosechas and Starbucks right away.
- The app tries to ask the backend for the updated list, but there is no connection, so it keeps showing the local copy.
- When the app is opened again with internet, the backend answers, and the table is replaced with the updated list inside a single transaction.

##### Strategy 2: SharedPreferences for the last sync time

Every time the saved restaurants are successfully synchronized with the backend, `SavedService` stores the current date and time in SharedPreferences under the key `saved_last_synced_at`. The Saved screen reads this value and shows "Synced at hh:mm" under the number of saved places. Because the value is stored on the phone, it is still shown after closing the app and when there is no internet, so the user knows how up to date the list they are seeing is.
I chose SharedPreferences because it is a single small value and using a database for it would be unnecessary.

An example would be:

- The user opens Saved with internet, and it shows "Synced at 10:32".
- Later, the user opens the app without internet.
- The list comes from sqflite, and the text still says "Synced at 10:32", which tells the user that the list was last updated at that time.

##### Strategy 3: Hive (key-value database) for pending analytics events

The class `PendingEvents` opens a Hive box called `pending_events`. When sending an event of my BQs fails (a search without results, an occupancy check or a "Get directions" decision), instead of losing it, the app stores in the box the backend path, the data and the time it happened. When the app opens, `sendAll()` goes through the box in order and sends each event, deleting it only after the backend confirms it was received; if one fails, it stops and keeps the rest for the next attempt. A flag prevents sending the same events twice at the same time.

I chose Hive because each event is a simple map with no relations, and Hive stores maps directly without defining tables. Using one generic queue (path + data) also lets every BQ use the same mechanism.

An exmaple of this would be:

- The user searches for "ramen" without internet and presses Enter.
- The request to the backend fails, so `.catchError` stores the event in the Hive box.
- The user closes the app.
- The next time the app is opened with internet, `sendAll()` sends "ramen" to the backend and deletes it from the box.
- "ramen" now appears in the search gaps report.

# Multi-threading Strategies

## Kotlin — Jeronimo Vasquez

### Multithreading/concurrency strategy: structured Kotlin coroutines

We use Kotlin coroutines rather than manually managing raw threads. HTTP work runs in `withContext(Dispatchers.IO)` inside `HttpRemoteApi.request`; Room DAO functions are suspending and do not require synchronous UI-thread disk access. Compose and ViewModel scopes coordinate lifecycle-aware UI state updates, and cancellation is propagated rather than swallowed.

**Startup.** When cached data exists, the screen can render it immediately while remote requests happen in parallel. Independent startup work (profile synchronization, restaurant/rating refresh, catalog and favorites) runs concurrently in a `coroutineScope`. After restaurant IDs become available, reviews and occupancy refresh concurrently. This preserves dependencies without forcing all unrelated requests to complete sequentially.

**Bounded parallelism.** `ReviewRepository.revalidateAll(ids, force, parallelism = 4)` uses `async` with a `Semaphore(4)`. It requests only expired restaurant reviews, permits at most four concurrent requests and isolates a failed restaurant fetch so previous locally stored reviews remain usable. Compared with sequential retrieval, ten restaurant calls can run in about three batches rather than ten sequential waits, although actual wall time depends on the network and server.

**Coordination and cancellation.** The analytics tracker uses synchronization to protect its queue shared between UI callbacks and IO delivery. A refresh guard prevents overlapping `refreshStale()` executions when lifecycle callbacks occur close together. `AnalyticsViewModel` cancels its supervised IO scope in `onCleared`; propagation of `CancellationException` avoids continuing work after a screen is destroyed.

**[IMAGE HERE — Concurrency timeline showing independent requests in parallel and review requests limited to four simultaneous operations.]**

The initial concurrency and technical-fix stage reported 109 passing unit tests. Later stages brought the documented suite to 122 passing tests. These results demonstrate build/unit-test success, not measured speedup in production. For the final demo, verify network request overlap in Logcat or Railway logs, normal UI responsiveness and no duplicate refreshes.

## Flutter
### Search screen (Sofía Alcalá)
In Flutter, everything runs by default on a single thread (the main isolate) which also renders the user interface. If that thread is busy computing or waiting, the app freezes. In my search functionality, I separated two types of work: the CPU-intensive work, which is comparing the text against all the restaurants, I moved to another isolate and the waiting work, which is sending the search without results to the backend, I handled using Futures, async/await, and handlers, so that the main thread never blocks.

#### Strategy 1: Isolate in the search
When the user types in the Search field, _onQueryChanged waits 250 ms without any keystrokes (debounce) before performing a search, to avoid triggering a search for every letter. Then _runSearch calls _searchInIsolate, which uses Isolate.run to create a second thread with its own memory. That thread receives a copy of the restaurants and the text searched, executes filterRestaurants, and returns the matching results. Meanwhile, the main thread continues to render the screen. Upon receiving the result, the app discards the old searches (_searchId) and displays the most recent one. This way, the filtering—which consumes CPU resources—never locks up the interface, even as the catalog grows.  
Comparing text is CPU-intensive, which is why it needs an isolate, the calculation runs in parallel on another thread, while the main thread continues to handle the interface. 
##### Example
The user types “sushi” into the search bar, and a moment later, “Yamato Sushi Wok” appears. Meanwhile, the keyboard and screen never freeze.
Here’s what happens behind the scenes, step by step:
- The user types “s,” “u,” “s,” “h,” “i.”
- The app waits a quarter of a second after the user stops typing, so it doesn’t have to search after every letter.
- The app creates a second thread (the “isolate”) and passes it two things: the list of restaurants and the word “sushi.”
- That second thread checks restaurant by restaurant: Does the name contain “sushi”? What about the category? Any tags? And it compiles a list of the ones that match.
- Meanwhile, the main thread remains free: it can render the screen and receive more letters.
- The second thread finishes, returns the list to the main thread, and exits.
- The main thread displays the results on the screen.

#### Strategy 2: Future con handlers en las búsquedas sin resultados
When you press Enter without any results, _onSearchSubmitted calls logZeroResultSearch without `await`, so the request to the backend runs in the background and the screen remains responsive. Inside that function, `await http.post(...)` suspends the function while the request is in progress—with a 10-second timeout—without blocking the main thread. When it finishes, `.then` confirms that the data was saved, and `.catchError` handles errors (such as no internet connection or a server outage) without crashing the app. Since this involves a network wait rather than a computation, a `Future` is sufficient; an `isolate` would only add overhead.  
The user doesn't need to wait for the server to save the search to continue using the app. That's why we don't use `await`: the request runs in the background.
Since no one is waiting for it, we need handlers to respond when it finishes:
.then → the server saved it.
.catchError → it failed (no internet, server down, timeout), and it's handled without disrupting the screen.
##### Example
The user types “mexican,” presses Enter, and “No results” appears. The user can continue using the app normally right away. The user doesn’t see anything else, since the request to the server happens “behind the scenes.”
Here’s what happens behind the scenes, step by step:
- The user presses Enter after typing “mexican.”
- The app sees that there are no results.
- The app sends a message to the server: “Someone searched for ‘mexican’ and found nothing.”
- It doesn’t wait for the response: the screen continues to function normally. This is achieved using Future + async/await.
- A moment later, the response from the server arrives, and that’s when the handlers kick in:
- If the server said “saved” → .then → it prints “Logged zero-result search.”
- If there’s no internet connection or the server doesn’t respond within 10 seconds → .catchError → it prints “Could not log…”, and the app doesn’t crash.

# Caching Strategies

## Kotlin — Jeronimo Vasquez

### Caching strategy: stale-while-revalidate with resource-specific TTLs

The app implements **stale-while-revalidate (SWR)** over Room. It displays the latest locally saved copy immediately and requests fresh data only when the cache policy considers it expired. When a request fails, it retains the previously available response (even if stale) instead of replacing it with an empty screen. The caching strategy is client-side; it does not rely on ETag or conditional HTTP requests from the Backend.

| Cached resource | API | TTL | Why |
|---|---|---|---|
| Catalog | `GET /catalog` | 24 hours | Configuration and options change infrequently |
| Restaurants | `GET /restaurants` | 1 hour | Menus, prices and schedules change less often than live activity |
| Rating summaries | `GET /reviews/summary` | 10 minutes | May change after reviews |
| Reviews by restaurant | `GET /restaurants/{id}/reviews` | 10 minutes | Update only specific expired restaurant data |
| Occupancy | `GET /occupancy` | 2 minutes | Operational information is more time-sensitive |

`data/cache/CachePolicy.kt` defines a common `DocumentCache`, versioned resource keys (`restaurants.v1`, `catalog.v1` etc.), TTL values and freshness calculations. `RoomDocumentCache` persists cache documents and retrieval times. The policy uses an injectable clock, making expiration tests deterministic. A missing timestamp, a value of zero or a timestamp in the device's future makes data stale. `MainActivity.refreshStale()` runs at startup and on `ON_RESUME`, using a guard against concurrent refreshes. Cache invalidation on successful review or occupancy submission marks related content as expired without deleting the last usable content. Corrupted cached JSON is discarded and fetched anew when possible.

**[IMAGE HERE — SWR diagram: read Room → check now - fetchedAt against TTL → if stale request FastAPI → update Room; if offline keep stale data.]**

**[IMAGE HERE — Database Inspector cache_documents with example keys and fetchedAt values, plus log/network evidence that fresh data does not cause redundant calls.]**

The caching stage reported **98 passing unit tests**. Known limitations include fixed TTL values, full downloads for stale resources without ETags, and a possible short inconsistency where review freshness may be recorded before the downloaded review list is saved to Room. These should be described transparently and validated on an Android device.


# Sprint 2 Corrections

## Jeronimo Vasquez — Sprint 2 corrections and architectural improvements

### 1. Analytics pipeline and Business Questions

I implemented the Android analytics layer using `AnalyticsGateway`, `AnalyticsRepository`, `AnalyticsTransport`, `AnalyticsViewModel`, installation/session identifiers and UI instrumentation across search, filters, map and app navigation. The design sends user interactions to FastAPI without blocking the main interface. The server accepts and persists the relevant events, allowing analytics queries and supporting the type-2 question about occupancy checks and the Sprint 2 type-3 question about changes to dietary preferences. The original Sprint 2 BQ assigned to me is **“How often do users go back and edit their saved dietary preferences after their first use?”** Its coverage should be demonstrated with the profile-edit event endpoint and the corresponding analytics report; this is separate from my new Sprint 3 section-usage BQ.

**[IMAGE HERE — Diagram or screenshot of Sprint 2 analytics event flow and the profile-edits analytics endpoint/report; use a verified response.]**

### 2. Authentication and persistent session

I integrated user registration, login and session restoration in Kotlin using `AuthRepository`, `AuthViewModel`, validation helpers and `SessionStore`. The HTTP client attaches the JWT as a Bearer token when authentication is required. The login view provides user-facing feedback, and profile/favorites repositories use authenticated endpoints. The backend remains responsible for real authentication decisions; client-side validation only provides earlier feedback, not authorization.

**[IMAGE HERE — Login and registration screens, followed by a successful authenticated call shown without credentials.]**

### 3. Sensor, smart feature and context-awareness

The app accesses device location using the Android location API with permission handling and lifecycle-aware updates in `sensor/UserLocation.kt`. That location can be compared against restaurant coordinates to estimate distance. `data/Recommender.kt` evaluates candidates using food preferences, review scores, occupancy, distance and time to provide personalized recommendations. `data/OpeningHours.kt` and `data/MealContext.kt` support open/closed badges and meal-time-aware suggestions. These components cover distinct educational requirements: sensor input, a smart decision-making feature and contextual adaptation.

**[IMAGE HERE — Map screenshot showing location and distance; recommendation card; open/closed state at different times.]**

### 4. Migration from SQLite to PostgreSQL and Supabase

The previous FastAPI backend used a SQLite database file on a development machine. This was inadequate as a shared, remotely accessible source of truth for several developers and mobile clients. I contributed the migration to **PostgreSQL 16**, with a `DATABASE_URL` configured engine, SQLAlchemy and the psycopg driver. The server now rejects missing or non-PostgreSQL database configurations rather than silently creating another local SQLite file.

Alembic manages versioned schema changes: `0001` created the original 13 tables; `0002` enabled PostgreSQL row-level security; `0003` added the section-event table; `0004` introduced restaurants; `0005` introduced catalog data/options. The commit review also mentions `0006_tag_click_counters.py`; its owner, application status and precise purpose should be verified in the current repository. The import utility reads the old SQLite database in read-only mode, preserves IDs, password hashes and timestamps, compares records against the destination and uses a single transaction so failures can trigger rollback. The original migration report documented 70/70 rows imported correctly into PostgreSQL/Supabase; that historical import does not by itself prove the newest schema has been applied in production.

**[IMAGE HERE — Alembic revision chain and ER diagram, including section_events, restaurants and catalog-related tables as verified in the current schema.]**

**[IMAGE HERE — Supabase table editor showing the created tables and alembic_version, with credentials and personal data hidden.]**

### 5. Moving hardcoded content to server-managed data

Restaurant names, descriptions, coordinates, hours, menus, categories and other business data now come from `GET /restaurants`. UI option catalogs, survey choices, meal slots/moments, campus configuration, price/rating filter options, dietary categories and occupancy labels come from `GET /catalog`. Review summary information, review records and occupancy are retrieved through their respective endpoints. Home categories and search tags are derived from restaurant data rather than a fixed list. This allows both applications to consume an evolving shared catalog without shipping a new APK for every data adjustment.

Purely presentational items remain in Kotlin, such as interface text, theme and color definitions, time-of-day greetings and certain bundled restaurant images selected by identifiers provided by the server. There are also deliberately fixed UI controls, including the Open and Closed search options.

**[IMAGE HERE — Side-by-side: old hardcoded Restaurant model versus GET /restaurants response and the resulting Android screen.]**

### 6. Backend deployment on Railway

The deployment design runs FastAPI in Railway while PostgreSQL stays hosted by Supabase. The API is reachable over HTTPS at the configured service URL, and Kotlin's default `apiBaseUrl` was changed in `app/build.gradle.kts` to target the deployed backend. The backend Dockerfile is configured to run Alembic and start Uvicorn using Railway's runtime port. Environment variables include `DATABASE_URL`, `JWT_SECRET` and `ANALYTICS_ADMIN_EMAILS`. This avoids the requirement for every student or evaluator to start FastAPI manually on a laptop. The provided Git history and README show that deployment configuration was committed; actual live availability, variables and migrations must still be checked in Railway and Supabase before reporting a successful production demo.

**[IMAGE HERE — Railway service/deployment status and public HTTPS health response, captured from a verified running deployment; never show environment-variable values.]**

### 7. Evidence of individual participation

The Git review attributed **8 Kotlin commits and 9 backend commits** to `jeronimov10` as of October 29, 2026. Relevant work includes Kotlin analytics (`961f020`), authentication and synchronization (`fd989f4`, `ddd5a79`, `2ba80a0`), the first version of section tracking (`409e517`), server-driven content (`6dc3d12`), PostgreSQL migration (`6946365`), section analytics (`cf191b7`), restaurant/catalog migration (`8383dbc`) and Railway (`9da5f86` backend; `5014c03` Kotlin). The contribution audit lists related merged pull requests, including Backend #13, #20 and #22 and Kotlin #10 and #17. These are historical references; verify the current merged state and do not infer PR authorship from a merge commit alone.

**[IMAGE HERE — GitHub commits filtered by the contributor and relevant merged PRs/issues, showing dates, descriptions and links.]**

### 8. Verification and known limitations

As of the attached implementation reports, the Android local-storage, caching, concurrency and eventual-connectivity stages reported 77+, 98, 109 and **122 passing unit tests** in successive iterations, and `assembleDebug` successfully produced an APK after the eventual-connectivity changes. These are historical stage-specific results rather than one freshly reproduced run. The reports explicitly state that the most recent offline synchronization flow was **not tested on a physical device or emulator**. Remaining verification includes real-device behavior, Room migration 1→2, live network reconnection, actual Supabase schema version, authenticated section-usage queries and monitoring of Railway's deployment health. Failure modes to document include an empty offline first launch, queued requests lost on offline logout, possible duplicate non-idempotent operations and analytics or reviews awaiting sync.

**[IMAGE HERE — Gradle unit test summary and assembleDebug result, plus a separate real-device test checklist with pass/fail evidence after testing.]**

## Sofia Alcalá
### 1. Contribution to context-aware functionality ([#23](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/23))
In Sprint 2, the "Open" and "Closed" badges of the restaurants were hardcoded with a fixed value, so they never changed during the day. To fix it, I added an `isOpenNow` property to the restaurant model that reads each restaurant's opening hours (for example, "6:30am - 8:00pm") and compares them with the phone's current time, including schedules that go past midnight. I replaced the fixed value with this property in every screen that shows the status (Home, Map, Saved, Search and Detail), so the badges, the map pins and the "Open" filters now reflect whether each place is actually open at that moment. The fixed value is only used as a fallback when the hours cannot be read.

### 2. Contribution to functionality that uses a sensor ([#24](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/24))
The map screen always showed "Could not get your location" and never asked the user for permission. The cause was that the Android manifest did not declare the location permissions, so the GPS plugin failed before showing the permission dialog. I added the `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` permissions to the manifest. Now the app asks for permission the first time the map is opened, reads the user's real position and uses it to show the distance to each restaurant.

### 3. Contribution to BQ type 2 functionality ([#25](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/25))
I implemented the BQ "How often do users check or inquire about a restaurant's occupancy level before deciding to go?". I added a "Get directions" button to the restaurant detail screen, which opens Google Maps with a walking route and represents the user's decision to go. The app sends two events to the backend: one when the occupancy card is shown in the detail screen and another when the user taps "Get directions". Both are stored in a new `occupancy_events` table together with the user, taken from the session token. A new endpoint, `GET /analytics/occupancy-check-rate`, checks for every decision whether the same user looked at that restaurant's occupancy in the previous 30 minutes, and returns the percentage of decisions made after checking, along with a breakdown by restaurant and a CSV export. The results are shown in a Power BI page connected to the team's database.

### 4. Contribution to functionality that allows user authentication ([#26](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/26))
Before this correction, passwords only needed at least 8 characters. Now, when creating an account, the password must also include at least one letter, one number and one special character. The rule is validated in the app, to show the error immediately, and in the backend, so it cannot be skipped by calling the API directly. Login was not changed, so users who created their accounts with the previous rules can still sign in.

### Analytics dashboard for my Sprint 2 BQ
**BQ:** What categories of food or restaurants do users search for without getting any results? (Type 3)

The dashboard was built in Power BI and connects directly to the team's shared PostgreSQL database in Supabase, reading the zero-result searches with a SQL query that groups and counts the searched terms. It updates on demand: after a user searches for something with no results in the app, refreshing the report shows the new term immediately. The cards show the most searched term, the number of different terms and the total of searches with no results, and the chart orders the terms from the most to the least searched, so the strongest unmet demand appears at the top.  

<img width="800" height="450" alt="Analytics Dashboard_pages-to-jpg-0006" src="https://github.com/user-attachments/assets/993435c7-11f6-46cd-aee5-f88bfd97c8e5" />

