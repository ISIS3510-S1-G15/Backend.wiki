# Table of contents
- [Implemented Features](#implemented-features)
- [Business Questions](#business-questions)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi---threading-strategies)
- [Caching Strategies](#caching-strategies)
- [Sprint 2 Corrections](#sprint-2-corrections)

# Implemented Features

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

# Local Storage Strategies

# Multi-threading Strategies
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

# Sprint 2 Corrections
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

<img width="3075" height="1763" alt="Analytics Dashboard_pages-to-jpg-0006" src="https://github.com/user-attachments/assets/993435c7-11f6-46cd-aee5-f88bfd97c8e5" />

