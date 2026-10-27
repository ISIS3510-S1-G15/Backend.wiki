# Table of contents
- [Implemented Features](#implemented-features)
- [Business Questions](#business-questions)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi---threading-strategies)
- [Caching Strategies](#caching-strategies)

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

