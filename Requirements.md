# Functional Requirements 

### 1.1 User Requirements

#### 1.1.1 Account Requirements
1.1.1.1 Users shall be able to register for the system using an email and password.  
1.1.1.2 Registered users shall be able to log in to the system with valid credentials.  
1.1.1.3 Registered users shall be able to reset their passwords via an email verification link.  
1.1.1.4 Registered users shall be able to delete their accounts, removing all associated data.  
1.1.1.5 Registered users shall be able to log out from the system.  
1.1.1.6 Registered users shall have a profile page displaying their waste reduction statistics.  
1.1.1.7 Registered users shall be able to edit their profile, including username and goals.  
1.1.1.8 Registered users shall be able to set and update their waste reduction goals in kilograms per week.  
1.1.1.9 Registered users shall be able to upload a profile picture up to 2MB in size.  

#### 1.1.2 Waste Tracking Requirements
1.1.2.1 Registered users shall be able to log their daily waste generation in grams or kilograms.  
1.1.2.2 The system shall generate weekly and monthly visual reports summarizing waste data.  
1.1.2.3 Users shall be able to categorize waste into at least five predefined types (e.g., plastic, organic, paper, metal, glass).  
1.1.2.4 Users shall be able to view historical waste data for at least the past 12 months.  
1.1.2.5 The system shall calculate and display the percentage reduction in waste over time.  

#### 1.1.3 Gamification and Challenges
1.1.3.1 Users shall be able to join community sustainability challenges with a defined start and end date.  
1.1.3.2 The system shall maintain leaderboards displaying the top 10 users in each challenge based on waste reduction percentage.  
1.1.3.3 Users shall be able to earn points for logging waste reduction, with 10 points awarded per 500 grams reduced.  
1.1.3.4 The system shall assign achievement badges when users reach predefined milestones (e.g., 5kg, 10kg, 20kg waste reduction).  


### 1.2 System Requirements

#### 1.2.1 Performance and Storage
1.2.1.1 The system shall support at least 10,000 concurrent users.  
1.2.1.2 User data, including waste logs and progress reports, shall be stored for a minimum of 3 years.  
1.2.1.3 The system shall process and update waste reduction analytics within 5 seconds after new data entry.  




# Non-Functional Requirements

## 1. Performance Requirements
- **Concurrent Users Handling:** The platform should efficiently handle at least **X concurrent users** without performance degradation.
- **Response Time:** User actions such as logging waste, viewing leaderboards, and interacting with the community should have a **response time of under Y seconds** to maintain user engagement.
- **Optimized for Mobile and Desktop:** The system must be responsive and performant across various devices, ensuring smooth animations, minimal load times, and efficient rendering.

## 2. Usability Requirements
- **User-Friendly Interface:** The platform should provide an **intuitive and engaging UI**, allowing users of all backgrounds to easily log waste reduction efforts and interact with the system.
- **Accessibility Compliance (WCAG 2.1):** The system should be **accessible to users with disabilities**, ensuring support for screen readers, high-contrast modes, and keyboard-only navigation.
- **Multi-Language Support:** To encourage **global participation**, the platform should support multiple languages, enabling communities worldwide to engage with the system effectively.

## 3. Scalability Requirements
- **Horizontal Scaling:** The platform should be designed to **scale horizontally** by adding more servers or cloud instances when the number of users increases.
- **Efficient Data Storage:** The system should support **efficient database indexing and caching mechanisms** to prevent slow queries as data volume grows over time.

## 4. Security Requirements
- **Data Encryption:** User data must be encrypted **both in transit (using TLS) and at rest** to prevent unauthorized access and data breaches.
- **OAuth 2.0 Authentication:** The system should use **OAuth 2.0** or similar authentication mechanisms to allow users to securely log in via social media or email authentication.
- **Role-Based Access Control:** Different user roles (e.g., administrator, participant) should have defined permissions to prevent unauthorized actions.

## 5. Availability & Reliability Requirements
- **99.9% Uptime Guarantee:** The platform should have **high availability**, ensuring it remains accessible with minimal downtime.
- **Automated Backups:** Regular **automated backups** should be performed to prevent data loss in case of failures or cyberattacks.
- **Failover Mechanism:** The system should have a failover strategy, such as a **backup server**, to switch to in case of primary server failure.

## 6. Maintainability & Supportability Requirements
- **Modular Architecture:** The platform should follow a **modular design**, allowing easy updates and feature additions without breaking existing functionality.
- **Code Quality & Best Practices:** Code should follow industry **best practices (SOLID, DRY, KISS principles)** to improve long-term maintainability.
- **API Documentation:** If external integrations are supported, well-documented **RESTful APIs** should be provided to enable smooth third-party interactions.

## 7. Portability & Compatibility Requirements
- **Cross-Browser Compatibility:** The platform must function correctly on **modern web browsers (Chrome, Firefox, Safari, Edge)** without layout or feature issues.
- **Responsive Mobile Experience:** The platform should be fully responsive, ensuring that mobile users have the same seamless experience as desktop users.
- **Cloud-Agnostic Deployment:** The system should be deployable on **AWS, Google Cloud, or Azure**, preventing vendor lock-in and ensuring flexibility.

## 8. Legal & Compliance Requirements
- **GDPR & Data Protection Compliance:** If handling user data, the platform must adhere to **GDPR (for EU users), CCPA (for California users), and other relevant data protection laws**.
- **Eco-Friendly Hosting:** To align with the **sustainability** mission, the platform should prioritize **green hosting providers** with low carbon footprints.

## 9. Ethical & Sustainability Considerations
- **Low Energy Consumption:** The system should be designed to **minimize server energy usage** by using efficient algorithms, caching strategies, and green hosting services.
- **No Dark Patterns:** The platform should avoid manipulative design techniques (e.g., **forced engagement loops** that encourage excessive screen time), ensuring ethical user interactions.
