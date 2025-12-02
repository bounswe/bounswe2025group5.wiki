# Requirements Review & Acceptance Planning

## Revisit Requirements
The remaining requirements are given here  for Milestone 3, and evaluation is done for them.

### Remaining Requirements
| Requirement Number | Description
| :--- | :--- 
| 1.1.1.3 | Registered users shall be able to reset their passwords. 
| 1.1.3.2 | Registered users shall be able to earn points for logging recycling.
| 1.1.4.3 | Moderator shall be able to see reports that are sent by users about a post.
| 1.1.4.4 | Moderator shall be able to delete a post if it includes inappropriate words...
| 1.1.5.1 | Registered users shall be able to view available badge that they receive... 
| 1.1.5.2 | Registered users shall be able to take badges from the forum activities automatically.
| 1.1.5.3 | Users shall submit feedback, suggest improvements... 
| 1.2.3.2 | The system shall assign achievement badges when users reach predefined milestones... 
| 1.2.3.3 | The system shall provide a badge catalog where each badge is described. 
| 1.2.3.4 | The system shall assign achievement badges when users are in the first three places... 
| 1.2.4.2 | The system shall send notification to people for the update of the leaderboard situation.
| 1.2.5.2 | The system shall include tagging and categorization features... 
| 2.2.1 | The platform should be designed for horizontal scalability... 
| 2.5.1 | The platform shall prioritize hosting providers with certified renewable energy usage...

#### Reset password (1.1.1.3)
It is a small feature , so we will just put a reset password button and implement its endpoint.
#### Moderator and Report ( 1.1.4.3 ,1.1.4.4)
The report and moderator implementation is one the main features of the Milestone 3, we will figure out first before anything else.

#### Feedback ( 1.1.5.3 )
At the moderator page , there will be also feedbacks, and users will give feedback about the application which will have title, description etc.

#### Notification Addition ( 1.2.4.2 )
The notification feature is done at Milestone 2, we will just add new type for leaderboard.

#### Horizontal Scability ( 2.2.1 )
Since our system has not many user for this lecture and we will not need to figure out scaling, our deployment will be just as it is , digital ocean machine and containerized system with fixed memory, disk etc.

## Acceptance Test Planning


## Current Compliance Status


## User Experience Assessment

### 1. Customer Feedback on User Experience
During the Milestone 2 presentation, the customer validated the core functionality of the project. However, specific feedback was provided regarding the clarity and logic of the user interface:

* **Ambiguity in Notifications:** The customer identified a gap in the **Activity Stream**. The current notification format (e.g., *"User X liked your post"*) was deemed insufficient for a positive UX. Users currently lack the context to identify exactly which post triggered the interaction, and when the trigger emerged, leading to potential confusion or disengagement.
* **Generic Wastes in Challenges:** The customer highlighted the lack of waste type specification in the Challenges. The current text-based input and "amount" logs create a disconnected experience compared to the rest of the app. The feedback emphasized that for the challenge gamification to be engaging, it needs to have precise units and standardized metrics. This was already done for the Waste Goal functionality and the same UX needs to be transferred to Challenges.
* **Impact Visibility:** While the feature exists, the UX for Impact Visibility relies on historical data. Our demo revealed that without rich data population, the value of this feature cannot be showcased. Hence, more precise and careful data population, based on specific users, should be done before Milestone 3 presentation.

### 2. UX Goals for Final Delivery
Our goal in the UX side for the final delivery is as following:

1.  **Eliminate Ambiguity in Notifications:** Every notification must provide context. The user should never have to guess the source of an interaction. Our current plan is to achieve this by providing the following: if a post has a photo attached it will be included in the notification, the first 30 characters of the post body will be included, although the exact event time is included we will change it to "x < unit time > ago" for smoother user experience.
2.  **Unified Logical Flow in Challenges:** The experience between "Logging Waste" and "Participating in Challenges" must feel similar. By standardizing the units and inputs as we did in Waste Goals, we aim to reduce the cognitive load on the user.
3.  **Data-Rich Visualization:** We will ensure the final product is populated with sufficient demo data to allow the statistical visualizations to be accurately shown.