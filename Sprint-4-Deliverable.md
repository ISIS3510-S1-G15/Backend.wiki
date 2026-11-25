# Table of contents
- [New screens for this Sprint](#New-screens-for-this-Sprint)
- [List of all functionalities](#List-of-all-functionalities)
- [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
- [Local Storage Strategies](#local-storage-strategies)
- [Multi-threading Strategies](#multi-threading-strategies)
- [Caching Strategies](#caching-strategies)
- [Sprint 3 Corrections](#sprint-3-corrections)
- [Application Releases & APKs](#application-releases--apks)

# New screens for this Sprint
## My Reviews: A Screen that shows all the user's reviews if they have written any.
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

# List of all functionalities
## Sprint 2
## Sprint 3
## Sprint 4

# Eventual Connectivity Strategies

# Local Storage Strategies

# Multi-threading Strategies

# Caching Strategies

# Sprint 3 Corrections
## Business questions

### Sofia Alcalá. What places are saved as favorites but rarely viewed in detail again over the past 2 weeks? - Type 3  

To answer the Type 3 business question “What places are saved as favorites but rarely viewed in detail again?”, I implemented an analytics pipeline that connects the app to the FastAPI backend and combines two sources of data. The first is the list of saved restaurants: when a user taps the bookmark icon on a restaurant’s detail screen, the app now stores it in the backend (PUT /me/saved/{restaurant_id}) instead of keeping it only on the phone, so each saved place is recorded together with the user, taken from the session token, and the moment it was saved. The second is the detail views: every time a user opens a restaurant’s detail screen, the app sends an event to a new endpoint (POST /analytics/restaurant-view), which stores the user, the restaurant and a timestamp in the team’s PostgreSQL database. Finally, a GET endpoint (/analytics/saved-rarely-viewed) crosses both tables within a fixed time window: for every saved place, it counts how many times that same user opened its detail during the first 14 days after saving it, and marks the save as "rarely viewed" when that number is at or below a threshold (by default, once or less). Using the same 14-day window for every save makes old and recent saves comparable, since otherwise older saves would have had more time to collect views. The window can be adjusted with the window_days parameter, the threshold with max_views, and min_days_saved excludes saves that are too recent to be evaluated. This answers the business question by showing which restaurants users save “just in case” but then ignore. For example, if many users save a place but almost none open it again, the team could remind users about it on the Home screen when it is open, or review whether its information in the app is useful enough. The results can also be exported as a CSV report.

In the analytics pipeline, the Flutter app captures the saves and detail views, the backend stores them in the saved_restaurants and restaurant_views tables, the GET endpoint processes them, and the analytics dashboard shows which restaurants have the highest percentage of saves that are rarely viewed again.

# Application Releases & APKs