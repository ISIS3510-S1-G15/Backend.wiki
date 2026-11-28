# Table of contents
- [Value proposition of our app](#Value-proposition-of-our-app)
- [List of all functionalities](#List-of-all-functionalities)
- [New screens for this Sprint](#New-screens-for-this-Sprint)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi-threading-strategies)
- [Caching Strategies](#caching-strategies)
- [Micro-optimization strategies](#Micro-optimization-strategies)
- [Sprint 3 Corrections](#sprint-3-corrections)
- [Application Releases & APKs](#application-releases--apks)
- [Ethics Video](#ethics-video)


#### Disclaimer: all of our Business Questions were implemented on Sprint 3. In this Sprint we corrected some issues but we did not implement any new ones since there were no new Business Questions to implement. To see the corrections skip to Sprint 3 Corrections.
---
# Value proposition of our app

**Campus Eats helps Uniandes students decide where to eat on campus quickly and with confidence: what is open, how crowded it is right now, what fits their budget and diet, and what other students think, all in one free app that keeps working when the connection fails.**

### The problem we solve
There are many restaurants, cafés and snack spots around Universidad de los Andes, but the information to choose between them is scattered across Instagram, WhatsApp groups, Google Maps and word of mouth. Students have short breaks between classes, so they often walk to a place that turns out to be packed, closed or without options for their diet, or they end up repeating the same place because comparing takes too long.

### Who gets value and how
| Who | Their pain | How Campus Eats creates value |
|---|---|---|
| **Students** (main users) | Little time between classes, tight budgets, dietary restrictions, uncertainty about crowds | Find and compare every campus option in one place; see the **real-time crowding level** reported by other students before walking there; get recommendations that match their survey answers, location and the time of day; read and write reviews by category (taste, service, value, diet options) |
| **Students in a hurry** | Spending minutes comparing before deciding | **Today's Pick** (best rated place open right now), the personalized **match score** on the Map, **Top Ranking** by criteria and **Quick Pick**, a one-tap shortcut to the place the student usually chooses at that meal moment, shown only when they take longer than other students to decide |
| **Students with bad connectivity** | Campus Wi-Fi and mobile data are unreliable inside buildings | Reviews, saved places, history, rankings and the map keep working offline. Reviews, saves and other changes made without internet are kept on the phone and sent automatically when the connection returns, and the app always says clearly what is pending |
| **Partner restaurants** | Hard to reach students through generic channels; no visibility of their peak hours | Targeted visibility to a high-volume, repeat-visit student audience, aggregated and anonymous insights such as traffic by time slot and review summaries, and honest feedback from categorized reviews |
| **Our product team** (analytics persona) | Not knowing which features help students decide | An analytics pipeline (FastAPI + PostgreSQL + Power BI) that answers business questions about real usage, for example how long students take to choose a place and whether our shortcuts reduce that time |

### What makes it different from the current alternatives
- **Campus-specific and live:** Google Maps does not know how crowded a campus café is *right now*; Campus Eats does, because students report it and the level is averaged over the last hour.
- **Built around the student's constraints:** budget, diet, meal moment and walking distance shape what the app shows first.
- **Designed for real campus conditions:** offline-first features, so the app is still useful in a basement classroom or with no data plan.
- **Same experience on every phone:** two native mirror apps (Flutter and Kotlin) that share one backend and one design.

### Business model
The app is **free for students**: charging them would block adoption in a budget-constrained audience. Revenue comes from **standard in-app advertising** aimed at food businesses and other advertisers interested in the student population (Sprint 1 decision). Ads are clearly separated from recommendations: Today's Pick, the match score, Top Ranking and Quick Pick are calculated only from ratings, opening hours, crowding and the student's own choices, never from payments. In the future, aggregated and anonymous insights could be offered to partner restaurants as an additional service.

<!-- Team: verify this summary against the original value proposition before submission. -->

---
# List of all functionalities







## Functionalities and design details – Alejandro Franco

#### a. Features

**Sprint 2**

| Feature | Category | Description |
|---|---|---|
| Occupancy indicators on restaurant cards | Answers a Type 2 BQ | The cards of Home, Map and Saved show the crowding status and the Open/Closed badge next to each restaurant, so students can check how busy a place is before deciding where to go. These indicators are the touchpoint used to measure whether occupancy is checked before going. |
| Interactive Campus Map & Location Status | External services (OpenStreetMap) | Campus map backed by OpenStreetMap with a pin for each restaurant. The markers and their info windows show the real Open/Closed status, so students can see nearby options and their state at a glance. |

**Sprint 3**

| Feature | Category | Description |
|---|---|---|
| Anonymous partner report (backend) | Answers a Type 4 BQ | `partner_report.py` adds `GET /analytics/partner-report/{restaurant_id}` and a CSV export, restricted to the emails in `ANALYTICS_ADMIN_EMAILS`. For 7, 30 or 90 days it returns visit volume (detail views, unique visitors and "went there" decisions vs. the previous period), overall sentiment and recurring complaints grouped into seven themes. It never returns names, emails, user ids or comment text, and hides complaints with fewer than three reviews. |
| Partner report screen (Kotlin) | New view | A "Partner report" button in the restaurant detail opens `PartnerReportView`, with a period selector, highlights, the three blocks of the report and a "Refresh" button. Accounts outside the allowed list see a clear access message. *(This screen was removed from the Kotlin app during the Sprint 4 build fixes.)* |

In Sprint 3 I also added one strategy for each technical requirement where it solved a real problem: an offline campus map, persistent Home filters, "Today's Pick" calculated in the background, and a cache for the partner report (sections c to f).

**Sprint 4**

| Feature | Description |
|---|---|
| Recently Viewed (new view) | Replaces a Saved section that only showed fixed restaurants. The Saved tab shows a "Recently Viewed" row with photo, Open/Closed badge, name and rating, and "See all" opens the full History screen. The history groups places by Today, Yesterday and the date, and shows the category, location, how many times each place was viewed and when. |
| Recording views | Every time a restaurant detail is opened, the view is saved on the phone and sent to the backend (`POST /analytics/restaurant-view`) with the real time of the visit. |
| Managing the history | A long-press on a card removes that place and the trash icon clears the whole history, both with a confirmation dialog. The app consumes `GET /me/recent-views`, `DELETE /me/recent-views/{restaurant_id}` and `DELETE /me/recent-views`. |
| Sync status and Refresh | The History screen shows "Updated at HH:mm" (with "· cached" when it comes from the cache), the number of changes waiting to sync, an offline banner and a "Refresh" action. |
| Micro-optimizations | The History model is built with fewer allocations and memoization, the offline merge went from O(n·m) to O(n+m), and Compose skips unchanged rows (`@Immutable`, `contentType`). |

#### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| How often do users check or inquire about a restaurant's occupancy level before deciding to go? | Alejandro Franco (corrected by Sofía Alcalá in Sprint 3) | 2 | 2 | Measures whether the occupancy indicators actually influence where students decide to eat, which justifies keeping and improving them. |
| What type of report based on anonymous reviews (visit volume, recurring complaints, overall sentiment) would be most valuable to offer partner restaurants? | Alejandro Franco | 4 | 3 | Defines an anonymous report per restaurant with visit volume, sentiment and recurring complaints, which could be offered to partner restaurants as a service without exposing any student. |

#### c. Eventual connectivity

**Sprint 3**

| Where | Strategy | Why |
|---|---|---|
| Campus map | Network falling back to cache + prefetch while online | The map was the only feature without connectivity handling: offline it turned gray and kept waiting for timeouts. `OfflineMap` keeps the tiles in a persistent cache (14 days, 100 MB), downloads the campus area while there is internet, switches to cache-only mode when the connection is lost and shows "Offline · showing saved map areas". |
| Partner report | Network falling back to cache | If the request fails and there is a saved copy, the screen shows it with "Offline · showing saved data from X ago" instead of an error. |

**Sprint 4**

| Where | Strategy | Why |
|---|---|---|
| Recently Viewed | Save locally and sync (outbox) + reconciliation with pending changes | Students open restaurants with weak signal around campus. Views, removals and clearing the history are applied on the phone first and queued in the persistent outbox with their real time; WorkManager sends them when the connection returns. Before saving the server list, the pending changes are replayed on top of it, so a removed place never comes back and an offline view is never lost. An offline banner and a "changes waiting to sync" label keep the user informed. |

#### d. Local storage

**Sprint 3**

| Storage | What | Why |
|---|---|---|
| SharedPreferences (`HomeFilterStore`) | Home filters: category, "Open now", "Saved only", price range and minimum rating | The filters were lost when the app closed or the user changed tabs. They are a few small values always read and replaced together, so a Room table would add an entity and a migration for no benefit. They fall back to "All" if the category no longer exists and are cleared on logout. |

**Sprint 4**

| Storage | What | Why |
|---|---|---|
| Room (table `recent_views`, database version 5) | The viewing history: restaurant, view count and last view time, plus the last sync time | The history needs ordering, upserts, deletions and limits, so a relational table fits better than preferences or files. An explicit migration from version 4 keeps existing data, the screens observe a Room `Flow` so both views update at once, writes run in transactions, and only the last 50 places from the last 30 days are kept. It is deleted on logout and is not removed by "Clear cache". |

#### e. Multi-threading

**Sprint 3**

| Where | Strategy | Why |
|---|---|---|
| Today's Pick on Home | Kotlin coroutines with `Dispatchers.Default` (`produceState`) | The recommendation was calculated on the main thread on every recomposition, so the screen could stutter. It now runs on a background thread, the previous calculation is cancelled when its inputs change, and reviews and crowding are copied before being sent to the other thread to avoid race conditions. |

**Sprint 4**

| Where | Strategy | Why |
|---|---|---|
| Building the History model | Coroutines with `Dispatchers.Default` (`produceState`) | Grouping by day, evaluating opening hours and formatting labels ran on the main thread during composition. It now runs in the background, stale work is cancelled ("latest wins") and the model refreshes every minute. |
| History sync | `Mutex` | A view recorded during a sync could be lost when the sync replaced the table. The lock makes "write + enqueue" and "read pending + replace" mutually exclusive, while the network call stays outside the lock. |
| History images | Parallel prefetch on `Dispatchers.IO` limited by a `Semaphore` (3) | While online, the history images are downloaded in parallel so they stay visible offline, without saturating the network. |

#### f. Caching

**Sprint 3**

| Where | Strategy | Why |
|---|---|---|
| Partner report | Disk cache with TTL (15 minutes) + stale-while-revalidate | The report is an expensive aggregation. The saved copy is shown first and a new one is requested only when it is older than 15 minutes or the user taps "Refresh". The key includes user, restaurant and period, so another account can never read a restricted report. |

**Sprint 4**

| Where | Strategy | Why |
|---|---|---|
| Recently Viewed history | Two-level cache (memory → Room) with TTL (2 minutes) and shared requests | The history was requested every time Saved or History opened and every 60 seconds. Within two minutes the same answer is reused, the TTL follows the user's cache-freshness setting, and simultaneous requests share a single call. "Refresh" bypasses the cache, and it is cleared on "Clear cache", logout or account change. |



















## Functionalities and design details – Sofía Alcalá

### a. Features

#### Sprint 2
| Feature | Category | Description |
|---|---|---|
| Current location on the map | Uses a sensor (GPS) | The app asks for the location permission before reading the GPS and keeps working if the user denies it. With the permission granted, the map shows the user's position next to the campus restaurants. |
| Occupancy check before going | Answers a Type 2 BQ | The detail screen registers when the user looks at the occupancy indicator, and the "Get directions" button counts as the decision to go. The backend returns how many decisions to go were preceded by an occupancy check. |
| Open/Closed badge | Context aware | The badge is calculated from each restaurant's opening hours and the current time on the phone, so it always shows the real state and changes on its own as time passes. |
| Crowding indicator | Smart feature | Users report how busy a restaurant is (Not crowded, Moderate or Busy). The app averages the reports and turns them into a single label, a color and a five-bar indicator. |
| Password rules | Authentication | The registration form requires at least one letter, one number and one special character, and explains which rule is not met. |
| Zero-result search tracking | External services | When a search returns no results, the app sends it to the FastAPI backend, which stores it in the team's database. |
| Saved restaurants | External services | Saved places are stored in the backend per user (`/me/saved`) instead of only on the phone, so they are kept after closing the app or logging in on another device. |
| Food preferences survey | External services | The survey answers are stored in the user's profile in the backend. |
| Get directions | External services | Opens Google Maps with walking directions to the restaurant. |

#### Sprint 3
In Sprint 3 I added the Sprint 3 strategies (sections c to f) to my existing features: Search, Saved and the restaurant detail. The search keeps working offline, saved restaurants can be changed without internet and are synced later, and repeated searches are answered from a cache. I also implemented two new business questions (section b).

#### Sprint 4
| Feature | Description |
|---|---|
| Recently Viewed (new view) | The real history of the restaurants the user has opened, replacing a section that only showed the first four restaurants that were not saved. It is opened with "See all" from Saved, groups the restaurants by Today, Yesterday and Earlier, and shows how many times each one was viewed and when. Swiping a card removes it, and the trash icon clears the whole history. |
| Recently Viewed backend | New endpoints `GET /me/recent-views`, `DELETE /me/recent-views/{restaurant_id}` and `DELETE /me/recent-views`. Removing only hides the views for the user (`hidden_at` column), so the analytics keep all the data. |
| Time window for the "saved but rarely viewed" BQ | The BQ now only counts views during the first 14 days after saving (`window_days`), so old and recent saves are compared with the same rule. |

### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| What categories of food or restaurants do users search for without getting any results (gaps in the listed offerings)? | Sofía Alcalá | 3 | 2 | Shows what students look for that the app does not offer yet, so the team can decide which restaurants or categories to add. |
| How often do users check or inquire about a restaurant's occupancy level before deciding to go? | Sofía Alcalá (correction of my Type 2 functionality; the BQ was first listed by Alejandro Franco in Sprint 2) | 2 | 3 | Measures whether the occupancy indicator is actually used to decide where to eat, which justifies keeping and improving it. |
| What places are saved as favorites but rarely viewed in detail again? | Sofía Alcalá | 3 | 3 (14-day window added in 4) | Shows which restaurants users save "just in case" but then forget, so the app could remind them or improve their information. |
| What patterns of traffic by time slot could be shared with partner restaurants to help them better manage their peak hours? | Sofía Alcalá | 4 | 3 | Gives partner restaurants their busiest days and hours so they can plan staff and stock, which could be offered to them as a service. |


### c. Eventual connectivity

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Search | Always offline + save locally and sync | Searching only needs the restaurant list stored on the phone, so it works the same without internet. Zero-result searches that cannot be sent go to a queue and are sent when the connection returns, so no analytics data is lost. |
| Saved | Network falling back to cache + save locally and sync | Without internet, the user still sees their saved restaurants from the last sync and the time of that sync. Saving or removing a place offline is applied on the phone and queued, and the queue is sent in order when the connection returns. |
| Restaurant detail | Save locally and sync | The save button keeps working offline and tells the user that the change will sync later. The occupancy events of my Type 2 BQ are also queued if they cannot be sent. |

All three views show a banner with a specific message about what the user can still do there, and a `ConnectivityService` listens to the connectivity Stream to send everything automatically when the phone is back online.

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Recently Viewed | Cache then network + save locally and sync | The view shows the history saved on the phone first and then updates it from the backend, so it never appears empty offline. Views, removals and clearing the history are applied right away and queued with their real time, and they are sent in order when the connection returns, before downloading the list again so pending changes are not overwritten. |

### d. Local storage

#### Sprint 3
| Storage | What | Why |
|---|---|---|
| sqflite (relational database) | Saved restaurants and the pending saved changes | A set of records with a primary key: no duplicates, ordered queries, and a transaction to replace the list without leaving it half-written. Pending changes have an auto-increment id so they are sent in order. |
| SharedPreferences | Time of the last sync ("Synced at") | A single simple value, so a table would be unnecessary. |
| Hive | Queue of analytics events that could not be sent | Each event is a separate object that does not need queries or relations, and Hive stores maps directly without defining tables. |

#### Sprint 4
| Storage | What | Why |
|---|---|---|
| File (JSON with `path_provider`) | The viewing history, its last update time and its pending changes | The history is a small list that is always read and saved as a whole, in the same JSON shape the backend sends, so a database would add tables without any benefit. It is written to a temporary file and then renamed, so it is never left half-written, and it is deleted on logout. |

### e. Multi-threading

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Search filtering | Isolate (`Isolate.run`) | Comparing the text with every restaurant is CPU work, so it runs in another isolate and typing never freezes the screen. A 250 ms debounce avoids starting one isolate per letter, and a search counter discards answers from older searches. |
| Sending zero-result searches | Future with `.then` / `.catchError` and async/await | Sending to the backend is waiting, not computing, so a Future is enough. The screen keeps working, and if the request fails the search goes to the queue. |
| Connection changes | Stream (`connectivity_plus`) | The phone notifies the app every time the connection changes, so the app reacts without checking repeatedly. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Recently Viewed | Long-lived worker isolate (`Isolate.spawn` with `SendPort`/`ReceivePort`) | Reading and writing the history file and grouping it by day are frequent, small CPU tasks. A worker created once and reused avoids paying the cost of a new isolate on every task, unlike `Isolate.run` in Sprint 3. Each request carries an id so answers are matched to the right request. |

### f. Caching

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Search results | LRU cache in memory (20 searches) | Users repeat searches often, so a repeated search is answered without starting a new isolate. The least recently used search is removed when the cache is full, and the cache is cleared when a new restaurant list arrives. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Recently Viewed history | Time-based cache (TTL, 2 minutes) with shared requests | The history is requested when the app opens, when the view opens and from Saved. Within two minutes the same answer is reused and no request is sent, and two simultaneous requests share one call. Pulling the list down forces a refresh, and the cache is skipped while there are pending offline changes. |

## Functionalities and design details – Camilo Tellez

### a. Features

#### Sprint 2
| Feature | Category | Description |
|---|---|---|
| Food preferences survey (onboarding) | Answers a Type 2 BQ | After registering, the user answers a short survey (cuisines, dietary restrictions, budget, foods they don't like and priorities). Every start, step and completion is sent to the backend to measure the completion rate. |
| Map with the user's position | Uses a sensor (GPS) | The Map shows the campus restaurants, the user's live position and the distance and walking time to each place. |

#### Sprint 3
| Feature | Category | Description |
|---|---|---|
| Personalized match score on the Map | Smart feature | Every restaurant gets a 0–100% match from the survey answers, the distance, the rating and the wait time, and the banner recommends the best match. |
| Busy-place alternative | Answers a Type 5 BQ | When the recommended place is busy, the Map suggests another place, and the backend measures whether users follow the suggestion. |
| Context-aware recommendation | Context aware | The recommendation changes with the meal moment, the GPS position and the crowding of each place. |
| Encrypted session | Authentication | The session token is stored with `flutter_secure_storage` instead of plain SharedPreferences. |
| Restaurants from the backend | External services | `RestaurantService` loads `GET /restaurants`, so Flutter and Kotlin show the same data and IDs. |

#### Sprint 4
| Feature | Description |
|---|---|
| Top Ranking (new view, mirror of the Kotlin screen) | Ranks the restaurants by Overall, Taste, Service, Value or Less crowded, for this month or all time, with medals for the top 3 and ▲/▼ arrows that show how each place moved since the last ranking. It is opened with the trophy button next to the avatar in Discover, in the same place as in the Kotlin app. Same rules as Kotlin: Bayesian smoothing with a weight of 3 reviews, a 30-day window with the older places listed after the recent ones, and Less crowded = 6 − the average crowding level (3 when there are no reports). |
| Restaurant photos from the backend (Sprint 3 correction) | The Cosechas photo never loaded in Flutter because the app ignored `image_url`. Now every screen uses one `RestaurantImage` widget that reads `image_url` and keeps the photo on disk. |
| Map and restaurant list offline (Sprint 3 correction) | The Map explains what still works offline, shows how old the restaurant list is and reloads it by itself when the connection returns. |

### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| What percentage of users complete the food preferences survey during onboarding? | Camilo Tellez | 2 | 2 | If few users finish the survey, the match score has no data to personalize the Map, so the survey should be shortened. |
| How does a place's real-time occupancy level relate to how often users end up choosing an alternative recommended place? | Camilo Tellez | 5 | 3 (dashboard connected to the database in 4) | Shows whether the busy-place suggestion of the Map really changes where students go, so the team knows if the feature is worth keeping. |

### c. Eventual connectivity

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Onboarding survey events | Save locally and send later (Hive queue) | Events made offline reach the backend later, so the completion rate is not lower than the real one. |
| Completion rate banner | Network falling back to cache | Shows the last downloaded rate with "Offline · last updated X ago". |
| Map | Cached restaurant list + 7-day tile cache | The campus and the restaurants still show without internet. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Top Ranking | Cache then network + queued refresh | The last ranking saved in SQLite shows instantly, also offline, with its time. Tapping refresh offline queues the refresh and it runs when the connection returns. |
| Map and restaurant list (correction) | Cache then network + automatic reload | A specific offline message with the age of the data, an empty state instead of a blank list, and the list reloads when the phone is back online. |
| Restaurant photos (correction) | Cache falling back to network | After the first download the photo is read from disk, so it shows offline. |

### d. Local storage

#### Sprint 3
| Storage | What | Why |
|---|---|---|
| flutter_secure_storage | Session token and user | The only sensitive data, encrypted with the Android Keystore. |
| SharedPreferences | Restaurant list and completion rate | Single values always read and replaced as a whole. |

#### Sprint 4
| Storage | What | Why |
|---|---|---|
| sqflite (relational database, `ranking.db`) | Every computed ranking (current and previous version) | Rows with the same columns, read with a WHERE by criterion and window and replaced in a transaction. The previous version is what the ▲/▼ arrows compare against. |
| Files (app support folder) | Restaurant photos downloaded from `image_url` | Binary data, one file per photo. |

### e. Multi-threading

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Map match score | Isolate (`Isolate.run`) | Reading every menu for each restaurant is CPU work, so it runs outside the UI thread. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Top Ranking computation | Isolate (`Isolate.run`) with a `TimelineTask` | Averaging and sorting all reviews for 5 criteria runs in one background run and shows up in DevTools. |
| Top Ranking refresh | Futures with handlers (`.then` / `.catchError`) + async/await + `Future.wait` | Restaurants, rating summaries and the reviews of every restaurant are downloaded at the same time, and one failing restaurant does not cancel the others. |
| Map isolate (correction) | `CoalescingRunner` + 50 m throttle | Only one match isolate runs at a time and new GPS positions never discard a result forever. |

### f. Caching

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Map tiles | Disk cache with a 7-day fresh age (50 MB) | The campus rarely changes, and the Map works offline. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Top Ranking | LRU cache in memory (`LinkedHashMap`, 10 entries) + 30-minute TTL | Switching criteria or windows never recomputes the same ranking, and the data is refreshed after 30 minutes. |
| Restaurant photos | Two-level cache: memory, then disk, then network | Each photo is downloaded once and parallel requests share one download. |

---
## Functionalities and design details – Juan Felipe Ochoa

### a. Features

#### Sprint 2
| Feature | Category | Description |
|---|---|---|
| Login, registration and session | Authentication | Students register and log in with their institutional email. The backend stores the password only as a bcrypt hash and returns a JWT, and the session is restored when the app starts. |
| Discover adapts to the time of day | Context aware | The app reads the phone's clock to choose the greeting, the meal moment and "Today's Pick", the best rated place that is open right now. |
| Weekly app opens | Answers a Type 1 BQ | Every open by a logged-in user is sent to the backend to know how many times a student opens the app in an academic week. |

#### Sprint 3
| Feature | Category | Description |
|---|---|---|
| Reviews and crowding in the backend | Smart feature (crowding) | Reviews and crowding reports moved from each phone to the FastAPI backend, so every phone shows the same level. The level is the average of the last hour, counting only the newest report of each user. |
| Reviews available offline | Local storage, caching and multi-threading | Reviews already opened are stored in SQLite, kept in an LRU memory cache, and their summary is calculated in a background isolate. |
| Offline-aware views | Eventual connectivity | Login, Write review, the crowding report and the rating labels react to the connection before the user acts. |
| In-app directions with live GPS | Uses a sensor (GPS) | "Get directions" opens a route inside the app that follows the student's position. The GPS listener is paused in the background and cancelled when the screen closes. |
| Crowding update time and decision time | Answers a Type 1 and a Type 2 BQ | How long the crowding indicator takes to update on other phones, and how long a student takes from opening the app to choosing a place. |

#### Sprint 4
| Feature | Description |
|---|---|
| My Reviews (new view, Flutter mirror of the Kotlin screen) | Opened with the "My Reviews" button in Profile. Shows how many reviews the student wrote, the average rating they gave and every review, newest first. Tapping a review opens that restaurant. |
| Write a review without internet (Sprint 3 correction) | The review is saved on the phone, the app says that it has not been posted yet, it appears as "Pending sync" in Reviews and My Reviews, and it is sent automatically when the connection returns. |
| Review drafts | While the student fills in a review, the answers are saved on the phone. If they leave or the app closes, the form is restored with "Draft restored from device" and a Discard option, the same as in Kotlin. |
| Quick Pick (BQ Type 2 correction) | If the student takes longer than other students to decide at this meal moment, Discover shows the place they usually choose then, and one tap opens the route. After using it, the app shows how long this decision took. |
| Lighter review cards (micro-optimization) | The category grid of every review card no longer creates a hidden scrollable list (details in Micro-optimization strategies). |

### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| On average, how many times does a user open the app during a typical academic week? | Juan Felipe Ochoa | 1 | 2 | Tells the team whether students make the app part of their weekly routine or open it only occasionally. |
| How long does it take for the real-time occupancy indicator to update after a place reports its status? | Juan Felipe Ochoa | 1 | 3 | The crowding indicator is the core of the value proposition and is only useful if it is recent; this measures if it really is "real time". |
| How long does it take, on average, for a user to go from opening the app to selecting a place to eat? | Juan Felipe Ochoa | 2 | 3 (corrected in 4) | Since Sprint 4 the answer acts for the user: if they take longer than other students at a meal moment, Discover offers Quick Pick, and the backend measures whether the shortcut reduces the decision time. |

### c. Eventual connectivity

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Reviews of a restaurant | Network falling back to cache + cached on network response | Without internet, the reviews already opened are shown from the phone with the date they were saved. |
| Write a review | Network only | Kept the form and disabled Submit offline. *Corrected in Sprint 4: now the review is queued (see below).* |
| Crowding report, login | Network only | A crowding report is only useful in real time and the login needs the server, so the app explains it and enables the action again when the connection returns. |
| Ratings, decision time, directions | Generic fallback / network falling back to cache | "—" instead of a false "New", the last decision time with its age, and directions with cached map tiles and the live GPS. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Write a review | Save locally and sync (queue in Hive) | The student never loses what they wrote. The app says the review is saved but not posted, and the queue is sent when the connection returns. |
| My Reviews | Cache then network | The copy on the phone is shown at once (also offline), with the pending reviews on top, and then replaced by the backend's answer. |
| Quick Pick | Network falling back to cache | Offline, Discover shows the last suggestion saved for this student and meal moment; a selection made offline is queued with the time measured at the tap. |

### d. Local storage

#### Sprint 3
| Storage | What | Why |
|---|---|---|
| sqflite (relational database) | Reviews and rating summaries already opened | Structured data (one restaurant, many reviews with the same fields) read by restaurant and ordered by date; saved in one transaction and deleted on logout. |
| SharedPreferences | The student's last decision time | A single small value per user. |

#### Sprint 4
| Storage | What | Why |
|---|---|---|
| Hive, typed box with a hand-written `TypeAdapter` | Review drafts, one per restaurant | Stores a Dart object in binary, without parsing JSON, and updates one draft per key without rewriting the others. A version byte lets the format evolve. |
| Hive boxes (maps) | Offline review queue and the copy of My Reviews | Support the eventual connectivity strategies above; both belong to the logged-in student and are cleared on logout. |

### e. Multi-threading

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Reviews summary | Isolate (`Isolate.run`) | Decoding the reviews and calculating the 4 averages and top diets is CPU work, done in one pass outside the main thread. |
| Requests | Futures with async/await | Waiting for the network never blocks the screen. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| My Reviews | Stream (`async*`) + subscription lifecycle + shared Future for the sync | The data arrives in two moments (phone copy, then network), so a Stream fits better than a single Future. The screen cancels its subscription when it closes, and the review sync is shared so it never runs twice at the same time. |

### f. Caching

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Reviews of a restaurant | LRU memory cache (3 restaurants) with a 2-minute TTL | Other students change these reviews at any time, so the cache expires by time and by size. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| My Reviews | In-memory `HashMap` with event-based invalidation (write-through) | Only the student changes their own reviews, so the app knows exactly when they change: the review answered by the server is written into the cache and the Hive copy. Reopening My Reviews reads no disk and sends no request. |


## Functionalities and design details – Jerónimo Vásquez

### a. Features

#### Sprint 2
| Feature | Category | Description |
|---|---|---|
| Authentication | Authentication | Backend-connected authentication and session management. |
| Least Interactions | Business question | Tracks interaction with app sections to identify the least-used sections. |
| Backend integration | External services | Kotlin integration with the backend and migration to Railway; restaurant information and analytics across Home, Search, Map, Saved, Profile and Detail. |

#### Sprint 3
| Feature | Description |
|---|---|
| Offline-first repositories | Persistent local data and queued user operations allow the application to remain useful offline. |
| Settings, cache & sync | Configurable Wi-Fi-only sync, background prefetch, data saver, cache size, disk persistence, freshness and Home preferences. |
| Secure session | Encrypted session storage and account-specific data cleanup. |
| Automatic recovery | Validated connectivity observation, background sync, retries and pending-change preservation. |

#### Sprint 4
| Feature | Description |
|---|---|
| Top Ranking | Native Kotlin screen ranking restaurants by Overall, Taste, Service, Value or Less crowded, for the last 30 days or all time. |
| Ranking movement | Gold, silver and bronze positions and movement arrows based on persisted ranking history. |
| Offline ranking | Saved snapshots, local computation, automatic revalidation and deferred refresh with WorkManager. |
| Memory optimizations | Five optimizations addressing thumbnails, boxing, temporary objects, collection structures and repeated UI allocations. |

### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| Which sections receive the least interaction? | Jerónimo Vásquez | 3 (provisional classification) | 2 | Identifies underused sections so the team can prioritize usability improvements. |

<!-- Sprint 4 BQ: pending confirmation of the assigned question and implementation evidence; do not claim completion. -->

### c. Eventual connectivity

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Reviews, saved places, occupancy and profile | Save locally and sync later | Keeps pending changes across connection failures. |
| Repositories | Cache then network | Displays saved content while revalidating. |
| Background sync | WorkManager, exponential backoff | Executes pending operations when network constraints are met. |
| Authentication | Network only | Authentication requires a server response. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Top Ranking | Cache then network | Displays a Room snapshot immediately and refreshes stale data. |
| Manual refresh | Network falling back to cache | Retains saved ranking if refresh fails. |
| Offline refresh | WorkManager deferred refresh | Runs once connectivity is available. |
| Empty offline state | Generic fallback | Explains why no ranking can be displayed. |

### d. Local storage

#### Sprint 3
| Storage | What | Why |
|---|---|---|
| Room v3 | Reviews, occupancy, saved places, recent searches, profile, outbox and cache documents | Persistent relational data and transactions. |
| Preferences DataStore | Cache, sync and Home settings | Simple preferences exposed through Flow. |
| EncryptedSharedPreferences | Session token | Protects authentication information. |
| App-specific files | Offline map tiles | Keeps downloaded map information offline. |
| Coil disk cache | Images | Avoids repeated image downloads. |

#### Sprint 4
| Storage | What | Why |
|---|---|---|
| Room v4 (`ranking_snapshots`) | Current and previous ranking generations | Preserves ranking history and movement across restarts. |
| Room (`cache_documents`) | `ranking_last_refresh` | Records actual successful network refresh time. |

### e. Multi-threading

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Network and Room | `Dispatchers.IO` | Moves I/O away from the UI thread. |
| Home filtering and recommendation | `Dispatchers.Default` | Moves CPU work off the UI thread. |
| Review refresh | `async` / `awaitAll` with `Semaphore(4)` | Bounds concurrent network requests. |
| Initialization | Background warm-up | Avoids blocking the first frame with service initialization. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Ranking engine | Structured concurrency, `async(Dispatchers.Default)` | Computes five criteria concurrently. |
| Input gathering | `async(Dispatchers.IO)` | Reads independent sources in parallel. |
| Filter changes | Job cancellation and `ensureActive()` | Prevents stale computations from replacing the current selection. |
| Offline refresh | CoroutineWorker | Runs deferred work outside the active screen. |

### f. Caching

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Repositories | In-memory LRU with TTL and in-flight deduplication | Avoids repeated requests and parsing. |
| Documents | Memory then Room | Combines fast access and persistent availability. |
| Images | Coil memory and disk cache | Avoids repeated downloads. |
| Cache settings | Configurable expiration and memory trimming | Adapts freshness and memory use to user preferences and system pressure. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Top Ranking | Size-aware `android.util.LruCache` and fingerprint | Reuses computed rankings and invalidates them when inputs change. |
| Ranking snapshots | Room disk cache | Makes ranking available immediately after restart. |
| Ranking freshness | 30-minute configurable TTL | Avoids redundant network refreshes. |
| Thumbnails | Coil explicit target size | Requests image decoding at the displayed size. |

## Functionalities and design details – Kevin Hernandez

### a. Features

#### Sprint 2
| Feature | Category | Description |
|---|---|---|
| Core screens & unidirectional state flow | UI / Architecture | Built the initial Kotlin Compose screens with unidirectional data flow and state hoisting coordinated through `CampusEatsMainScreen` in `MainActivity.kt`, keeping `ui/` presentation separated from `data/` models and persistence. |
| Filter-chip usage tracking | Answers a Type 2 BQ | Logs an analytics event every time a user taps a category chip on Discover or a quick-filter tag on Search, sending it to the backend to rank the most-used filters. |
| Real-time Open/Closed filtering | Context aware | Evaluates each restaurant's opening hours against the phone's current time in `SearchView` to show live Open/Closed status and enable dynamic "Open Now" filtering. |
| Campus Map with OpenStreetMap | External services | Integrated OpenStreetMap (OSM) in `MapView` and restaurant details to dynamically fetch and render map tiles of the Universidad de los Andes campus, showing nearby restaurants, their Open/Closed status, and their location relative to the user's GPS position when permission is granted. |

#### Sprint 3
| Feature | Description |
|---|---|
| Authentication bug fixes & testing | Fixed a bug preventing newly registered users from completing the initial onboarding survey on first access, and tested authentication flows across emulators and physical devices. |
| Encrypted session storage | Upgraded `SessionStore` from plain-text `SharedPreferences` to `EncryptedSharedPreferences` backed by the Android Keystore, removing legacy plain-text session files under a zero-trust policy. |
| Safe offline logout | Added an offline logout safeguard in `AuthViewModel` and `ProfileView` that warns users with an `AlertDialog` when pending outbox changes would be lost before confirming logout. |
| Optimistic UI for pending reviews | Merged queued offline reviews from the Room outbox into `ReviewsListView` with a `"Pending sync"` indicator so users get immediate feedback before synchronization. |
| Manual pull-to-refresh & freshness banner | Added Material 3 pull-to-refresh in `HomeView` to force cache revalidation, persisted `last_sync` timestamps in Room for relative offline staleness notices, and upgraded connectivity checks with `NET_CAPABILITY_VALIDATED` and `LocalWindowInfo.current.isWindowFocused`. |
| Parallel outbox synchronization | Refactored `OutboxFlusher` to process different `OutboxKind` domains concurrently while keeping strict sequential order within each domain. |
| Destination tag tracking (Type 5 BQ) | Replaced the earlier Type 5 BQ with anonymous tracking of restaurant tags whenever a user taps "Get directions", sending tag counts to the FastAPI backend. |
| Version consolidation | Consolidated team branches and strengthened existing caching, storage, connectivity, and threading strategies across the Kotlin app. |

#### Sprint 4
| Feature | Description |
|---|---|
| My Reviews (new view & endpoint) | Added a dedicated screen accessible from Profile displaying a review summary (total count and average rating) and a newest-first list of the user's own reviews with category ratings, dietary tags, comments, and navigation to restaurant details, backed by `GET /me/reviews`. |
| Review drafts persistence | Added `ReviewDraftStore` to automatically save in-progress reviews per restaurant as JSON files in app-private storage, restore them on return with a "Discard draft" banner, and delete them on logout or account switch. |
| Foreground TTL cache watcher | Added a 60-second lifecycle-aware coroutine loop in `MainActivity.kt` that silently revalidates expired caches while the app is online and in focus without triggering the pull-to-refresh spinner. |
| Tag-visit BQ Power BI integration (Sprint 3 correction) | Connected `POST /analytics/tag-click` and `GET /analytics/tag-clicks` to a live Power BI dashboard showing top tags, visit share, and ranked breakdown. |
| Bug fixes, TTL tuning & design consolidation (Sprint 3 corrections) | Fixed the `MapView` OSM crash and Login/Register scrolling issues, tuned TTLs for Reviews, Occupancy, and Review Summaries, adjusted caching to network-first falling back to cache, and consolidated UI design consistency between the Kotlin and Flutter apps. |

### b. Business questions

| BQ | Author | Type | Sprint | Rationale |
|---|---|---|---|---|
| Which filters (diet, budget, distance, available time) are most commonly used when searching for a place to eat? | Kevin Hernandez | 2 | 2 | Reveals whether students prioritize dietary restrictions, convenience, or cuisine types when searching, helping the team optimize default sorting and highlight the most in-demand filters. |
| What are the main tags restaurants have when a user decides to visit it? | Kevin Hernandez | 5 | 3 (Power BI dashboard connected in 4) | Identifies which restaurant attributes actually motivate visits (tracked anonymously on "Get directions"), helping the team prioritize high-impact categories and giving partner restaurants insight into what students value most. |

### c. Eventual connectivity

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Profile logout | Safe offline logout guard | Intercepts logout when offline with pending outbox items and displays an `AlertDialog` so users do not accidentally discard unsynchronized reviews, favorites, or analytics. |
| Reviews list | Optimistic UI + save locally and sync | Reads pending `OutboxKind.REVIEW` entries from Room and merges them at the top of `ReviewsListView` with a `"Pending sync"` badge until the outbox flusher confirms delivery. |
| Home & connectivity monitoring | Validated connectivity detection + freshness transparency | Uses `NET_CAPABILITY_VALIDATED` and `LocalWindowInfo.current.isWindowFocused` to detect real internet access without false positives and display the relative age of cached data from `last_sync`. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| My Reviews & Reviews List | Network falling back to cache + Optimistic UI | Both screens remain usable offline with a yellow banner showing how long ago reviews were fetched from the backend, and `MyReviewsView` merges pending offline reviews with a `"Pending sync"` tag that automatically syncs and updates once online. |

### d. Local storage

#### Sprint 3
| Storage | What | Why |
|---|---|---|
| `EncryptedSharedPreferences` (Android Keystore) | Session JWT token and user credentials (`SessionStore`) | Protects sensitive authentication data with AES256-GCM encryption and permanently removes legacy plain-text preference files on initialization so exposed tokens cannot remain valid. |
| Room (`cache_documents`) | `last_sync` timestamp | Persists the last successful network refresh time alongside cached data so offline freshness banners survive app restarts. |

#### Sprint 4
| Storage | What | Why |
|---|---|---|
| App-specific internal files (JSON in `filesDir/review_drafts/`) | In-progress review drafts per restaurant (`draft_<id>.json`) | Each draft is a small per-restaurant form state always read and written as a single JSON object without relational queries; saving in `context.applicationContext.filesDir` keeps it private to the app, and `clearAll()` deletes all drafts on logout (`AppServices.purgeUserData`) or account switch (`AppServices.ensureDataOwner`). |

### e. Multi-threading

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Outbox synchronization (`OutboxFlusher`) | Concurrent coroutines per `OutboxKind` (`coroutineScope`) + `Mutex` and `Collections.synchronizedSet` | Synchronizes independent domains (reviews, favorites, occupancy, analytics) in parallel while preserving sequential order within each domain, reducing total reconnection sync time and isolating domain-specific failures. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| Foreground cache freshness watcher (`MainActivity`) | Lifecycle-aware `LaunchedEffect` coroutine loop (`delay(60_000L)`) + `coroutineScope { launch { ... } }` + decoupled `syncInFlight` lock | Checks cache TTLs every 60 seconds while online and focused without blocking a thread, cancels automatically when backgrounded or offline, runs independent repository checks concurrently, and prevents silent refreshes from overlapping flushes or triggering the pull-to-refresh spinner. |
| Review draft persistence (`ReviewDraftStore`) | `withContext(Dispatchers.IO)` | Moves JSON serialization and disk reads/writes off the main thread so editing or leaving `WriteReviewView` never blocks the UI. |

### f. Caching

#### Sprint 3
| Where | Strategy | Why |
|---|---|---|
| Home & repositories | Manual cache invalidation (pull-to-refresh) + staleness tracking | Lets users bypass TTL policies on demand with `force = true` while online and displays the relative age of cached data via `DateUtils` whenever offline. |

#### Sprint 4
| Where | Strategy | Why |
|---|---|---|
| My Reviews & restaurant reviews (`ReviewRepository`) | Reused two-tier TTL cache (`MemoryCache` + `DocumentCache` with `CachePolicy` and `CacheTtl.REVIEWS`) | Caches `/me/reviews` and per-restaurant reviews in memory and Room, skips network requests while TTLs are fresh, reuses `fetchedAt` metadata (`myReviewsLastSync()` and `documentCache.fetchedAt`) for offline banners without duplicate keys, and clears personal review caches on logout or account switch via `clearMyReviewsCache()`. |

# New screens for this Sprint

## Recently Viewed History – Quickly Returning to the Restaurants Already Explored (Kotlin) - Alejandro Franco 

Since the first design, the Saved tab only covered places explicitly bookmarked by the user. However, most decisions in a campus food app happen in short sessions: a restaurant is opened, compared with others, and the choice is postponed until later. Without a history, finding that place again meant searching it manually or scrolling through Discover, and the old "Recently Viewed" row of the Saved tab only showed a fixed list of restaurants that were not related to the user's real activity. For that reason, a dedicated Recently Viewed history was added: a quick preview inside the Saved tab and a full screen that records every restaurant detail opened by the user, how many times it was viewed and when, so going back to a place considered earlier takes one tap.

What the user sees: The entry point is at the bottom of the Saved tab, right below the user's saved spots: a Recently Viewed row shows horizontal cards with the restaurant's photo, an Open/Closed badge, its name and its rating, ordered from the most recent view. Tapping a card opens the restaurant detail directly, and the orange See all button opens the full History screen. Under the header HISTORY · Recently viewed the user finds a line with the last synchronization time (Updated at 08:37, plus · cached when the data comes from the cache) and a Refresh action, followed by the places grouped by day (TODAY, YESTERDAY or the date, e.g. MONDAY, NOV 23). Each card shows the photo, the name, whether it is open right now, its category and location (Asian · Calle 20) and how many times and when it was last viewed (Viewed 2 times · last at 18:49). Tapping a card opens the restaurant detail, and the back button returns to the history. The history can also be managed from the same screen: a long‑press on a card asks for confirmation and removes only that place, while the trash icon in the header clears the whole history after a confirmation dialog. When there is no history yet, an empty state explains that the restaurants opened by the user will appear there. The history is stored on the phone with a limit of the last 50 places from the last 30 days, and it is deleted when the user logs out, so another account never sees someone else's activity. 

To keep the history consistent across devices and sessions, the backend exposes the endpoints of app/routers/recent_views.py: GET /me/recent-views returns, for the logged user, one row per restaurant with its view count and last view time; DELETE /me/recent-views/{restaurant_id} removes one place and DELETE /me/recent-views clears the whole history (both hide the rows with a hidden_at timestamp instead of deleting them, so the analytics of the business questions are not lost). Each time a restaurant detail is opened, the app sends POST /analytics/restaurant-view with the real time of the visit.

When the user is offline, a dark banner at the top of the History screen indicates that the history shown is the one saved on the phone and that removed places will sync when the connection returns. Views, removals and clears made offline are applied immediately on the screen and an orange label shows how many changes are waiting to sync (3 changes waiting to sync); once the device is online again, they are sent automatically and the history is refreshed with the server.

Entry point in the Saved tab – "Recently Viewed" row with "See all" 
app/src/main/java/com/uniandes/campuseats/ui/SavedView.kt

<img width="387" height="406" alt="image" src="https://github.com/user-attachments/assets/456f9516-a81a-4623-b313-d9bb2118892c" />


Navigation – new overlay opened from "See all" and back to the history from the detail 
app/src/main/java/com/uniandes/campuseats/MainActivity.kt
<img width="822" height="387" alt="image" src="https://github.com/user-attachments/assets/2a8790d6-d82c-4a3b-b627-5fdfdd1814bd" />



Recording a view every time a restaurant detail is opened 
app/src/main/java/com/uniandes/campuseats/MainActivity.kt
<img width="847" height="228" alt="image" src="https://github.com/user-attachments/assets/7b89a874-730a-4482-b4f3-c0810b477cb4" />



History screen – header with back button and trash icon 
app/src/main/java/com/uniandes/campuseats/ui/RecentlyViewedView.kt
<img width="727" height="197" alt="image" src="https://github.com/user-attachments/assets/bf7b02c4-1615-4d3d-9e72-14b670181954" />



History screen – list grouped by day and history card 
app/src/main/java/com/uniandes/campuseats/ui/RecentlyViewedView.kt
<img width="577" height="330" alt="image" src="https://github.com/user-attachments/assets/9e96dd9e-c18a-4f36-ac05-338a5a7a7674" />



Managing the history – remove one place (long‑press) or clear everything (trash) 
app/src/main/java/com/uniandes/campuseats/ui/RecentlyViewedView.kt
<img width="873" height="280" alt="image" src="https://github.com/user-attachments/assets/fd2f9107-a855-4b07-bd6d-8b9ef8430913" />


Sync state and offline feedback 
app/src/main/java/com/uniandes/campuseats/ui/RecentlyViewedView.kt
<img width="793" height="255" alt="image" src="https://github.com/user-attachments/assets/73ad25a8-5d56-47d7-bfc5-35a7a07b32bd" />



App - backend contract 
app/src/main/java/com/uniandes/campuseats/data/remote/RecentViewsRepository.kt
<img width="857" height="155" alt="image" src="https://github.com/user-attachments/assets/3875d0ad-757b-4d5a-80ea-ada52fd9f51c" />



Backend  
app/routers/recent_views.py
<img width="763" height="236" alt="image" src="https://github.com/user-attachments/assets/ff8731b2-c49d-458d-b4cd-cb7fe8ed73a5" />



## My Reviews - Kevin Hernandez

Ever since the first design, the team didn't considered the users would want a way to effectively see their own reviews since it wasn't in the scope of the value we wanted the app to provide. However, it could become impossible to know if you had written a review since the Restaurants' review list doesn't display a clear distinction between reviews, meaning every review regardless of its author was effectively the same. That's why we decided it could be useful for the user to be able to have a dedicated screen where they could see their reviews and a summary of those to better track them.

### What the user sees
To access this new screen you must go to the bottom of the Profile screen and press the "My Reviews" button. This will direct users to a new view where they'll be welcomed by an overview of their reviews, indicating how many they have written and the average rating of all the reviews followed by a list where they can scroll through their written reviews if they have any. The reviews are organized from newer to older and you can tap on any of the reviews to go directly to the restaurant details screen. Each review features the Restaurant's name followed by the general rating, the 4 categories to rate (Taste, Service, Value and Dietary options) and their star ratings, the dietary options tags if the user selected any when writing the review and finally the text input in the review.

In order to retrieve an user's reviews we exposed a new endpoint on the backend `GET /me/reviews` that fetches the logged user reviews so that we can comfortably render them on the screen. 

When the user is offline they will see a yellow banner indicating how long ago the reviews where brought from the backend and they will also be able to see any reviews they have written while offline but they will have a tag under the restaurant's name indicating it is Pending to sync.

<img width="240" height="550" alt="My Reviews Screen without reviews" src="https://github.com/user-attachments/assets/37001a92-537e-4700-aac6-8ce77f4bad11" />
<img width="240" height="550" alt="My Reviews Screen with some reviews while online" src="https://github.com/user-attachments/assets/f3943733-4682-4b05-a8f8-2ea575f34c6d" />
<img width="240" height="550" alt="My Reviews Screen offline featuring a pending review" src="https://github.com/user-attachments/assets/a39fca51-dc84-46eb-a0bc-89884e496395" />

## Recently Viewed – Sofía Alcalá

Before this sprint, the "Recently Viewed" section in the Saved screen did not show what the user had actually viewed. It simply listed the first four restaurants that were not saved, in the order of the catalog, so a restaurant the user had opened many times could never appear there. I replaced it with a new view that shows the real history of restaurants the user has opened.

### What the user sees
The view is opened from the Saved screen. At the end of Saved, the "Recently Viewed" section now shows the last four restaurants the user opened, from the most recent to the oldest, and a "See all" button that opens the full view. The full view has a header with a back button, the title "Recently viewed" and a trash icon to clear the whole history (it asks for confirmation first). Below it, the app shows the time of the last update. The restaurants are grouped under Today, Yesterday and Earlier, and each card shows the restaurant's photo, its name, whether it is open or closed right now, its category and location, how many times the user has viewed it and the time of the last visit. For example, a card can read "Starbucks · Open · Café · Plazoleta Lleras · Viewed 5 times · last at 12:10". Tapping a card opens the restaurant's detail, swiping it to the left removes it from the history, and pulling the list down refreshes it. If the user has not opened any restaurant yet, the view shows a message explaining that the places they open will appear there.

The backend already stored every time a user opened a restaurant's detail, because the app sends a `POST /analytics/restaurant-view` event for the Type 3 business question about saved places that are rarely viewed again. What was missing was a way to read those views back. I added three endpoints in a new `recent_views` router:
- `GET /me/recent-views` groups the user's views by restaurant and returns, for each one, how many times it was viewed and when it was last viewed, ordered from the most recent.
- `DELETE /me/recent-views/{restaurant_id}` removes one restaurant from the user's history.
- `DELETE /me/recent-views` clears the whole history.

Removing a restaurant does not delete the rows from the database. Instead, an Alembic migration added a `hidden_at` column to the `restaurant_views` table, and the delete endpoints only mark the user's views as hidden. This way the history disappears for the user, but the business question that analyzes the same table keeps all its data. I also added backend tests that check the grouping and order of the history, that removing and clearing hide the views without affecting the analytics, and that the endpoints require a session.

In the app, a new `RecentViewsService` keeps the list of recent views. Every time the detail screen opens, it calls `RecentViewsService.recordView()`, which moves that restaurant to the top of the list and sends the view to the backend. The new `RecentlyViewedScreen` listens to that list, groups it by day and joins each item with the restaurant catalog to show its name, photo and opening state. The Saved screen reads the same list for its "Recently Viewed" section, so both always show the same history.

<img width="314" height="700" alt="image" src="https://github.com/user-attachments/assets/8781abc1-4450-46db-a2cd-c0ff672a0cd3" />
<img width="314" height="700" alt="image" src="https://github.com/user-attachments/assets/09030534-4269-4ca6-b86f-ef9df3b23b42" />



## Top Ranking – Camilo Tellez

Top Ranking is the Flutter mirror of the screen Jerónimo built in the Kotlin app. Both apps use the same rules, the same criteria and the button in the same place, and I ported the Kotlin unit tests to Dart (`test/ranking_test.dart`) so both apps are checked to rank in the same order.

### What the user sees
The screen is opened with the orange trophy button next to the avatar in Discover. At the top there are two rows of pills: the criterion (Overall, Taste, Service, Value, Less crowded) and the time window (This month, All time). Below them, a line tells the user how fresh the ranking is ("Updated 10:50"). Each card shows the position (gold, silver and bronze medals for the top 3), the restaurant's photo, a bar with its score, the score and how many ratings it is based on, for example "Kai Sushi · 3.81 · 15 ratings". When a place went up or down since the previous ranking, a green ▲ or red ▼ shows how many positions it moved. Tapping a card opens the restaurant's detail.

<img width="300" alt="Trophy button next to the avatar in Discover" src="images/camilo-s4-home_ranking_button.png" />
<img width="300" alt="Top Ranking, Overall, this month" src="images/camilo-s4-ranking_online.png" />

### How the ranking is calculated
- **Bayesian smoothing.** The average of each place is pulled toward the global average with a weight of 3 reviews: `score = n/(n+3) · average + 3/(n+3) · global average`. This way a place with a single 5-star review does not beat a place with ten 5-star reviews.
- **This month.** Only reviews from the last 30 days count. Places without recent reviews are still listed after the others, using all their reviews, so the list is never empty at the start of a month.
- **Less crowded.** The crowding reports (backend levels 0/1/2, mapped to 1/3/5 like Kotlin) are averaged and turned into `6 − average`, so emptier places get higher scores. A place with no reports gets the neutral value 3.
- **Overall without downloaded reviews.** The rating summary of the place is used, same as the Kotlin `applyRatingSummaries`.

### How it is built
The screen never talks to the backend, the database or the isolate directly. It asks `RankingRepository` (Repository pattern, `lib/ranking/ranking_repository.dart`), which decides where each ranking comes from: first the last ranking saved in SQLite (instant, also offline), then the memory LRU cache, and only on a miss the isolate. The ranking logic lives in `RankingEngine` as pure functions, so it can run in an isolate and be unit tested. The data comes read-only from the services of my teammates (`ReviewService` and `OccupancyService`), so the ranking uses exactly the same reviews and crowding reports the rest of the app shows.

---
## My Reviews (Flutter) – Juan Felipe Ochoa

I built the Flutter version of My Reviews as a mirror of Kotlin screen: same entry point (the "My Reviews" button in Profile), same summary card (reviews written and average rating given), same cards and the same order, newest first. The data comes from the same endpoint, `GET /me/reviews`, and each review is joined with the restaurant list to show its name. Tapping a review opens that restaurant's detail ([PR #106](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/106)).

The screen follows the app's MVC structure: `MyReviewsService` is the only place that reads the reviews (network, phone copy and memory), the screen's `State` acts as the controller, and `MyReviewCard` draws each review. Because of this, the offline copy, the cache and the Stream described in the next sections were added without rewriting the screen.

If the request fails and there is nothing saved, the screen shows an error with "Retry" instead of "No reviews yet", so a student is never told that their reviews do not exist when the app simply could not load them.

<img width="452" height="967" alt="my reviews profile" src="https://github.com/user-attachments/assets/2d37ee53-1e7a-4e66-954d-1cb3029bddb2" />

<img width="415" height="1007" alt="my reviews screen" src="https://github.com/user-attachments/assets/d2d8ebed-09c5-468f-8131-aae679bd605e" />

---
## Top Ranking – Jerónimo Vásquez (Kotlin)

Top Ranking is opened through the trophy button beside the avatar in Discover. It uses existing endpoints (`/restaurants`, `/reviews/summary`, `/restaurants/{id}/reviews`, `/occupancy`), without adding a backend endpoint.

### What the user sees

- Overall, Taste, Service, Value and Less crowded chips; This month and All time filters.
- Restaurant thumbnails, scores, rating counts, top-three medals and position movement arrows.
- Refresh button and last-update, offline or queued-refresh status.
- Tapping a restaurant opens Detail; Back returns to the ranking.

<img width="300" alt="Trophy button next to the avatar in Discover" src="images/camilo-s4-home_ranking_button.png" />
<img width="300" alt="Top Ranking, Overall, this month" src="images/camilo-s4-ranking_online.png" />

### How the ranking is calculated

Bayesian smoothing uses `score = (n * average + 3 * globalAverage) / (n + 3)`. Overall combines four review dimensions; Taste, Service and Value use `taste`, `attention` and `price`. Less crowded uses `6 - averageOccupancy`, or 3 without reports. The monthly window covers 30 days; restaurants without recent reviews are placed below those with recent reviews, using historical data. Ties use review count and then name. Movement is previous position minus current position.

### How it is built

`RankingView` → `RankingViewModel` → `RankingRepository` → `RankingEngine`, using restaurant, review and occupancy repositories, `RankingCache` and `LocalStore`. The ViewModel exposes UI state and cancels obsolete work; the repository manages data retrieval and snapshots.

# Eventual Connectivity Strategies




## Offline-First Recently Viewed History with a Persistent Outbox and Server Reconciliation - Alejandro Franco 
Where and why. Applied to the recording, removal and clearing of recently viewed restaurants. Students open restaurant details while walking around campus, often with weak or no signal (basements, elevators, crowded food courts). Without a strategy, every view opened offline would be lost and the history would show stale or missing data. The goal was that every action works the same with or without internet and reaches the backend (POST /analytics/restaurant-view, DELETE /me/recent-views/{id}, DELETE /me/recent-views) as soon as connectivity returns.

Local-first writes + persistent outbox. Every change is applied first on the device and then enqueued in the existing persistent outbox (Room table outbox), which survives app restarts and is flushed in order with exponential backoff; when the device is offline, WorkManager schedules the flush in the background. The Room write and the enqueue are executed together, so the UI updates instantly regardless of the network.

MainActivity.kt
<img width="1021" height="261" alt="image" src="https://github.com/user-attachments/assets/b3e2c971-a2c3-4e41-ad66-15220d6e225d" />

data/remote/RecentViewsRepository.kt
<img width="717" height="182" alt="image" src="https://github.com/user-attachments/assets/bc5f2053-1d7b-44f0-90dd-33446bb496de" />

Reconciliation without losing offline changes. When the server answers, its list does not yet contain the actions still waiting in the outbox. To avoid "resurrecting" a removed place or losing an offline view, the pending requests are replayed on top of the server snapshot (clear → remove → increment) before saving it. The original viewed_at timestamp travels with each view, so the backend stores the real moment of the visit and not the moment of the sync.

data/remote/RecentViewsRepository.kt
<img width="897" height="145" alt="image" src="https://github.com/user-attachments/assets/67c2df05-941b-4ada-9bed-7aab265edf0d" />

Transparent feedback to the user. The History screen shows an offline banner, the number of changes waiting to sync, and an Updated at HH:mm label that only changes when the server really answers (offline actions never fake a sync time). When connectivity returns, the outbox is flushed first and the history is refreshed afterwards.

ui/RecentlyViewedView.kt

<img width="640" height="128" alt="image" src="https://github.com/user-attachments/assets/311b16d3-544a-4d9c-befd-ba94db20f8cc" />

MainActivity.kt
<img width="795" height="51" alt="image" src="https://github.com/user-attachments/assets/53c912f7-187e-4e82-801b-e362dc7f480f" />


## Recently Viewed offline – Sofía Alcalá

The Recently Viewed view keeps working without internet. The user can still see their history, open restaurants and remove places from the list. The app explains what is happening, and everything done offline is sent to the backend automatically when the connection comes back. The strategy combines two patterns: cache then network to show the history, and save locally and sync for the changes the user makes.

When the view opens, the app first shows the history saved in the JSON file on the phone and then asks the backend for the newest version. Without internet, the request fails and the app keeps showing the saved history together with the time of the last update ("Updated at"), so the user knows how recent the list is. A dark banner with a crossed Wi-Fi icon appears at the top. It is not a generic "no connection" message: it explains that the list is the history saved on the phone and that removed places will sync later. For example, with the phone in airplane mode, the view still shows Kai Sushi and Starbucks with "Updated at 21:54", the last moment the app was able to reach the backend.

<img width="477" height="600" alt="image" src="https://github.com/user-attachments/assets/cd30b80f-f886-4c84-9cab-2034bc2080dc" />

Without internet, the user can still change the history. Opening a restaurant moves it to the top of the list, and swiping a card removes it. Both changes are applied on the phone right away, so the user never waits for the network or sees an error. Each change is also added to a queue of pending changes stored in the same file as the history, and the screen shows how many are waiting, for example "3 changes waiting to sync". Views are saved with the real time the restaurant was opened, so when they reach the backend later, the history and the business questions that use them keep the correct time instead of the time they were sent. For example, still offline, the user opened Cosechas and removed Kai Sushi: Cosechas appears first under Today, Kai Sushi is gone, and the counter shows the changes waiting to sync.

<img width="475" height="550" alt="image" src="https://github.com/user-attachments/assets/51908cc4-ae7d-42d0-a7da-6b39fe785138" />

Because the queue is stored in the file, the pending changes survive if the user closes the app while offline. They are sent the next time the app opens with a connection.

The app listens to the connectivity Stream of the `ConnectivityService` that the rest of my views already use. When the connection returns, it waits three seconds and asks for the history again, skipping the two-minute cache on purpose so the user does not keep seeing data from before going offline. Before downloading the list, it sends the pending changes to the backend in the same order they were made. The order matters: if the app downloaded the list first, the backend's version would overwrite the changes that had not been sent yet. If the backend rejects a change because it is no longer valid, that change is discarded so it does not block the rest of the queue. If the request fails because there is still no connection, the queue stays as it is for the next try. For example, once airplane mode is turned off, the banner and the counter disappear, the backend already has Cosechas as viewed and Kai Sushi as removed, and "Updated at" shows the new time, 21:56.

<img width="488" height="500" alt="image" src="https://github.com/user-attachments/assets/731c665e-a547-41b8-a9bb-f2b44b3b21d5" />

## Top Ranking offline – Camilo Tellez

**Strategy: cache then network, plus a queued refresh.** The ranking is always shown from the last version saved on the phone first, and then updated from the network when possible.

When the screen opens, `RankingRepository.snapshot()` reads the last ranking saved in SQLite and the screen shows it immediately, without waiting for any request. Then, if the phone is online and the data is older than 30 minutes, the app downloads restaurants, ratings and reviews again and recomputes the ranking. Without internet, the saved ranking stays on the screen with a specific message instead of a generic error: "Offline · showing saved ranking from 11:13", so the user knows how old it is.

If the user taps refresh while offline, the request is not lost and does not show an error. The screen says "Refresh queued · it will update when you're back online". The screen listens to the connectivity of `ConnectivityService.isOnline` (the same Stream Sofía's views use), and when the connection returns it runs the queued refresh by itself and the message changes back to "Updated …". If the user opens the screen offline for the first time, before any ranking was saved, it shows "You're offline and there is no saved data to rank" instead of an empty list.

For example, a student checks the ranking at 11:13 with internet. Later, in a classroom without signal, they open it again: the same ranking appears instantly. They tap refresh and see "Refresh queued". When the phone connects to the campus Wi-Fi, the ranking reloads without touching anything.

<img width="300" alt="Top Ranking offline: refresh queued" src="images/camilo-s4-ranking_offline_queued.png" />

## My Reviews and Review List offline - Kevin Hernandez
When offline the users can still access both My Reviews and Review List screens but they will be shown a yellow banner in the upper part of the screen indicating how long ago the data was last retrieved from the backend. Additionally, same as in the Review List view, in the new My Reviews screen users will also be able to see the reviews they wrote while offline with a different style and a tag indicating they are Pending to Sync. Once online, the reviews will be automatically push to the data base and will change their appearance to the standard.

<img width="250" height="550" alt="My Reviews offline with a Pending to Sync review and the yellow banner" src="https://github.com/user-attachments/assets/031a905b-7d53-4157-9fee-c6b57d35b4e7" />
<img width="250" height="550" alt="Review List Screen while offline showing the yellow banner" src="https://github.com/user-attachments/assets/236de890-240e-4cf6-9f58-3ef2525f8ae1" />

---
## Offline reviews and My Reviews – Juan Felipe Ochoa

In Sprint 3 a review could not be written without internet: the form was kept but "Submit" was disabled. That was corrected in this sprint. Now the student can always submit, nothing they write is lost, and the app is honest about what has and has not been posted ([PR #106](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/106)).

| Id | Event | System response | Anti-patterns avoided | Strategy | Storage | Data |
|---|---|---|---|---|---|---|
| JF-2 (corrected) | The student submits a review without internet | The review is saved on the phone. A message and the thank-you screen say it "is saved and will be posted when you're back online"; it appears on top as "Pending sync" in Reviews and in My Reviews; it is sent automatically when the connection returns | #4 lost content, #9 unexpected result from background process | Save locally and sync (queue) | Hive `pending_reviews` | Key-value <restaurantId, review> |
| JF-8 | The student opens My Reviews without internet | Shows the copy saved on the phone with the pending reviews on top, and "You're offline · N changes waiting to sync" (or the date of the copy) | #3 non-informative message, #4 lost content | Cache then network | Hive `my_reviews` | Key-value <user, saved list> |
| JF-9 | The student opens My Reviews offline for the first time | Explains that it needs internet once and loads by itself when the connection returns | #7 unavailable after recovery, #8 unclear behavior | Cache then network | — | — |
| JF-10 | The connection returns with pending reviews | "Syncing N changes…", the reviews are sent and the ratings refreshed; if the server rejects one, the student is told | #9 unexpected result from background process | Sync on reconnection | Hive | — |

Design decisions:
- **One pending review per restaurant.** The backend keeps one review per student and restaurant, so writing twice offline for the same place replaces the first review instead of sending two.
- **Only connection problems are queued.** A timeout or a server error (5xx) is retried later; a review rejected by the server (4xx) keeps the form open with the error, because retrying would never work.
- **Pending reviews belong to one account.** They are only sent with their owner's session. If the student logs out offline with pending reviews, the app warns that they will be lost.

<img width="437" height="1015" alt="my reviews offline" src="https://github.com/user-attachments/assets/6a3b0709-0b26-4b5a-9beb-6fb81f8adcf8" />
<img width="417" height="978" alt="offline-write-review png" src="https://github.com/user-attachments/assets/319261a6-01c3-4fad-a51b-fa717131f821" />
<img width="440" height="1012" alt="send a review offline" src="https://github.com/user-attachments/assets/95b5b2f8-d2a3-489e-a640-a0464d57a3ea" />
<img width="412" height="648" alt="offline-reviews-saved png" src="https://github.com/user-attachments/assets/bbf76b72-4550-49c3-b541-0a1940252bf3" />

My Reviews offline with the pending review first, and the same screen a few seconds after the connection returned.

---
## Top Ranking offline – Jerónimo Vásquez

**Cache then network.** `RankingViewModel.open()` restores a Room snapshot first, recalculates locally, and refreshes from the backend if connectivity is validated and the data is stale.

**Deferred refresh.** `RankingRefreshWorker` is scheduled as unique work `ranking-refresh` using `ExistingWorkPolicy.KEEP`, `CONNECTED` or `UNMETERED` constraints, exponential backoff and up to five attempts. It refreshes both windows and saves snapshots. The UI observes the work and reloads when it completes.

| Event | System response | Caching + retrieving | Storage |
|---|---|---|---|
| Open offline | Shows saved ranking and timestamp | Cache then network (#5) | Room |
| Refresh offline | Keeps ranking and shows `Refresh queued · it will update when you're back online` | Network falling back to cache (#3) | WorkManager |
| Reconnect | Automatically revalidates stale data | Cached on network response (#4) | Room and memory |
| Change criterion | Reuses memory result or computes locally | Cache falling back to network (#1) | LRU and Room |
| No data and no connection | Shows `You're offline and there is no saved data to rank` | Generic fallback (#6) | APK resources |
| Captive portal | Treats unvalidated connectivity as offline | Network falling back to cache (#3) | Connectivity state |

The strategy avoids blocked UI, endless progress, non-informative messages, lost content and unavailable functionality after reconnection. `ranking_last_refresh` is updated only after a successful network refresh, so local calculation does not falsely mark stale information as fresh.

Data fetching uses launch-time loading, background fetch, pull on demand and configurable expiration. Push was not implemented: FCM would require client and backend configuration and credentials, while existing refresh mechanisms already cover the freshness requirements.

<img width="372" height="768" alt="image" src="https://github.com/user-attachments/assets/aafc7267-c967-4541-a00b-23ea2ca96612" />
<img width="377" height="782" alt="image" src="https://github.com/user-attachments/assets/7553efd9-82bd-4e22-b868-429be93b2fbc" />
<img width="368" height="786" alt="image" src="https://github.com/user-attachments/assets/78930a00-2071-485d-9475-95f7a49c039c" />
<img width="361" height="777" alt="image" src="https://github.com/user-attachments/assets/530aed94-4d59-4a9c-952c-9ee44650f4b5" />


# Local Storage Strategies




## Room-Backed Recently Viewed History with Reactive Reads, Safe Migration and Retention Rules - Alejandro Franco 
Where and why. Applied to the persistence of the Recently Viewed history. Initially the history only lived in memory / a JSON blob, so it disappeared when the process died and could not be queried efficiently. A history is structured data (one row per restaurant with a counter and a timestamp) that needs ordering, upserts, deletions and limits, so a relational table in Room (already used by the app for reviews, saved places and the outbox) was the right fit instead of SharedPreferences or files.

Dedicated table with index and safe migration. A recent_views table was added with the restaurant id as primary key and an index on lastViewedAt, which is the column used for ordering and pruning. The database version was increased from 4 to 5 with an explicit migration, so existing users keep all their data (no destructive migration). Any history previously saved as a JSON document is imported automatically into the new table on first launch.

data/local/Entities.kt
<img width="773" height="190" alt="image" src="https://github.com/user-attachments/assets/4b5e211c-17be-4833-8cef-58a4e587a38a" />

data/local/AppDatabase.kt
<img width="1050" height="191" alt="image" src="https://github.com/user-attachments/assets/74462239-f617-4549-a24b-3d26cf3cf6c1" />

Single source of truth with reactive reads and atomic writes. The UI never keeps its own copy of the history: both the Saved preview and the History screen observe a Room Flow, so any change (a new view, a removal, a server sync) is reflected immediately on both screens. Writes are executed inside transactions, so incrementing a counter can never lose a view even if two openings happen at the same time.

data/local/AppDao.kt

<img width="583" height="73" alt="image" src="https://github.com/user-attachments/assets/65c4c809-91e6-4379-8d07-1ec2d0137fb3" />

data/local/LocalStore.kt
<img width="840" height="240" alt="image" src="https://github.com/user-attachments/assets/a453e47c-8a3a-406d-8e75-3880a612c4ce" />

Retention and data lifecycle. To keep storage bounded, only the last 50 places from the last 30 days are kept (pruned on every write, on every sync and on app start). The history is user data and not cache: the Clear cache action in Settings does not delete it, while logout or an account change wipes it so another user never sees someone else's history.

data/local/AppDao.kt
<img width="961" height="107" alt="image" src="https://github.com/user-attachments/assets/182b816d-82ca-4363-be2b-ba57f1f081c6" />



## Viewing history in a file – Sofía Alcalá

For this sprint, I stored the viewing history in a JSON file on the phone. In Sprint 3 I had already used a relational database (sqflite), SharedPreferences and Hive, so this time I used the remaining type of local storage: files.

### What is stored
The file is called `recent_views.json` and is saved in the app's private documents folder, which I get with the `path_provider` package. Other apps cannot read this folder, and it is kept when the app is closed. The file contains the list of recently viewed restaurants (restaurant id, number of views and time of the last view) and the time of the last sync with the backend. For example:

    {
      "updated_at": "2026-11-24T17:15:00Z",
      "items": [
        {"restaurant_id": "1", "view_count": 5, "last_viewed_at": "2026-11-24T17:10:00Z"}
      ]
    }

The file is read only once, the first time the history is needed. When the user opens the Recently Viewed screen, the app first shows the history from the file and then asks the backend for the newest version. If the backend answers, the list on the screen is updated and the file is written again. If there is no connection, the app keeps showing what was in the file, together with the time of the last update, so the user knows how recent it is. The file is also updated every time the user opens a restaurant, removes one from the history or clears it.

To avoid a damaged file, the app never writes directly over it. It first writes the new content to a temporary file and then renames it to `recent_views.json`. Renaming is a single step, so if the app is closed in the middle of a write, the previous file stays complete instead of being left half-written. When the user logs out, the file is deleted, so the next person who uses the same phone never sees someone else's history.

For example, if a student opens Starbucks and Kai Sushi on campus, then loses the connection and closes the app, the next time they open Recently Viewed both restaurants are still there, with the time of the last update, even though the app could not reach the backend. The console shows "Could not load recent views from the backend, using the saved file", which confirms that the list came from the file.
 
<img width="1368" height="90" alt="image" src="https://github.com/user-attachments/assets/10db1017-9c2a-4c7b-bb48-5591b133133e" />  

<img width="450" height="411" alt="image" src="https://github.com/user-attachments/assets/20e0e7f6-c211-4887-91d0-9614ba23e6c9" />  

The history is a small list that is always read and saved as a whole: the app never needs to search for one row or join it with other data, so a relational database would add tables and queries without any benefit. The list also has the same JSON shape that the backend sends, so the app can store it as it is, without converting it into tables or objects. A file is enough for this data, keeps the code simple, and is easy to inspect while debugging.

## Rankings in a relational database – Camilo Tellez

**Strategy: relational database (sqflite).** Every computed ranking is saved in `ranking.db` (`lib/ranking/ranking_db.dart`). In Sprint 3 I used `flutter_secure_storage` and SharedPreferences, so this time I used a relational database.

The table `ranking_rows(criterion, time_window, slot, position, restaurant_id, score, review_count, computed_at)` has one row per restaurant per ranking. `slot` is 0 for the current ranking and 1 for the previous one. A second table, `ranking_meta`, stores the time of the last successful refresh, which is what the 30-minute TTL is checked against.

The data is relational: many rows with the same columns, always read by criterion and window and ordered by position, which is exactly a `SELECT … WHERE criterion = ? AND time_window = ? ORDER BY position`. When a new ranking has a different order, it is saved in one transaction that moves the current ranking to the previous slot and writes the new one, so if the app is closed in the middle the database never has half a ranking. The ranking is only written when the order changes, so the previous version always holds the last different order, which is what the ▲/▼ arrows compare against. SharedPreferences would force me to read and rewrite the whole JSON of all ten rankings to change one, and could not keep both versions in a clean way.

For example, Cosechas was 2nd yesterday and today new reviews move it to 1st. The new order is saved in slot 0, yesterday's order goes to slot 1, and the card of Cosechas shows "▲ 1". If the student opens the screen offline tomorrow, both versions are still in the database, so the ranking and its arrows show the same.

The photos downloaded from `image_url` are stored as files in the app support folder (explained in the Sprint 3 corrections).

## Review drafts in a typed Hive box – Juan Felipe Ochoa

While the student fills in a review, the answers are saved on the phone, and when they come back to that restaurant's form it is restored with "Draft restored from device" and a "Discard" option ([PR #109](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/109)).

**Why Hive and a typed box.** In Sprint 3 I used sqflite and SharedPreferences, so this strategy is different. The draft is stored as a Dart object (`ReviewDraft`) in a typed box (`Box<ReviewDraft>`) with a hand-written `TypeAdapter`, which writes it in binary in a fixed field order. Compared with a JSON file (Kotlin) or SharedPreferences, there is no manual parsing, the types are respected when reading, and saving one draft never rewrites the others. The adapter writes a version byte first, so if a field is added later, the old drafts can still be read.

| What | Decision |
|---|---|
| Key | `restaurantId`: one draft per restaurant |
| When it is written | 400 ms after the last change (not on every letter), and immediately when the screen closes or the app goes to the background |
| When it is deleted | When the review is sent or queued, with Discard, when the form is left empty, and on logout |
| Owner | The draft stores the user id and is never restored for another account |

<img width="436" height="1007" alt="jf-s4-draft-restored" src="https://github.com/user-attachments/assets/7ad519eb-1748-44a5-be2c-1fda3df009c2" />

## Review Drafts as a file in local directory -  Kevin Hernandez

In the previous iteration of the app, closing the app or leaving the Write Review screen meant losing all progress and starting over. To solve this, I implemented a local draft persistence feature in `ReviewDraftStore.kt` that keep tracks of the progress made in the review saving a JSON file with the following structure:

```
{
  "taste": 4,
  "attention": 5,
  "price": 3,
  "options": 4,
  "dietary_options": [
    "Vegetarian",
    "Gluten-Free"
  ],
  "comment": "Great lunch combo, fast service."
}
```

Each draft is saved per restaurant `(review_drafts/draft_<id>.json)` inside the app's private internal storage directory using `context.applicationContext.filesDir`, with all file I/O executed off the main thread on `Dispatchers.IO`. When the user returns to the Write Review screen, the app checks for an existing draft, restores the saved ratings, dietary tags, and comment, and displays a banner at the top with a button to discard the draft if they prefer to start fresh.

<img width="250" height="550" alt="Write Review Screen showing the Discard draft banner" src="https://github.com/user-attachments/assets/eca59058-d52e-4511-a605-4892527cc691" />

To protect user privacy, all saved drafts are recursively deleted on logout via `ReviewDraftStore.clearAll()` inside `AppServices.purgeUserData()`. Similarly, if a session expires and a different account logs in, `AppServices.ensureDataOwner(userId)` detects the account mismatch and wipes any leftover drafts before loading the UI.

---
## Ranking snapshots in Room – Jerónimo Vásquez

`RankingSnapshotEntity` stores `criterionName`, `windowName`, `generation`, `position`, `restaurantId`, `score`, `reviewCount` and `computedAt`. The composite primary key is `(criterionName, windowName, generation, position)`.

Generation 0 represents the current ranking and generation 1 the previous ranking. Migration `MIGRATION_3_4` creates `ranking_snapshots` without deleting existing information. `LocalStore.saveRankingSnapshot` performs the rotation in a transaction: deletes generation 1, moves generation 0 to 1 and inserts the new generation 0. History rotates only when restaurant order changes. This preserves movement arrows across repeated openings and restarts.

`RankingMovement.apply` compares current positions against the appropriate previous generation; restaurants without a baseline do not display movement. Public snapshots survive logout but are removed by Clear cache. This is relational local storage because the feature needs keyed queries and atomic updates rather than an unstructured preferences value.



# Multi-threading Strategies



## Background UI Model, Mutex-Protected Sync and Bounded Parallel Image Prefetch - Alejandro Franco
Where and why. Applied to three points of the feature where work was either blocking the main thread or exposed to race conditions: (1) building the History UI model, (2) synchronizing the history with the server while new views are being recorded, and (3) downloading the restaurant images of the history. Kotlin coroutines with explicit dispatchers were used because they are already the concurrency model of the app and support structured cancellation.

Background UI model with cancellation (Dispatchers.Default). Joining the history with the restaurant catalog, grouping by day, evaluating opening hours (isOpen) and formatting every label used to run on the main thread during composition, on every recomposition. Now a presenter computes the whole model on Dispatchers.Default through produceState; when the data changes while a computation is running, the stale computation is cancelled ("latest wins"), and the model is refreshed every minute so the Open/Closed state stays correct.

MainActivity.kt

<img width="632" height="116" alt="image" src="https://github.com/user-attachments/assets/8a325ce2-0b8e-4b29-a196-aadf617d8729" />

Mutex to remove a real race condition. A view recorded while a sync was in progress could be lost: the sync read the pending queue, the new view was written, and then the sync replaced the whole table with a snapshot that did not include it. A Mutex now makes "write to Room + enqueue in the outbox" and "read pending + replace the table" mutually exclusive. The network call stays outside the lock, so nothing waits on the internet, and JSON parsing / merging run on Dispatchers.Default.

data/remote/RecentViewsRepository.kt
<img width="838" height="307" alt="image" src="https://github.com/user-attachments/assets/61ba704b-9723-4fd7-b986-279dbfc14825" />

Bounded parallel image prefetch (Dispatchers.IO + Semaphore). While online (and with Data Saver off), the images of the history are downloaded in parallel on Dispatchers.IO with at most 3 concurrent downloads, so they are stored in Coil's disk cache and remain visible later without internet, without saturating the network or the I/O pool. The strategy was verified with automated checks: the race test fails when the Mutex is removed and passes with it, and the prefetch completed 12 tasks with a measured peak of exactly 3 concurrent downloads.

ui/RecentlyViewedPresenter.kt
<img width="757" height="111" alt="image" src="https://github.com/user-attachments/assets/322f8290-0052-4c31-a9fb-8ae084f38090" />


## Long-lived worker isolate – Sofía Alcalá
For this sprint, the Recently Viewed feature uses a long-lived worker isolate to do its background work. In Sprint 3 I had used `Isolate.run`, which creates a new isolate for one task and destroys it when the task finishes. This time I used a different approach: an isolate that is created once with `Isolate.spawn`, stays alive while the app is open, and receives several tasks through messages.

In Flutter, everything runs by default on the main isolate, which is also the one that draws the screen. The Recently Viewed feature has to do work that is not waiting for the network but real CPU work: turning the history file's text into data when it is read (JSON decoding), turning the data back into text when it is saved (JSON encoding), and sorting and grouping the restaurants into Today, Yesterday and Earlier. This work happens every time the user opens a restaurant, removes one from the history or opens the view. If it ran on the main isolate, a long history could make the screen stutter while the user scrolls or swipes. Moving it to another isolate keeps the main isolate free to draw the screen.

Creating an isolate has a cost since Dart has to start a new thread with its own memory. With `Isolate.run`, that cost is paid on every task. In this feature, the tasks are small and very frequent (opening one restaurant already means updating the list and saving the file), so creating a new isolate each time would cost more than the work itself. A long-lived isolate pays the startup cost only once and is then reused for every task. For example, the console shows "History worker isolate started" only the first time the history is needed; after that, the user can open restaurants, remove items or reopen the view many times, and the message never appears again because the same isolate keeps working.

The worker lives in `lib/services/history_worker.dart`. The first time it is needed, the main isolate creates a `ReceivePort` and starts the worker with `Isolate.spawn`, giving it the port's `SendPort`. The worker creates its own `ReceivePort` and sends its `SendPort` back, so both isolates can send messages to each other. Isolates do not share memory, so they only exchange simple data such as strings, numbers, lists and maps.
Each request the main isolate sends is a small list with an id, the name of the task and its data, for example `[3, 'group', data]`. The worker runs the task (`decode`, `encode` or `group`) and answers with the same id and the result. On the main side, every request waits on a `Completer` saved under its id, so when an answer arrives it is delivered to the request that asked for it, even if several requests are being processed at the same time. To the rest of the app this is hidden behind three simple async functions: `HistoryWorker.decode()`, `HistoryWorker.encode()` and `HistoryWorker.group()`, which the history service and the screen call with `await`.
The grouping logic itself lives in `lib/utils/history_grouping.dart` as a top-level function that only receives data and returns data, without touching the screen or any shared state. That is what allows it to run inside the worker. Because the screen groups the history asynchronously, it uses a counter so that if the list changes again before an answer arrives, the outdated answer is discarded and only the newest one is shown correctly.

<img width="594" height="24" alt="image" src="https://github.com/user-attachments/assets/1b8d1e21-16ed-440f-bc33-e35a470a8d62" />

## Top Ranking: isolate and parallel downloads – Camilo Tellez

### Strategy 1: Isolate (`Isolate.run`) to compute the rankings
Computing a ranking means grouping every review by restaurant, averaging the right category, smoothing the score and sorting the list, for 5 criteria. It is CPU work, not waiting, so a Future alone would still run it on the UI thread. `RankingEngine.computeAllInBackground` sends a copy of the data (`RankingInputs`, only plain values) to `Isolate.run`, which computes **all 5 criteria in one run** and returns them. Doing all of them at once means that switching between pills afterwards is answered from the cache and never starts another isolate. The run is wrapped in a `TimelineTask` called `RankingEngine.computeAll`, so it can be seen in the DevTools timeline. A test checks that the isolate returns exactly the same ranking as the main thread.

### Strategy 2: Futures with handlers, async/await and `Future.wait`
To refresh, the repository needs the restaurant list, the rating summaries and the reviews of every restaurant. Requesting them one after another would add the time of every request. `refreshSources()` starts all of them at the same time with `Future.wait`, and the method itself is `async` and waits for the result with `await`. Each review request has its own handlers: `.then` counts the restaurants that really answered from the network (not from their offline copy), and `.catchError` logs the failure of that one restaurant without cancelling the others. If at least one restaurant answered, the time of the refresh is saved for the TTL. This way, if one restaurant fails, the ranking is still computed with the rest instead of showing an error.

For example, with 4 restaurants the logs show "Ranking: refresh done, 4/4 restaurants answered" followed by "cache=MISS … compute=…ms" the first time, and "cache=HIT" when the user switches to Taste and back.

## My Reviews: Stream, subscription lifecycle and shared sync – Juan Felipe Ochoa

Flutter runs the app's Dart code on one main thread with an event loop. In Sprint 3 I used `Isolate.run` for CPU work (the reviews summary) and simple Futures for requests. My Reviews needed something different: its data arrives in **two moments**, the copy on the phone and then the backend's answer.

**1. A Stream that emits twice.** `MyReviewsService.watch()` is an `async*` function: it emits the local copy at once and then the network answer, which also refreshes the copy. A Future returns one value; a Stream returns several over time. After the network answer it reads the pending queue again, because it may have been sent while waiting.

**2. Subscription lifecycle.** The screen subscribes when it opens, subscribes again when the connection returns or the pending queue changes, and cancels the subscription in `dispose()`. A subscription left alive would keep calling `setState` on a closed screen, which is a leak (Performance class, micro-optimization #12).

**3. A shared Future for the sync.** The queue can be sent from three places at almost the same time: on reconnection, when the app opens and on logout. `syncPending()` returns the same Future while a sync is running, so a review is never posted twice, and logout can wait for it to finish.

No new isolate is needed here: this work is waiting for the network and the disk, not computing, and the `await` frees the main thread while the operating system does the I/O.

## Lifecycle-aware foreground cache refresh - Kevin Hernandez
In the previous iteration of the app, cached data was only revalidated when the user manually pulled to refresh, refocused the app, or reconnected to the internet. To keep information such as crowding reports, restaurant ratings, and reviews fresh automatically without blocking the UI thread or wasting battery, I implemented a lifecycle-aware foreground coroutine watcher in `MainActivity.kt` that checks cache TTLs every 60 seconds while the app is online and in focus.

Since this coroutine is tied to the Compose lifecycle, the loop suspends with `delay()` instead of blocking a thread and cancels automatically whenever the user backgrounds the app or goes offline. On each tick, `refreshStale(force = false)` runs independent repository checks concurrently via `coroutineScope { launch { ... } }`, fetching the data base only for resources whose TTL has expired. Finally, I separated the concurrency lock (`syncInFlight`) from the UI spinner state (`refreshing`) so silent background refreshes cannot overlap outbox flushes and never trigger the pull-to-refresh animation.

---
## Top Ranking: structured concurrency – Jerónimo Vásquez

### Strategy 1: CPU parallelism

`RankingEngine.computeAll` uses `coroutineScope` and five `async(Dispatchers.Default)` tasks, one per criterion. Input review aggregation is shared. Structured concurrency propagates cancellation and failures; `ensureActive()` inside loops prevents obsolete work from continuing unnecessarily.

### Strategy 2: Parallel I/O

`RankingRepository.gatherInputs` reads restaurants, summaries, reviews and occupancy concurrently using `Dispatchers.IO`. `refreshSources` revalidates independent sources concurrently and reuses bounded review requests. CPU and I/O dispatchers are separated to avoid blocking the UI or occupying I/O threads with computation.

### Strategy 3: Lifecycle and cancellation

`RankingViewModel.load` cancels the previous Job when users change criteria or windows. WorkManager handles deferred refresh independently of screen lifetime. The ranking engine tests check consistency between individual and parallel criteria, ranking order, fallback rules and cancellation.



# Caching Strategies



## Two-Level TTL Cache (Memory → Room → Network) with Request De-duplication for History Sync - Alejandro Franco
Where and why. Applied to the synchronization of the history with GET /me/recent-views. Before this strategy, the app requested the full history from the server every time the Saved tab or the History screen was opened and also every 60 seconds from the periodic refresh, even if nothing had changed. Since the history only changes through actions already applied locally, most of those requests were redundant: they consumed mobile data, battery and backend capacity.
Two-level cache with TTL (memory → Room → network). A freshness TTL of 2 minutes was added to the app's existing CacheTtl policy, and it is scaled by the user's cache freshness preference (short / normal / long). The lookup goes first to an in-memory MemoryCache (L1), then to the last sync timestamp persisted in Room (L2, survives restarts) and only goes to the network when both are stale.

data/cache/CachePolicy.kt

<img width="433" height="45" alt="image" src="https://github.com/user-attachments/assets/622a1454-b61f-406d-a2cf-e4f69c8b2a27" />

data/remote/RecentViewsRepository.kt
<img width="931" height="185" alt="image" src="https://github.com/user-attachments/assets/6f2f5283-033c-47dc-a796-e9c0e6824d5f" />

Request de-duplication and correct invalidation. MemoryCache.getOrLoad shares a single in-flight request: if the Saved tab, the History screen and the periodic refresh ask at the same time, only one network call is made and all of them receive its result. The cache is invalidated when it could become wrong: on Clear cache, on logout and on account change, so a new user never gets another user's history marked as fresh.

AppServices.kt

<img width="407" height="160" alt="image" src="https://github.com/user-attachments/assets/c9e6cec5-8ee2-4717-bf40-278a99b92596" />

Visible state and manual override. The History screen shows Updated at HH:mm · cached when the data comes from cache, and a Refresh action that bypasses the cache (force = true). The behaviour was verified with automated checks: first open → network; reopen within 2 minutes → memory hit (0 requests); after 2 minutes → network; restart → disk hit; 3 concurrent calls → 1 request; TTL multiplier respected.

ui/RecentlyViewedView.kt

<img width="685" height="103" alt="image" src="https://github.com/user-attachments/assets/ec95ee16-b799-4906-a2e4-796084956a08" />



## Time-based cache for the viewing history – Sofía Alcalá

For this sprint, the Recently Viewed feature uses a time-based cache (TTL, time to live) for the history that comes from the backend. In Sprint 3 I implemented an LRU cache for search results, which removes entries when the cache is full, based on how recently they were used. This time the cache is different: entries are not limited by size but by time, so the history is reused for two minutes and then considered stale.

The history is requested from the backend in several places: when the app opens, every time the user enters the Recently Viewed screen, and when the Saved screen shows its preview. Before this change, each of those moments sent a new `GET /me/recent-views` request, even if the previous answer had arrived a few seconds earlier and nothing had changed. For example, a student who goes into "See all", goes back to Saved and opens it again three times in one minute would send four identical requests, spending mobile data and battery and making the backend do the same work again. The history does not change that fast, because it only changes when the same user opens or removes a restaurant, and those changes are already applied locally on the phone.

The cache lives in `RecentViewsService`. Every time the history is downloaded successfully, the service saves the time of that request. When the app asks for the history again, the service first checks how long ago the last request was. If it was less than two minutes ago, it is a cache hit: the list already in memory is used and no request is sent. If more than two minutes have passed, it is a cache miss: the service asks the backend again and restarts the timer. For example, the console shows "Recent views cache miss: asking the backend" when the app opens, "Recent views cache hit: fetched 8s ago, no request sent" when the user enters the view a few seconds later, and a new miss once the two minutes are over.

<img width="832" height="82" alt="image" src="https://github.com/user-attachments/assets/307f624b-1aeb-4316-ade7-c145a6a6cb7b" />

The cache also handles some special cases. If two parts of the app ask for the history at the same time, for example the app starting and the user opening the view right away, both share the same request instead of sending two. When the user pulls the list down to refresh, the cache is skipped on purpose, because the user is explicitly asking for the newest data. When the user removes a restaurant or clears the history, the backend's answer already contains the updated list, so it is used as a fresh response and the timer restarts. Finally, when the user logs out, the cache is emptied, so the next account never reuses another person's history.

The time needed to be long enough to avoid repeated requests while the user moves between Saved and the Recently Viewed screen, but short enough that the list is not shown outdated for long. Two minutes covers a typical moment of browsing the app, and the user can always force a refresh by pulling the list down. The time to live is defined in one constant, `freshFor`, so it can be changed easily.

<img width="847" height="36" alt="image" src="https://github.com/user-attachments/assets/2b2be1c1-7909-4000-a644-df5d5a0ded69" />

<img width="699" height="46" alt="image" src="https://github.com/user-attachments/assets/55db6f57-1ee2-4b26-8d98-b29495fae68c" />

## LRU cache of rankings – Camilo Tellez

**Strategy: LRU (Least Recently Used) cache in memory, with a 30-minute TTL for the data.** `RankingCache` (`lib/ranking/ranking_cache.dart`) is the same structure as the Kotlin `RankingCache`.

**Structure.** It is a `LinkedHashMap`, which keeps the keys in insertion order. Every `get` of an existing key removes it and inserts it again, so the most recently used ranking is always last and the least recently used is first. When a `put` goes over the limit, the first key is evicted. `get`, `put` and eviction are O(1).

**Parameters.**
- **10 entries.** There are 5 criteria × 2 windows = 10 rankings for the current data, so the whole screen fits and switching pills back and forth never recomputes, while memory stays small.
- **Key = criterion | window | fingerprint of the data.** The fingerprint is a hash of the reviews, ratings and crowding reports. When any of them changes, the key changes, so an old ranking is never returned: it is simply a miss, and the LRU evicts it later. This avoids invalidating entries by hand.
- **30-minute TTL.** Reviews and crowding change during the day, so after 30 minutes the data is downloaded again when the screen opens online. Inside that time, opening the screen does not send any request.
- **Hits and misses are counted** and printed in the logs, so the effect can be checked.

For example, the student opens Top Ranking (miss: the isolate computes the 10 rankings and they are cached), taps Taste, Service and back to Overall (3 hits, no isolate, no request). If someone writes a new review, the fingerprint changes and the next load is a miss that recomputes with the new review.

The restaurant photos also use a cache: memory first, then disk, then network (explained in the Sprint 3 corrections).

---
## Size-aware LRU and ranking memoization – Jerónimo Vásquez

Sprint 3 cached network responses; Sprint 4 additionally caches computation results. The final implementation uses `android.util.LruCache`, behind `CacheBacking`, with a budget of one eighth of the maximum heap in KB, capped at 4096 KB. `sizeOf` estimates row memory at 192 bytes per row. The cache key combines criterion, window and an input fingerprint. Changed inputs produce a new key; old entries are evicted by LRU. `onTrimMemory` trims or clears cached results.

| Source | Meaning | Debug indicator |
|---|---|---|
| MEMORY | Fingerprint-validated LRU hit | Green |
| DISK | Room snapshot | Blue |
| NETWORK | Computation after network refresh | Red |
| LOCAL | Computation from local inputs | Gray |

| Course strategy | Implementation |
|---|---|
| Cache falling back to network | Memory lookup, local computation, repository fetching when required. |
| Cached on network response | Stores computed rankings, snapshots and successful refresh timestamp. |
| Cache then network | Displays disk snapshot first, then revalidates. |
| Network falling back to cache | Preserves existing data on failed manual refresh. |
| Generic fallback | Informative empty state or image placeholder. |
| Network only | Reserved for authentication, not ranking. |

TTL is 30 minutes, scaled by the user's freshness preference. The hierarchy is inspired by Glide/Picasso; the debug indicators help identify the source. Coil provides image memory and disk caching. The final implementation replaces the preliminary fixed-entry AndroidX LRU design with a memory-budgeted Android LRU.

## My Reviews: event-based in-memory cache (write-through) – Juan Felipe Ochoa

In Sprint 3 my reviews cache was an LRU with a 2-minute TTL, because the reviews of a restaurant are written by any student and the app cannot know when they change. My Reviews is different: **only the student changes their own reviews, and always through the app**. So this cache does not expire by time: it stays exact through events ([PR #110](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/110)).

| | Sprint 3 (reviews of a restaurant) | Sprint 4 (My Reviews) |
|---|---|---|
| Who changes the data | Any student | Only the logged-in student |
| How it stays fresh | Expires after 2 minutes (TTL) | Updated by events (publishing or syncing a review) |
| When a review is written | The entry is removed and requested again | **Write-through:** the review answered by the server is written into the cache and into the Hive copy; no extra `GET` |
| Structure | LRU (LinkedHashMap, access order) | `HashMap<restaurantId, Review>`: O(1) get/put |
| Eviction | By size (3 restaurants) | None: one review per restaurant, so the size is bounded by the catalog |

Effects: reopening My Reviews in the same session reads no disk and sends no request; after publishing a review, My Reviews shows it without downloading the list again; and when an offline review is synced, its card changes from "Pending sync" to normal without flickering. The cache is filled only from a complete network answer, never from one single review, so it can never show a partial list. It is cleared on logout.

Known limitation: a review written from another device appears after the app is restarted, because the cache lives in memory for the session.

## Reusing the Existing Cache for Reviews & Freshness- Kevin Hernandez
Rather than building a new caching mechanism, I reused the app's existing `DocumentCache`, `MemoryCache`, and `CachePolicy` already wired into `ReviewRepository.kt` to cache both per-restaurant reviews and the user's own reviews (`my_reviews`). When fetching `/me/reviews`, `myReviews()` saves the response in memory and on disk with `policy.now()`, while `cachedMyReviews()` and `revalidateMyReviews(force)` read from that cache and skip network calls whenever `CacheTtl.REVIEWS` is still fresh. To power the offline freshness banners without creating extra timestamp keys in LocalStore, I reused the `fetchedAt` metadata already saved by DocumentCache. I added `myReviewsLastSync()` in `ReviewRepository.kt` for MyReviews View and queried `services.documentCache.fetchedAt(CacheKeys.reviews(restaurantId))` in `MainActivity.kt` for ReviewsList View, falling back to the global `lastSyncTime` when needed. Finally, `clearMyReviewsCache()` is called inside `AppServices.purgeUserData()` and `AppServices.ensureDataOwner(userId)` so cached personal reviews are cleared on logout or when switching accounts. 

# Micro-optimization strategies

## Faster History Rendering with a Low-Allocation Presenter, Memoization and Compose Skipping - Alejandro Franco

Where and why. Applied to the hot path of the History screen and the Saved preview: the function that builds the UI model (executed on every data change and every minute) and the rows of the LazyColumn (executed on every scroll and recomposition). The original version allocated a new Calendar for every entry, created new SimpleDateFormat objects on every call, re-sorted a list that Room already returns sorted, built intermediate collections with groupBy, searched the removal candidate with a linear scan, decoded full-size images for 96 dp thumbnails and recomputed opening hours during composition.
Optimizations in the presenter and repository. A single reusable Calendar, thread-safe reused formatters (ThreadLocal), memoized day labels, skipping the sort when the input is already ordered, pre-sized ArrayList/HashMap, a single pass with StringBuilder instead of groupBy + string templates, an O(1) byId map, and memoization of the whole result when the inputs did not change (same instance → no recomposition). In the repository, the offline merge went from O(n·m) (filtering the list on every pending request) to O(n+m) with a LinkedHashMap.

ui/RecentlyViewedPresenter.kt
<img width="881" height="247" alt="image" src="https://github.com/user-attachments/assets/160d40e5-fd9a-4e10-a421-1bd5da99eea2" />

Optimizations in Compose. @Immutable on the UI models so Compose can skip unchanged rows; contentType in the LazyColumn so header and item compositions are reused while scrolling; shapes hoisted to top-level constants instead of being allocated on every recomposition; images decoded at thumbnail size (thumbnailSize = 96.dp in the History, 150.dp in the Saved preview) instead of full resolution; and the Saved preview now uses the precomputed isOpen instead of parsing the opening hours on every recomposition.

ui/RecentlyViewedView.kt
<img width="810" height="122" alt="image" src="https://github.com/user-attachments/assets/2900934a-8d07-445a-8ddb-99664668b353" />

Performance evaluation (before vs. after). The presenter was benchmarked on the JVM (Kotlin 2.2.10, warm-up of 30 runs, median of 4 complete runs), comparing the previous and the optimized implementation over the same input. Equivalence was also verified: on 30 random datasets (sorted and unsorted) the optimized output is identical to the previous one.

| Scenario | Before | After | Improvement |
|---|---|---|---|
| Build History model – 50 places (normal case) | 94.0 µs | 64.2 µs | **1.5× faster** |
| Build History model – 5,000 places (stress) | 12,725.0 µs | 7,103.9 µs | **1.8× faster** |



**Typical operations: before vs. after**

<img width="1350" height="780" alt="summary_typical" src="https://github.com/user-attachments/assets/606f436e-1a68-422f-a12d-662e1fc55c9e" />

This chart compares the four most common operations of the Recently Viewed feature before and after the micro-optimizations (median of 4 runs). Building the History model for a typical history of 50 places went from 94.0 µs to 64.2 µs (1.5× faster), and parsing 200 dates received from the server went from 335.5 µs to 267.3 µs (1.3× faster) thanks to the reused `ThreadLocal` formatters.

The biggest gains appear in the two cases that happen most often in real use. Rebuilding the model when the data did not change (the 60-second refresh or reopening the screen) dropped from 77.5 µs to 2.4 µs (32× faster), because memoization returns the same instance and Compose skips the recomposition. Merging 50 pending offline changes dropped from 33.0 µs to 1.9 µs (17.5× faster) after replacing the list filtering with a `LinkedHashMap`.

**Building the History model: time per build**

<img width="1350" height="780" alt="presenter_time" src="https://github.com/user-attachments/assets/e1587272-abcc-4626-87a4-50ca5ab41fae" />

This chart shows how long it takes to build the History model as the number of places grows from 10 to 5,000 (logarithmic scales). The optimized version is faster at every size, and the gap widens as the history grows: with 5,000 places the build goes from 12,725 µs to 7,104 µs (1.8× faster), because the per-entry `Calendar`, the repeated formatting and the extra sort no longer scale with the size of the list.

With 25 places the two lines almost touch (57.0 µs vs. 52.9 µs), which shows that for very small histories the fixed cost of the build dominates. Even in that case, the next chart shows that memory still improves.

**Building the History model: memory allocated per build**

<img width="1350" height="780" alt="presenter_alloc" src="https://github.com/user-attachments/assets/d2a953ec-96ba-4940-a9ee-a4e36e0d8a7f" />

This chart shows the memory allocated each time the History model is built. It is the most consistent improvement: the optimized version allocates between 31 % and 47 % less memory at every size, for example 126.6 KB vs. 87.5 KB with 50 places and 17,180 KB vs. 9,021 KB with 5,000 places. The reduction comes from removing short-lived objects (one `Calendar` per entry, new `SimpleDateFormat` instances, and the intermediate lists created by `groupBy`, `filter` and string templates).

Less temporary memory means less work for the garbage collector. On a phone, garbage-collector pauses on the main thread are what users notice as stutter while scrolling, so this reduction directly helps the History list stay smooth, especially on low-end devices.

**Merging pending offline changes over the server list**

<img width="1350" height="780" alt="merge_time" src="https://github.com/user-attachments/assets/82b3ee51-4596-4553-ac41-ebabd669eeb9" />


This chart measures the merge that replays the changes made offline on top of the list returned by the server, with a history of 50 places and from 10 to 1,000 pending changes. Before the optimization the merge was O(n·m): every pending change scanned and copied the whole list, so the time grew quickly, reaching 1,166 µs with 1,000 changes.

After switching to a single `LinkedHashMap` the merge became O(n+m), and the line stays almost flat: 25.5 µs with 1,000 changes, 45.7× faster. This matters right after the device reconnects, when many changes made offline are synchronized at once and the merge must finish quickly so the history is updated without delay.





















## Map match score: fewer isolates – Camilo Tellez

**Problem.** In Sprint 3 the Map started a new isolate to compute the match score every time the GPS sent a new position, and each run had a number so older results were ignored. The feedback was that, while the user is moving, a new position can arrive before the isolate finishes, so the result of every run is discarded and the banner may never update. Even when it did update, the app was recomputing the same scores for positions only a few meters apart.

**Change** ([PR #90](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/90)):
- `CoalescingRunner` (`lib/utils/coalescing_runner.dart`): only one match isolate runs at a time. Requests that arrive while it is running are merged into one re-run with the newest data, so the latest result is always delivered and never discarded forever.
- 50 m throttle: the scores are only recomputed when the user moved more than 50 m since the last computation, or when the survey or the restaurant list changed. Distances on the cards still update with every GPS position, because they are cheap.
- "Calculating your match…" is shown while the first result is not ready, and if the isolate fails, the scores are computed on the main thread as a fallback.

**Measurement.** I ran the same scenario before and after the change in profile mode on an Android emulator: open the Map logged in with a completed survey and walk 600 m (30 GPS positions, 20 m apart, every 6 s). The runs were recorded with the Dart VM timeline, the same one DevTools shows, filtering the `PreferenceMatcher.scoreAll` `TimelineTask`.

| Metric | Before | After | Change |
|---|---|---|---|
| Match isolates started | 30 | 10 | −67% |
| Total time in match isolates | 273.9 ms | 91.4 ms | −67% |
| Average time per isolate | 9.1 ms | 9.1 ms | same |
| GC events during the walk | 94 | 71 | −24% |
| Final banner | Cosechas · 54% match · 532 m | Cosechas · 54% match · 532 m | same |

<img width="900" alt="Dart timeline: PreferenceMatcher.scoreAll before and after" src="images/camilo-s4-profiling_timeline.png" />
<img width="900" alt="Summary of the profiling before and after" src="images/camilo-s4-profiling_summary.png" />

**Result.** Each isolate costs the same, but now there are three times fewer, so the Map does a third of the background work for the same result on the screen, which means less CPU, battery and memory (fewer GC events) while walking. With the GPS sending a position about every 5 seconds and an isolate taking about 9 ms, no result was discarded in either run, so the measurable gain of this change is the reduction of work, while the `CoalescingRunner` guarantees the banner updates even on a slower phone or a faster GPS.

## Search and Recently Viewed – Sofía Alcalá

I applied three micro-optimizations to my own code in the Search and Recently Viewed screens. They follow the strategies seen in class: avoid creating unnecessary objects inside loops and while drawing the screen, avoid repeating the same lookup many times (like `findViewById` in Android), use indexed loops, and use lists that only build the items on screen. To prove their impact, I measured the old and the new version with Flutter DevTools on a real device.

With only four real restaurants, both versions take a few microseconds and the difference is below what the profiler can show. For this reason, I created a small profiling app (`profiling/main.dart`) that runs exactly the same functions the app uses, before and after the optimization, over a larger synthetic dataset: 2,000 restaurants, 200 history rows, 50 rounds of 10 searches and 60 redraws of the Recently Viewed list. The "before" functions in `profiling/benchmarks.dart` are copies of my original code, and the "after" functions are the ones the app uses now, so both versions do the same work with the same data. Before measuring, every function is run a few times, so the comparison is not affected by the code still being optimized by Dart while it runs.

I ran it on a real phone in profile mode (`flutter run --profile -t profiling/main.dart`), which behaves like the release app, and recorded it with the DevTools CPU Profiler. I also ran the benchmark three times and took the average. Finally, `test/micro_optimizations_test.dart` checks that the old and the new code return exactly the same results, so the optimizations do not change what the user sees.

### 1. Search: precomputed search index
Before, every search converted the name, category, location and every tag of every restaurant to lowercase before comparing them with the text. Each `toLowerCase()` creates a new string, so a single search over 2,000 restaurants created thousands of strings that were thrown away right after, and this happened again on every search even though the restaurants had not changed.

<img width="650" height="500" alt="image" src="https://github.com/user-attachments/assets/a4a43293-0507-4554-a970-c23af5811bd8" />

Now the lowercase version of each restaurant's fields is built only once, when a new list of restaurants arrives, and kept as a search index. Each search only lowercases the text the user typed and compares it with the index, using an indexed loop that stops at the first field that matches. No new strings are created inside the loop.

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/2bc1f93f-4301-472a-9d89-f5448e7fc20f" />
<img width="1175" height="500" alt="image" src="https://github.com/user-attachments/assets/47815916-f7a3-45a0-831a-b4eb3c5182d0" />

### 2. Recently Viewed: id map and rows prepared once
Before, every time the Recently Viewed list was drawn, each row turned its data back into a `RecentView` object and searched for its restaurant by going through the whole catalog one by one. It did this search twice per row, so with 200 rows and 2,000 restaurants, each redraw could compare hundreds of thousands of ids.

Now a map from restaurant id to restaurant is built once, when the catalog changes, so each row finds its restaurant immediately. The rows themselves (the section titles and each restaurant with its data) are prepared only when the history or the catalog changes, not every time the screen is drawn.

### 3. Recently Viewed: ListView.builder
Before, the list was built with `ListView(children: ...)`, which creates every row at once even if only a few fit on the screen. Now it uses `ListView.builder`, which only builds the rows that are visible and creates the rest while the user scrolls.


### Results
| Optimization | Before (average of 3 runs) | After (average of 3 runs) | Improvement |
|---|---|---|---|
| Search (500 searches over 2,000 restaurants) | 905.0 ms | 515.9 ms | 43% less time (1.75× faster) |
| Recently Viewed rows (60 redraws of 200 rows) | 348.3 ms | 1.34 ms | 99.6% less time |

| Run | Search before | Search after | Rows before | Rows after |
|---|---|---|---|---|
| 1 | 887.33 ms | 510.55 ms | 343.44 ms | 1.35 ms |
| 2 | 942.46 ms | 522.35 ms | 351.39 ms | 1.29 ms |
| 3 | 885.17 ms | 514.85 ms | 350.09 ms | 1.39 ms |

<img width="305" height="700" alt="image" src="https://github.com/user-attachments/assets/d28af062-1c94-4472-85ed-e396527e12a4" />
<img width="305" height="700" alt="image" src="https://github.com/user-attachments/assets/bb4301e9-9dd7-4a45-b45a-a8dba59423e8" />
<img width="305" height="700" alt="image" src="https://github.com/user-attachments/assets/83bf3603-db42-464f-a18d-feafef737d21" />


The DevTools CPU Profiler shows the same result. In the same recording, `searchBefore` used 48.41% of the recorded CPU time and `searchAfter` used 30.01%, about 38% less for the same searches.

<img width="994" height="256" alt="image" src="https://github.com/user-attachments/assets/eae2e328-916d-4d22-8658-04da0d0a10e2" />

For Recently Viewed the difference is much bigger: `historyRowsBefore` used 15.23% of the CPU time and `historyRowsAfter` only 0.07%. The profiler also shows where the old version spent its time: `_linearLookup` (8.64% self time) and `_OneByteString.==` (5.08%) come from searching each restaurant by comparing ids one by one, and `allocateOneByteString` (3.12%) comes from creating new strings on every redraw. These are exactly the costs that the id map and the prepared rows remove.

<img width="987" height="543" alt="image" src="https://github.com/user-attachments/assets/bb2853d0-3691-4f58-9f1c-12049c2680e5" />

<img width="1042" height="39" alt="image" src="https://github.com/user-attachments/assets/a99a1dae-ffb4-4303-b76a-e6a6c5ef8481" />

Both tools agree: the search takes around 40% less time and preparing the Recently Viewed rows is almost free after the optimization. In the real app the catalog is still small, so the user does not notice it yet, but the work now grows much more slowly as the number of restaurants and the history grow.

---
## Top Ranking memory optimizations – Jerónimo Vásquez

I implemented five memory-oriented optimizations following the course material on Performance Bugs and Caching DS. The controlled benchmark uses 200 synthetic restaurants and 10,000 reviews, 15 warm-up runs and 25 measured runs, with three before and three after executions. It measures allocated bytes across threads and elapsed time. Android Studio Profiler recordings use Full Java/Kotlin allocation tracking on the Android 17 emulator. A temporary `RankingStress` harness exercises the same engine; it is not part of the delivered app. UI measurements use 14 chip changes.

### 1. Decode thumbnails at the displayed size (O1)

**Problem.** Restaurant images were requested without explicitly specifying thumbnail dimensions. **Change.** `RestaurantImage` accepts `thumbnailSize`; `RankingView` supplies `52.dp` and Coil receives `size(Size(px, px))`. This makes the intended decoding size explicit.

**Result.** The documented heap dumps showed 11 Bitmap objects and 2,559,392 native bytes in both versions. No measurable improvement is claimed; Coil may already have decoded to the target size.



### 2. Primitive accumulators instead of boxing (O2)

**Problem.** `reviews.map { valueOf(it, criterion) }` created boxed `Double` values and intermediate collections. **Change.** A shared `Accumulator` uses `DoubleArray` and primitive counts in one pass; each candidate holds a primitive `score: Double`.

**Illustrative before/after pattern (not a verbatim source excerpt):**
```kotlin
// Before
val values = reviews.map { valueOf(it, criterion) }
val average = values.average()
// After: primitive accumulation pattern
var sum = 0.0
for (i in reviews.indices) sum += valueOf(reviews[i], criterion)
val average = sum / reviews.size
```

The technical report records 95,876 boxed `java.lang.Double` allocations before and none afterward in the stress recording. The corresponding screenshots have not been supplied here.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/26b5eb4b-d9ae-4b94-8cc8-812653ed4d58" />
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/4384ff2f-8c67-4529-80c3-3e783b986f99" />


### 3. Avoid temporary objects and use indexed loops (O3)

**Problem.** Chains of `filter`, `groupBy`, `map`, sorting and `mapIndexed` created intermediate lists, iterators and `Pair` objects. **Change.** Indexed loops, pre-sized arrays, a reusable `CANDIDATE_ORDER` comparator and `Arrays.sort` replace repeated temporary allocations. The fingerprint combines occupancy entries commutatively rather than constructing a sorted map.

| Class | Before allocations | After allocations |
|---|---:|---:|
| `ArrayList$Itr` | 56,264 | 4 |
| `kotlin.Pair` | 30,305 | 196 |

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/a40c2ef2-0129-4aa6-a29e-d82fcf0c87a8" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/8926d1af-4899-4392-8637-1801f28d7ffc" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/2682767b-f2bf-4a3c-9c58-43dedcb66d8d" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/545d2526-0717-467f-893a-54140c86035c" />

### 4. Memory-friendly data structures (O4)

**Problem.** `groupBy`, `associate` and `associateBy` used `LinkedHashMap` with entry objects and boxed values. **Change.** `ArrayMap` is used for small restaurant-ID indexes, `MutableObjectIntMap<String>` stores primitive positions and `EnumMap` stores ranking results by criterion. These structures reduce allocation overhead for the expected collection sizes.

| Class | Before allocations | After allocations |
|---|---:|---:|
| `LinkedHashMap$Entry` | 13,458 | 196 |
| `androidx.collection.ArrayMap` | Not listed | 152 |
| `EnumMap` | Not listed | 153 |

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/80cb9f2b-580a-428d-b1b5-f111e0f2edad" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/c1a34a49-a8ab-415b-9ff6-5a8a83bd78f9" />

### 5. Avoid repeated UI objects and expensive formatting (O5)

**Problem.** Recomposition created `RoundedCornerShape`, `SimpleDateFormat` and `String.format` objects repeatedly. **Change.** `PillShape`, `RowShape` and `ThumbnailShape` are reused; time and row text use `remember` with appropriate keys. The repository constructs the cutoff date using Calendar fields and a pre-sized StringBuilder.

```kotlin
// Illustrative reuse pattern
private val ThumbnailShape = RoundedCornerShape(8.dp)
// In a composable, reuse the shape rather than allocating it per row.
```

| Class | Before | After reported in technical documentation |
|---|---:|---:|
| RoundedCornerShape | 154 | Not listed |
| Outline$Rounded | 31 | 9 |
| SimpleDateFormat | 22 | Not listed |
| Formatter | 26 | Not listed |
| Formatter-related group | 150 | Not listed |

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/2b7c5585-e04a-4d80-9faa-94f021355cc8" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/d0f06681-953f-4e99-8f99-f55a47dfed41" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/f4c0a82c-e4bb-42ea-b59d-9737eb959886" />

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/fac47740-6a55-4ae2-a1b2-0fae13d54c23" />


### Results

| Operation | Time before | Time after | Allocated memory before | Allocated memory after |
|---|---:|---:|---:|---:|
| `computeAll` | 4.704 ms | 3.201 ms (-32%) | 1174.5 KB | 122.0 KB (-90%) |
| `RankingFingerprint.of` | 1.536 ms | 0.834 ms (-46%) | 8.5 KB | 0.5 KB (-94%) |
| `RankingMovement.apply` | 0.313 ms | 0.220 ms (-30%) | 32.8 KB | 12.6 KB (-62%) |
| `RankingSnapshots.restore` | 0.495 ms | 0.304 ms (-39%) | 59.2 KB | 23.7 KB (-60%) |

The Android emulator runtime-stat measurements reported in the technical document use equal workloads:

| Workload | Metric | Before | After |
|---|---|---:|---:|
| 300 computeAll runs, no profiler | Time | 15.8 s | 6.9 s |
| | Allocated bytes | 320 MB | 38 MB |
| | GC events | 52 | 4 |
| 150 computeAll runs, profiler | Time | 289.9 s | 132.2–164.2 s |
| | Allocated bytes | 153 MB | 17 MB |
| | GC events | 14 | 2 |
| 3000 fingerprint runs, no profiler | Time | 4.9 s | 3.9 s |
| | Allocated bytes (reported precision) | 18 MB | 0 MB |
| | GC events | 1 | 0 |

The JFR report also records 668 → 277 allocation samples and 350 → 256 CPU samples. These are sampling counts, not exact allocation totals. The benchmark and runtime-stat results are reported by the technical documentation; the raw logs were not supplied in this chat.

**Interpretation and limitations.** Fewer temporary objects reduce allocation overhead and garbage-collection pressure. The stress recordings differ in duration, so their class counts illustrate the change in object types and order of magnitude rather than a controlled rate comparison. The equal-workload benchmarks provide the quantitative performance comparison. The production dataset is much smaller, so the real-world benefit is expected to be smaller. O1 is not claimed as a measured improvement. The O5 candidate screenshots require build verification because they show the before project label. No memory-leak claim is made from allocation counts alone.

## Review cards: flat category grid – Juan Felipe Ochoa

**Problem.** Every review card (Reviews list and My Reviews) drew its 2x2 category grid with `GridView.count(shrinkWrap: true, physics: NeverScrollableScrollPhysics())`. Even if it never scrolls, every GridView is a full scrollable: a `Scrollable`, a viewport, a `ScrollPosition`, gesture detectors and semantics nodes, and `shrinkWrap` forces the viewport to lay out all its children to know its size. With 200 reviews there were 200 hidden scrollables inside the main list just to paint 4 fixed cells per card. `reviews_list_screen.dart` also created new `Color` objects with `withOpacity` on every rebuild.

**Change** ([PR #114](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/114)). A new `ReviewCategoryGrid` widget, used by both cards, draws the grid as a `Column` of two `Row`s. Each cell keeps `AspectRatio(4.6)`, so it looks exactly the same (a test compares its size and positions with the old grid). The colors are now compile-time constants, and the `prefer_const_constructors` linter rule was enabled and fixed in my files.

Related micro-optimizations from the Performance class: #7 flatter layouts instead of nested ones, #1 avoid unnecessary objects, #8 use linters.

**How it was measured.** Same method as Sofía: the shared profiling app (`flutter run --profile -t profiling/main.dart`) on a real Android phone. The benchmark mounts 200 review cards at once, the same way the Reviews list builds all its cards, 10 times for each version, alternating before and after so the order does not favor either one, after a warm-up. It also counts the `Scrollable` widgets mounted. It was run 3 times.

### Results
| Optimization | Before (average of 3 runs) | After (average of 3 runs) | Improvement |
|---|---|---|---|
| Review cards (200 mounted × 10) | 13,664.35 ms | 12,843.14 ms | 6.0% less time |
| Time to mount 200 cards once | 1,366.4 ms | 1,284.3 ms | 82.1 ms less per mount |
| Scrollables mounted with 200 cards | 201 | 1 | 200 fewer (only the list itself) |

| Run | Cards before | Cards after | Improvement |
|---|---|---|---|
| 1 | 12,136.92 ms | 11,761.83 ms | 3.1% |
| 2 | 15,132.97 ms | 13,973.34 ms | 7.7% |
| 3 | 13,723.15 ms | 12,794.26 ms | 6.8% |

<img width="250" alt="microopt-1" src="https://github.com/user-attachments/assets/f4102f09-dd76-40b1-959d-ce4f4bd00ce6" />
<img width="250" alt="microopt-2" src="https://github.com/user-attachments/assets/f8781a7e-1d76-4b6d-9c35-b22a3418eda6" />
<img width="250" alt="microopt-3" src="https://github.com/user-attachments/assets/c97e0590-4eef-4ca6-9d4b-0409ad2e0848" />

**What the numbers show.** The new version was faster in all 3 runs, 6% on average. The gain in time is moderate because most of the cost of a card is the rest of its content (texts, stars, chips and the comment), and the grid was only one part of it. The structural change is the important one: mounting 200 cards now creates **1 scrollable instead of 201**, so 200 viewports, scroll positions and gesture detectors are no longer created, laid out and kept in memory. The times vary between runs (from 12.1 s to 15.1 s before), which is normal on a phone with other apps and the screen on; this is why before and after are alternated inside each run and the comparison is made run by run. In the real app each restaurant has few reviews today, so the student does not notice it yet, but the old version would get slower with every review, because the Reviews list builds all its cards at once.

## APK and Bundle Size Reduction and Unused Resource Removal - Kevin Hernandez

Following the course performance guidelines (*Micro-Optimizations* #8 **Use linters and code analyzers**, #10 **Reduce APK and bundle size**, and #11 **Remove unused resources**), I audited and optimized the release build of the Android application (`com.uniandes.campuseats`) to reduce binary footprint, download size, and DEX loading overhead.

### 1. Baseline Analysis (Before)

Using Android Studio's **Build → Analyze APK...** tool on the unoptimized `release` build (`assembleRelease`), we identified the primary contributors to the **15.8 MB** APK (**15.2 MB** estimated download size):

* **DEX bytecode (90.4% of download size):** Three uncompressed DEX files totaling `49.4 MB` raw (`13.8 MB` compressed) — `classes.dex` (`7.1 MB`), `classes2.dex` (`3.6 MB`), and `classes3.dex` (`3.1 MB`) — caused by disabled R8 shrinking and large transitive dependencies such as `material-icons-extended`, Jetpack Compose, Room, Coil, and `osmdroid`.
* **Resources & locale tables (8.8% of download size):** `res/` (`1.2 MB`) and `resources.arsc` (`491.3 KB`), inflated by default unused XML resources and 80+ locale string tables bundled by AndroidX/Material libraries.
* **Debug artifacts in release:** `DebugProbesKt.bin` (`1.7 KB` raw), a `kotlinx.coroutines` debugging file not needed in production builds.
* **Native libraries (`lib/`):** Only `58.9 KB` (`0.2%`), confirming that ABI splitting was unnecessary compared to code and resource shrinking.

<img width="1460" height="560" alt="Baseline APK Analyzer breakdown before optimizations" src="https://github.com/user-attachments/assets/215009e2-3a93-40da-a176-312c69502c7a" />

---

### 2. Applied Micro-Optimizations

1. **R8 Code & Resource Shrinking (`app/build.gradle.kts`, `app/proguard-rules.pro`):**
   * Enabled `isMinifyEnabled = true` and `isShrinkResources = true` in the `release` build type using `proguard-android-optimize.txt` and a dedicated `app/proguard-rules.pro`.
   * *Location in `app/build.gradle.kts`:* added inside `android { buildTypes { release { ... } } }`, directly above the `firebaseAppDistribution` configuration block.
   * Added `-dontwarn com.google.errorprone.annotations.**` in `proguard-rules.pro` to handle compile-time Error Prone annotations referenced by Google Tink (`androidx.security:security-crypto:1.1.0`) without disabling strict R8 checks.
   * Removed unreachable classes, methods, and unused vector icons from `material-icons-extended` and other dependencies, consolidating bytecode from 3 DEX files down to 1.

   **`app/proguard-rules.pro`:**
   ```proguard
   # CampusEats R8 rules (AndroidX, Room, WorkManager, and Coil bundle their own)
   # Compile-time Error Prone annotations referenced by Google Tink (security-crypto)
   -dontwarn com.google.errorprone.annotations.**
   ```

2. **Library Locale Filtering (`app/build.gradle.kts`):**
   * Configured `androidResources { localeFilters += listOf("en", "es") }` to strip unused third-party translation tables from `resources.arsc`, keeping only English and Spanish.
   * *Location in `app/build.gradle.kts`:* added as an `androidResources` block directly inside `android { ... }`.

3. **Release Packaging Cleanup (`app/build.gradle.kts`):**
   * Excluded `DebugProbesKt.bin` via `packaging { resources { excludes += "DebugProbesKt.bin" } }` so coroutine debug metadata is omitted from release builds.
   * *Location in `app/build.gradle.kts`:* added as a `packaging` block directly inside `android { ... }`.

4. **Static Analysis & Unused Resource Removal (Android Lint):**
   * Ran Android Studio's **Refactor → Remove Unused Resources...** inspection (Android Lint), which detected **7 unused template color declarations** (`purple_200`, `purple_500`, `purple_700`, `teal_200`, `teal_700`, `black`, `white`) in `app/src/main/res/values/colors.xml`, and removed them cleanly.

   **`app/src/main/res/values/colors.xml`:**
   ```diff
    <?xml version="1.0" encoding="utf-8"?>
    <resources>
   -    <color name="purple_200">#FFBB86FC</color>
   -    <color name="purple_500">#FF6200EE</color>
   -    <color name="purple_700">#FF3700B3</color>
   -    <color name="teal_200">#FF03DAC5</color>
   -    <color name="teal_700">#FF018786</color>
   -    <color name="black">#FF000000</color>
   -    <color name="white">#FFFFFFFF</color>
    </resources>
   ```

<img width="1822" height="785" alt="Android Lint unused resource detection in colors.xml" src="https://github.com/user-attachments/assets/9295bd88-5cca-44b7-9099-8368e51e931c" />

---

### 3. Results (Before vs After)

Comparing the baseline release APK against the optimized release APK using Android Studio's **Compare with previous APK...** tool yielded an **80.4% total APK size reduction**:

<img width="741" height="672" alt="APK Analyzer side-by-side comparison before and after optimization" src="https://github.com/user-attachments/assets/505d5639-69bf-427b-9b15-866280985db9" />


#### 4. Runtime Verification

The minified `release` APK was installed and verified end-to-end across core flows — Authentication (`EncryptedSharedPreferences`), Home feed, OpenStreetMap (`osmdroid`), My Reviews, Write Review drafts (Room persistence), and Top Ranking — confirming that R8 shrinking and obfuscation preserved all runtime functionality with zero crashes.

# Sprint 3 Corrections
## Business questions

### Sofia Alcalá. What places are saved as favorites but rarely viewed in detail again within 14 days of being saved? - Type 3  

To answer the Type 3 business question “What places are saved as favorites but rarely viewed in detail again?”, I implemented an analytics pipeline that connects the app to the FastAPI backend and combines two sources of data. The first is the list of saved restaurants: when a user taps the bookmark icon on a restaurant’s detail screen, the app now stores it in the backend (PUT /me/saved/{restaurant_id}) instead of keeping it only on the phone, so each saved place is recorded together with the user, taken from the session token, and the moment it was saved. The second is the detail views: every time a user opens a restaurant’s detail screen, the app sends an event to a new endpoint (POST /analytics/restaurant-view), which stores the user, the restaurant and a timestamp in the team’s PostgreSQL database. Finally, a GET endpoint (/analytics/saved-rarely-viewed) crosses both tables within a fixed time window: for every saved place, it counts how many times that same user opened its detail during the first 14 days after saving it, and marks the save as "rarely viewed" when that number is at or below a threshold (by default, once or less). Using the same 14-day window for every save makes old and recent saves comparable, since otherwise older saves would have had more time to collect views. The window can be adjusted with the window_days parameter, the threshold with max_views, and min_days_saved excludes saves that are too recent to be evaluated. This answers the business question by showing which restaurants users save “just in case” but then ignore. For example, if many users save a place but almost none open it again, the team could remind users about it on the Home screen when it is open, or review whether its information in the app is useful enough. The results can also be exported as a CSV report.

In the analytics pipeline, the Flutter app captures the saves and detail views, the backend stores them in the saved_restaurants and restaurant_views tables, the GET endpoint processes them, and the analytics dashboard shows which restaurants have the highest percentage of saves that are rarely viewed again.  

<img width="1144" height="643" alt="image" src="https://github.com/user-attachments/assets/a77d5e1c-aed5-4301-98d9-2c309c892596" />

### Camilo Tellez. How does a place's real-time occupancy level relate to how often users end up choosing an alternative recommended place? - Type 5

**Feedback:** the dashboard read a downloaded CSV instead of being connected to the database.

**Correction:** the Power BI dashboard now connects directly to the team's PostgreSQL database on Railway with the PostgreSQL connector and two native SQL queries, so it shows the real data every time it is refreshed:
- **By occupancy level:** joins `recommendation_events` with the `go_decision` events of `occupancy_events` from the same user in the next 30 minutes, and counts, for each level (not_crowded, moderate, busy, no_data), the recommendations, the decisions, how many chose the recommended place, the suggested alternative or another place, and the alternative rate.
- **Decisions:** one row per decision, for the detail table.

The queries use the same rules as `GET /analytics/occupancy-alternatives`, and I checked that both give the same numbers. The cards show the recommendations shown, the decisions and the alternative rate when the place was busy, and the bars show where users went for each level.

With the data in the database, 83 recommendations were shown and 33 ended in a decision to go. When the recommended place was busy, 8 of 10 users went somewhere else and 7 of them chose the alternative the app suggested (80% alternative rate). When it was not crowded, 8 of 9 went to the recommended place (11%). The rate goes down as the place gets emptier, which means users do pay attention to crowding and the suggestion is followed, so it is worth keeping in the Map. The data still comes from the team's test accounts, not from real students.

<img width="900" alt="Power BI dashboard of the BQ Type 5 connected to the PostgreSQL database" src="images/camilo-s4-bq5-dashboard-db.png" />


### Kevin Hernandez. What are the main tags restaurants have when a user decides to visit it? (Type 5)

**Feedback:** In the last Sprint there wasn't an integration for this business question even when it was implemented in the app. 

To answer the business question, I implemented an analytics pipeline that connects the app to the backend and feeds a live Power BI dashboard. Whenever a user taps the “Get directions” button—signaling an actual decision to visit—the app sends that restaurant’s tags to `POST /analytics/tag-click`, which initializes or increments a visit counter for each tag in the database. Then, `GET /analytics/tag-clicks` returns all registered tags ordered from most to least visited, and the Power BI dashboard consumes this endpoint directly so the information updates every time it is refreshed.

In the dashboard, top summary cards highlight the leading tags, their share of total visits, and the overall visit volume, while a ranked bar chart and a breakdown table compare how much each individual tag contributes to total decisions. This answers the business question by revealing which restaurant attributes genuinely motivate users to visit rather than just browse. For example, if a small set of tags consistently captures a large share of visits, the team can prioritize those categories on the Home screen or in default filters, while third-party restaurants gain clear insight into the qualities students value most when deciding where to eat.

<img width="900" alt="What are the main tags restaurants have when a user decides to visit it? (Type 5) PowerBI board" src="https://github.com/user-attachments/assets/745998ab-0657-46a6-8f82-3bab6fd5df1d" />


## Other Sprint 3 corrections – Camilo Tellez

**Multi-threading: the Map isolate could never return.** Fixed with the `CoalescingRunner` and the 50 m throttle, explained and measured in the Micro-optimization section.

**Eventual connectivity of the Map** ([PR #97](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/97)). The Map now shows a message specific to the Map instead of a generic one: "You're offline. Showing saved places from just now. Distances and your match are calculated on your phone, and map areas you already visited still show." The age of the data comes from the time the restaurant list was saved (`restaurants_cache_saved_at_v1`). If there are no restaurants at all, the list shows an empty state that explains why instead of a blank space. `RestaurantService` listens to `ConnectivityService.isOnline` and reloads the restaurant list by itself when the connection returns, with a guard so two loads never run at the same time.

<img width="300" alt="Map offline with a specific message" src="images/camilo-s4-map_offline.png" />

**The Cosechas photo did not load** ([PR #93](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/93)). `GET /restaurants` describes each picture with `image_key` (bundled in the app) or `image_url` (hosted online). Cosechas only has `image_url`, and the Flutter app ignored that field, while Kotlin already read it. Now `Restaurant` reads `image_url`, and a new `RestaurantImage` widget replaces the 8 `Image.asset` calls in Home, Detail, Map, Search, Saved and Recently viewed. It uses `ImageDiskCache`, a two-level cache (memory, then a file on disk, then the network): each photo is downloaded once, parallel requests for the same photo share one download, only `image/*` answers are saved, and the file is written to a temporary file and renamed so a cut connection never leaves half a photo. After the first download the photo also shows offline, and while loading a placeholder is drawn instead of an empty gap.

<img width="300" alt="Cosechas photo loaded from image_url" src="images/camilo-s4-cosechas_photo.png" />

## Other Sprint 3 Corrections - Kevin Hernandez

* Fixed a bug where the app would crash when accesing the Map View due to incorrect configuration of OSM
* Fixed a bug causing the Log In and Sign In screens to not be scrollable when they should be
* Updated TTL for Reviews, Occupancy and Review Summaries for them to reflect real life better
* Changed the cache general configuration to be Network first, fall back to cache so that it uses cached data as long as its TTL is current or unable to fetch from the backend.
* I was in charge of consolidating the design between the two apps in the Kotlin project

 
---
## Other Sprint 3 corrections – Jerónimo Vásquez

The corrections were integrated in `master` through branch `Fix-Sprint3`, PR #46, commit `f92bd39`. The technical report records 140 passing tests at integration and 171 after Sprint 4, with no failures and successful `assembleDebug`.

- **Caching:** added thread-safe `MemoryCache` with per-entry TTL, LRU eviction, request deduplication and observable hit/miss statistics. `TieredDocumentCache` promotes disk reads to memory and respects disk persistence preferences. Coil uses a 64 MB disk cache and data-saving rules. Repositories use stale-while-revalidate.
- **Local storage:** Room v3 migrations preserve reviews, occupancy, saved places, profile and outbox. DataStore replaces SharedPreferences for Home filters and settings. Encrypted session storage handles Keystore recovery. `ensureDataOwner` and `purgeUserData` prevent cross-account data leakage.
- **Eventual connectivity:** `ConnectivityObserver` requires validated internet, handles captive portals and exposes metered connections. Persistent outbox retries transient errors, preserves pending data on 401 and sends an idempotency key (duplicate protection depends on backend support). Profile changes sync upon reconnection. WorkManager executes deferred writes and periodic prefetch (every three hours when enabled). Pending saved and occupancy changes are reapplied over downloaded data.
- **Multi-threading:** network and Room use IO; CPU filtering uses Default; review refresh uses bounded concurrent requests; service initialization runs off the main thread.
- **UI and reliability:** informative offline/error messages, automatic recovery, lifecycle-aware state collection, saved navigation state on rotation, map detachment and reuse of pin bitmaps, and prevention of overlapping refresh operations.

<!-- Release APK, Firebase distribution and Sprint 4 BQ completion were not verified in the supplied evidence. -->

### Juan Felipe Ochoa. How long does it take, on average, for a user to go from opening the app to selecting a place to eat? - Type 2

**Feedback:** the answer was only a number in Profile ("You usually pick a place in about 2 min. Students take about 3 min"). It informed the student but did not improve their experience, which is the point of a Type 2 question.

**Correction:** the question and the capture stay the same (time from opening the app to the first "Get directions"), but now **the answer acts for the student** ([App PR #115](https://github.com/ISIS3510-S1-G15/App_Flutter/pull/115), [Backend PR #39](https://github.com/ISIS3510-S1-G15/Backend/pull/39)):
1. **Detect.** For the current meal moment, the backend compares the student's average decision time with the other students' (`GET /analytics/time-to-selection/me/quick-pick`). The average counts only decisions made **without** the shortcut, so it does not improve just by using it.
2. **Help.** If the student takes as long as or longer than the others, Discover shows **Quick Pick**: the place they choose most at that meal moment, only if it is open now. One tap on "Get directions" opens the route directly: no searching, no detail screen, no comparing. A student without history at that moment gets the place students choose most. Students who already decide fast do not see it, and it can be dismissed for today.
3. **Show the improvement.** After using it, the app shows how long this decision took: "⚡ Picked in 12 s · you usually take about 3 min at lunch". Profile now points to Quick Pick when the student is slower than the campus.
4. **Measure the effect.** Every selection stores where it came from (`source`: `detail` or `quick_pick`, Alembic migration `0012`), and `GET /analytics/time-to-selection/by-source` compares both. This closes the loop: the answer changes the app, and the app produces the data to answer the question again.

The suggestion is based only on the student's own choices and other students' choices, never on payments.

<img width="447" height="102" alt="quick pic profile" src="https://github.com/user-attachments/assets/a639455c-818d-4fc3-ae43-702303eb2288" />

**Dashboard.** The Power BI dashboard now compares the decision time with and without Quick Pick: ⟨RELLENAR: p. ej. "with Quick Pick the median decision time was X s against Y s without it, and Z% of the selections used the shortcut"⟩. These numbers come from synthetic demonstration data created with `scripts/seed_place_selections.py` plus the team's own tests, because the app has no real users yet.

<img width="900" alt="BQ Type 2 dashboard: decision time with and without Quick Pick" src="⟨jf-s4-bq2-dashboard.png⟩" />

# Application Releases & APKs
## Kotlin
Release: The release for sprint 4 is [here](https://github.com/ISIS3510-S1-G15/App_Kotlin/releases/tag/4.0.0)

APK: The APK and invitation link for sprint 4 is [here as the release on Firebase](https://appdistribution.firebase.google.com/testerapps/1:481002583069:android:d711079114e7ff167c02f4/releases/051clpc9h3h7g?utm_source=firebase-console) and [here as an apk to download from Drive](https://drive.google.com/file/d/1ad1JjwtszVh0CJtjeFS7px2UMMhU_QfB/view?usp=sharing)

## Flutter
Release: The release for sprint 4 is [here](https://github.com/ISIS3510-S1-G15/App_Flutter/releases/tag/v4.0.0).  

APK: The APK and invitation link for sprint 4 is [here](https://appdistribution.firebase.dev/i/ce3b9982ad1d6561).

# Ethics Video
Here you can find the [link](https://youtu.be/5t8_4w3B0ag) for the Ethics Video