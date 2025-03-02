# 🎨 Glossary

# ⚙️ Functional Requirements 

### 1.1 User Requirements

#### 1.1.1 Account Requirements
1.1.1.1 Users shall be able to register for the system using an email and password.  
1.1.1.2 Registered users shall be able to log in to the system with valid credentials.  
1.1.1.3 Registered users shall be able to reset their passwords via an email verification link.  
1.1.1.4 Registered users shall be able to delete their accounts, removing all associated data.  
1.1.1.5 Registered users shall be able to log out from the system.  
1.1.1.6 Registered users shall have a profile page displaying their waste reduction statistics.  
1.1.1.7 Registered users shall be able to edit their profile, including username and goals.  
1.1.1.8 Registered users shall be able to set and update their waste reduction goals in grams or kilograms per week.  
1.1.1.9 Registered users shall be able to upload a profile picture up to 2MB in size.  

#### 1.1.2 Waste Tracking Requirements
1.1.2.1 Registered users shall be able to log their daily waste generation in grams or kilograms.  
1.1.2.2 Registered users shall be able to categorize waste into at least five predefined types (e.g., plastic, organic, paper, metal, glass).  
1.1.2.3 Registered users shall be able to view historical waste data for at least the past 12 months.  

#### 1.1.3 Gamification and Challenge Requirements
1.1.3.1 Registered users shall be able to join community sustainability challenges with a defined start and end date.  
1.1.3.2 Registered users shall be able to earn points for logging waste reduction, with 10 points awarded per 500 grams reduced.   

#### 1.1.4 Post Requirements
1.1.4.1 Registered users shall be able to create and share posts containing tips, eco-friendly product recommendations, and stories.  
1.1.4.2 Registered users shall be able to delete their own posts.  

#### 1.1.5 Incentive and Reward Requirements
1.1.5.1 Registered users shall be able to view available eco-friendly rewards that they can redeem using accumulated points.  
1.1.5.2 Registered users shall be able to view their points balance and transaction history.  
1.1.5.3 Registered users shall be able to redeem rewards through a confirmation process.  

### 1.2 System Requirements

#### 1.2.1 Performance and Storage
1.2.1.1 The system shall store user data, including waste logs and progress reports for a minimum of 3 years.  
1.2.1.2 The system shall process and update waste reduction analytics within 5 seconds after new data entry.  

#### 1.2.2 Waste Tracking Requirements
1.2.2.1 The system shall generate weekly and monthly visual reports summarizing waste data.  
1.2.2.2 The system shall calculate and display the percentage reduction in waste over time. 

#### 1.2.3 Gamification and Incentive Requirements
1.2.3.1 The system shall maintain leaderboards displaying the top 10 users in each challenge based on waste reduction percentage.    
1.2.3.2 The system shall assign achievement badges when users reach predefined milestones (e.g., 5kg, 10kg, 20kg waste reduction).   
1.2.3.3 The system shall provide a rewards catalog where each reward is described (e.g., discount vouchers, eco-friendly products, etc.)    

#### 1.2.4 Post Requirements 
1.2.4.1 The system shall support text, image, and link attachments in shared posts.  
1.2.4.1 The system shall include tagging and categorization features to help organize content by sustainability topics.  

# ⚡ Non-Functional Requirements

### 2.1 User Experience Requirements

#### 2.1.1 Performance Requirements
2.1.1.1 The system shall provide a response time of under 2 seconds for 95% of user actions, including logging waste, viewing leaderboards, and interacting with the community.

#### 2.1.2 Usability Requirements  
2.1.2.1 The platform shall support multilingual functionality, allowing translation of all UI elements and content into multiple languages.\
2.1.2.2 The user interface (UI) shall follow UX best practices to ensure an intuitive experience with a minimal learning curve.\
2.1.2.3 The system shall provide tooltips, tutorials, or onboarding guides for first-time users.\
2.1.2.4 All form inputs shall include inline validation to prevent errors before submission. 

#### 2.1.3 Waste Tracking Requirements
2.1.3.1 The system shall ensure waste tracking data is updated in real-time, reflecting the latest user inputs without requiring a page refresh.\
2.1.3.2 The waste tracking module shall support batch data entry, enabling users to log multiple waste records at once.\
2.1.3.3 The system should provide automated reminders (e.g., push notifications or emails) to encourage users to log their waste consistently.

#### 2.1.4 Gamification and Challenge Requirements
2.1.4.1 The system shall ensure fairness in leaderboards by preventing fraudulent activity (e.g., duplicate waste logs).

### 2.2 Scalability Requirements
2.2.1 The platform should be designed for horizontal scalability, enabling the addition of more servers or cloud instances as user demand increases.

### 2.3 Security Requirements  
2.3.1 User data must be encrypted to prevent unauthorized access and data breaches.  
2.3.2 The system should use authentication mechanisms to allow users to securely log in via social media or email authentication.  
2.3.3 The platform must comply with Turkish KVKK, ensuring minimal, accurate data storage and robust security measures to prevent unauthorized access.   
2.3.4 ??? Different user roles (e.g., administrator, default_user) should have defined permissions to prevent unauthorized actions.   

### 2.4 Portability & Compatibility Requirements
2.4.1 The platform shall function correctly on modern web browsers, including Chrome, Firefox, and Edge, without layout or feature issues.\
2.4.2 The platform shall be responsive and function correctly on mobile devices, tablets, and desktop screens.

### 2.5 Eco-Requirements
2.5.1 The platform shall prioritize hosting providers with certified renewable energy usage and low carbon footprints to align with sustainability goals.\
2.5.2 The system shall optimize API calls and reduce unnecessary data transfers to minimize energy consumption.