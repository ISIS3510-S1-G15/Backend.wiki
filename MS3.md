# Table of contents
- [New brainstorming process](#new-brainstorming-process)
- [Decision process](#decision-process)
- [Empathy maps](#empathy-maps)
    - [Empathy Map 1 - Sofía Alcalá](#empathy-map-1---sofía-alcalá)
    - [Empathy Map 2 - Juan Felipe Ochoa](#empathy-map-2---juan-felipe-ochoa)
    - [Empathy Map 3 - Juan Felipe Ochoa](#empathy-map-3---juan-felipe-ochoa)
- [Identified personas](#identified-personas)
- [Description of solution](#description-of-solution)  

# New brainstorming process
_Written by: Sofia Alcalá_  

For MS3, instead of running a brand new divergence-convergence session from scratch, we built directly on the results already produced during MS2's brainstorming process, using them as the foundation to evolve our selected solution (University Gastronomic Offer) with smart features.

We went back to several post-its from our MS2 board that had strong potential to become smart features and asked "what would the intelligent version of this idea look like?" This produced the following smart features, each grounded in a specific idea already generated and categorized during MS2:
- Restaurant crowd level: a real-time indicator of how crowded a place is, built from user-submitted reports, plus estimated wait time and push notifications when a saved favorite's crowd level drops.
- Chatbot to help choosing restaurant: a conversational assistant that asks the user a couple of quick questions (budget, cravings, time available) and returns a ranked suggestion instead of making the user browse manually.
- Custom dietary preferences saved in the user's profile: a recommendation engine that automatically filters and ranks results based on the user's saved profile (vegetarian, halal, gluten-free, etc.) without the user having to re-apply filters every time.
- Filter by available time between classes: a schedule-aware suggestion feature that, given how much time the user has before their next class, only recommends places they can realistically visit and return in time.
- Group voting to choose where to eat: a real-time group decision tool where multiple users vote simultaneously and the app surfaces a consensus recommendation, useful for groups of friends who can't agree on where to go.
- Live daily menu / today's specials: a dynamic feed of daily specials pulled directly from partner restaurants, updated automatically instead of relying on static menu photos.  

Because these ideas had already gone through convergence in MS2, we used that existing prioritization as our starting point: the crowd-level indicator and the dietary-preference features had already surfaced as high-value ideas, while the chatbot, schedule-aware suggestions, and group voting had remained as lower-priority divergence ideas. We kept that same relative prioritization when translating them into smart features: the crowd-level indicator and the personalized dietary recommendation engine became our top two smart features to build first, since both directly respond to needs explicitly raised in our interviews (Karim's frustration with crowded restaurants, and Ana María's dependence on vegetarian-friendly options), while the chatbot, schedule-aware suggestions, and group voting tool remain as stretch goals for later in the semester.

# Decision process
_Written by: Sofia Alcalá_  

The team's deciding criterion was the reach of the problem across the university community. Unlike Parking (which only affects those who own a vehicle), Campus App (which mainly helps newcomers), or Second Hand Clothing (an occasional, not daily, need), the question of where to eat is something every single member of the community faces, regardless of what semester they're in, everyone needs to decide where and what to eat near campus every day. This gives the problem a sustained, universal impact, meaning any solution we build generates real, consistent value for the largest possible number of users, rather than just one specific segment of the student population. 

After deciding, we relied on the divergence-convergence pattern taught in class, which we had already applied once during MS2 and revisited here as the foundation for our final decision.

**Divergence**: During the Ideate phase of MS2, the team generated ideas without filtering or judging them, following the "yes, and..." rule instead of "yes, but...", which encourages building on a teammate's idea instead of shutting it down. We wrote over 40 ideas from simple features (search restaurants by name, photos of the place, save favorite places) to more disruptive ones (a chatbot to help choose a restaurant, a "surprise me" button, a "lunch roulette").

**Convergence**: Once the divergence phase was closed, each team member cast three votes across all the generated ideas using post-it voting. The most-voted ideas were then sorted into the four convergence categories taught in class:

- The Rational Choice (most feasible with current resources): centralized content, search by name or by food type, nearby restaurants, opening/closing hours, photos, saved favorites, and location assistance.  

- The Most Likely to Delight (what would most engage users): friends' recommendations, helpful reviews, a "popular this week" section, and daily promotions.  

- The Darling (the team's personal favorite): "lunch roulette," a decision quiz, and a cravings-based survey.  

- The Long Shot (high risk, high reward): real-time restaurant crowd level, delivery partnerships (e.g., Rappi), and pickup options.
<img alt="Brainstorming" src="https://github.com/user-attachments/assets/f7ba87d0-01a4-410c-9dd0-d84f1ef6dc34" />

After all that, we confirmed that this would be the idea to work on, reasuring that this idea is the option most aligned with the broad-impact criterion.

# Empathy maps
## Empathy Map 1 - Sofía Alcalá
After conducting two interviews, we found the first prospective user: a member of the university community who invest time and effort in doing research before choosing where to eat near campus. They check reviews on Instagram or TikTok and is influenced by a place’s popularity or recommendations from friends, but they discover that this preliminary research doesn’t guarantee a good experience: as happened to Karim, who arrived with high expectations at a spot very popular among students and ended up disappointed because “the burger wasn’t that good,” or as Ana María describes it more subtly, acknowledging that even when she’s seen very good reviews, she sometimes ends up disappointed and admits that “it’s not so certain that the effort was worth it.” This user experiences a constant tension between the effort they put into gathering information and the real uncertainty of whether that information will translate into a good decision, which gradually erodes their trust in the sources they use to choose where to eat.  

<img width="500" height="700" alt="Empathy map_2026-08-20_21-31-20" src="https://github.com/user-attachments/assets/8c299f9c-1d8f-491c-af03-6cc49f39d3e2" />  

[Link to the empathy map](https://app.mural.co/t/sofia1814/m/sofia1814/1787181904502/f447d629d1565a3ef9645dda400ff756413fdbba?sender=u0bd30612e5567dee74679288)

## Empathy Map 2 - Juan Felipe Ochoa

We identified a second prospective user: a student with very limited time between clases who prioritizes speed, proximity, and predictable when choosing where to eat. Karim mentioned that she sometimes has only around thirty minutes between classes, while Ana María also tends to repeat familiar options when time is limited. This user is mainly affected by the uncertainty of waiting times and distance, which often leads them to choose nearby, known restaurants instead of exploring new alternatives.

<img width="500" height="650" alt="Empathy map 2" src="https://github.com/user-attachments/assets/5d5b2bf9-0f42-4c7b-a9ec-974d89bac8a6" />

[Link to the Empathy Map](https://app.mural.co/t/moviles2769/m/moviles2769/1787278184450/37b95db49fb6b916a4e8d4b7845b49f9b620fe65?sender=ucc04ff32bf8fb626e3616352
)

## Empathy Map 3 - Juan Felipe Ochoa

We identified a third prospective user, a student with specific dietary preferences who looks for balanced, affordable, and suitable food options near campus. Ana María, for example, follows a vegetarian diet and often returns to familiar restaurants because she already knows they offer meals that fit both her nutritional expectations and budget. Although there is a wide gastronomic offer around the university, this user faces fewer realistic options once dietary needs, price, variety, and available time are considered together, which often leads them to rely on the same trusted places instead of exploring new alternatives.

<img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/1b9c0353-5848-4703-82a0-07e177f0ae5e" />

[Link to the Empathy Map](https://app.mural.co/t/moviles2769/m/moviles2769/1787281470013/1e8c26decef0930a5921724ee7fada822abc3f9b?sender=ucc04ff32bf8fb626e3616352)


# Identified personas 
# Description of solution
_Writen by: Sofia Alcalá and Juan Felipe Ochoa_  


aaaaaaaa
 