# Table of contents
- [Value Proposal](#value-proposal)
- [Native Prototype](#native-prototype)

# Value Proposal
Unlike the current approach students take piecing together information from Instagram, Tiktok, Google Maps, word of mouth, and WhatsApp groups, our app centralizes the entire nearby gastronomic offer in one place and personalizes it automatically based on budget, dietary restrictions, and free time between classes. Where existing tools only show what exists (a location pin, a photo, a generic review), our app tells students what fits them right now: it combines a real-time occupancy indicator with a personalized recommendation engine, something no single existing platform offers together. This saves students time and reduces the uncertainty of showing up to a full restaurant or a place that doesn't match their diet or budget, all at no cost to them.  

The app's smart features  (the real-time occupancy indicator and the personalized recommendation engine) generate value by turning raw information into an actionable decision. Existing tools like Google Maps or Instagram only show static facts about a place (a location, a photo, a star rating), leaving the student to do the mental work of figuring out whether that place is actually a good choice right now. The recommendation engine does that work instead, cross-referencing the student's saved dietary restrictions and budget against the available options so the suggestion is already filtered to what fits them. The occupancy indicator adds a layer of value existing tools don't offer at all: it prevents the specific frustration identified in the interviews (arriving at a full restaurant with no warning), saving the student a wasted trip during their limited time between classes.  

The app's context-aware features (using the student's free time between classes and their current location on campus) generate value by making the recommendation relevant to the exact moment the student is using the app, not just their general preferences. A generic recommendation engine might suggest a great restaurant that takes 20 minutes to reach when the student only has 10 minutes free. The context-aware layer helps you filters that out automatically, factoring in the actual constraint the student is under right now. This is what makes the app fundamentally different from browsing Instagram or a static map, it doesn't just centralize information, it adapts that information to the situation the student is currently in, which is precisely the differentiation the value proposition claims over existing tools.

# Native Prototype
## Views
### Search View - Flutter
We created the search screen with a text field that filters the list of restaurants in real time by name, category, location, or tags. When no text is entered, it displays recent searches, popular tags for quick filtering, and the complete list of restaurants. As the user types, it highlights the text in the list that matches the search and displays an empty status if there are no results.  
#### Screenshot of the screen:  

<img width="300" height="600" alt="Screenshot_1789696357" src="https://github.com/user-attachments/assets/b94900e5-0ff0-4e44-bf8f-c0e5e17650ef" />  

#### Video of the screen functioning: 
https://github.com/user-attachments/assets/7e5d9a93-bd65-4ac0-95b5-3f2e84064405

### Saved View - Flutter
We created the favorites screen, which displays the user's saved dietary preferences (just as informational text, for now), a featured section with up to 3 restaurants that are currently open and their closing times, a list of saved restaurants (also hardcoded, for the time being) as large photo cards, and a “recently viewed” section with horizontal scrolling for unsaved restaurants. It includes an empty state if the user hasn’t saved any places yet.
#### Screenshots of the screen:  

<img width="300" height="600" alt="saved screen 1" src="https://github.com/user-attachments/assets/531180b4-2bdf-4fd5-a147-27a79c3e91df" />
<img width="300" height="600" alt="saved screen 2" src="https://github.com/user-attachments/assets/1107c988-e1e3-4b2c-b698-24d08602b40c" />

#### Video of the screen functioning: 

https://github.com/user-attachments/assets/8f819763-3e45-407f-8277-aaec61039b6f





