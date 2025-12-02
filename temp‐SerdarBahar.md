# User Experience Assessment

## 1. Stakeholder Feedback on User Experience
During the Milestone 2 presentation, the customer validated the core functionality of the project. However, specific feedback was provided regarding the clarity and logic of the user interface:

* **Ambiguity in Notifications:** The customer identified a gap in the **Activity Stream**. The current notification format (e.g., *"User X liked your post"*) was deemed insufficient for a positive UX. Users currently lack the context to identify exactly which post triggered the interaction, and when the trigger emerged, leading to potential confusion or disengagement.
* **Generic Wastes in Challenges:** The customer highlighted the lack of waste type specification in the Challenges. The current text-based input and "amount" logs create a disconnected experience compared to the rest of the app. The feedback emphasized that for the challenge gamification to be engaging, it needs to have precise units and standardized metrics. This was already done for the Waste Goal functionality and the same UX needs to be transferred to Challenges.
* **Impact Visibility:** While the feature exists, the UX for Impact Visibility relies on historical data. Our demo revealed that without rich data population, the value of this feature cannot be showcased. Hence, more precise and careful data population, based on specific users, should be done before Milestone 3 presentation.

## 2. UX Goals for Final Delivery
Our goal in the UX side for the final delivery is as following:

1.  **Eliminate Ambiguity:** Every notification and alert must provide context. The user should never have to guess the source of an interaction. Our curernt plan is to achieve this by providing the following: if a post has a photo attached it will be included in the notification, the first 30 characters of the post body will be included, although the exact event time is included we will change it to "x <unit time> ago" for smoother user experience.
2.  **Unified Logical Flow:** The experience between "Logging Waste" and "Participating in Challenges" must feel similar. By standardizing the units and inputs as we did in Waste Goals, we aim to reduce the cognitive load on the user.
3.  **Data-Rich Visualization:** We will ensure the final product is populated with sufficient demo data to allow the statistical visualizations to be accurately shown.