# Table of contents
- [Business Questions](#business-questions)

# Business Questions
## Sofía Alcalá  
### What categories of food or restaurants do users search for without getting any results (gaps in the listed offerings)? - Type 3  
To answer the Type 3 business question "What categories of food or restaurants do users search for without getting any results?", I implemented an analytics pipeline connecting the app to a real backend service. When a user submits a search on the Search screen (by pressing Enter) and no restaurants or key words match their query, the app sends the search term to a FastAPI endpoint (POST /analytics/zero-result-search), which stores it in a SQLite database along with a timestamp. A second endpoint (GET /analytics/search-gaps) aggregates this data, grouping and counting how many times each term has been searched without results, returning the terms ordered from most to least frequent. This directly answers the business question by surfacing concrete gaps in the app's current restaurant offerings. For example, if "mexican" or "breakfast" repeatedly appear with no matches, that signals demand the team could address by adding partner restaurants in those categories. The pipeline can also be exported as a CSV report (GET /analytics/search-gaps/export) for easier review outside the app.  

An example of unsuccessful searches and what they would look like:
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/a86efde2-8131-4bb2-a8e0-4524bddb1bd0" />
