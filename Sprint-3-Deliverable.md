# Table of contents
- [Implemented Features](#implemented-features)
- [Business Questions](#business-questions)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi-threading-strategies)
- [Caching Strategies](#caching-strategies)
- [Sprint 2 Corrections](#sprint-2-corrections)
- [Application Releases & APKs](#application-releases--apks)

# Implemented Features

## Kotlin
### Jeronimo Vasquez

For the Kotlin application, I contributed to the implementation of the main restaurant detail experience and its supporting screens, including filters, the crowding interface, the food preferences survey, the reviews list, the write-review screen and the login interface. These screens are connected to the application state and, where required, to the FastAPI backend through repositories and an HTTP client. My contributions also cover authentication, analytics instrumentation, use of location, personalized recommendations and adapting restaurant information to the current time of day.

For authentication, I worked with `AuthRepository`, `AuthViewModel`, `AuthValidation`, `SessionStore` and `LoginView`. Users can register, sign in and restore a stored session; authenticated requests include a JWT Bearer token. In addition, the application uses `sensor/UserLocation.kt` to request location access and obtain device location, `data/Recommender.kt` to score restaurants using preferences, ratings, occupancy, distance and time, and `data/OpeningHours.kt` and `data/MealContext.kt` to adapt recommendations and open/closed information to context. These components provide evidence for the Sprint 2 requirements concerning sensors, smart features, context awareness, authentication and an external backend service.

Another contribution was replacing previously hardcoded restaurant and configuration information with data fetched from FastAPI. The Kotlin repositories now request restaurants, catalog options, reviews, ratings and occupancy through backend endpoints such as `GET /restaurants`, `GET /catalog`, `GET /reviews/summary` and `GET /occupancy`. Purely visual UI content, such as colors, labels and certain bundled image resources, remains in Android. This separates shared business data from the way it is displayed on the phone.

On the server side, I contributed to moving the application from a local SQLite database to PostgreSQL on Supabase. The FastAPI server is responsible for accessing that shared database: Kotlin does not receive database credentials or connect directly to Supabase. The server uses SQLAlchemy and psycopg for persistence and Alembic for versioned schema changes. We also configured the backend for a public Railway deployment, allowing the Android application to use an HTTPS API instead of depending on a developer running the server manually. The final deployment status and actual database migration version should be checked in Railway and Supabase before the demonstration.

For Sprint 3, my Android work includes Room local storage, a time-based caching strategy, structured concurrency and an outbox for eventual connectivity. The next sections describe these strategies separately, including their behavior, rationale and current limitations.



### Alejandro Franco

The main feature of this sprint is the anonymous partner report, built to answer the business question about which report would be most valuable for partner restaurants. In the backend, partner_report.py adds GET /analytics/partner-report/{restaurant_id} and a CSV export, both restricted to the emails in ANALYTICS_ADMIN_EMAILS. For a period of 7, 30 or 90 days, the endpoint calculates the visit volume (detail views, unique visitors and “went there” decisions, compared with the previous period), the overall sentiment (average score, share of positive, neutral and negative reviews, and the average of each category) and the recurring complaints. These complaints are grouped into seven themes from low category scores and keywords in the comments, and only appear when they repeat in two or more reviews. The report is anonymous: it never returns names, emails, user ids or comment text, and it hides the complaints when there are fewer than three reviews. It needs no new tables, because it reuses reviews, restaurant_views and place_selection_events.

In the app, a new “Partner report” button in the restaurant detail opens PartnerReportView. The screen has a period selector, a summary of highlights, the three blocks of the report and a “Refresh” button. PartnerReportRepository parses the response and handles the cache, and MainActivity adds the new overlay and passes the user id and the connection state. If the account is not in the allowed list, the screen shows a clear access message instead of a generic error.

Around that feature, I implemented one strategy for each technical requirement, applied where it solved a real problem in the app. For multi-threading, the “Today’s Pick” recommendation on Home was calculated on the main thread on every recomposition, so I moved it to produceState with Dispatchers.Default, copying the reviews and crowding before sending them to the background thread. For local storage, the Home filters were lost when the app closed or when the user changed tab, so HomeFilterStore now saves them in SharedPreferences, restores them on start, falls back to “All” if the saved category no longer exists, and clears them on logout.

For caching, the partner report is an expensive aggregation, so it is stored on the device with a 15-minute TTL and a stale-while-revalidate flow: the saved copy is shown first and a new one is requested only when it is old or the user taps “Refresh”. The cache key includes the user, the restaurant and the period, and the screen shows whether the data is “Updated just now”, “Saved data” or “Offline”. For eventual connectivity, the map was the only feature without any handling, so OfflineMap keeps the tiles in a persistent cache for 14 days, downloads the campus area while there is internet, switches the map to cache-only mode when the connection is lost and shows an “Offline · showing saved map areas” notice. The partner report also falls back to its saved copy when the network fails, so it keeps working in the same situations as the rest of the app.




### Kevin Hernandez 
For the Kotlin application, I contributed to the initial creation of the main screens which were first coded with static information for restaurants and only worked as an anonymous user. The screen were using a MVVM model to update the Main Activity in the app to show the information required by the user in each screen.

I was responsible for map related features such as: A feature that used an external service that allowed users to have a quick glance the restaurant's location in relation to theirs if they had GPS active and gave us permission to use it when they accessed the detail of a restaurant, if not, then the user could see the restaurant location; A feature that showed the restaurants near your location with relevant information as open/closed status.

For authentication, I worked fixing Bugs and design choices, specially a bug that wasn't allowing newly register users to complete the initial survey when they first accessed the app. I was also in charge of testing the correct functionality of the Auth related features in search for bugs in different devices, using both emulators and real devices.

In addition to the former contributions, I successfully implemented the BQ "What are the main tags restaurants have when an user decides to visit it?" changing the former first Type 5 BQ "How does the use of the “free time between classes” filter relate to the likelihood that the user will actually visit the recommended location?" since we considered this question represented a better practice as it was more straightforward and helped the user remain anonymous as it is our priority.

For the rest of Sprint 3 my work was to consolidate versions, to come up with more strategies to benefit the app functionality and to tackle weaknesses found in other strategies. In the next section you will find detailed description for every implementation and change made.

## Flutter
### Sofia Alcalá  

Functionality that uses at least one sensor in the phone: I fixed the current location permission used by the map. The app now asks the user for the GPS permission correctly before reading the location, and it keeps working if the user denies it, instead of failing. With the permission granted, the map shows the user’s current position next to the campus restaurants.

Functionality that answers type 2 business questions: I implemented the type 2 business question “How often do users check or inquire about a restaurant’s occupancy level before deciding to go?”. In the restaurant’s detail screen, the app registers when the user looks at the occupancy indicator, and the “Get directions” button counts as the decision to go, since it opens Google Maps with walking directions to the restaurant. Both events are sent to the backend, which returns the percentage of decisions to go that were preceded by an occupancy check. The result is shown in the analytics dashboard.

Functionality that is context aware: The Open/Closed badge of each restaurant used to be fixed in the code. I changed it so it is calculated from the restaurant’s opening hours and the current time on the user’s phone. The badge always shows the real state of the restaurant at the moment the user is looking at it, and it changes on its own as the time passes.

Functionality that can be considered a smart feature: I built a crowdsourced crowding indicator to help students avoid arriving at a full restaurant. From the restaurant’s detail screen, users can report how busy the place is (Not crowded, Moderate or Busy). The app does not just show the raw reports: it averages them and turns the result into a single label and color, plus a five-bar indicator, so students can understand at a glance how full a place is.

Functionality that allows users authentication: I changed the password requirements in the registration form. The password must now include at least one letter, one number and one special character, and the user sees a clear message explaining which rule is not met, so accounts are created with safer passwords.

Functionality that uses external services: I implemented the zero-result search tracking. When a user’s search returns no results, the app sends an HTTP POST request to the /analytics/zero-result-search endpoint of our FastAPI backend, which stores it in the team’s database. This feature does not involve logging in. It depends on a server the team built and controls, and it shows what students are looking for that the app does not offer yet.

### Camilo Tellez

Functionality that can be considered a smart feature: I added a personalized match score to the Map ([#48](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/48)). The app takes the answers of the food preferences survey (cuisines, dietary restrictions, budget, foods the user doesn't like and priorities) and gives every restaurant a score from 0 to 100%. It also uses the distance to the user, the rating and the wait time. The banner at the top of the Map now says something like "Lunch time · Best match for you: Cosechas · 82% match (Vegetarian, Fits your budget) · 188 m · 3 min walk", and each restaurant in the list shows its own percentage. If the user hasn't answered the survey, the Map works as before and recommends the closest open place.

<img width="300" alt="Map banner with the personalized match score" src="images/camilo-s3-map_match.png" />


Functionality that answers a type 5 business question: building on that recommendation, when the recommended place is busy the Map suggests a different place instead ([#50](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/50)). This feeds my Sprint 3 BQ, which is explained in the Business Questions section.

Functionality that is context aware: the Map recommendation changes with the time of day (meal moment), the user's GPS position and the crowding level of each place. I also fixed a bug where the "Retry" button on the Map did nothing when the location permission was permanently denied or the GPS was turned off ([#56](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/56)). Now the banner says what is wrong and shows an "Open settings" button that opens the right settings screen. When the user comes back to the app, the Map reads the location again on its own.

Functionality that allows users authentication: the session token used to be saved in SharedPreferences as plain text, which we listed as a limitation in Sprint 2. Now it is saved encrypted with `flutter_secure_storage` ([#46](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/46)).

Restaurants from the backend: the Flutter app had the restaurant list written in the code (`restaurants_data.dart`), while Kotlin was already getting it from `GET /restaurants`. I created `RestaurantService`, so now Home, Map, Search and Saved show the restaurants that come from the backend, and both apps use the same data and the same IDs ([PR #69](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/69)).

<img width="300" alt="Home showing the restaurants that come from GET /restaurants" src="images/camilo-s3-home_backend.png" />

### Juan Felipe Ochoa

Functionality that allows user authentication (from Sprint 2): students register and log in with their institutional email, the backend stores the password only as a bcrypt hash and returns a JWT, and the session is restored when the app starts. In Sprint 3 the login screen also detects when the phone is offline before the user tries to log in (details in Eventual Connectivity).

Functionality that is context aware (from Sprint 2): the Discover screen reads the phone's clock to choose the greeting, the meal moment and "Today's Pick", which is the best rated place that is open right now.

Reviews and crowding in the backend ([PR #30](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/30)): in Sprint 2 the reviews lived in the app's memory and each phone kept its own crowding reports in SharedPreferences, so the same place could show a different level on each screen. I moved both to the FastAPI backend.
- **Reviews:** each user has one review per restaurant (writing again updates it), and the backend calculates the rating from all the real reviews.
- **Crowding:** the level shown everywhere is the average of the reports of the last hour, counting only the newest report of each user (at most the 10 newest), so a person who taps "Busy" five times only counts once.

Reviews available offline ([PR #73](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/73), [PR #74](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/74)): the reviews a student already opened are stored in a local SQLite database and kept in an LRU memory cache. The rating summary is calculated in a background isolate (details in Local Storage, Caching and Multi-threading).

Offline-aware views ([PR #75](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/75)): Login, Write review, the crowding report and the rating labels react to the connection before the user acts.

Business questions: the Type 1 question about how long the crowding indicator takes to update ([PR #39](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/39)) and the Type 2 question about how long a student takes to choose a place ([PR #67](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/67), Backend [PR #27](https://github.com/ISIS3510-S1-G15/Backend/pull/27)), both explained in Business Questions.

In-app directions with live GPS ([PR #81](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/81)): "Get directions" now opens a route inside the app that follows the user's position while they walk, instead of sending them to Google Maps (details in Sprint 2 Corrections).

Decision time in Profile ([PR #80](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/80), Backend [PR #29](https://github.com/ISIS3510-S1-G15/Backend/pull/29)): the Type 2 question is answered to the user, who sees how long they take to choose a place compared with all students.

[Back to top](#table-of-contents)

# Business Questions
## Business questions implemented on Sprint 2
- Juan Felipe Ochoa: On average, how many times does a user open the app during a typical academic week? - Type 1
- Alejandro Franco: How often do users check or inquire about a restaurant’s occupancy level before deciding to go? - Type 2
- Kevin Hernandez: Which filters (diet, budget, distance, available time) are most commonly used when searching for a place to eat? - Type 2
- Camilo Tellez: What percentage of users complete the food preferences survey during onboarding? - Type 2
- Jeronimo Vasquez: How often do users go back and edit their saved dietary preferences after their first use? - Type 3
- Sofía Alcalá: What categories of food or restaurants do users search for without getting any results (gaps in the listed offerings)? - Type 3

## Business questions implemented on Sprint 3
### Sofia Alcalá
#### What places are saved as favorites but rarely viewed in detail again? - Type 3
To answer the Type 3 business question “What places are saved as favorites but rarely viewed in detail again?”, I implemented an analytics pipeline that connects the app to the FastAPI backend and combines two sources of data. The first is the list of saved restaurants: when a user taps the bookmark icon on a restaurant’s detail screen, the app now stores it in the backend (PUT /me/saved/{restaurant_id}) instead of keeping it only on the phone, so each saved place is recorded together with the user, taken from the session token, and the moment it was saved. The second is the detail views: every time a user opens a restaurant’s detail screen, the app sends an event to a new endpoint (POST /analytics/restaurant-view), which stores the user, the restaurant and a timestamp in the team’s PostgreSQL database. Finally, a GET endpoint (/analytics/saved-rarely-viewed) crosses both tables: for every saved place, it counts how many times that same user opened its detail after saving it, and marks the save as “rarely viewed” when that number is at or below a threshold (by default, once or less). It then groups the results by restaurant and returns the places ordered from most to least forgotten, together with the overall percentage of saved places that are rarely revisited. The threshold can be adjusted with the max_views parameter, and the min_days_saved parameter excludes very recent saves, which naturally have not had time to be revisited yet. This answers the business question by showing which restaurants users save “just in case” but then ignore. For example, if many users save a place but almost none open it again, the team could remind users about it on the Home screen when it is open, or review whether its information in the app is useful enough. The results can also be exported as a CSV report.

In the analytics pipeline, the Flutter app captures the saves and detail views, the backend stores them in the saved_restaurants and restaurant_views tables, the GET endpoint processes them, and the analytics dashboard shows which restaurants have the highest percentage of saves that are rarely viewed again.

An example of the response and how to read it:  

<img width="572" height="323" alt="image" src="https://github.com/user-attachments/assets/d77623ca-a1bd-45ae-89ed-c9c34d751070" />

#### What patterns of traffic by time slot could be shared with partner restaurants to help them better manage their peak hours? (Type 4)  

This question creates value for a third party: campus restaurants can use the busiest days and hours to plan staff, stock and promotions, so it could be offered to them as a service.  

In the analytics pipeline, this question reuses data the Flutter app already captures. Each time a user opens a restaurant’s details, taps “Get directions” or reports how crowded a place is, the app sends the event to the existing FastAPI endpoints, which store it with its timestamp in the team’s PostgreSQL database. The aggregation and consumption happen in the Power BI dashboard. A SQL query groups the events by restaurant, day of the week and hour, converting the times from UTC to Colombia’s time zone, and the results are shown in a heatmap with the peak time slot, the busiest restaurant and the average crowd level. A restaurant filter shows only one restaurant’s data, which simulates what each partner would receive.

No new backend endpoint was created because the backend already collects and stores all the data this question needs, and the app never has to show this result to users. Only the dashboard needs it, so querying the database directly avoids duplicating logic in the backend and ensures the dashboard always shows the most recent data when it is refreshed.  

<img width="572" height="323" alt="image" src="https://github.com/user-attachments/assets/cf4faaa1-2efc-4177-84e6-cb0e33151fa4" />


### Alejandro Franco

#### What type of report based on anonymous reviews (visit volume, recurring complaints, overall sentiment) would be most valuable to offer partner restaurants? 

My answer is a report per restaurant, for the last 7, 30 or 90 days, with three blocks. Visit volume counts detail views, unique visitors and “went there” decisions, and compares them with the previous period. Overall sentiment shows the average score, the share of positive, neutral and negative reviews (thresholds of 4.0 and 3.0) and the average of each category. Recurring complaints groups the reviews with a category score of 1 or 2, or with a keyword in the comment, into seven themes, and only shows a theme if it appears in two or more reviews.

The report is built in the backend (partner_report.py) and exposed in GET /analytics/partner-report/{restaurant_id}, with a CSV version in /export, only for the emails in ANALYTICS_ADMIN_EMAILS. It needs no new tables, because it reuses reviews, restaurant_views and place_selection_events. It is anonymous by design: it never returns names, emails, user ids or the text of the comments, and with fewer than three reviews in the period the complaints are hidden so that nobody can be identified. In the app, PartnerReportView opens from the restaurant detail.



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

<img width="1250" height="432" alt="image" src="https://github.com/user-attachments/assets/4b8fcf35-78f8-40bc-a277-d456e88c97bf" />

**Analytics pipeline.**

1. A user enters a screen or performs a tracked action in Kotlin.
2. The tracker produces an event with a stable `event_id` and the current `visit_id`.
3. The client submits up to 50 events using `POST /analytics/sections/events`.
4. FastAPI authenticates the caller and derives `user_id` from the JWT, rather than trusting an arbitrary user identifier in the payload.
5. Pydantic validates valid section/action combinations, timestamps, bounded metadata and batch sizes.
6. SQLAlchemy persists the records to the PostgreSQL `section_events` table. `ON CONFLICT (event_id) DO NOTHING` prevents duplicate inserts when an identical event is delivered again.
7. An authorized administrator queries `GET /analytics/sections/usage` or `GET /analytics/sections/least-used` to evaluate the usage of the four sections.

<img width="1748" height="603" alt="image" src="https://github.com/user-attachments/assets/166df639-0f82-4d0d-984d-e320796ed683" />

**Database design.** The `section_events` table was introduced by Alembic migration `0003_section_events`. Its primary key is `event_id` (UUID). It also stores `event_type`, `section`, optional `action`, `visit_id` (UUID), `user_id` (foreign key), `client_timestamp`, `received_at` and optional JSON `extra`. Indexed access supports lookups by visit, user and `(section, event_type, client_timestamp)`.

<img width="1458" height="652" alt="image" src="https://github.com/user-attachments/assets/04950531-4df5-4571-9dde-f7589c6d33d4" />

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

<img width="1392" height="686" alt="image" src="https://github.com/user-attachments/assets/10c1ef15-b706-44d9-9048-6241d64b3e4f" />

<img width="1473" height="841" alt="image" src="https://github.com/user-attachments/assets/ddd5f47b-3d3e-4bb8-ac10-1114ffdd102a" />


**Why it matters.** This BQ creates evidence for product decisions by joining navigation exposure with meaningful action signals. Its main technical contributions are stable event identity, visit-level grouping, asynchronous transmission, backend validation, duplicate protection, and an explicit minimum-data threshold that reduces overconfident conclusions.

### Kevin Hernandez 
#### What are the main tags restaurants have when an user decides to visit it?

This question replaced the former first Type 5 BQ "How does the use of the “free time between classes” filter relate to the likelihood that the user will actually visit the recommended location?". We considered this was a better applied question since we had already implemented other BQ's related to filters and this is a more straightforward approach that also gives more value to third parties as they could analyze this data to better know the users needs and likes.

In the analytics pipeline, this question uses the "Get directions" button that serves other BQ's but this time it sends the restaurant tags and initializes or increases a counter to keep track of the frequency of visits for each tag. This information is sent to the backend using (POST /analytics/tag-counter) and administrators can check this information any time with (GET /analytics/tag-counter) and it returns all the tags registered in the back from most to least visited.

### Camilo Tellez
#### How does a place's real-time occupancy level relate to how often users end up choosing an alternative recommended place? - Type 5

This question is about the smart feature of the Map. The app recommends the place that best matches the user, but if that place is full, a student probably won't go. I wanted to know if showing an alternative really changes where people go, and if it depends on how crowded the recommended place is. It is a Type 5 question because the answer is used to improve the recommendation feature itself: if users almost never take the alternative, the suggestion is not helping and should change.

How it works in the app: when the Map shows a recommendation, the app checks the crowding level of that place. If it is Busy, the banner changes to something like "Kai Sushi is busy right now · Try La Puerta instead · 48% match · 285 m", and the "Show" button takes the user to La Puerta. The banner listens to the crowding levels, so if someone reports that the place is busy, the suggestion appears without reloading the screen. Every new recommendation is sent once to the backend (`POST /analytics/recommendation-shown`) with the recommended place, its crowding level at that moment (0 not crowded, 1 moderate, 2 busy, or empty if there are no reports) and the alternative, if there was one. If there is no internet, the event is saved in the Hive queue and sent later. I didn't add a new button for the decision: I reused the "Get directions" event that Sofía's BQ already sends, because tapping it means the user decided to go.

Analytics pipeline:
1. The Flutter app sends the recommendation shown and, later, the "Get directions" decision.
2. FastAPI takes the user from the session token and saves the recommendation in a new `recommendation_events` table (Alembic migration `0007`, which Railway applies on start).
3. `GET /analytics/occupancy-alternatives` joins both tables: a decision counts for a recommendation if it is from the same user and happens in the next 30 minutes. Then it groups the results by crowding level (not_crowded, moderate, busy, no_data) and, for each one, counts how many users chose the recommended place, the suggested alternative or another place. It also returns the alternative rate.
4. `GET /analytics/occupancy-alternatives/export` returns the same data as a CSV for the dashboard.

For example, if for busy places most decisions go to the suggested alternative, but for not crowded places almost everybody goes to the recommended one, it means users really pay attention to crowding and the suggestion is useful. If the alternative rate stays low even when the place is busy, the suggestion is not convincing (maybe it is too far or has a lower match) and we should improve it. I added 4 backend tests in `tests/test_recommendations.py` and tested the whole flow on the emulator: I marked Kai Sushi as busy, the banner suggested La Puerta, I tapped "Get directions" on La Puerta and the endpoint returned 1 decision under busy, with 100% choosing the alternative.

Kai Sushi reported as busy at dinner time: the banner suggests Starbucks, and after tapping "Get directions" on Starbucks the endpoint counts it as a decision for the suggested alternative.

<img width="300" alt="Map banner: Kai Sushi is busy right now, try Starbucks instead" src="images/camilo-s3-map_busy_alternative_selected.png" />
<img width="420" alt="Response of GET /analytics/occupancy-alternatives" src="images/camilo-s3-endpoint_alternatives.png" />

**Dashboard.** The dashboard reads the CSV from `GET /analytics/occupancy-alternatives/export`, so it always shows the same numbers as the endpoint. The cards show how many recommendations were shown, how many ended in a decision to go and the alternative rate when the place was busy, which is the answer to the question. The bars show where users went for each crowding level. The data comes from the demo accounts we use for testing: each one saw a recommendation on the Map, opened the detail of a place and tapped "Get directions", so it is test data and not real student behavior. Even so, the pattern is the one we expected: when the recommended place was not crowded, 8 of 9 users went there, but when it was busy, 8 of 10 went somewhere else and 7 of them chose the place the app suggested. This means the suggestion is being followed, so it is worth keeping it in the Map.

<img width="900" alt="Dashboard of the BQ Type 5: where users went by occupancy level" src="images/camilo-s3-bq5-dashboard.png" />

### Juan Felipe Ochoa
#### How long does it take for the real-time occupancy indicator to update after a place reports its status? - Type 1

The crowding indicator is the core of our value proposition, and it is only useful if it is recent. If a student reports that a place is busy and the other phones take ten minutes to show it, the indicator is no longer "real time". This is a Type 1 (app telemetry) question because it measures how the app itself performs, and its answer is for the team: it tells us whether the way the app refreshes the crowding level is fast enough.

How it works in the app: the phone already refreshes the crowding level when the app opens, when the user changes tab, when a restaurant's detail opens and every 30 seconds while that detail stays open. `OccupancyService` remembers the newest report id it has seen for each restaurant. When a refresh brings a newer report than the one the phone had, the app sends `POST /analytics/occupancy-propagation` with the restaurant, the report id, the previous report id, the source of the refresh (`tab_change`, `detail_open`, `detail_poll` or `own_report`) and the milliseconds since the previous refresh. The first load when the app opens is never measured, because it is only the starting point and the time in between would not be a propagation delay.

Analytics pipeline:
1. **Capture:** the Flutter app detects that a new report reached the phone and sends the event.
2. **Storage:** FastAPI takes the user from the session token and checks that the report belongs to that restaurant. It saves one row per report that is new for this phone in `occupancy_propagation_events` (Alembic migration `0008`), counting only reports made by other users in the last hour. The time the event arrives is set by the database clock, the same clock that stamped the report, so a wrong phone clock cannot change the result. A unique constraint (user, report) ignores duplicates.
3. **Processing:** `GET /analytics/occupancy-propagation` joins each event with its report and calculates the seconds between the report and the moment the phone showed it. It returns the average, the median, the 90th percentile and the percentage of updates that arrived within 30 seconds and within 5 minutes, overall and by source.
4. **Visualization:** the team's Power BI dashboard connects to the PostgreSQL database and calculates the same metrics on demand. There is also a CSV export (`GET /analytics/occupancy-propagation/export`).

```mermaid
sequenceDiagram
    actor B as Student B (reports)
    actor A as Student A (observes)
    participant AppB as App on phone B
    participant AppA as App on phone A
    participant API as FastAPI
    participant DB as PostgreSQL (Supabase)
    participant PBI as Power BI
    B->>AppB: Reports "Busy" at La Puerta
    AppB->>API: POST /occupancy/reports
    API->>DB: insert report, created_at from the database clock
    A->>AppA: Opens the detail, changes tab or waits for the 30 s refresh
    AppA->>API: GET /occupancy
    API-->>AppA: crowding level with last_report_id
    AppA->>AppA: Is this report newer than the one I had?
    AppA->>API: POST /analytics/occupancy-propagation
    API->>DB: insert event, seen_at from the database clock
    PBI->>DB: SQL query on demand (seen_at minus created_at)
    PBI-->>PBI: average, median, % within 30 s, by source
```

For example, if updates that come from the detail's 30 second refresh arrive in a few seconds but updates that depend on changing tab take several minutes, the bottleneck is not the backend but how often the other screens refresh. In that case, the team should add a periodic refresh there before adding more features.

<img width="900" alt="pbi-bq1 png" src="https://github.com/user-attachments/assets/a04a155e-2299-46fe-bf3d-9dc726d95a4a" />

In this snapshot, with 21 updates measured, a new report reached the other phone in 27.5 seconds on average (median 16 s), and 86% of the updates arrived within 30 seconds. The updates from the detail's 30 second refresh took about 21 s, while the ones that depended on changing tab took about 100 s, so the slowest path is waiting for the user to change tab.


#### How long does it take, on average, for a user to go from opening the app to selecting a place to eat? - Type 2

Students open the app during short breaks between classes, so the time it takes them to decide where to eat is a direct measure of how well the app helps them. If that time is long, the recommendations, filters or crowding information are not making the decision easier. It is a Type 2 question because it is about the user's own experience of choosing a place.

How it works in the app: I reused the same definition of "opening the app" as my Sprint 2 Type 1 question: entering the app after logging in or restoring the session, or coming back from the background after at least 30 seconds. At that moment `PlaceSelectionAnalytics` starts a `Stopwatch`. The first time the user taps "Get directions" after that open, which already means "I decided to go" for the team's other questions, the app sends `POST /analytics/place-selection` with the restaurant, the milliseconds since the open and the meal moment. The duration is measured on the phone with a monotonic clock, so it is not affected if the phone's time changes. If there is no internet, the event waits in the Hive queue, and the duration is still correct because it was measured at the moment of the tap.

Analytics pipeline:
1. **Capture:** `AppOpenTracker` marks the open and the detail screen sends the first selection.
2. **Storage:** FastAPI stores it in `place_selection_events` (Alembic migration `0009`), with the user taken from the token. It rejects negative values or durations longer than a day.
3. **Processing:** `GET /analytics/time-to-selection` returns the average (the answer to the question), the median, the 90th percentile and the percentage of selections within 1 and 5 minutes, overall and by meal moment.
4. **Visualization:** the team's Power BI dashboard reads the same table on demand. There is also a CSV export with only the internal user id.

<img width="900" alt="pbi-bq2 png" src="https://github.com/user-attachments/assets/9492e322-a25b-40eb-83cd-3508bfb67e9b" />

In this snapshot, with 13 selections from 3 students, a student took 4.6 minutes on average to choose a place after opening the app, but the median was only 0.7 minutes: most decisions take less than a minute, and two long sessions pull the average up. Starbucks was the place chosen the most.

Known limitation: "Get directions" is the best signal the app has for "the student chose a place", but a student who already knows how to get there may decide without tapping it. These sessions are not measured.

**The answer for the user.** A Type 2 question has to benefit the user directly, so the answer is also shown inside the app ([PR #80](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/80), Backend [PR #29](https://github.com/ISIS3510-S1-G15/Backend/pull/29)). The Profile screen has a "Decision time" card, right below the survey completion rate, that asks `GET /analytics/time-to-selection/me`. The backend calculates two averages from the same table: the user's own (taken from the session token) and the one of all students. The card shows, for example, "You usually pick a place in about 2 min. Students take about 3 min on average." If the user has not chosen a place yet, it only shows the students' average, and if nobody has chosen a place yet, the card stays hidden instead of showing a number that is not real.

Without internet, the card uses network falling back to cache: it shows the last value saved on the phone with "Offline · last updated X ago". The value is saved in SharedPreferences with a key that includes the user id, because "your average" is personal, and another account on the same phone never sees it.

```mermaid
sequenceDiagram
    actor S as Student
    participant T as AppOpenTracker
    participant P as PlaceSelectionAnalytics
    participant D as DetailScreen
    participant API as FastAPI
    participant DB as PostgreSQL (Supabase)
    participant PR as Profile card
    S->>T: Opens the app
    T->>P: markAppOpen() starts the Stopwatch
    S->>D: Taps "Get directions"
    D->>P: logSelection(restaurantId)
    Note over P: Only the first tap after each open counts
    P->>API: POST /analytics/place-selection
    API->>DB: insert place_selection_events
    S->>PR: Opens Profile
    PR->>API: GET /analytics/time-to-selection/me
    API->>DB: average of this user and of all students
    API-->>PR: both averages
    PR-->>S: "You usually pick a place in about 2 min"
```

<img width="300" height="650" alt="profile-decision-time png" src="https://github.com/user-attachments/assets/bf094cd6-b94e-4e92-9918-7a40c85dcb51" />
<img width="300" height="650" alt="profile-decision-time-offline png" src="https://github.com/user-attachments/assets/e4e8f835-db5b-4a3c-a55b-811365cf93f5" />


[Back to top](#table-of-contents)


# Eventual Connectivity Strategies

## Kotlin
### Offline reads and pending operations (Jeronimo Vasquez)

For eventual connectivity, I implemented a persistent outbox in Room so that a user's actions are not immediately lost when there is no internet connection. Before this change, actions such as saving a restaurant, posting a review or reporting occupancy could fail or be reverted if the server was unavailable. Now, when the user performs one of these actions, the application first updates the local state and stores the corresponding HTTP request in an `outbox` table. This is an optimistic UI approach: the user sees an immediate response while the actual server update may occur later. The queue stores the request type, method, path, JSON body, creation time and retry count, and it survives closing and reopening the application.

The implementation is organized around `data/outbox/Outbox.kt` and `data/outbox/OutboxFlusher.kt`. The flusher sends queued operations in creation order and uses a `Mutex` to prevent two synchronization processes from running at the same time. A successful operation is removed; a network failure or timeout stops the current flush without losing the pending requests. An expired session (401) also preserves the queue. Other permanent 4xx errors are discarded, while server errors, 408 and 429 are retried up to five times. This preserves the order of operations, which matters if a user saves a restaurant and then removes it before reconnecting.

To detect network availability, `net/ConnectivityObserver.kt` registers an Android `NetworkCallback` and exposes an `online` state through `StateFlow`. The application displays a **“You're offline”** banner when disconnected and **“Syncing N changes…”** when it has pending work. It tries to flush the outbox when connectivity returns, when the app starts, when it resumes and when a new action is created while online. After successful synchronization, it refreshes the affected favorites, reviews or occupancy data. Analytics also uses the outbox: events that cannot be delivered are stored locally and resent later, rather than being immediately lost.

For example, if a user opens CampusEats on a subway without internet, the app can still show previously downloaded restaurants from Room. If they save a restaurant, the Saved interface updates and the operation enters the local outbox. After the phone reconnects, the request is sent to FastAPI, which persists the change in PostgreSQL. If the user closed the app before reconnecting, the operation remains available for the next launch.

This is an eventual-connectivity strategy rather than continuous background synchronization. We intentionally did not add WorkManager, so the app does not guarantee delivery while completely closed. A request may also be duplicated if the server accepts it just before the client terminates and the local queue entry remains.

### Safe Offline Logout for Data Loss Prevention (Kevin Hernandez)

In the initial eventual connectivity implementation there was a limitation where logging out without an internet connection removed pending user data because the Room outbox and local profile were cleared immediately and the user had no way to know this was happening. 

To fix this and protect the offline experience, I implemented a safe logout mechanism in Kotlin by having the `AuthViewModel` consume the network state from `ConnectivityObserver` and the pending operations count from `LocalStore`'s outbox. Now when a user attempts to log out from the Profile screen the app evaluates the current network status and queries the local outbox for pending HTTP requests. If the device is offline and there are pending items in the queue, the logout process is intercepted and the application presents an `AlertDialog` in the `ProfileView`. This dialog warns the user that they have unsynchronized changes, such as favorites, analytics, or reviews, that will be permanently lost if they proceed. The user can then explicitly choose to wait, canceling the logout and keeping their data safe in the local outbox for future synchronization, or to log out anyway, which purges the data and local databases. If the device is online or the outbox is empty, the application attempts to flush any remaining items and logs out normally. This strategy ensures that the optimistic UI paradigm is not broken by accidental session terminations, giving users full control and awareness over their locally stored, eventually connected data.

### Optimistic UI for Pending Reviews (Kevin Hernandez)

In the previous eventual connectivity implementation, a clear limitation was that pending reviews did not appear in the public review list until synchronized. If a user wrote a review while offline, the POST request was correctly queued in the outbox, but the UI provided no clear visual confirmation, which could make it seem like the review had been lost or ignored. To address this, I implemented an Optimistic UI strategy for the restaurant reviews. When a user submits a review offline, the payload is still saved to the local Room outbox, but the UI components, such as `ReviewsListView`, were updated to read not only the cached reviews table but also parse the pending review entries from the local queue. The application extracts the pending JSON payload, temporarily merges it at the top of the restaurant's review list, and displays it with a distinct visual indicator, such as a "Pending sync" label. This lets the user know their action was successfully captured locally. Once connectivity is restored and the outbox flusher successfully posts the review to the FastAPI server, the local cache is refreshed, the pending indicator disappears, and the review transitions into the permanent public list. This strategy provides immediate, reassuring feedback to the user and effectively hides network latency.

### Map and Partner report (Alejandro Franco)

The app already had a cache for reading data and an outbox queue for saved places, reviews, crowding reports and analytics. The map was the only feature with no connectivity handling: without internet it turned gray and osmdroid kept waiting for timeouts to download tiles. I handled it with one strategy, and the partner report with another.

Map. Strategy: network falling back to cache + prefetch while online. The OfflineMap object configures a persistent tile cache in the app’s private storage (filesDir/osmdroid/tiles, tiles valid for 14 days, 100 MB maximum). While there is internet, prefetchCampus downloads the tiles of the campus once per session (zoom 15 to 17, around 50 tiles). Without internet, applyConnectivity puts the map in cache-only mode with setUseDataConnection(false), so it stops wasting requests. MapView receives isOnline from the online state that MainActivity already had, shows the OfflineMapNotice (“Offline · showing saved map areas”) and goes back to normal by itself when the connection returns. The detail map uses the same persistent cache.

Partner report. Strategy: network falling back to cache. If the request fails and there is a saved copy, PartnerReportRepository.load emits that copy marked as refreshFailed, and the screen shows “Offline · showing saved data from X ago” instead of an error. If there is no saved copy, the user sees a connection error message.

For example, a student opens the Map tab on campus Wi-Fi and moves around the campus:

The tiles are saved on the phone and the campus area is downloaded in the background.
Later, the student turns on airplane mode and opens the Map tab again.
The banner “Offline · showing saved map areas” appears and the campus map is still visible, without waiting.
When the phone reconnects, the banner disappears and the map loads new tiles by itself.

## Flutter
#### Saved, Detail and Search screens (Sofía Alcalá)  
To make my features useful even when the phone loses its connection, I applied eventual connectivity to three views: Search, Saved and Restaurant Detail. In each one, the user can keep using the main functionality without internet, the app explains what is happening and what can still be done, and everything done offline is sent automatically when the connection comes back.

### Detecting the connection
I created a `ConnectivityService` that listens to the connectivity Stream of the `connectivity_plus` package, which emits a new value every time the phone switches between Wi-Fi, mobile data or no connection. The service keeps the current state in a `ValueNotifier<bool>` called `isOnline`, so any screen can react to it. When the service detects that the connection has just returned, it waits three seconds (the network sometimes needs a moment before it really works) and then sends the pending analytics events, sends the pending saved changes and refreshes the saved list from the backend. This is the only connectivity listener in the app, so the profile changes that a teammate keeps offline are also synchronized from this same point.

To tell the user they are offline, I created a reusable `OfflineBanner` widget. It listens to `isOnline` and only appears when there is no connection. It is not a generic "no connection" message: each view passes its own text, explaining what the user can still do there. For example, if a student walks into a classroom with no signal, the banner appears at once in the screen they are using, and it disappears by itself when they walk out and the phone reconnects.

### Search
Strategy: always offline + save locally and sync. Search does not need the internet to work, because the filtering runs in an isolate over the restaurants stored on the phone. Without a connection, the user can still search exactly as usual, and the banner explains that the results come from the restaurants on the phone. When a search returns no results, the app tries to send it to the backend for the zero-result search business question. If there is no connection, the search is saved in the Hive queue instead of being lost, and it is sent automatically when the connection returns.  

For example, a student with no signal can type "sushi" and still find the sushi restaurant. If they then search for "tamales", which no restaurant offers, the app shows no results and keeps the search in the queue. A few seconds after the phone reconnects, "tamales" appears in the search gaps of the analytics dashboard, as if it had been sent at the moment.

### Saved
Strategy: network falling back to cache + save locally and sync. When the user opens Saved, the app first shows the list stored in the local sqflite database, and then tries to update it from the backend. Without internet, the user still sees their saved restaurants from the last sync, together with the time of that sync ("Synced at"), so they know how recent the information is. The user can also save or remove restaurants while offline. Each change is applied locally at once and written to a `pending_saved_changes` table in sqflite, and the screen shows how many changes are waiting to sync. When the connection returns, the pending changes are sent to the backend in the same order they were made, and only after that is the list downloaded again. This order matters: if the app downloaded the list first, it would overwrite the changes that had not been sent yet. For example, if a student synced at 10:15 and lost the connection, the Saved screen still shows their places with "Synced at 10:15". If they remove Starbucks and save Cosechas while offline, both changes appear right away and the screen says "2 changes waiting to sync". When the connection returns, the counter disappears, "Synced at" shows the new time, and the backend has exactly the same list.

### Restaurant Detail
Strategy: save locally and sync. In the detail screen, the save button keeps working without internet. Instead of undoing the change and showing an error, the app keeps it on the phone and tells the user: "Change kept on this phone. It will sync when you're back online." The banner at the bottom also warns that the crowding level and ratings may be outdated, since they come from the backend. The events of my Type 2 business question (checking the occupancy and tapping "Get directions") are also kept in the Hive queue if they cannot be sent, so no data is lost for the analytics. For example, a student in an area with no signal opens La Puerta, sees its last known crowding level with a warning that it may be outdated, and saves it for later. The bookmark stays marked, and La Puerta is already in their Saved list. If they also tap "Get directions", that decision to go is counted in the business question once the phone is online again.

### What happens when the connection returns
When the phone is online again, without the user doing anything:
1. The banners disappear.
2. The queued analytics events are sent.
3. The pending saved changes are sent in order.
4. The saved list is downloaded from the backend, and "Synced at" shows the new time.

The pending changes are stored on the phone, so they are not lost even if the user closes the app while offline. They are sent the next time the app opens with a connection. For example, if a student saves a restaurant in airplane mode, closes the app and opens it hours later with Wi-Fi, the change is sent as soon as the app starts. When the user logs out, the pending changes are deleted, so they are never sent with another person's account.

#### Onboarding survey, Map and restaurant list (Camilo Tellez)

My features had three cases where the connection could fail, and I handled each one with the strategy that made more sense for it.

**Onboarding survey events. Strategy: save locally and send when the connection returns.** The survey sends an event when the user starts it, when they move to each step and when they finish it. These events are what my Sprint 2 BQ uses to calculate the completion rate. Before, if the student filled the survey without internet, those events were lost and the rate came out lower than it really was. Now, if sending an event fails because of the network, it is saved in the same Hive queue (`PendingEvents`) that Sofía created, and it is sent automatically when the connection comes back, using the same connectivity listener. If the server answers with an error (for example, a 400), the event is not queued, because sending it again would fail the same way and would block the events behind it.

**Completion rate banner. Strategy: network falling back to cache.** The welcome step of the survey and the Profile screen show "X% of students complete this survey". Before, this banner simply disappeared without internet. Now, every time the rate is downloaded, it is saved on the phone, and without connection the app shows the last value with the text "Offline · last updated X ago", so the user knows it may not be the latest number.

**Map and restaurant list.** The restaurants now come from the backend, so the app keeps the last list it downloaded and shows it when there is no internet (explained in Local Storage). The Map tiles are also kept on the phone for 7 days (explained in Caching), so the campus map can still be seen offline. The busy-place recommendation events of my BQ use the Hive queue too.

For example, a student registers while on campus Wi-Fi, but loses the signal in the middle of the survey. They can finish it normally. When the phone connects again, the "step" and "completed" events reach the backend, and the completion rate counts them as if they had been sent at that moment. If they then open Profile in airplane mode, they still see "76% of students complete this survey · Offline · last updated 2 h ago".

<img width="300" alt="Completion rate in Profile with airplane mode on" src="images/camilo-s3-profile_rate_offline.png" />
<img width="300" alt="Map opened in airplane mode after closing the app" src="images/camilo-s3-map_offline_coldstart.png" />

#### Reviews, writing a review, crowding reports and login (Juan Felipe Ochoa)

My views did not detect the connection: without internet, the user filled a form, tapped the button and only saw an error after the 5 second timeout. That is the "unclear behavior" anti-pattern from class. Now each view checks `ConnectivityService.isOnline` (the listener Sofía created) before the user acts, and each one has its own offline behavior instead of a generic message. Login also needed one more change: the connectivity listener only started inside the main app, so I start it in `AuthGate`, and the login screen also knows when there is no connection.

**Reviews list. Strategy: network falling back to cache.** The app always asks the backend for the newest reviews, and every answer is stored in a local SQLite database (cached on network response). Without internet, the screen shows the stored copy with the banner "You're offline. Showing reviews saved on <date>", so the user knows how old the information is. The "Retry" buttons ignore the memory cache and always try the backend.

**Write review. Strategy: network only, with the form kept.** A review has to reach the server to count, so it is not queued. Offline, the form can still be filled, a banner says "You're offline. Your answers stay here: you can send the review when you're back online", and the submit button is disabled with the reason. When the connection returns, the button is enabled again on its own.

**Crowding report. Strategy: network only, on purpose.** A crowding report describes how busy a place is right now. A "Busy" sent 40 minutes later would show other students a situation that already ended, so it is never queued. Offline, the dialog explains this instead of showing the three options, and if the connection comes back while it is open, the options appear.

**Login. Strategy: early detection.** Offline, a banner explains that logging in and creating an account need internet, and the button is disabled until the connection returns. A saved session is still restored offline, as in Sprint 2.

**Ratings on the restaurant cards. Strategy: generic fallback.** If the app starts without internet, the ratings have not been downloaded yet. Before, every card said "New", which means "no reviews" and was false. Now the card shows "—" (unknown) until the ratings load, and "New" only appears when the backend confirms that a place has no reviews.

| Id | Event | System response | Anti-patterns avoided | Caching + retrieving strategy | Storage | Stored data |
|---|---|---|---|---|---|---|
| JF-1 | The user opens the reviews of a place without internet | Shows the local copy with the date it was saved | #4 lost content, #3 non-informative message | Network falling back to cache + cached on network response | SQLite (sqflite) | Rows: restaurant meta and reviews |
| JF-2 | The user writes a review without internet | Keeps the form, disables "Submit" with the reason and enables it again when the connection returns | #7 unavailable after recovery, #8 unclear behavior | Network only | None (form state in memory) | n/a |
| JF-3 | The user reports the crowding level without internet | Explains why reports need internet and does not queue it | #5 non-existent result notification, #8 unclear behavior | Network only (on purpose) | None | n/a |
| JF-4 | The user tries to log in without internet | Banner and disabled button, enabled again when the connection returns | #3 non-informative message, #7 unavailable after recovery | Network only (a saved session is restored offline) | flutter_secure_storage (session, by Camilo) | Key-value <String, String> |
| JF-5 | The app starts without internet and the ratings are not loaded | Shows "—" instead of a false "New" | #4 lost content | Generic fallback | None | n/a |
| JF-6 | The user opens Profile without internet | Shows the last decision time saved for this account with "Offline · last updated X ago" | #4 lost content, #3 non-informative message | Network falling back to cache | SharedPreferences (key per user) | Key-value <String, String> (JSON) |
| JF-7 | The user opens the in-app directions without internet | The map (cached tiles), the live GPS position and the distance still work; only "Open in Google Maps" needs internet, and the screen says so | #4 lost content, #6 redirection without connectivity check | Cache falling back to network (map tiles, Camilo's 7 day cache) + local GPS | flutter_map tile cache | Images (tiles) |

For example, a student in a classroom with no signal opens the reviews of La Puerta, which they read yesterday. They see them with "saved on Oct 29". They start writing their own review, the button explains that it needs internet, and when they walk out and the phone reconnects, they send it without filling the form again. If they try to report the crowding level from inside the classroom, the app explains why it can't be reported.

<img width="250" alt="offline-write-review png" src="https://github.com/user-attachments/assets/89491c46-c5ff-4cab-8af2-0a4294563088" />
<img width="250" alt="offline-crowding png" src="https://github.com/user-attachments/assets/ee85ca2a-4e4d-4dfa-90d3-f9358388c076" />
<img width="250" alt="offline-login png" src="https://github.com/user-attachments/assets/626f2f7d-5f6c-42a9-8e1f-4a32f926647c" />

Known limitation: `connectivity_plus` detects whether the phone has a network, not whether it has internet. On a Wi-Fi network without internet the views look "online", and the previous timeout with a clear message is still the fallback.

[Back to top](#table-of-contents)

# Local Storage Strategies

## Kotlin

### Home filters (Alejandro Franco)

The filters of Home (active category, “Open now”, “Saved only”, price range and minimum rating) only lived in memory, so they were lost when the app closed and also when the user changed tabs. Strategy: SharedPreferences for the Home filters. The class HomeFilterStore saves them in the campus_eats_home_filters file, following the same convention as SessionStore. The write is asynchronous (edit {} uses apply()), and the minimum rating is saved as text so that no precision is lost with a Float. MainActivity loads the saved state once in savedHome, and HomeView receives it with initialCategory and initialFilters. Every change is saved from a LaunchedEffect and also updates savedHome, so the filters survive a tab change too. If the saved category no longer exists in the catalog, the app goes back to “All”, and when the user logs out homeFilterStore.clear() deletes the filters so the next user does not inherit them.

I chose SharedPreferences because these are a few small values that are always read and replaced together. A Room table would have required a new entity and a database migration for no benefit.

For example, a student sets Home to “Open now” with a minimum rating of 4.0:

The student switches to the Map tab and comes back: the filters are still applied.
The student closes the app completely and opens it again: Home shows the same category and filters.
The student logs out and another user logs in: Home starts clean, because the file was cleared.

### Room local database for offline persistence (Jeronimo Vasquez)

I replaced the application's previous SharedPreferences-based storage for structured content with **Room**, which uses a SQLite database on the Android device. This local database is not the same as our shared PostgreSQL database in Supabase. PostgreSQL is the central source of truth accessed through FastAPI, while Room keeps a persistent copy of data that the application can read without an internet connection. The local file is `campus_eats_local.db`.

The database includes `cache_documents` for restaurant and catalog JSON with a `fetchedAt` timestamp, `reviews` for downloaded restaurant reviews, `crowding_reports` for occupancy information, `saved_restaurants` for favorites, `recent_searches` for up to five recent searches, and `profile` for the survey preferences and a `pendingSync` indicator. The subsequent eventual-connectivity work added an `outbox` table and a Room schema migration from version 1 to version 2. The session token and user identification remain in `SessionStore` using SharedPreferences, because the session mechanism was intentionally kept separate.

The implementation consists of `data/local/Entities.kt`, `AppDao.kt`, `AppDatabase.kt`, `LocalStore.kt`, `RoomDocumentCache.kt` and the migration helper `LegacyPreferencesMigration.kt`. Room DAOs provide `suspend` operations so the UI does not read structured data synchronously from a composable. `LocalStore` acts as a facade for the repositories and screens. List replacement operations run in transactions to avoid leaving partially replaced data in the database. At startup, old data from the previous preferences implementation is imported into Room only once, allowing existing users to keep survey and saved data when updating the app.

For example, a user who previously loaded CampusEats with internet can reopen the app in airplane mode and still see cached restaurants, saved places and their profile. If there is no local content at all and the first launch has no network access, the app shows a connection error and offers a **Try again** action rather than displaying unexplained empty content. On logout, the user's profile and saved entries are cleared while shared restaurant and catalog data may remain cached on the device.

I chose Room because these features require structured, persistent records, typed DAOs and transactions. Restaurant and catalog payloads are stored as JSON documents to reuse the existing parsers rather than unnecessarily normalizing menus and configuration into numerous local tables. Room also provides the foundation used by the caching and eventual-connectivity strategies.

### Encrypted Session Storage and Migration (Kevin Hernandez)

In the previous architecture, the user's session token (JWT) and profile data were stored in plain text using the standard Android `SharedPreferences`. This represented a significant security vulnerability, as anyone with physical access to a rooted device or application data extraction tools could potentially read the token and take over the user's session. To improve the application's security the `SessionStore` was upgraded to use `EncryptedSharedPreferences` from the `androidx.security:security-crypto` library. This ensures that both the keys and the values are encrypted using AES256-GCM, with the master key backed securely by the Android Keystore. As part of this upgrade, a strict Zero-Trust approach was implemented: a deliberate decision was made **not** to migrate legacy plain-text tokens. Instead, during initialization, the `SessionStore` actively locates and permanently destroys the old unprotected file. This intentionally invalidates all previous sessions, forcing users to re-authenticate. This revocation strategy ensures that any potentially compromised plain-text tokens are instantly neutralized, guaranteeing that only newly issued, cryptographically secure sessions exist on the device going forward.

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

- The user opens Saved with internet, and it shows "Synced at 13:03".
- Later, the user opens the app without internet.
- The list comes from sqflite, and the text still says "Synced at 13:03", which tells the user that the list was last updated at that time.  

<img width="327" height="750" alt="image" src="https://github.com/user-attachments/assets/689d3af8-5bb7-4e35-b978-99be358daa9f" />  

##### Strategy 3: Hive (key-value database) for pending analytics events

The class `PendingEvents` opens a Hive box called `pending_events`. When sending an event of my BQs fails (a search without results, an occupancy check or a "Get directions" decision), instead of losing it, the app stores in the box the backend path, the data and the time it happened. When the app opens, `sendAll()` goes through the box in order and sends each event, deleting it only after the backend confirms it was received; if one fails, it stops and keeps the rest for the next attempt. A flag prevents sending the same events twice at the same time.

I chose Hive because each event is a simple map with no relations, and Hive stores maps directly without defining tables. Using one generic queue (path + data) also lets every BQ use the same mechanism.

An exmaple of this would be:

- The user searches for "ramen" without internet and presses Enter.
- The request to the backend fails, so `.catchError` stores the event in the Hive box.
- The user closes the app.
- The next time the app is opened with internet, `sendAll()` sends "ramen" to the backend and deletes it from the box.
- "ramen" now appears in the search gaps report.

#### Session, restaurant list and completion rate (Camilo Tellez)

I used two different tools, depending on how sensitive the data is.

##### Strategy 1: flutter_secure_storage for the session

The session token (JWT) and the user data are saved by `SessionStore` (`lib/services/session_store.dart`) using `flutter_secure_storage`. On Android this encrypts the values with a key that lives in the Android Keystore, so another app or someone who copies the app's files can't read the token. Before this change, the token was in SharedPreferences as plain text. To avoid logging everybody out after the update, the first time the app opens, `SessionStore` checks if there is an old session in SharedPreferences: if there is one, it moves it to secure storage and deletes it from SharedPreferences. On logout, both places are cleared.

I chose secure storage only for the session because it is the only sensitive data. With that token anyone could act as the user, while the rest of the local data (restaurants, saved places) is not secret.

An example would be:

- A student logged in with the old version of the app.
- They install the new version and open it. `SessionStore` finds the old token, moves it to secure storage and deletes the plain copy.
- The student is still logged in and doesn't notice anything, but the token is now encrypted on the phone.

##### Strategy 2: SharedPreferences for the restaurant list and the completion rate

When `RestaurantService` downloads the restaurants from `GET /restaurants`, it saves the JSON response in SharedPreferences under `restaurants_cache_v1`. The next time the app opens, it first shows that saved list and then asks the backend for the new one (cache then network). This way Home, Map, Search and Saved have restaurants to show even without internet, and the search isolate always has a list to filter. The completion rate of the survey is saved the same way (`onboarding_completion_rate` and the time it was downloaded).

I chose SharedPreferences because in both cases it is a single value that is always read and replaced as a whole. I don't need to search inside it or change one restaurant at a time, so a database would add complexity without any benefit. Keeping the backend JSON as it arrives also lets me use the same `Restaurant.fromJson` for the cache and for the network.

An example would be:

- The student opens the app with internet: the restaurants arrive from the backend and are saved on the phone.
- The next day they open it in a classroom with no signal.
- Home and the Map show the restaurants right away from SharedPreferences, and the request to the backend fails without affecting the screen.

Home after closing the app and opening it again in airplane mode (the restaurants come from the cache):

<img width="300" alt="Home in airplane mode with the cached restaurant list" src="images/camilo-s3-home_offline.png" />

#### Reviews (Juan Felipe Ochoa)

##### Strategy: sqflite (relational database) for the reviews

Before, the reviews were kept only in memory, so after closing the app a student without internet could not see the reviews of places they had already opened. I created `ReviewsDb` (`lib/services/reviews_db.dart`), a SQLite database with its own file (`reviews_cache.db`) and two tables: `restaurant_reviews_meta`, with the rating, the number of reviews and the time of the last sync, and `reviews`, with one row per review. Each review references its restaurant with a foreign key, and an index on (restaurant, date) returns the reviews already ordered from newest to oldest.

I chose a relational database because the data is structured: one restaurant has many reviews, every review has the same fields, and the app always reads them by restaurant and ordered by date. SharedPreferences works for single values, like the restaurant list Camilo stores, but not for a list that is read and replaced per restaurant. I used a separate file instead of the `LocalDb` of Saved so that the two modules never share migrations.

Three decisions protect the data:
- Every save runs in **one transaction**: the old copy is deleted and the new one inserted together, so if the app closes in the middle, the phone keeps the previous complete copy instead of half a list.
- The database is opened only once, even if two screens ask for it at the same time.
- The reviews include other people's names, so the database is **deleted on logout**, and the next account never sees them.

`read()` returns the same JSON shape the backend sends, so the app reuses `Review.fromJson` and `RatingSummary.fromJson` for the network and for the local copy. The diagram in Caching Strategies shows where this database fits in the order of the levels.

An example would be:
- The student opens the reviews of Cosechas with internet; the answer is saved in SQLite.
- They close the app completely.
- The next day, in airplane mode, they open those reviews again: they appear right away with "You're offline. Showing reviews saved on Oct 29".

<img width="412" height="648" alt="offline-reviews-saved png" src="https://github.com/user-attachments/assets/f502a3b9-33a1-43cd-9847-b6aedfd60290" />


[Back to top](#table-of-contents)

# Multi-threading Strategies

## Kotlin

### Today’s Pick on Home (Alejandro Franco)

In Compose, the body of a composable runs on the main thread, and it runs again on every recomposition. The recommendation of “Today’s Pick” was calculated there with recommend(...), which goes through the reviews once per restaurant. Typing in the search field or changing the category recalculated it each time, and with many restaurants and reviews the screen could stutter.

Strategy: Kotlin coroutines with Dispatchers.Default. I moved the calculation to produceState with withContext(Dispatchers.Default), so it runs on a background thread from the CPU pool. The keys of the state are the restaurants, the profile, the reviews, the crowding reports and the distances, so when any of them changes the running calculation is cancelled and a new one starts. Since reviews and crowding are mutable Compose state, I copy them with toList() and toMap() before passing them to the other thread, which avoids race conditions and gives keys that can be compared by value. The distances to each restaurant are also wrapped in remember(userLocation, restaurants) so they are not recalculated on every recomposition. While the new result is being computed, the previous pick stays on screen, so there is no flicker.

For example, a student changes the category on Home:

The screen redraws right away and the main thread stays free for scrolling.
produceState cancels the previous calculation and starts a new one on a DefaultDispatcher-worker thread.
The recommendation is scored against the profile, the reviews, the crowding and the distance.
When it finishes, the new “Today’s Pick” replaces the old one on the main thread.


### Parallel startup and bounded review requests (Jeronimo Vasquez)

In Kotlin, I use coroutines to keep network and database work away from UI rendering. `HttpRemoteApi.request` performs HTTP operations in `withContext(Dispatchers.IO)`, while Room exposes suspending DAO operations. UI state is updated from lifecycle-aware coroutine scopes such as Compose scopes and `viewModelScope`, rather than changing Compose state directly from a background worker.

Previously, startup could wait for profile, restaurant and catalog requests one after another. In `MainActivity.kt`, `loadRemote()` now launches independent tasks concurrently: profile synchronization, restaurants with rating summaries, catalog options and saved restaurants. Once restaurant identifiers are available, review refresh and occupancy refresh can also run concurrently. This reflects a dependency-aware strategy: independent requests run in parallel, but work that depends on restaurant IDs waits until those IDs exist. If local Room data is available, the app can display it before these remote operations finish.

For review refresh, `ReviewRepository.revalidateAll()` uses `async` with a `Semaphore(4)`, limiting the application to four simultaneous requests instead of requesting every restaurant's reviews sequentially. It only fetches reviews whose TTL has expired. A failure for one restaurant does not force all other review responses to be discarded. This improves perceived performance without launching an unbounded number of HTTP requests.

Concurrency also requires controlling shared state and cancellation. The analytics tracker protects its in-memory queue with `synchronized`; the outbox flusher uses a `Mutex` to prevent duplicate simultaneous flushes. An existing refresh guard prevents multiple stale refresh operations from overlapping when the app resumes. `CancellationException` is rethrown instead of being absorbed by general error handling, and the analytics ViewModel cancels its scope in `onCleared`.

For example, when a user opens CampusEats, restaurant and catalog data can be loaded at the same time instead of waiting for one another. Later, several sets of reviews can be downloaded at once while the interface remains interactive. We chose structured coroutines and bounded parallelism rather than manually creating threads, so work can be cancelled and its concurrency is controlled.

### Parallel Outbox Synchronization (Kevin Hernandez)

The initial eventual connectivity implementation processed the Outbox queue strictly sequentially to preserve the chronological order of user actions. However, this created an innecesary bottleneck causing a server error in one domain to halt the entire synchronization process, delaying independent pending actions like favorites or reviews. To optimize performance, the `OutboxFlusher` was refactored to group pending requests by their `OutboxKind`. Using a `coroutineScope`, the flusher now launches an independent concurrent coroutine for each category. This multithreading approach maintains strict sequential ordering within each specific domain preventing race conditions like deleting a favorite before saving it while allowing different domains to synchronize simultaneously. A thread-safe `Collections.synchronizedSet` and internal `Mutex` locks were introduced to safely aggregate the success and failure counts from the parallel coroutines. This drastically reduces the total synchronization time upon network reconnection and isolates domain-specific network failures, elevating the robustness of the optimistic UI experience. In the screenshot you can see how once the connection is restored the coroutines for the different kinds are sent almost at the same time.

<img width="1623" height="133" alt="image" src="https://github.com/user-attachments/assets/de1634f6-6705-42b3-aa10-f4c180a0c746" />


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
The user types “ensaladas,” presses Enter, and “No results” appears. The user can continue using the app normally right away. The user doesn’t see anything else, since the request to the server happens “behind the scenes.”
Here’s what happens behind the scenes, step by step:
- The user presses Enter after typing “ensaladas”
- The app sees that there are no results.
- The app sends a message to the server: “Someone searched for ‘ensaladas’ and found nothing.”
- It doesn’t wait for the response: the screen continues to function normally. This is achieved using Future + async/await.
- A moment later, the response from the server arrives, and that’s when the handlers kick in:
- If the server said “saved” → .then → it prints “Logged zero-result search.”
- If there’s no internet connection or the server doesn’t respond within 10 seconds → .catchError → it prints “Could not log…”, and the app doesn’t crash.  
<img width="327" height="750" alt="image" src="https://github.com/user-attachments/assets/56ec825b-1a16-44d3-883a-a6a151788178" />  

<img width="640" height="37" alt="image" src="https://github.com/user-attachments/assets/8068d9d3-5e23-424c-a832-7f1b7a2862dd" />  

<img width="327" height="750" alt="image" src="https://github.com/user-attachments/assets/23e18fcf-0d7c-453d-a7d9-863e5ebc4373" />

<img width="1369" height="78" alt="image" src="https://github.com/user-attachments/assets/be3e5346-8e11-4755-880f-b011ff123c34" />

### Map match scores (Camilo Tellez)

#### Strategy: Isolate for the match score

To calculate the match score of each restaurant, `PreferenceMatcher` has to go through the whole menu: it reads the names and descriptions looking for dietary keywords and foods the user doesn't like, and it reads the prices to compare the cheapest item with the user's budget. Then it adds the distance, the rating and the wait time. At first this ran inside the `build()` of the Map, on the main thread, every time the screen was redrawn. The Map redraws a lot, because the GPS sends a new position while the user walks, and now that the restaurants come from the backend the list can keep growing.

I moved this work to a separate isolate with `PreferenceMatcher.scoreAllInBackground`, which uses `Isolate.run`. The isolate receives a copy of the restaurants, the survey answers and the distances, computes all the scores and returns them. The Map saves the result in its state and only computes it again when something that changes the score happens: the user edits the survey, the GPS position changes or a new restaurant list arrives. Each run has a number, so if an older run finishes after a newer one, its result is ignored. While the first result is not ready, the Map shows the normal banner (closest open place), so the screen never waits.

It is CPU work and not waiting for the network, so a `Future` alone would still run it on the main thread. That's why it needed an isolate. I also added a test that checks that the isolate gives exactly the same scores as the normal function.

##### Example
- The student opens the Map while walking to the ML building.
- The GPS sends a new position every few meters.
- Each time, the main thread only redraws the pin and the distances, and the isolate calculates the new scores in parallel.
- When it finishes, the banner updates to "Best match for you: Cosechas · 82% match". The map can still be moved and zoomed the whole time without freezing.

### Reviews summary (Juan Felipe Ochoa)

#### Strategy 1: Isolate to decode and summarize the reviews

The reviews screen shows an average bar for each of the 4 categories and the dietary options most mentioned by reviewers. Before, these numbers were calculated inside `build()`, on the main thread: four loops over every review for the averages and another one for the diets, repeated every time the screen was redrawn. On top of that, the JSON with up to 50 reviews was decoded on the main thread too.

Now `ReviewService` receives the raw JSON text (`ApiClient.getRawJson`) and sends it to a background isolate with `Isolate.run`. The isolate decodes it, builds the `Review` objects and calculates the 4 averages and the top 5 diets in **one pass** over the list. It then returns everything ready to draw. The local SQLite copy goes through the same function in an isolate. The functions that run inside the isolate (`digestReviewsJson` and `digestReviews`, in `lib/services/reviews_digest.dart`) are top-level, because an isolate does not share memory with the main thread: it receives a copy of the text and returns a copy of the result.

#### Strategy 2: Future with async/await for the waiting

The request to the backend and the SQLite reads and writes are not CPU work: the app is only waiting. For them I used `Future` with `async/await`, which keeps the main thread free while waiting, so an isolate there would only add the cost of creating it. The rule I followed is the one from the performance class: CPU work goes to an isolate, and waiting for the network or the disk goes to a Future.

##### Example
- The student opens the reviews of La Puerta.
- The main thread sends the request and keeps drawing the screen while it waits (Future).
- When the answer arrives, the isolate decodes it and calculates the averages and diets.
- The screen draws the result. If the student scrolls or a badge updates, the averages are not calculated again.

I added tests in `test/reviews_digest_test.dart`, including one that runs the function inside `Isolate.run` and checks that the result is the same.

<img width="907" height="592" alt="test-digest png" src="https://github.com/user-attachments/assets/85045191-5aa9-4736-a298-04daf282e07d" />


[Back to top](#table-of-contents)

# Caching Strategies

## Kotlin

### Partner report (Alejandro Franco)

The partner report is an expensive aggregation in the backend (visits, reviews and complaints for two periods), so it is worth not asking for it every time. Strategy: disk cache with a TTL + stale-while-revalidate. PartnerReportRepository reuses the cache that the app already had (DocumentCache, CachePolicy, CacheTtl and CacheKeys) and adds CacheTtl.PARTNER_REPORT of 15 minutes. The method load returns a Flow that first emits the saved copy and then, only if the copy is older than 15 minutes or the user taps “Refresh”, asks for a new one and emits it. The cache key has the schema version, the user, the restaurant and the period (partnerReport(userId, restaurantId, days)), so each period has its own entry and another account cannot read a restricted report left on the phone.

Only successful responses that were already parsed are saved, so a 403 error or a corrupted answer is never stored, and a damaged copy is deleted and requested again. The screen tells the user where the data comes from: “Updated just now”, “Saved data · X min ago” or “Offline · showing saved data…”. This makes the report open instantly, reduces the load on the backend and keeps it available without internet.

For example, a restaurant manager opens the report of La Puerta for the last 30 days:

The first time, the report is downloaded and saved, and the screen says “Updated just now”.
The manager leaves and comes back five minutes later: the report appears at once with “Saved data · 5 min ago”, without any request to the backend.
The manager taps “Refresh”: a new request is sent and the text goes back to “Updated just now”.
The manager changes to the last 7 days: that period has no copy yet, so it is downloaded and saved in its own entry.


### Stale-while-revalidate caching with TTL (Jeronimo Vasquez)

For caching, I implemented a **stale-while-revalidate** strategy backed by Room. When the app starts or comes back to the foreground, it first displays any locally stored data and then checks whether each resource is still fresh. A resource is fresh if the elapsed time since its last successful download (`fetchedAt`) is lower than its assigned **TTL (time to live)**. If it has expired, the app attempts to refresh it from FastAPI. If the network fails, it keeps displaying the previous cached value even though it is stale, instead of clearing the screen.

The implementation uses `data/cache/CachePolicy.kt`, a shared `DocumentCache` abstraction, and `data/local/RoomDocumentCache.kt`. The cache uses versioned keys such as `restaurants.v1`, `catalog.v1` and `reviews.v1.<restaurantId>`, allowing a future payload format change to invalidate incompatible old entries. `CachePolicy` accepts an injectable clock, which lets unit tests simulate time passing without actually waiting. Invalidating a cache entry changes its freshness status; it does not immediately delete the visible information.

Different resources have different TTLs according to how quickly they change:

| Resource | TTL | Reason |
|---|---|---|
| Catalog | 24 hours | Options and campus configuration rarely change |
| Restaurants | 1 hour | Menus, prices and schedules change relatively slowly |
| Review summaries | 10 minutes | Scores can change when reviews are submitted |
| Reviews for an individual restaurant | 10 minutes | Only expired restaurant reviews need refreshing |
| Occupancy | 2 minutes | Crowding information changes frequently |

For example, if the user returns to the app after five minutes, the restaurant catalog can still be considered fresh, but occupancy will be expired and should be fetched again. When a user posts a review, the application invalidates the review list for that restaurant and the rating summary; when the user reports occupancy, it invalidates occupancy. The `refreshStale()` mechanism runs when the app returns to the foreground and avoids overlapping refreshes, so TTLs continue to matter after the initial launch.

This policy reduces unnecessary network requests and makes the application responsive even under poor connectivity. It also has limitations: the backend does not currently provide ETag-based conditional responses, so an expired resource is downloaded in full, and the TTL values are constants in the client. The caching report also identifies a possible timing window where a review's freshness marker may be updated before its data has finished being stored in Room; this should be tested and improved if needed.

### Manual Cache Invalidation and State Transparency (Kevin Hernandez)

In order to give users control over the `DocumentCache` and provide transparency regarding data freshness, two complementary strategies were implemented. First, a manual Pull-to-Refresh mechanism was integrated into the `HomeView` using Jetpack Compose Material 3 components. When triggered while online, this mechanism passes a forced flag to the repositories, bypassing the automatic Time-to-Live (TTL) policies to fetch real-time data directly from the backend. Second, to maintain user trust when operating offline, a "last_sync" timestamp is saved in the local Room database upon every successful refresh. If the device loses connection, a warning banner dynamically displays the relative age of the cached data using native DateUtils. To guarantee these UI elements react instantaneously, the network connectivity observer in `MainActivity` was re-engineered. The traditional lifecycle listener was replaced with a `LocalWindowInfo.current.isWindowFocused` effect, and the network validation was upgraded to `NET_CAPABILITY_VALIDATED`. This ensures the application accurately detects actual web connectivity the exact moment the Android notification shade is dismissed, eliminating false positives caused by dead cellular connections.

## Flutter
### LRU cache of search results to skip the isolate on repeated searches (Sofia Alcalá)
## Caching – Sofía Alcalá

For caching, I implemented an LRU (Least Recently Used) cache for the search results in the Search screen. Every search runs the filtering in a separate isolate so the screen never freezes, but starting an isolate has a cost: the app has to create a new thread and copy the list of restaurants into it. Users repeat the same searches very often, for example when they delete a letter and type it again, or when they leave Search and come back to look for the same thing. The cache keeps the results of recent searches in memory, so a repeated search is answered immediately without starting a new isolate.

### How the LRU cache works
I created a generic `LruCache<K, V>` class in `lib/utils/lru_cache.dart`, built on a `LinkedHashMap`, which remembers the order in which its entries were used. The cache has a maximum size of 20 searches. When a search is read from the cache, it is moved to the end as the most recently used one. When a new search is added and the cache is full, the entry that has gone the longest without being used is removed. This keeps the memory used by the cache limited, while keeping the searches the user repeats the most. For example, if a student often searches for "coffee" and once searched for "pasta", after many other searches "pasta" will be removed first, and "coffee" will stay in the cache because it keeps being used.

### How it is used in Search
Before starting the isolate, the Search screen checks whether the same search is already in the cache. The search text is normalized first (trimmed and in lowercase), so "Sushi", "sushi " and "SUSHI" count as the same search. If the results are in the cache (a cache hit), they are shown right away. If they are not (a cache miss), the app searches in the isolate as before and stores the results in the cache for next time. The results are stored as unmodifiable lists, so they cannot be changed by mistake while they are in the cache. For example, if a student types "caf", the first time the console shows `Search cache miss: "caf", searching in the isolate`. If they erase it and type "caf" again, the console shows `Search cache hit: "caf" (1/20 cached)`, and the results appear without starting a new isolate.  

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/f885ec80-ab9b-4e2e-8fac-5d777a329cb2" />  
<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/9ddee6d0-d206-44a9-a312-51b45ac1e7e0" />  
<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/49d489c3-ccc5-425d-a4f4-06422b1e64f3" />


The cache is static, so it is kept while the app is open, even if the user switches tabs and comes back to Search. It also works without internet, because it lives in memory, so it complements the offline behavior of Search. Searches with no results are cached too, and they are still sent to the backend for the zero-result search business question, since that happens separately when the user presses Enter.

### Why LRU and why search results
I chose an LRU cache because the searches a user repeats are usually the most recent ones, so keeping the most recently used results gives the most hits with a small, fixed amount of memory. Search results were a good fit because they only depend on the search text and the restaurant catalog, so the same text always gives the same results. Since the restaurant catalog now comes from the backend, the cache is cleared every time a new list of restaurants arrives, so it never shows outdated results.

### Map tiles cached for 7 days (Camilo Tellez)

The campus map is made of small images (tiles) downloaded from OpenStreetMap. `flutter_map` already had a cache, but it only reused a tile while the server headers said it was still fresh, which is usually a short time. When a tile expired and there was no internet, the tile failed and the Map showed grey squares instead of the campus.

I created `MapTileCache` (`lib/services/map_tile_cache.dart`), which uses the `BuiltInMapCachingProvider` of `flutter_map` with two settings: `overrideFreshAge` of 7 days, so each tile is considered fresh for a week no matter what the server says, and `maxCacheSize` of 50 MB, so it never takes too much space on the phone. The Map uses it through `NetworkTileProvider`, created once per screen and not on every redraw. The strategy is cache on network response: each tile is saved on disk the first time it is downloaded, and it is read from there while it is fresh.

I chose 7 days because the campus streets and buildings almost never change, so a week-old tile is still correct, and it covers a whole week of classes. With a short TTL we would download the same tiles every day, and the map would fail offline.

For example, a student opens the Map on Monday with internet and moves around campus. On Wednesday they open it again in airplane mode: the campus still shows complete, with the restaurant pins on top, because the tiles are read from the phone.

Map after closing the app and opening it in airplane mode:

<img width="300" alt="Map tiles loaded from the disk cache in airplane mode" src="images/camilo-s3-map_offline_coldstart.png" />

### LRU memory cache with a 2 minute TTL for reviews (Juan Felipe Ochoa)

Every time the reviews screen opened, the app asked the backend again, even if the student had seen those same reviews a few seconds earlier. The old memory map also never removed anything. I created `ReviewsMemoryCache` (`lib/services/reviews_memory_cache.dart`), which sits in front of the network and of the SQLite copy.

**Structure.** I reused Sofía's `LruCache`, which is built on a `LinkedHashMap`. Reading an entry moves it to the end as the most recently used. When a new entry arrives and the cache is full, the first one (the least recently used) is removed. Both operations are O(1). Duplicating that class would have made no sense. What is specific to the reviews is what is stored, how much, for how long and when it is invalidated.

**Parameters.**
- **Key:** the restaurant id, because the reviews are always requested per restaurant.
- **Capacity: 3.** Each entry holds a whole list of up to 50 reviews, much heavier than a list of search results (Search uses 20). With a 2 minute TTL, the memory only helps while the student goes back and forth between the 2 or 3 places they are comparing, and the persistent copy already lives in SQLite. With the 4 restaurants of the catalog, the eviction can also be seen in practice.
- **TTL: 2 minutes.** Reviews change slowly, so asking again within 2 minutes wastes data. A longer time would hide new reviews from other students.

**Invalidation.** Only an answer that came from the network counts as fresh: a copy read from SQLite always tries the backend next time. After the user writes a review, and when they tap "Retry", the app skips the cache and asks the backend, so their new review appears immediately.

```mermaid
flowchart TD
    A[ReviewsListScreen asks ReviewService.fetch] --> B{Fresh entry in the LRU memory cache?<br/>from the network and less than 2 min old}
    B -- yes --> H[Show it without any request]
    B -- no --> C[GET reviews of the restaurant]
    C -- answer --> D[Isolate.run: decode, averages and diets]
    D --> E[Save in the LRU cache and in SQLite]
    E --> H2[Show it]
    C -- no internet --> F{Any entry in the LRU cache, even expired?}
    F -- yes --> G[Show it as an offline copy with its date]
    F -- no --> I{Copy in SQLite?}
    I -- yes --> J[Isolate.run on the stored rows]
    J --> G
    I -- no --> K[Could not load the reviews, with Retry]
```

For example, a student opens the reviews of Starbucks (the console shows `Reviews cache miss`), goes back and opens them again a minute later (`Reviews cache hit: 1 (1/3)`, no request). If they open four different restaurants and return to the first one, it has been evicted and it is requested again. The behavior is covered by `test/reviews_memory_cache_test.dart` (TTL, eviction order and local copies never counting as fresh).

<img width="625" height="100" alt="cache-console png" src="https://github.com/user-attachments/assets/deb3fd8b-f5ea-4d57-b73a-afbefd860260" />

[Back to top](#table-of-contents)

# Sprint 2 Corrections

## Jeronimo Vasquez — Sprint 2 corrections and architectural improvements

### 1. Analytics pipeline and Business Questions

I implemented the Android analytics layer using `AnalyticsGateway`, `AnalyticsRepository`, `AnalyticsTransport`, `AnalyticsViewModel`, installation/session identifiers and UI instrumentation across search, filters, map and app navigation. The design sends user interactions to FastAPI without blocking the main interface. The server accepts and persists the relevant events, allowing analytics queries and supporting the type-2 question about occupancy checks and the Sprint 2 type-3 question about changes to dietary preferences. The original Sprint 2 BQ assigned to me is **“How often do users go back and edit their saved dietary preferences after their first use?”** Its coverage should be demonstrated with the profile-edit event endpoint and the corresponding analytics report; this is separate from my new Sprint 3 section-usage BQ.


### 2. Authentication and persistent session

I integrated user registration, login and session restoration in Kotlin using `AuthRepository`, `AuthViewModel`, validation helpers and `SessionStore`. The HTTP client attaches the JWT as a Bearer token when authentication is required. The login view provides user-facing feedback, and profile/favorites repositories use authenticated endpoints. The backend remains responsible for real authentication decisions; client-side validation only provides earlier feedback, not authorization.



### 3. Sensor, smart feature and context-awareness

The app accesses device location using the Android location API with permission handling and lifecycle-aware updates in `sensor/UserLocation.kt`. That location can be compared against restaurant coordinates to estimate distance. `data/Recommender.kt` evaluates candidates using food preferences, review scores, occupancy, distance and time to provide personalized recommendations. `data/OpeningHours.kt` and `data/MealContext.kt` support open/closed badges and meal-time-aware suggestions. These components cover distinct educational requirements: sensor input, a smart decision-making feature and contextual adaptation.


### 4. Migration from SQLite to PostgreSQL and Supabase

The previous FastAPI backend used a SQLite database file on a development machine. This was inadequate as a shared, remotely accessible source of truth for several developers and mobile clients. I contributed the migration to **PostgreSQL 16**, with a `DATABASE_URL` configured engine, SQLAlchemy and the psycopg driver. The server now rejects missing or non-PostgreSQL database configurations rather than silently creating another local SQLite file.

Alembic manages versioned schema changes: `0001` created the original 13 tables; `0002` enabled PostgreSQL row-level security; `0003` added the section-event table; `0004` introduced restaurants; `0005` introduced catalog data/options. The commit review also mentions `0006_tag_click_counters.py`; its owner, application status and precise purpose should be verified in the current repository. The import utility reads the old SQLite database in read-only mode, preserves IDs, password hashes and timestamps, compares records against the destination and uses a single transaction so failures can trigger rollback. The original migration report documented 70/70 rows imported correctly into PostgreSQL/Supabase; that historical import does not by itself prove the newest schema has been applied in production.

<img width="310" height="667" alt="image" src="https://github.com/user-attachments/assets/cec9f3db-32ed-4911-84ac-be846122889e" />


### 5. Moving hardcoded content to server-managed data

Restaurant names, descriptions, coordinates, hours, menus, categories and other business data now come from `GET /restaurants`. UI option catalogs, survey choices, meal slots/moments, campus configuration, price/rating filter options, dietary categories and occupancy labels come from `GET /catalog`. Review summary information, review records and occupancy are retrieved through their respective endpoints. Home categories and search tags are derived from restaurant data rather than a fixed list. This allows both applications to consume an evolving shared catalog without shipping a new APK for every data adjustment.

Purely presentational items remain in Kotlin, such as interface text, theme and color definitions, time-of-day greetings and certain bundled restaurant images selected by identifiers provided by the server. There are also deliberately fixed UI controls, including the Open and Closed search options.

<img width="1438" height="681" alt="image" src="https://github.com/user-attachments/assets/86fc8488-c734-4851-bc5a-69d40e03181b" />


### 6. Backend deployment on Railway

The deployment design runs FastAPI in Railway while PostgreSQL stays hosted by Supabase. The API is reachable over HTTPS at the configured service URL, and Kotlin's default `apiBaseUrl` was changed in `app/build.gradle.kts` to target the deployed backend. The backend Dockerfile is configured to run Alembic and start Uvicorn using Railway's runtime port. Environment variables include `DATABASE_URL`, `JWT_SECRET` and `ANALYTICS_ADMIN_EMAILS`. This avoids the requirement for every student or evaluator to start FastAPI manually on a laptop. The provided Git history and README show that deployment configuration was committed; actual live availability, variables and migrations must still be checked in Railway and Supabase before reporting a successful production demo.

<img width="1802" height="848" alt="image" src="https://github.com/user-attachments/assets/54708092-523b-4766-9a72-e5b3bb9fb42a" />


## Sofia Alcalá
### 1. Contribution to context-aware functionality ([#23](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/23))
In Sprint 2, the "Open" and "Closed" badges of the restaurants were hardcoded with a fixed value, so they never changed during the day. To fix it, I added an `isOpenNow` property to the restaurant model that reads each restaurant's opening hours (for example, "6:30am - 8:00pm") and compares them with the phone's current time, including schedules that go past midnight. I replaced the fixed value with this property in every screen that shows the status (Home, Map, Saved, Search and Detail), so the badges, the map pins and the "Open" filters now reflect whether each place is actually open at that moment. The fixed value is only used as a fallback when the hours cannot be read.

### 2. Contribution to functionality that uses a sensor ([#24](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/24))
The map screen always showed "Could not get your location" and never asked the user for permission. The cause was that the Android manifest did not declare the location permissions, so the GPS plugin failed before showing the permission dialog. I added the `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` permissions to the manifest. Now the app asks for permission the first time the map is opened, reads the user's real position and uses it to show the distance to each restaurant.

### 3. Contribution to BQ type 2 functionality ([#25](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/25))
I implemented the BQ "How often do users check or inquire about a restaurant's occupancy level before deciding to go?". I added a "Get directions" button to the restaurant detail screen, which opens Google Maps with a walking route and represents the user's decision to go. The app sends two events to the backend: one when the occupancy card is shown in the detail screen and another when the user taps "Get directions". Both are stored in a new `occupancy_events` table together with the user, taken from the session token. A new endpoint, `GET /analytics/occupancy-check-rate`, checks for every decision whether the same user looked at that restaurant's occupancy in the previous 30 minutes, and returns the percentage of decisions made after checking, along with a breakdown by restaurant and a CSV export. The results are shown in a Power BI page connected to the team's database.  
<img width="730" height="416" alt="image" src="https://github.com/user-attachments/assets/f7e20c3d-16d1-4934-a5d6-e7b5157f9845" />


### 4. Contribution to functionality that allows user authentication ([#26](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/26))
Before this correction, passwords only needed at least 8 characters. Now, when creating an account, the password must also include at least one letter, one number and one special character. The rule is validated in the app, to show the error immediately, and in the backend, so it cannot be skipped by calling the API directly. Login was not changed, so users who created their accounts with the previous rules can still sign in.

### Analytics dashboard for my Sprint 2 BQ
**BQ:** What categories of food or restaurants do users search for without getting any results? (Type 3)

The dashboard was built in Power BI and connects directly to the team's shared PostgreSQL database in Supabase, reading the zero-result searches with a SQL query that groups and counts the searched terms. It updates on demand: after a user searches for something with no results in the app, refreshing the report shows the new term immediately. The cards show the most searched term, the number of different terms and the total of searches with no results, and the chart orders the terms from the most to the least searched, so the strongest unmet demand appears at the top.  

<img width="735" height="421" alt="image" src="https://github.com/user-attachments/assets/4bd048fc-933d-4713-8588-55002404bb02" />

## Camilo Tellez
### 1. BQ type 2 answered inside the app ([#44](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/44))
In Sprint 2, my BQ "What percentage of users complete the food preferences survey during onboarding?" was answered only for the team in the dashboard. The feedback was that a Type 2 question has to give the answer to the user inside the app. I created the `SurveyCompletionBanner` widget, which asks `GET /analytics/onboarding-completion` for the rate and shows "X% of students complete this survey". It appears on the welcome step of the survey, so a new student knows that most people finish it, and on the Profile screen above "Retake Food Preferences Survey". The request has a 5 second timeout, and in Sprint 3 I added the offline version described in Eventual Connectivity.

<img width="300" alt="Completion rate banner in Profile" src="images/camilo-s3-profile_rate_online.png" />


### 2. Contribution to the smart feature functionality ([#48](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/48))
In Sprint 2, each member had to contribute to every type of functionality, and I didn't have a contribution to the smart feature. I added the personalized match score on the Map (described in Implemented Features), which connects the preferences survey with the context-aware Map. It has 5 unit tests in `test/preference_match_test.dart`.

### 3. Encrypted session storage ([#46](https://github.com/ISIS3510-S1-G15/App_Flutter/issues/46))
In the Sprint 2 wiki we listed as a limitation that the session token was saved without encryption. I moved it to `flutter_secure_storage` and migrated the existing sessions, so nobody had to log in again (details in Local Storage).

### Analytics dashboard for my Sprint 2 BQ
**BQ:** What percentage of users complete the food preferences survey during onboarding? (Type 2)

The dashboard was built in Power BI and connects to the team's PostgreSQL database in Supabase, reading the onboarding events that the app sends when a new user starts the survey, reaches each step and saves their preferences. The cards show how many surveys were started, how many were completed and the completion rate, which is the answer to the question. The funnel shows how many sessions reached each of the five steps, so the biggest drop between two bars shows the step where users give up and that could be simplified. In this snapshot, all the sessions got to step 3 and one of them left before step 4.

<img width="800" alt="Power BI dashboard of the onboarding survey completion rate" src="images/camilo-s2-bq-type2-dashboard.png" />


## Juan Felipe Ochoa

### 1. Contribution to BQ type 2 functionality ([PR #67](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/67), [PR #80](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/80))
In Sprint 2 I did not have a contribution to a Type 2 business question. In Sprint 3 I implemented "How long does it take, on average, for a user to go from opening the app to selecting a place to eat?", from the Type 2 list of our Sprint 1 deliverable. Following the feedback that a Type 2 question must give its answer to the user, the result is not only in the dashboard: the Profile screen shows each student how long they take to choose a place compared with all students, and it keeps working offline with the last saved value (details in Business Questions).

<img width="300" height="650" alt="profile-decision-time png" src="https://github.com/user-attachments/assets/acf8c9e5-be0d-4a10-ad49-1acc37614708" />

### 2. Contribution to the smart feature functionality 
The crowding indicator, our smart feature, used to keep the reports on each phone, so every student saw only their own reports, and one person could change the level by tapping the same option many times. I moved the reports to the backend ([PR #30](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/30)). The level is now the average of the reports of the last hour, counting only the newest report of each user (at most 10), and the app shows the same level on every screen. Reports older than an hour are treated as "no data", so the app never shows an old "Busy" as if it were current. I did the same for the ratings: they are now calculated by the backend from the real reviews, with one review per user per restaurant.

### 3. Contribution to functionality that uses a sensor ([PR #81](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/81))
In Sprint 2 I did not contribute to a functionality that uses a sensor. "Get directions" used to send the student out of the app to Google Maps. Now it opens a route inside the app that uses the phone's GPS while the student walks. The screen shows the app's own map with the student's position, the restaurant and a line between them, and a panel with the distance and the walking time that updates every time the student moves 10 meters. When they are less than 30 meters away, it says "You've arrived at <restaurant>". I used a straight line on purpose: a real walking route needs an external routing service, which adds another network dependency, while on campus the distances are short, the panel says it is a straight-line distance, and Google Maps is still one tap away for step by step directions.

The GPS listener is created when the screen opens and is cancelled when it closes. It is also paused when the app goes to the background and resumed when the user comes back, so the GPS never keeps working on a hidden screen, which is the location listener leak described in the performance class. If the location permission is denied or the GPS is off, the screen still shows the restaurant and a button that opens the right settings. The screen also works offline: the GPS does not need internet, the distance is calculated on the phone and the map tiles come from Camilo's 7 day cache. The analytics events of "Get directions" are still sent at the moment of the tap, so the business questions of the team that use that button did not change.

<img width="300" height="650" alt="directions png" src="https://github.com/user-attachments/assets/06101fd2-25f3-4ba1-a0ff-64fc6113d782" />
<img width="300" height="650" alt="directions-arrived png" src="https://github.com/user-attachments/assets/5e5dac17-9ac0-49b2-bb30-c98aa02c4db3" />


[Back to top](#table-of-contents)

# Application Releases & APKs

## Kotlin
* Release: The release for sprint 3 is [here](https://github.com/ISIS3510-S1-G15/App_Kotlin/releases/tag/3.0.0)
* APK: The APK for sprint 3 is [here](https://drive.google.com/file/d/17TyVWrZ1sK51VQ4FejflMeTgpnFBlkb_/view?usp=sharing) and [here](https://appdistribution.firebase.google.com/testerapps/1:481002583069:android:d711079114e7ff167c02f4/releases/18409idcso6ng?utm_source=firebase-console)
## Flutter
* Release: The release for sprint 3 is [here](https://github.com/ISIS3510-S1-G15/App_Flutter/releases/tag/v3.0.0).
* APK: The APK for sprint 3 is [here](https://appdistribution.firebase.google.com/testerapps/1:260179493109:android:26c4eab1709ce8664745bc/releases/6gm9qt4n5ntl8?utm_source=firebase-console).

# Ethics Video

* You can find the video [here](https://youtu.be/_XZYyFgcdJ0)


[Back to top](#table-of-contents)
