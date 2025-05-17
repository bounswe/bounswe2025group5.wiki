# Milestone Report


# Introduction

This is the milestone report for our group project, **bounswe2025group5**. We are a group of dedicated students, committed to building **WasteLess**, a comprehensive platform designed to empower users to track, manage, and reduce their environmental footprint through features like waste logging, community challenges, and a supportive forum. The documentations for the different parts such as deployment, backend, dockerization etc are done at the wiki and the links to them are provided at the deliverables part of this report.

## Team Members

- [Uygar Apan](https://github.com/bounswe/bounswe2025group5/wiki/Uygar-Apan)
- [Abdurrahman Arslan](https://github.com/bounswe/bounswe2025group5/wiki/Abdurrahman-Arslan)
- [Serdar Bahar](https://github.com/bounswe/bounswe2025group5/wiki/Serdar-Bahar)
- [Ahmet Mert Balcı](https://github.com/bounswe/bounswe2025group5/wiki/Ahmet-Mert-Balc%C4%B1)
- [Ahmet Çağdaş Girit](http://github.com/bounswe/bounswe2025group5/wiki/Ahmet-%C3%87a%C4%9Fda%C5%9F-Girit)
- [Abdülkerim Kasar](https://github.com/bounswe/bounswe2025group5/wiki/Abd%C3%BClkerim-Kasar)
- [Yusuf Onur Öksüz](https://github.com/bounswe/bounswe2025group5/wiki/Yusuf-Onur-%C3%96ks%C3%BCz)
- [Cengiz Bilal Sarı](https://github.com/bounswe/bounswe2025group5/wiki/Cengiz-Bilal-Sar%C4%B1)
- [Yüksel Eren Şen](https://github.com/bounswe/bounswe2025group5/wiki/Y%C3%BCksel-Eren-%C5%9Een)
- [Ahmet Ege Tanrıverdi](https://github.com/bounswe/bounswe2025group5/wiki/Ahmet-Ege-Tanr%C4%B1verdi)
- [Osman Yusuf Tosun](https://github.com/bounswe/bounswe2025group5/wiki/Osman-Yusuf-Tosun)

# Table of Contents

*   [1. Executive Summary](#1-executive-summary)
    *   [1.1 Project Description](#11-project-description)
    *   [1.2 Project Status](#12-project-status)
        *   [1.2.1 Summary of Project Status](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#121-summary-of-project-status)
            * [1.2.1.1 Status of the Applications](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#1211-status-of-the-apps)
            * [1.2.1.2 Status of the DB](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#1212-status-of-the-db)
            * [1.2.1.3 Status of the Releases](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#1213-status-of-the-releases)
            * [1.2.1.4 Status of the Third Party APIs](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#1214-third-party-apis)
        *   [1.2.2. Status of Deliverables](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#122-status-of-deliverables)
    *   [1.3 Development Approach and Challenges](#13-development-approach-and-challenges)
    
*   [2. Implementation Details](2#-implementation-details)
    *   [2.1 Status of Requirements](#21-status-of-requirements)
    *    [2.2 UI-UX](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#22-ui-ux)
*   [3. Individual Contributions](#3-individual-contributions)
*   [4. Tools Used ](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#4-tools-used)
*   [5. Acknowledgments](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#5-acknowledgments)

# 1. Executive Summary

## 1.1 Project Description

WasteLess is a comprehensive, gamified platform available on both web and mobile, designed to empower individuals and communities to actively track, manage, and reduce their environmental footprint. The core mission of WasteLess is to foster sustainable habits by providing users with intuitive tools to monitor their waste generation, engage in motivating challenges, and connect with a like-minded community.

Users begin their journey by registering an account, which unlocks a personalized experience including a profile page displaying waste reduction statistics, goals, and achievements. A key feature of WasteLess is its waste tracking system with user friendly interface, allowing registered users to log their daily waste across predefined categories (e.g., plastic, organic, paper, metal, glass) using various units of measurement. This part is utilized by the users to limit themselves to specific amount of usage of waste and try to not exceed that.  This data is then visualized through insightful bar representation, enabling users to monitor their progress and identify areas for improvement. Registered users can set personal waste reduction goals and strive to meet them. With using the waste tracking feature of the application, users are able to obtain badges for their effort such as "First Try" for creating first waste goal or "Plastic Saver" for logging 100 amount of plastic usage.

Beyond individual tracking, WasteLess cultivates a vibrant community through features like posts, where users can share tips, eco-friendly product recommendations, and sustainability stories or ask questions. Individuals are able to like, comment or save posts, also they can see the their saved and own posts in the profile page to reach them readily. A significant aspect of the platform is its Community Sustainability Challenges, time-bound events where users compete to reduce waste and see their rankings at the leaderboards. The challanges are started by admins and they are created per waste type like "Monthly challenge to reduce plastic waste in our community!". All users start with the point 100 ( the amount is determined by the admin for that  month), then with each log for that duration their point is decreased for that waste type if s/he attends the challenge. The challenge part is the one of the main motivating part of the application and it also provides connection between individuals. Each challenge has its own leaderboard and all users are able to see the status of the leaderboard from challenge page.

For unregistered users, WasteLess offers read-only access to browse forum discussions and view community challenges, encouraging them to join the platform for full participation.

Overall, WasteLess aims to make waste reduction an engaging, measurable, and community-driven endeavor, providing users with the knowledge, motivation, and tools to make a tangible positive impact on the environment.

## 1.2 Project Status

### 1.2.1 Summary of Project Status

During the current milestone period, development efforts on the WasteLess platform concentrated on the implementation and refinement of core functionalities, with a focus on enhancing user engagement and streamlining the overall user experience. Progress was made across user interaction features, backend infrastructure including Dockerization, deployment and cloud storage , and in achieving greater UI/UX consistency between the web and mobile applications. The primary objectives for this milestone have been addressed, resulting in an expanded set of operational features designed to improve platform utility.

Specific advancements include the completion of the content management features, allowing users to create, share, and interact with posts now enriched with image upload capabilities, thereby fostering more dynamic community participation. User profile functionality was extended to include photo customization and an automated profile creation process post-registration, aiming for a more personalized user journey. The photos are saved in the secure cloud storage. The core waste tracking and goal management systems were implemented and stabilized to ensure a reliable experience for users monitoring their progress. The visualization of the waste tracking is provided to user for to make the tracking be pleasing to the eyes.
Administrative controls for managing community challenges were developed, providing essential oversight tools. Furthermore, efforts were directed towards ensuring UI/UX parity between the web and mobile interfaces, contributing to a more cohesive and predictable user experience across different access points. Foundational work in backend containerization using Docker has also progressed, alongside the establishment of unit testing procedures. After the deployment part is ended, the releases also provided in the github with the tags "1.24.x". These developments collectively enhance the platform's interactivity, usability, and maintainability.
#### 1.2.1.1 **Status of the Apps**  
  - Client application is live on http://161.35.42.102:3000
  - The backend server is live on http://138.68.102.215:8000
  - Mobile application is present on the [expo](https://expo.dev/accounts/kerim.kasar/projects/mobile/builds/d26d6c32-f383-4845-a09d-a3a684b0ccc0) as an `.apk` file


#### 1.2.1.2 **Status of the DB**  
  - 200+ realistic users with their profiles
  - 50+ posts for the forum part
  - 600+ waste log
  - 300+ waste goal
  - 5+ challenge and leaderboard
#### 1.2.1.3 **Status of the Releases**
  - [1.24.9](https://github.com/bounswe/bounswe2025group5/releases/tag/1.24.9) - First release with the deployment
  - [1.24.10](https://github.com/bounswe/bounswe2025group5/releases/tag/1.24.10) -Feed page for load more fix
  - [1.24.11](https://github.com/bounswe/bounswe2025group5/releases/tag/1.24.11) - Mobile apk configuration files
      - How to build and run the services inside a container is given in the releases. For the mobile application: 
      - Download the APK from [here](https://expo.dev/accounts/kerim.kasar/projects/mobile/builds/d26d6c32-f383-4845-a09d-a3a684b0ccc0)
      - Enable "Installation from unknown sources" in your Android device settings if required.
      - Open the downloaded APK file to install the application.
#### 1.2.1.4 **Third Party APIs**
  - Semantic search: [wikidata](https://www.wikidata.org)
  - Motivational Quote: [zen-quotes](https://zenquotes.io/api/random)
  - Air Quality : [geocoding-api](https://open-meteo.com/en/docs/geocoding-api)
  - Number Service for User count [numbers-api](http://numbersapi.com)
  - Energy Stats : [worldbank-api](https://api.worldbank.org/v2/country/TR/indicator/EG.FEC.RNEW.ZS?format=json&per_page=50)
  - Weather Stats: [openweather-map](https://openweathermap.org/api)
  - Forest Stats:  [worldbank-forest-api](https://api.worldbank.org/v2/country/WLD/indicator/AG.LND.FRST.K2?format=json&per_page=100)
### 1.2.2 Status of Deliverables

| Deliverable                | Status | Related Link |
|----------------------------|--------|--------------|
| Communication Plan         |Done        |    [link](https://github.com/bounswe/bounswe2025group5/wiki/Communication-Plan)          |
| Requirements               | Done       |    [link](https://github.com/bounswe/bounswe2025group5/wiki/Requirements)          |
| Scenarios                  |  Done      | [spotlight](https://github.com/bounswe/bounswe2025group5/wiki/Project-Scenarios) [all](https://github.com/bounswe/bounswe2025group5/wiki/Scenarios)             |
| Research                   |    Done    |   [git_documentation](https://github.com/bounswe/bounswe2025group5/wiki/Git-as-VCM) [zero-waste-communities](https://github.com/bounswe/bounswe2025group5/wiki/An-Analysis-of-Zero%E2%80%90Waste-Communities-Across-The-Web)          |
| Meeting Notes              |    Done    |  [general](https://github.com/bounswe/bounswe2025group5/wiki#%EF%B8%8F-meeting-notes) [teams](https://github.com/bounswe/bounswe2025group5/wiki#-team-meeting-notes) |
| Issues and PRs             |    Done    |   [PRs](https://github.com/bounswe/bounswe2025group5/pulls) [issues](https://github.com/bounswe/bounswe2025group5/issues?q=is%3Aissue%20state%3Aclosed)    [contributions](https://github.com/bounswe/bounswe2025group5/wiki#-contributors--contributions)       |
| Implementation             |  Done      |    [backend-documentation](https://github.com/bounswe/bounswe2025group5/wiki/Backend-Documentation)      |
| Project Plan               |  Done      |  [roadmap](https://github.com/orgs/bounswe/projects/101/views/4)            |
| Demo Video                 |  Done      |  [mobile_demo_drive_link](https://drive.google.com/file/d/12bGgzhzY68h3zlbml1avovukW-WBpNgA/view?usp=sharing)            [web-demo-drive-link](https://drive.google.com/file/d/1SB303l4Yr2GMWVs8hkotnbtXQeNyww4k/view?usp=sharing)|
| Unit Tests                 |   Done     | [backend](https://github.com/bounswe/bounswe2025group5/tree/main/backend/src/test/java/com/example/CMPE352/service)  [mobile](https://github.com/bounswe/bounswe2025group5/tree/mobile-dev/mobile/app/(tabs)/__tests__)          |
| Dockerization              |    Done    | [link](https://github.com/bounswe/bounswe2025group5/wiki/Docker-Documentation)   |
| API Documentation          | Done       |  [link](https://github.com/bounswe/bounswe2025group5/wiki/API-Endpoints-Documentation)           |
| UI/UX Documentation        | Done       |    [link](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#22-ui-ux)          |
|Postman Collection |  Done    |  [collection-link](https://www.postman.com/cmpe352-backend/workspace/zero-waste)|
| APK of the mobile app |  Done    |  [link](https://expo.dev/accounts/kerim.kasar/projects/mobile/builds/d26d6c32-f383-4845-a09d-a3a684b0ccc0)|

## 1.3 Development Approach and Challenges

### Team Members Main Jobs
| Team Member | Main Jobs|
|-------------|---------------|
| Kerim Kasar| Mobile Development|
| Serdar Bahar | Mobile Development |
| Yusuf Onur Öksüz   | Mobile Development|
| Uygar Apan | Mobile Development |
| Eren Şen| Frontend Development |
| Abdurrahman Arslan | Frontend Development|
| Ahmet Çağdaş Girit| Frontend Development |
| Cengiz Bilal Sarı  | Backend Development|
| Cengiz Bilal Sarı  | Deployment- Devops|
|Ahmet Mert Balcı| Backend Development|
| Osman Yusuf Tosun | Backend Development|
| Ahmet Ege Tanrıverdi | Backend Development|


The development process during this milestone continued to follow the established framework of parallel sub-teams for frontend (web), backend, and mobile components, as outlined in our initial project planning and detailed in previous milestone reports ([Milestone 1](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-1-Report) and [Milestone 2](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-2-Report)). This structure facilitated focused work on distinct platform areas. Regular inter-team coordination meetings, documented in our [Meeting Notes](https://github.com/bounswe/bounswe2025group5/wiki) (can be found on the sidebar), were maintained to ensure alignment, address dependencies, and integrate functionalities progressively. The team adhered to the agreed-upon version control practices, utilizing separate branches for feature development to maintain the stability of the main codebase until features were ready for group-approved merges. This structured approach enabled concurrent progress across the different parts of the **WasteLess** platform, contributing to the timely completion of planned features for this period, all of which are tracked within our [issues](https://github.com/bounswe/bounswe2025group5/milestone/3) for this milestone.

Throughout this phase, the primary challenges encountered were typical of a multi-faceted software development project. These included ensuring seamless integration between the frontend, backend, and mobile components, and maintaining UI/UX consistency across the different user interfaces. Managing dependencies between sub-teams and coordinating feature rollouts required ongoing communication and agile adjustments, as reflected in our task management. Additionally, the team focused on adapting to new requirements and incorporating feedback effectively, informed by ongoing [research](https://github.com/bounswe/bounswe2025group5/wiki/An-Analysis-of-Zero%E2%80%90Waste-Communities-Across-The-Web) and iterative development insights. This involved tasks such as implementing robust image handling capabilities across platforms and refining the user experience. Overcoming these challenges required collaborative problem-solving and a steadfast commitment to the project's core objectives.

----

### Webpage Development 

We made an initial plan for our design and page navigation. After that we followed the plan with consistent meetings mostly once a week. Also whenever we needed to work together we were on 1-1 meetings. @yukseleren lead the scenario for our development and made the division of labor mostly. We also exchanged ideas for any challenge in our whatsapp group. The main thing we focused on was the backend-database implementation before we began implementing anything. 

Key challenges & learnings

* Learning Frontend development
2 of our team members didn't have any prior web development experience. So they needed to learn how react, javascript, html, css and browser engines work.

* Steep Bootstrap learning curve
We didn't have experience with React-Bootstrap, so we spent several days diving into the docs, experimenting with the grid system, and custom‐overriding its Sass variables to match our brand.

* Maintaining cross-device consistency
Tweaking margins, paddings, and breakpoints across desktop/tablet/mobile took far more time than anticipated—especially around our custom PostCard and GoalCard components.

* Figma→Code handoff
Ensuring every CSS property from Figma made it into our Tailwind/Bootstrap mix with the designer and frequent style.

* State & props propagation
Passing url, isLoggedIn, username (and later isAdmin) down multiple levels forced us to refactor our routing and lift state into App.js—we learned the value of context early on.

* Third-party integration pain points
Adding the Bootstrap carousel and modal for our home and leaderboard views uncovered CORS edge cases and forced us to mock API calls locally before hitting our staging server.


----

### Mobile Development, Challenges and Communication
We followed a plan where we do our weekly mobile meetings in between 2 weekly main group meetings. This way had 2 different pseudo deadlines for doing our works every week and keeped constant communication everyday through the "mobile development" whatsapp group for implementing features, discuss design choices. We also had mixed meetings with frontend team communicator @yukselerensen to decide on in app designs. 
Here are the key challenges we encountered and development ideas we had in our journey of releasing the mobile version of our app:
1. All 4 of the team members had no experience with developing any mobile app or coding process.
    - We all had to spend significant work hours to understand and get a start on coding/developing with react-native
    - We gathered documentations and tutorial videos/web pages in order to achieve this. Most of the learning process happened on the way.
2. We had to keep a consistent UI/UX design with the frontend and had to always keep in touch to sustain that whenever a new feature/design is introduced.
3. The main feature in our app that makes it stand out is waste logging and tracking feature and it's well and logical integration with the community.
    - We had to do several meetings just to decide on whether we should implement the idea as 1) waste reduction log or 2) waste log and how to keep track of goals user friendly and intuitive for people to use our app. 
4. The requirements we wanted to implement before the deadline for our milestones were more than we could handle in time, mostly because of we were very new to developing mobile projects.
    - We did not give up on any important feature even though some of them take very long and effort consuming work hours. For example: like, commet, save, semantic search features. 
5. Feature Specific Development and Challenges:
    - We had to re-implement the layouts and page hierarchy because of design choices we made through the development.
    - We tried to make our welcome page as interactive as possible with several external APIs so that it attracts new users in.
        - These could be found in 1.2.1.4 of this milestone 3 report.
    - We implemented a "Dark Mode" for a better visuality and more attractive UI/UX design.
    - The variable "user_id" was a problem for us. Starting the development the backend team did not pass us the variable and we did not need to use it either until the "save/unsave posts" feature was implemented. It took us some hours to redefine specific parts of the code to include user_id and pass it through pages. We still ended up with multiple errors yielding mishandling it. In the end we decided to revert the changes and asked backend team to re-implement relevant 5 endpoints with username, which is an error-free and easier approach. We saw the benefits of using different branches to implement features here since it did not take us much time to revert back to a working version. 
    - Creating posts from the feed page under the navigation bar was in the process of implementation to make the app more user friendly. But after some testing and strict deadline for the implementation we had to stop the implementation for now and creating post feature is only in profile page in the current release.
    - Explore page was a difficult task by itself since it required too many different feature to sustain the requirements:
        - We had to change the way we implemented comment section: from a pop-up view to a resizeable/growing comment section.
        - Every new feature added such as: lile, save, comment, photo, editing posts, requires a better/new handlement for the page dependencies and other functions. So every new feature required us to re-do some page functions.
    - We had difficulties on sustaining page ui design consistency across devices, arranging margins, padders and other <view/> layouts took significantly more than we expected.
6. Building with Expo Challenges: (We had no previous experience on deploying too. We had difficulties on nearly every step)
    - We had an CORS-policy error when we changed the IP's for deoployment, even though it is very easily fixable since this was our first encounter with such a problem, it took 5 hours to find a solution for it searching online, asking pears, scaning documentations on expo page.
    - Re-deploying after fixing a bug takes more than we envisioned (around 3 hours for 1 re-build since we used expo's free builder options).
    - We had to do an extended (both as time and depth) research on why our .apk had network errors, it was a result of expo android build properties and certifiation processes.

----
### Backend  Development and Challenges

The backend team is responsible for the core logic, database management, and API services of WasteLess. The team has made one backend team meeting per week other than group meetings.
The encountered several key challenges during this milestone:

1.  **Complex Data Modeling and Database Management:**
    *   **Challenge:** Designing a relational database schema (MySQL on Google Cloud SQL) to efficiently store and retrieve data for diverse features like user profiles, posts (with likes, comments, saves), waste logs, waste goals, community challenges, and leaderboards involved intricate relationships. Ensuring data integrity, writing efficient queries, and implementing complex triggers (e.g., for automatic profile creation post-registration, leaderboard updates based on waste logs) required careful planning and iteration. Having stable one instance of database and arrranging connections of the individuals and environment.
    *   **Impact:** This required building stable and deployed database to Google Cloud SQL Server. The trigger parts were hard to arrange but they were tested well.
2.  **API Design and Integration Consistency:**
    *   **Challenge:** Developing a comprehensive and consistent RESTful API to serve both the web (React) and mobile (React Native) clients, each with potentially slightly different data needs or interaction flows. Managing evolving API contracts and ensuring clear communication with the frontend and mobile teams was crucial.
    *   **Impact:** Difference in expected request/response formats or endpoint functionalities occasionally led to integration issues, requiring debugging sessions. The need to support both authenticated and unauthenticated access for certain endpoints (like viewing posts) added another layer of complexity.

3.  **Third-Party API Integration:**
    *   **Challenge:** Integrating multiple external APIs (Wikidata for semantic search, ZenQuotes for motivational quotes, Open-Meteo for air quality, etc.) each came with its own set of  rate limits, response structures, and reliability concerns.
    *   **Impact:** This required building services to handle API calls, parse varied responses, implement error handling (e.g., fallbacks), and transform data into a consistent format usable by the WasteLess platform. Debugging issues related to external API were needed.

4.  **Deployment and DevOps :**
    *   **Challenge:** Setting up the deployment using Docker for containerizing the Spring Boot application, deploying it to DigitalOcean, and connecting it securely to the Google Cloud SQL instance. This was the first time for some team members working with this specific stack and cloud providers.
    *   **Impact:** Initial deployment setups faced configuration hardness, particularly around environment variables, management of the containers and the cloud database, and ensuring smooth updates. Automating build and deployment processes is an ongoing effort.

5.  **Secure Image Handling and Storage:**
    *   **Challenge:** Implementing a secure and efficient way to handle image uploads for user profiles and posts, and storing them in a cloud storage solution accessible by the backend.
    *   **Impact:** The first thing was come to the mind is storing images as binary in the database but it is the worst design since the size of the images are huge. The images were stored in cloud and urls were given to database. This involved setting up the cloud storage, managing access permissions, and ensuring that image URLs were correctly associated with user profiles and posts in the database, while also considering security implications.

Addressing these challenges required a combination of technical research, collaborative problem-solving within the backend team, and close coordination with the frontend, mobile, and DevOps efforts.


# 2. Implementation Details
## 2.1 Status of Requirements
Our [requirements](https://github.com/bounswe/bounswe2025group5/wiki/Requirements) are extensively documented and can be found in our Wiki page. We present the status of our requirements in the following table. We have classified the status of the requirements as the following:
- ✅ Done: Requirements that we finished implementing.
- ⏳ Partially Done: There are some aspects of it that are not finalized.
- NF (not finished): Requirements that we have not implemented in our release 3 different ways;
    - 🗣️ NF.1  : Requirements that did not implemented after a customer meeting/communication.
    - 🔜 NF.2  : Requirements that will be implemented in the next releases.


| Requirement Number                     | Description                                                                                                                                                                                                                          | Status         |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| **1.1**              | **User Requirements**                                                                                                                                                                                                                   |                |
| **1.1.1**         | **Account Requirements**                                                                                                                                                                                                                 |                |
| 1.1.1.1                                | Users shall be able to register for the system using an email, a username and a password.                                                                                                                                           | ✅ Done        |
| 1.1.1.2                                | Registered users shall be able to log in to the system with valid credentials.                                                                                                                                                       | ✅ Done        |
| 1.1.1.3                                | Registered users shall be able to reset their passwords via an email verification link.                                                                                                                                             | 🗣️ NF.1        |
| 1.1.1.4                                | Registered users shall be able to delete their accounts, removing all associated data.                                                                                                                                               | 🔜 NF.2        |
| 1.1.1.5                                | Registered users shall be able to log out from the system.                                                                                                                                                                           | ✅ Done        |
| 1.1.1.6           | Registered users shall have a profile page displaying their waste reduction statistics.                                                                                                                                             | ⏳ Partially Done        |
| 1.1.1.7                                | Registered users shall be able to edit their profile, including username and goals.                                                                                                                                                  | ⏳ Partially Done        |
| 1.1.1.8                                | Registered users shall be able to set and update their waste reduction goals in grams or kilograms per week.                                                                                                                        | ✅ Done        |
| 1.1.1.9                                | Registered users shall be able to upload a profile picture up to 2 MB in size.                                                                                                                                                       | ✅ Done        |
| 1.1.1.10            | Unregistered users shall have limited, read-only access to the application: view posts, community challenges and forums, but no interactive or posting capabilities.                                                                | ✅ Done        |
| **1.1.2**  | **Waste Tracking Requirements**                                                                                                                                                                                                          |                |
| 1.1.2.1                                | Registered users shall be able to log their daily waste generation in grams or kilograms.                                                                                                                                            | ✅ Done        |
| 1.1.2.2                                | Registered users shall be able to categorize waste into at least five predefined types (plastic, organic, paper, metal, glass).                                                                                                      | ✅ Done        |
| 1.1.2.3                                | Categorized waste shall be tracked using different units based on type (count items, weight, or volume).                                                                                                                             | ✅ Done        |
| 1.1.2.4                                | Registered users shall be able to view historical waste data for at least the past 12 months.                                                                                                                                        | ✅ Done       |
| 1.1.2.5                                | Registered users shall be able to visualize historical waste data through charts and bar graphs.                                                                                                                                      | ⏳ Partially Done       |
| **1.1.3** | **Gamification and Challenge Requirements**                                                                                                                                                                               |                |
| 1.1.3.1                                | Registered users shall be able to join community sustainability challenges with a defined start and end date.                                                                                                                        | ✅ Done        |
| 1.1.3.2                                | Registered users shall earn 10 points per 500 g of waste reduction logged.                                                                                                                                                            | ⏳ Partially Done      |
| **1.1.4**            | **Post Requirements**                                                                                                                                                                                                                     |                |
| 1.1.4.1                                | Registered users shall be able to create and share posts containing tips, eco-friendly product recommendations, and stories.                                                                                                        | ✅ Done        |
| 1.1.4.2                                | Registered users shall be able to delete their own posts.                                                                                                                                                                            | ✅ Done        |
| 1.1.4.3                                | Moderators shall be able to see reports that users send about a post.                                                                                                                                                                 | 🔜 NF.2      |
| 1.1.4.4                                | Moderators shall be able to delete a post if it includes inappropriate words or hate speech.                                                                                                                                         | 🔜 NF.2        |
| 1.1.4.5                                | Registered users shall be able to save posts.                                                                                                                                                                                         | ✅ Done        |
| 1.1.4.6                                | Registered users shall be able to like posts.                                                                                                                                                                                        | ✅ Done        |
| 1.1.4.7                                | Registered users shall be able to comment on posts.                                                                                                                                                                                  | ✅ Done        |
| 1.1.4.8                                | Registered users shall be able to share (create) posts (to the explore page).                                                                                                                                                                                       | ✅ Done        |
| **1.1.5** | **Incentive and Reward Requirements**                                                                                                                                                                                            |                |
| 1.1.5.1                                | Registered users shall be able to view available eco-friendly rewards that they can redeem using accumulated points.                                                                                                                 | 🗣️ NF.1          |
| 1.1.5.2                                | Registered users shall be able to view their points balance and transaction history.                                                                                                                                                  | 🔜 NF.2      |
| 1.1.5.3                                | Registered users shall be able to redeem rewards through a confirmation process.                                                                                                                                                     | 🔜 NF.2        |
| 1.1.5.4                                | Registered users shall be able to take rewards (such as points) from forum activities automatically.                                                                                                                                  | 🔜 NF.2       |
| **1.2**            | **System Requirements**                                                                                                                                                                                                                  |                |
| **1.2.1**      | **Performance and Storage**                                                                                                                                                                                                               |                |
| 1.2.1.1                                | The system shall store user data, including waste logs and progress reports, for a minimum of 3 years.                                                                                                                                | ✅ Done        |
| 1.2.1.2                                | The system shall process and update waste reduction analytics within 5 seconds after new data entry.                                                                                                                                  | ✅ Done        |
| **1.2.2**  | **Waste Tracking Requirements**                                                                                                                                                                                                          |                |
| 1.2.2.1                                | The system shall generate weekly and monthly visual reports summarizing waste data.                                                                                                                                                   | 🔜 NF.2        |
| 1.2.2.2                                | The system shall calculate and display the percentage reduction in waste over time.                                                                                                                                                   | ✅ Done        |
| 1.2.2.3                                | The system shall generate graphs and charts for visualizing waste data.                                                                                                                                                              | 🔜 NF.2        |
| **1.2.3** | **Gamification and Incentive Requirements**                                                                                                                                                                                      |                |
| 1.2.3.1                                | The system shall maintain leaderboards displaying the top 10 users in each challenge, ranked by completed waste reduction goals.                                                                                                     | ✅ Done        |
| 1.2.3.2                                | The system shall assign achievement badges when users reach predefined milestones (5 kg, 10 kg, 20 kg waste reduction).                                                                                                               | ✅ Done        |
| 1.2.3.3                                | The system shall provide a rewards catalog where each reward is described (discount vouchers, eco-friendly products).                                                                                                                | 🔜 NF.2       |
| 1.2.3.4                                | The system shall grant predetermined rewards automatically when users level up or finish top 3 in a challenge.                                                                                                                     | 🔜 NF.2       |
| 1.2.3.5                                | The system shall create different leaderboards by country, reflecting local waste-management policies.                                                                                                                              | 🔜 NF.2        |
| 1.2.3.6                                | The system shall assign achievement badges to the top 3 users at the end of each challenge.                                                                                                                                         | 🔜 NF.2        |
| **1.2.4** | **Notification System Requirements**                                                                                                                                                                                         |                |
| 1.2.4.1                                | The system shall send notifications to users about their goal-progress as warnings.                                                                                                                                                   | 🔜 NF.2        |
| 1.2.4.2                                | The system shall send notifications for leaderboard updates.                                                                                                                                                                         | 🔜 NF.2        |
| **1.2.5**            | **Post Requirements**                                                                                                                                                                                                                     |                |
| 1.2.5.1                                | The system shall support text, image, and link attachments in shared posts.                                                                                                                                                           | ✅ Done        |
| 1.2.5.2                                | The system shall include tagging and categorization features to help organize content by sustainability topics.                                                                                                                      | 🔜 NF.2        |
| 1.2.5.3                                | The system shall provide a semantic search over the forum page.                                                                                                                                                                        | ✅ Done        |
| **2**     | **Non-Functional Requirements**                                                                                                                                                                                                         |                |
| **2.1**   | **User Experience Requirements**                                                                                                                                                                                                         |                |
| **2.1.1**     | **Performance Requirements**                                                                                                                                                                                                             |                |
| 2.1.1.1                                | The system shall provide a response time under 2 s for 95 % of user actions (logging waste, viewing leaderboards, interacting with community).                                                                                        | ✅ Done        |
| **2.1.2**       | **Usability Requirements**                                                                                                                                                                                                               |                |
| 2.1.2.1                                | The platform shall support multilingual functionality, translating all UI elements and content.                                                                                                                                      | 🔜 NF.2        |
| 2.1.2.2                                | The system shall provide tooltips, tutorials, or onboarding guides for first-time users.                                                                                                                                            | 🔜 NF.2        |
| 2.1.2.3                                | All form inputs shall include inline validation to prevent errors before submission.                                                                                                                                                  | ✅ Done        |
| **2.1.3**  | **Waste Tracking Requirements**                                                                                                                                                                                                         |                |
| 2.1.3.1                                | The system shall ensure waste tracking data updates in real-time without page refresh.                                                                                                                                                | ✅ Done        |
| 2.1.3.2                                | The waste tracking module shall support batch data entry, enabling users to log multiple records at once.                                                                                                                           | 🗣️ NF.1       |
| **2.1.4** | **Gamification and Challenge Requirements**                                                                                                                                                                                      |                |
| 2.1.4.1                                | The system shall ensure fairness in leaderboards by preventing fraudulent activity (duplicate logs).                                                                                                                               | 🔜 NF.2       |
| **2.2**       | **Scalability Requirements**                                                                                                                                                                                                             |                |
| 2.2.1                                  | The platform should be designed for horizontal scalability, enabling additional servers or cloud instances as demand increases.                                                                                                       | ✅ Done        |
| **2.3**          | **Security Requirements**                                                                                                                                                                                                              |                |
| 2.3.1                                  | User data shall be encrypted to prevent unauthorized access and data breaches.                                                                                                                                                        | ✅ Done        |
| 2.3.2                                  | System shall require a password with at least 6 characters, including at least one number and one letter.                                                                                                                           | ✅ Done        |
| 2.3.3                                  | The platform should comply with Turkish KVKK, ensuring minimal, accurate data storage and robust security measures.                                                                                                                  | ✅ Done        |
| 2.3.4                                  | System shall ask user for KVKK approval to register.                                                                                                                                                                                | ✅ Done        |
| **2.4** | **Portability & Compatibility Requirements**                                                                                                                                                                                    |                |
| 2.4.1                                  | The platform shall function correctly on modern web browsers (Chrome, Firefox, Edge) without layout or feature issues.                                                                                                              | ✅ Done        |
| 2.4.2                                  | The platform shall be responsive and function correctly on mobile devices, tablets, and desktops.                                                                                                                                   | ✅ Done        |
| **2.5**               | **Eco-Requirements**                                                                                                                                                                                                                     |                |
| 2.5.1                                  | The platform shall prioritize hosting providers with certified renewable energy usage and low carbon footprints to align with sustainability goals. 
                                                                                | 🔜 NF.2        |
### Additional Notes
- The gamification procces is reworked, so there is no need to add point balance system implementation.
- We have decided to continue with a badge sytem tracked by the overall historical data of the user.


## 2.2 UI-UX
### Code Repository Links
- Mobile UI Implementation: [repo](https://github.com/bounswe/bounswe2025group5/tree/main/mobile)    
- Web UI Implementation: [repo](https://github.com/bounswe/bounswe2025group5/tree/main/frontend)       

### Mobile Interface

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/57b1f137-8057-4db0-86fd-9c81cc246d7b" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/52e5773e-737b-4924-9b4a-8e03f0728646" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/559bb92a-2386-442d-abb4-dcbb211846e4" width="300"/></td>   
    <td><img src="https://github.com/user-attachments/assets/d9a4985b-b962-4424-8de6-280a9ca1db98" width="300"/></td>
  </tr>
  <tr>
    <td>1. Welcome Page  </td>
    <td>2. Guest Explore Page  </td>
    <td>3. Login Required Warning</td>
    <td>4. Register Page  </td>
  </tr>
</table>

- The app greets us with the welcome page. There are navigators to the "Login", "Register", and "Continuing to Forum Without Login" there. Also, external APIs such as "Trivia Associated With the Total Number of Users", "Air Quality Report", and "Weather Widget" and trending posts container can be seen.    
- A first-time user can directly start viewing the explore (forum) page and explore the content about waste reduction and environmental topics.     
- In order to save (or like and comment on) posts, a user needs to log in first.    
- By clicking on the "Go to Login" button on top of the "Guest Forum" page, the user can create an account with secure credentials or log in.     

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/a3728b9b-9400-4d8c-8e48-cc61a4b8861a" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/ecb28a71-a6f2-4315-8747-a03a83919699" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/4e0b7ce7-ada5-4694-8ec9-b6cd867c9803" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/5895a30a-c00b-47a4-a8fc-2cc932fa6c14" width="300"/></td>
  </tr>
  <tr>
    <td>5. Explore Page </td>
    <td>6. Light Mode </td>
    <td>7. Comment on Post</td>
    <td>8. Edit & Delete Comments</td>
  </tr>
</table>

- Logged-in users can enjoy the full capabilities of the feed page by liking, saving, and commenting on posts.   
- The mobile app also fully supports both light and dark modes across all pages.      
- It is also possible to edit and delete a comment. 


<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/448f17ad-e6a4-4cb1-be23-5c56bd020e67" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/a9793b65-c4b6-451a-8d86-467a53db054b" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/8ac3cfc9-d079-4cf5-b2bc-9c3394548c5a" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/9378dfd0-5838-403b-aa6f-81dc9ed701cb" width="300"/></td>
  </tr>
  <tr>
    <td>9. Search posts</td>
    <td>10. Goals page</td>
    <td>11. Challenges page</td>
    <td>12. Leaderboard </td>
  </tr>
</table>

-  By using Wikidata's external API, a user can search for a specific word semantically, in the example above the word "Trash" has been searched and related posts are shown.   
- A user can switch the Goals page from the navigation bar at the bottom. On this page, it is possible to create new waste reduction goal entries, edit and delete them, add a waste log associated with that waste goal, and visually track the Waste Log with a colorful progression bar.   
- On the challenges page, a user can view and filter challenges. After a specific challenge has been clicked, a user can attend/leave that challenge and view the leaderboard associated with it.   
- Administrators are able to create a challenge by assigning a deadline, waste type, and a base point. Initially, everyone has that base point, (in the example above the user @kerim.kasar just attended the challenge so he has 100 base points). The more waste log entries a user logs, the more points they lose and end up being demoted from the upper places in the leaderboard.


<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/ed1b7cde-4bd7-45bd-a4ba-05d36493efe4" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/17cf7238-95d7-48ee-89f5-07a7cc3a5258" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/0388efcf-172e-47a0-9264-9defc26d05c9" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/78a1470c-bed5-44f4-9a4c-5e0ce44ccbbc" width="300"/></td>
  </tr>
  <tr>
    <td>13. Create New Waste Goal</td>
    <td>14. Add Waste Log </td>
    <td>15. Updated Leaderboard</td>
    <td>16. Profile Page</td>
  </tr>
</table>


- If a user adds a waste log entry after joining a challenge, their rank in the leaderboard will change dynamically. In the example above, the user logs 1.9 kilograms of plastic and as a result, moves to 4th place in the leaderboard. This process goes on till the end of the challenge.      
- On the personalized profile page, it is possible to navigate to the logout, edit profile, view badges, view saved posts, and create and manage posts. 


<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2515ccaa-33dd-4c5c-9d8c-e9780dbfa0d5" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/17313563-d9e7-440d-b37d-0123d31b8bcb" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/b44d0778-ef76-43b4-9c84-16bee6787870" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/c0495670-a7bf-4e47-a8a5-2a9f4d3305b6" width="300"/></td>

  </tr>
  <tr>
    <td>17. Saved Posts Page</td>
    <td>18. My Badges Page</td>
    <td>19. Edit Profile Page</td>
    <td>20. Create a New Post Page</td>

  </tr>
</table>

- A user can save a post to see it later and unsave it if they change their minds. The saved posts page can be accessed from the profile page.       
- A user can also view the badges they earn after starting using the app. After adding some specific amount of waste log, a user may earn several badges for those waste types.        
- It is also possible to edit your bio and update your profile picture anytime.    

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/37b28b74-bcb4-4236-bf77-3cdb96af78f0" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/ee128730-b7a2-497e-92ec-a1b8ed8798c7" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/7d774c81-3731-4537-8fd3-79d36e27f290" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/c75bc82e-0381-4416-8769-d04e3ee67e60" width="300"/></td>
  </tr>
  <tr>
    <td>21. Add Image </td>
    <td>22. Updated Explore Page</td>
    <td>23. Manage My Posts Page</td>
    <td>24. Edit Posts Page</td>
  </tr>
</table>

- A user can attach a photo that is selected from the gallery too.      
- After a post is created, it can be interacted from the explore page by other users as well.   
- To edit or delete a post, the user can go to the "Manage Posts" section under the profile page. It is possible to edit the description of the post or change the image.




### Web Interface
![1](https://github.com/user-attachments/assets/b84c9bb0-8664-4bf4-a0fb-f612f9ae3a7f)
- The first page when we open the website is the homepage. 
There are Multiple slides in homespage.
In the first slide we can either login , register or enter the feed as an unregistered user.

![2](https://github.com/user-attachments/assets/22f99cdc-c664-41a2-9eaa-5e1a33dd51e8)
- The second slide of homepage shows how many user we have.

![3](https://github.com/user-attachments/assets/1d60ea08-e0d9-45b2-8feb-b38566cde76b)
- The third slide of homepage shows how much plastic,paper,metal,glass and organic waste is produced  each year. This lets people see how much of an impact we can have on our planet.

![4](https://github.com/user-attachments/assets/19299458-2998-40cb-8878-b68b1f5958f7)
- The forth slide of homepage shows the percentage of renewable energies in energy production in the world,EU and Turkey. Note the there is an trend towards increase as years pass.

![5](https://github.com/user-attachments/assets/92aec70d-de5e-49f4-af36-b44b525c9da3)
- The fifth slide of homepage shows how much forest we lost in 2022 to highlight the importance of waste reduction.

![6](https://github.com/user-attachments/assets/14690936-7eee-4749-ba02-38ee523ecdbe)
- The first slide of main page allows us to go to register or login page. In register page you can register with a username, password and e-mail. You must also accept the KVKK to register.  After registering you can enter via login page with your e-mail or username and password.

![7](https://github.com/user-attachments/assets/4decaa95-081b-4204-8c27-ffc9dadf6070)
- After logging in, you are redirected to mainpage. Here you can use the top bar to navigate and visit goal pgae, challenge page, the feed or your profile. You also log out. In the left side mainpage shows some of the posts in feed without the user needing to visit the feed. In the left side some of the challenges are shown from challenge page. User can join these challenges inside mainpage.

![8](https://github.com/user-attachments/assets/c6ec571a-2a09-4bfb-a665-c6c89ed11546)
- In feed, We page posts , a search bar(1) and a create post button(2). The search bar can be used to search various post semantically. The posts themselves have many functionalities including like(3) , edit(4),make comment(7)i delete(6) and save. The post shows who posted it(5), how many likes and comments is has and whether you saved it or not.

![9](https://github.com/user-attachments/assets/d218fa2b-53e2-49ad-8585-c4f1c24407ec)
- If the use presses the create post button in feed, a panel opens that the user to post any text and a picture (optional). When the user is ready to send the post , he/she can push the post button.

![10](https://github.com/user-attachments/assets/81c2726b-aea1-4e16-b83b-27dd98b4d54a)
- In the challenge page, we have various challenges(6) created by the admins in the left. Users can  join(1) and leave(3) these challenges. Each challenge has a due date and a set amount(5). These are the amounts you shouldn’t exceed until the due date if you join the challenge.  Each challenge also has a leaderboard(2). By clicking the leaderboard button(2) , user can view the leaderboard for that challenge in the right side. The number in the leaderboard correstpond to the amount set by the challenge minus the amount of waste that user created. 

![11](https://github.com/user-attachments/assets/a09819c2-d69f-4b1c-b889-7999cda04915)
- In the goal page, users can create(1), view, edit(2) and delete waste goals. Each goal has a type(3), unit(4) , a limit(3) and a duration. The user is supposed to not react the limit in this duration. When the user wants to log their waste, They can press the add log button inside each goal and give how many waste they created. If the user wants to create a new goal ; he/she can press the create goal button , give maste type, unit, duration and amount, and create a new goal.

![12](https://github.com/user-attachments/assets/7db766ff-6c3a-47d9-8d17-fa1f87f6fc04)

- In the profile page, the user sees his/her name, biography(2), profile picture (if there is one)(1) and any saved post(5). The user can edit(3) profile details then save(6) it.
The user can also get various badges(4) from challenges and waste logs. These bagdes are shown in the profile page.


# 3. Individual Contributions

## 3.1 Ahmet Çağdaş Girit

### Member  
Ahmet Çağdaş Girit, Group 5, Frontend (React).

### Responsibilities  
Frontend Developer, Documenter.

### Main Contributions
* Implemented the register page: [#117](https://github.com/bounswe/bounswe2025group5/issues/117) 
* Implemented Waste goal page: [#157](https://github.com/bounswe/bounswe2025group5/issues/157)

### Project Management & Documentation  
* Wrote the create ui/ux documentation comments.

### Reviews
* Implement frontend for external api function: [#274](https://github.com/bounswe/bounswe2025group5/issues/274)

## 3.2 Abdurrahman Arslan

### Member  
Abdurrahman Arslan, Group 5, Frontend (React).

### Responsibilities  
Frontend Developer, Documenter.

### Main Contributions
| Task | Duration | Related Link |
-- | -- | -- 
Added "Research" section in sidebar | 10 mins | [issue-20](https://github.com/bounswe/bounswe2025group5/issues/20)
Made a research about git and added introduction section of [git documentation](https://github.com/bounswe/bounswe2025group5/wiki/Git-as-VCM) | 2 hours | [issue-21](https://github.com/bounswe/bounswe2025group5/issues/21)
Added two scenarios and one of them is in final page with mockups as [Scenario-3](https://github.com/bounswe/bounswe2025group5/wiki/Scenarios#scenario-3-participating-in-a-community-challenge) | 2 hour |  [issue-28](https://github.com/bounswe/bounswe2025group5/issues/28)
Took and finalize notes of [meeting-5](https://github.com/bounswe/bounswe2025group5/wiki/Meeting-5-of-352) | 1 hour | [issue-46](https://github.com/bounswe/bounswe2025group5/issues/46)
Attended to customer meeting and updated requirements according to meeting notes. Here are my changes "1.1.1.1 is modified; 1.1.4.5, 1.1.4.3, 1.1.4.4, 1.2.5.3, 2.3.2 and 2.34 are new; 2.3.2(old) is removed, fixed some enumarations"| 2 hours | [issue-47](https://github.com/bounswe/bounswe2025group5/issues/47)
Updated glossary with following additions: Moderator, Report, Tagging, Semantic Search, Batch Data Entry, KVKK | 40 mins | [issue-59](https://github.com/bounswe/bounswe2025group5/issues/59)
Added a use case diagram draft as [draft-4](https://github.com/bounswe/bounswe2025group5/wiki/UseCaseDiagramsDraft). | 2 hours | [issue-48](https://github.com/bounswe/bounswe2025group5/issues/48)
Reviewed user scenario of Ahmet Çağdaş | 10mins | [issue-63](https://github.com/bounswe/bounswe2025group5/issues/63)
Reviewed class uml diagram with @yukseleren | 30 mins | [issue-76](https://github.com/bounswe/bounswe2025group5/issues/76)
Created a class uml diagram draft as [draft-8](https://github.com/bounswe/bounswe2025group5/wiki/ClassUMLdiagramdraft#draft-8-by-abd%C3%BClkerim-kasar-and-abdurrahman-arslan) | 2 hours | [issue-77](https://github.com/bounswe/bounswe2025group5/issues/77)
Created [semantic search sequence diagram](https://github.com/bounswe/bounswe2025group5/wiki/SequenceDiagramsDraft#semantic-search-by-abdurrahman-arslan) and add necessary methods to class uml diagram | 2 hours | [issue-84](https://github.com/bounswe/bounswe2025group5/issues/84), [issue-90](https://github.com/bounswe/bounswe2025group5/issues/90)
Learned about frontend development from youtube-[link1](https://www.youtube.com/watch?v=G6D9cBaLViA)-[link-2](https://www.youtube.com/watch?v=wIyHSOugGGw) and [freecodecamp](https://www.freecodecamp.org/news/how-to-set-up-a-front-end-development-project/)| 5 hours | [#103](https://github.com/bounswe/bounswe2025group5/issues/103) |
Implemented login page | 2 hours | [issue-104](https://github.com/bounswe/bounswe2025group5/issues/103), [pr](https://github.com/bounswe/bounswe2025group5/pull/199) |
Implemented post cards, like button, save button and their functionalities. | 5 hours | [issue-143](https://github.com/bounswe/bounswe2025group5/issues/143), [issue-144](https://github.com/bounswe/bounswe2025group5/issues/144), [issue-146](https://github.com/bounswe/bounswe2025group5/issues/146), [pr](https://github.com/bounswe/bounswe2025group5/pull/199)
Implemented feed page with limitations according to login status | 1.5 hours | [issue-138](https://github.com/bounswe/bounswe2025group5/issues/138),[pr](https://github.com/bounswe/bounswe2025group5/pull/199) |
Implemented comment system | 2 hours | [issue-188](https://github.com/bounswe/bounswe2025group5/issues/188),[pr](https://github.com/bounswe/bounswe2025group5/pull/199) |
Implemented post, update and delete features | 3 hours | [issue-197](https://github.com/bounswe/bounswe2025group5/issues/197),[pr](https://github.com/bounswe/bounswe2025group5/pull/199)| 
Reviewed and helped @yukseleren while he is fixing cache handling for username | 20 mins | [issue-193](https://github.com/bounswe/bounswe2025group5/issues/193)
Implemented challenge page with viewing, attending or leaving and viewing leaderboard using the leaderboard cards Ahmet Çağdaş implemented.| 4 hours | [issue-196](https://github.com/bounswe/bounswe2025group5/issues/196) ,[pr](https://github.com/bounswe/bounswe2025group5/pull/199)| 
Implemented create and end challenge features reserved to admins. | 2 hours | [issue-245](https://github.com/bounswe/bounswe2025group5/issues/245) |,[pr](https://github.com/bounswe/bounswe2025group5/pull/199)
Fixed the delayed reaction of like and save buttons and prevent api call conflicts with repetitive clicks | 1 hour | [issue-212](https://github.com/bounswe/bounswe2025group5/issues/212),[pr](https://github.com/bounswe/bounswe2025group5/pull/265) |
Added spinner component to be used for loading information all around the app. | 1 hour | [issue-247](https://github.com/bounswe/bounswe2025group5/issues/247)
Updated feed page for new decisions about bootstrap integration | 2 hours | [issue-259](https://github.com/bounswe/bounswe2025group5/issues/259) |
Implemented an api function using an external api as sustainable energy to total energy consumption ratio from world bank | 2 hours | [issue-270](https://github.com/bounswe/bounswe2025group5/issues/270) |
Implemented search bar for feed page for semantic search in a way that feed page shows the resulting posts and allowing to go back to feed. | 3 hours | [issue-272](https://github.com/bounswe/bounswe2025group5/issues/272), [pr](https://github.com/bounswe/bounswe2025group5/pull/282) |
Implemented frontend for external api function | 1 hour | [issue-274](https://github.com/bounswe/bounswe2025group5/issues/274),[pr](https://github.com/bounswe/bounswe2025group5/pull/282) |
Implemented badges for profile page | 1 hour | [issue-293](https://github.com/bounswe/bounswe2025group5/issues/293) | 
Fix load more in feed | 1 hour| [pr](https://github.com/bounswe/bounswe2025group5/pull/303) |
## 3.3 Yüksel Eren Şen

### Member  
Yüksel Eren Şen, Group 5, Frontend Team (React).

### Responsibilities  
Frontend Lead, Documenter.

### Main Contributions  
#### Web Development  
* Set up the figma pages and showed members how to use figma : [issue](https://github.com/bounswe/bounswe2025group5/issues/100)
* Explained and showed how react, javascript and related components work to my teammates
* Arranged the flow of pages in frontend : [issue](https://github.com/bounswe/bounswe2025group5/issues/102)
* Created carousel element in homePage with login register and feed buttons. Added some motivatonal carousel items after first page. [issue](https://github.com/bounswe/bounswe2025group5/issues/256)
* Added some effects to the numbers we show in homepage.
* Implemented the cache handling for caching username and isAdmin properties.
* Added navigation between pages
* Showed how to pass variables to children elements to teammates for component handling and implemented it for url, isLoggedIn, username variables for app.js. Then used this technique if needed between children.
* Implemented main page where we show some posts and challenges. Used bootstrap carousel and cards. Edited PostCard accordingly. [issue](https://github.com/bounswe/bounswe2025group5/issues/262)
* Implemented profile page showing biography, username and user photo. [issue](https://github.com/bounswe/bounswe2025group5/issues/192)
* Added edit profile logic to profile page. [issue1](https://github.com/bounswe/bounswe2025group5/issues/192) , [issue2](https://github.com/bounswe/bounswe2025group5/issues/209)
Added saved posts and posts by user to profile page. Implemented a button to switch between them. [issue](https://github.com/bounswe/bounswe2025group5/issues/263)
* Reimplemented the goals page. Since the initial implementation of goals page was not fit to our design parameters and didnt include some features (adding log, showing progress bar, showing duration and amount) I reimplemented it from scratch. [issue](https://github.com/bounswe/bounswe2025group5/issues/296)
* Implemented goalcard. [issue](https://github.com/bounswe/bounswe2025group5/issues/296)
* Implemented the navigation bar. Added logout button as a side component which is also implemented by me. [issue1](https://github.com/bounswe/bounswe2025group5/issues/145) , [issue2](https://github.com/bounswe/bounswe2025group5/issues/150)
* Solved issue of navbar scrolling and background image zooming. [issue](https://github.com/bounswe/bounswe2025group5/issues/249)
* Edited login page according to our new approach with bootstrap, created a new css field for it. [issue](https://github.com/bounswe/bounswe2025group5/issues/254?issue=bounswe%7Cbounswe2025group5%7C260)
* Finalized registration page with some new functionalities. [issue](https://github.com/bounswe/bounswe2025group5/issues/254?issue=bounswe%7Cbounswe2025group5%7C261)
* Edited registration page with our new approach with bootstrap. [issue](https://github.com/bounswe/bounswe2025group5/issues/254?issue=bounswe%7Cbounswe2025group5%7C261)
* Edited challenges page with our new approach with bootstrap, created a new css field for it.
* Implemented challenge card according to new bootstrap approach and added edit and leaderboard buttons to it.
* Implemented leaderboard modal.
* Reviewed all the pages and solved bugs that are generated because of bootstrap import. [issue](https://github.com/bounswe/bounswe2025group5/issues/254)

#### Project Management & Documentation  
* Managed the meetings of frontend
* Arrenged the division of labor for frontend throughout the implementation
* Wrote the create ui/ux documentation slides
* Guided mobile team in the beginning of their implementation for 2 weeks showed them some basic implementations and how react native works. Implemented a basic login logic.




### Pull Requests 

- [PR1](https://github.com/bounswe/bounswe2025group5/pull/137) : I created an endpoint for backend to give the total users registered to system currently.
- [PR2](https://github.com/bounswe/bounswe2025group5/pull/199) : The initial implementation of most of the pages for frontend. I implemented Logout, homepage, mainpage, profile page, navbar, goalcard in this pr. But the main work for me was to fix the bugs in all of the frontend and lead the implementation for frontend team. 
- [PR3](https://github.com/bounswe/bounswe2025group5/pull/206) : I arranged the frontend requests according to deployed url
- [PR4](https://github.com/bounswe/bounswe2025group5/pull/265) : After using bootstrap for both implementation and design, all the pages except waste goal page are changed. Added new functionalities of milestone 3.
- [PR5](https://github.com/bounswe/bounswe2025group5/pull/282) : Added final implementations for frontend. I reviewed all the pages again, fixed bugs, added waste goal page and components, added external api handling to both frontend and backend, added progress bar and goaldcard edit functionality
- [PR6](https://github.com/bounswe/bounswe2025group5/pull/297) : Added saved posts in profile page. Fixed bugs


### External API 
* Researched suitable external APIs and selected the total forest area api for world. The reason for that was it was closely related to wasting and I wanted to show that in homepage how much forest we lost in a year with api call.
* Implemented a new backend route `/forestReduction` by adding three Java files:  
  - `HomePageController.java` edited this file to include endpoint  
  - `ForestStatsService.java` to call the forest area api and calculate the forest reduced in a year  
  - `ForestResponse.java` to model the returned JSON  
* On the frontend side, extended `HomePage` so that immediately after fetching `usersCount` it calls `/api/number/{usersCount}` and saves the returned forest area number.  
* Added a carousel to show forest area reduced in 2022(latest year api returns)  
* All changes committed in [PR Commits](https://github.com/bounswe/bounswe2025group5/pull/282/commits)

## 3.4 [ABDÜLKERİM KASAR](https://github.com/bounswe/bounswe2025group5/wiki/Abd%C3%BClkerim-Kasar) 

### Member  
Abdülkerim Kasar, Group 5, Mobile (React Native/Expo).

### Responsibilities  
Group Communicator, Mobile Developer, Mobile Communicator, Documenter.

### Main Contributions  

#### Mobile Development  

* Set up the mobile workspace, emulator configuration and a dedicated development branch: [#116](https://github.com/bounswe/bounswe2025group5/issues/116) & [#218](https://github.com/bounswe/bounswe2025group5/issues/218).  
* Implemented the authentication flow (basic login & register) and refactored it after Mobile Meeting 3: [#115](https://github.com/bounswe/bounswe2025group5/issues/115), [#125](https://github.com/bounswe/bounswe2025group5/issues/125).  
* Delivered a dynamic Home page featuring live user count and trending posts — merged in [PR #190](https://github.com/bounswe/bounswe2025group5/pull/190) (issue [#174](https://github.com/bounswe/bounswe2025group5/issues/174)).  
* Implemented semantic search with deep-link navigation, merged in [PR #190](https://github.com/bounswe/bounswe2025group5/pull/190) (issue [#175](https://github.com/bounswe/bounswe2025group5/issues/175)).  
* Built the end-to-end Waste Goal/Waste Log page with progress visualisation, emulator-safe layout and continuous UI upgrades: [#220](https://github.com/bounswe/bounswe2025group5/issues/220), [#242](https://github.com/bounswe/bounswe2025group5/issues/242).  
* Added post management tools: edit & delete posts ([#225](https://github.com/bounswe/bounswe2025group5/issues/225)), image upload in post composer ([#227](https://github.com/bounswe/bounswe2025group5/issues/227)) and profile-photo upload/view ([#243](https://github.com/bounswe/bounswe2025group5/issues/243)).  
* Integrated the saved-posts API endpoint on backend side: [#173](https://github.com/bounswe/bounswe2025group5/issues/173).  
* Fixed critical runtime issues: CORS policy during local testing [#171](https://github.com/bounswe/bounswe2025group5/issues/171) and non-scrollable comments list [#252](https://github.com/bounswe/bounswe2025group5/issues/252)).  
* Integrated a global environmental-data API from backend to mobile dashboard widget: [#257](https://github.com/bounswe/bounswe2025group5/issues/257).  
* Added unit tests for HomeScreen.test.tsx and PostItem.test.tsx using Jest & Testing-Library: [#217](https://github.com/bounswe/bounswe2025group5/issues/217).  
* Contributed to backend endpoints (saved posts, external API wrapper) and ensured Expo-web compatibility for new routes.  


#### Project Management & Documentation  
* Authored the initial communication plan and personal wiki template: [#7](https://github.com/bounswe/bounswe2025group5/issues/7) & [#8](https://github.com/bounswe/bounswe2025group5/issues/8).  
* Published and moderated meeting notes for 14+ sessions (e.g., [#26](https://github.com/bounswe/bounswe2025group5/issues/26), [#91](https://github.com/bounswe/bounswe2025group5/issues/91), [#216](https://github.com/bounswe/bounswe2025group5/issues/216)).  
* Re-organised the wiki sidebar, refreshed the home page and opened dedicated mobile-documentation sections: [#110](https://github.com/bounswe/bounswe2025group5/issues/110), [#129](https://github.com/bounswe/bounswe2025group5/issues/129), [#130](https://github.com/bounswe/bounswe2025group5/issues/130)).  
* Drafted and iterated on UML artefacts – use-case, class and sequence diagrams: [#56](https://github.com/bounswe/bounswe2025group5/issues/56), [#67](https://github.com/bounswe/bounswe2025group5/issues/67), [#81](https://github.com/bounswe/bounswe2025group5/issues/81)).  
* Expanded and reviewed requirements, glossary and user scenarios: [#40](https://github.com/bounswe/bounswe2025group5/issues/40), [#51](https://github.com/bounswe/bounswe2025group5/issues/51), [#61](https://github.com/bounswe/bounswe2025group5/issues/61)).  
* Compiled and uploaded the Milestone 2&3 report and artefacts: [#159](https://github.com/bounswe/bounswe2025group5/issues/159) [#306](https://github.com/bounswe/bounswe2025group5/issues/306)).  
---

### Code-Related Significant Issues  
- [#115](https://github.com/bounswe/bounswe2025group5/issues/115) Basic login & register  
- [#125](https://github.com/bounswe/bounswe2025group5/issues/125) Mobile refactor after Meeting 3  
- [#171](https://github.com/bounswe/bounswe2025group5/issues/171) CORS policy fix  
- [#174](https://github.com/bounswe/bounswe2025group5/issues/174) Dynamic Home page (PR [#190](https://github.com/bounswe/bounswe2025group5/pull/190))  
- [#175](https://github.com/bounswe/bounswe2025group5/issues/175) Semantic search (PR [#190](https://github.com/bounswe/bounswe2025group5/pull/190))  
- [#173](https://github.com/bounswe/bounswe2025group5/issues/173) Saved-posts endpoint integration  
- [#220](https://github.com/bounswe/bounswe2025group5/issues/220) Waste Goal / Waste Log feature  
- [#225](https://github.com/bounswe/bounswe2025group5/issues/225) Edit & delete posts  
- [#227](https://github.com/bounswe/bounswe2025group5/issues/227) Image upload in posts  
- [#243](https://github.com/bounswe/bounswe2025group5/issues/243) Profile-photo upload/view  
- [#257](https://github.com/bounswe/bounswe2025group5/issues/257) External API integration  

### Management-Related Significant Issues  
- [#7](https://github.com/bounswe/bounswe2025group5/issues/7) Communication plan  
- [#8](https://github.com/bounswe/bounswe2025group5/issues/8) Personal wiki template  
- [#110](https://github.com/bounswe/bounswe2025group5/issues/110) Wiki sidebar redesign  
- [#129](https://github.com/bounswe/bounswe2025group5/issues/129) Mobile documentation hub  
- [#158](https://github.com/bounswe/bounswe2025group5/issues/158) & [#159](https://github.com/bounswe/bounswe2025group5/issues/159) Milestone 2 report & uploads  
- Meeting-note logs (e.g., [#26](https://github.com/bounswe/bounswe2025group5/issues/26), [#131](https://github.com/bounswe/bounswe2025group5/issues/131), [#180](https://github.com/bounswe/bounswe2025group5/issues/180), [#228](https://github.com/bounswe/bounswe2025group5/issues/228))  

### Pull Requests 
 
#### Created by Me
- [PR #190](https://github.com/bounswe/bounswe2025group5/pull/190) Dynamic Home page, live metrics & semantic search  
- [PR #189](https://github.com/bounswe/bounswe2025group5/pull/189) Backend Side getSavedPosts API implementation  
- [PR #224](https://github.com/bounswe/bounswe2025group5/pull/224) Functionally complete Waste Log/Goal page with proper input validation, edit/delete post page, Android UI improvements, unit test, view posts with images
- [PR #248](https://github.com/bounswe/bounswe2025group5/pull/248) Photo upload option on edit/create post, graphical improvements on Waste Log/Goals page, add/edit profile photo, scrollable comments, proper API handling of manage posts page, more UI adjustments
- [PR #258](https://github.com/bounswe/bounswe2025group5/pull/258) External API (Number trivia), comment bugfix, more unit tests
 - [PR #285](https://github.com/bounswe/bounswe2025group5/pull/285) margin fix
 - [PR #286](https://github.com/bounswe/bounswe2025group5/pull/286) All mobile implementations (mobile-dev) 
 - [PR #301](https://github.com/bounswe/bounswe2025group5/pull/301) configuration files of deployed APK 

#### Reviewed / Merged by Me
- [PR #191](https://github.com/bounswe/bounswe2025group5/pull/191) Implement challenges and leaderboard tab. 
- [PR #198](https://github.com/bounswe/bounswe2025group5/pull/198) Comment feature (not merged)
- [PR #200](https://github.com/bounswe/bounswe2025group5/pull/200) Like/save posts (not merged)
- [PR #229](https://github.com/bounswe/bounswe2025group5/pull/229) Like and comment post.  
- [PR #246](https://github.com/bounswe/bounswe2025group5/pull/246) Save post/saved posts page. 
- [PR #251](https://github.com/bounswe/bounswe2025group5/pull/251) Scroll down in mobile posts page bug resolved. 
- [PR #269](https://github.com/bounswe/bounswe2025group5/pull/269) External API, unit tests.

### Unit Tests  
Unit tests for HomeScreen.test.tsx and PostItem.test.tsx are in `mobile/__tests__/` and were merged via issue [#217](https://github.com/bounswe/bounswe2025group5/issues/217).

### External API 
* Researched suitable external APIs and selected the public Numbers API for its simplicity and fit with our existing `totalUserCount` variable.  
* Implemented a new backend route `/api/number/{n}` by adding three Java files:  
  - `NumberController.java` to expose the endpoint  
  - `NumberService.java` to call the Numbers API and handle fallbacks  
  - `NumberTriviaResponse.java` to model the returned JSON  
* On the mobile side, extended `HomeScreen` so that immediately after fetching `usersCount` it calls `/api/number/{usersCount}` and saves the returned trivia text.  
* Updated the UI to render the trivia fact below the trending posts (see screenshot in commit).  
* All changes committed in [25c6333 on mobile-kerim branch](https://github.com/bounswe/bounswe2025group5/commit/25c6333) and documented in [issue #257](https://github.com/bounswe/bounswe2025group5/issues/257): backend service, controller, response model and mobile integration complete.  

This page is just a summary and extraction of the main parts of my contribution. For a detailed log of weekly contributions and time spent, please see [here.](https://github.com/bounswe/bounswe2025group5/wiki/Abd%C3%BClkerim-Kasar)



## 3.5 [Cengiz Bilal Sarı](https://github.com/bounswe/bounswe2025group5/wiki/Cengiz-Bilal-Sar%C4%B1) 

### Member  
Cengiz Bilal Sarı, Group 5, Backend Team

### Responsibilities  
Backend Lead, Devops Engineer, DB Manager, Documenter.
### Main Contributions  
**For a detailed log of weekly contributions and time spent, please see [here](https://github.com/bounswe/bounswe2025group5/wiki/Cengiz-Bilal-Sar%C4%B1#cmpe352-contributions)**

#### Backend Development
- Designed and implemented core authentication endpoints (login/register) with secure credential handling [here](https://github.com/bounswe/bounswe2025group5/pull/98)
- Designed and implemented profile feature of the users [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/ProfileController.java)
[here-service](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/ProfileService.java)
- Designed and implemented post feature (like-comment-save-create) of the application [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/PostController.java) [here-service](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/PostService.java)

- Designed and implemented forum-semantic search feature of the application [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/SearchController.java) [here-service-1](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/ForumSearchService.java) [here-service-2](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/WikidataLookUpService.java)
- Designed and implemented challenge-leaderboard feature of the application [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/ChallengeController.java) [here-service](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/ChallengeService.java)
- Designed and implemented waste goal  feature of the application [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/WasteGoalController.java) [here-service](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/WasteGoalService.java)
- Designed and implemented waste log feature of the application [here-controller](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/controller/WasteLogController.java) [here-service](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/main/java/com/example/CMPE352/service/WasteLogService.java)

#### Deployment & Infrastructure
- Researched and deployed backend on DigitalOcean with Docker containers [here](https://github.com/bounswe/bounswe2025group5/issues/165)
- Configured Google Cloud SQL for managed MySQL database instance and connections (ip: 34.58.140.184)
- Arranged docker container system and docker compose file for it  [here](https://github.com/bounswe/bounswe2025group5/blob/main/docker-compose.yml)
- MySQL database schema design and initialization scripts, including triggers for waste log, waste goal, profile etc. [here](https://github.com/bounswe/bounswe2025group5/blob/main/database/init.sql)

#### Code Review & Quality Assurance
- Reviewed 20+ PRs  [here](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-3-Report#reviewed-modifiedmerged-by-me)
- Authored unit tests for auth services, validating edge cases like duplicate registration [here](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java)

#### Documentation & Leadership
- Created comprehensive backend documentation covering API contracts, setup, and Wikidata integration [here](https://github.com/bounswe/bounswe2025group5/wiki/Backend-Documentation)
- Moderated 4+ backend team meetings and maintained decision logs  [here](https://github.com/bounswe/bounswe2025group5/wiki#-team-meeting-notes)
- Writing API documentation for the deliverable [here](https://github.com/bounswe/bounswe2025group5/wiki/API-Endpoints-Documentation)
- Writing Dockerization documentation for the deliverable [here](https://github.com/bounswe/bounswe2025group5/wiki/Docker-Documentation)
#### Issues

##### Code-Related Significant Issues  
| Issue Explanation| Issue Link|
|-------------|---------------|
| login and register functionality  |[#99](https://github.com/bounswe/bounswe2025group5/issues/99)  |
|Review and  corrections of codes written by other individuals, review and correction of database |[#112](https://github.com/bounswe/bounswe2025group5/issues/112)  |
|Review of the backend codes written by the others and correct the code, make neccessary modifications and additions |[#153](https://github.com/bounswe/bounswe2025group5/issues/153)  |
|Review of the backend codes written by the others and correct the code, make neccessary modifications and additions |[#153](https://github.com/bounswe/bounswe2025group5/issues/153) |
|bug fix for photo url  |[#136](https://github.com/bounswe/bounswe2025group5/issues/136)  |
| most liked posts and total amount of logs endpoint for home page  |[#154](https://github.com/bounswe/bounswe2025group5/issues/154)  |
|  Create generic structure of the wikidata external API calls   |[#161](https://github.com/bounswe/bounswe2025group5/issues/161)  |
|  Create challenge related endpoints  |[#177](https://github.com/bounswe/bounswe2025group5/issues/177)  |
|  Create leaderboard related endpoints- triggers update for it|[#179](https://github.com/bounswe/bounswe2025group5/issues/179)  |
|   Addition of saved liked info to the post endpoints |[#183](https://github.com/bounswe/bounswe2025group5/issues/183)  |
|   bug fix - modify get post endpoints for unregistered users |[#185](https://github.com/bounswe/bounswe2025group5/issues/185)  |
| Review of the get saved posts- resolve conflict and modify the code for requirements |[#173](https://github.com/bounswe/bounswe2025group5/issues/173)  |
|change the response of waste goal for progress of the user|[#214](https://github.com/bounswe/bounswe2025group5/issues/214)  |
|research and find a way for the saving photos for profile and posts|[#221](https://github.com/bounswe/bounswe2025group5/issues/221)  |
|implementation of saving photos for profile and post to the storage |[#222](https://github.com/bounswe/bounswe2025group5/issues/222)  |
### Deployment Related Significant Issues  
| Issue Explanation| Issue Link|
|-------------|---------------|
| Back-end initial setup for the individuals/ explanation of the system/ Deployment System Search And Setups  |[#92](https://github.com/bounswe/bounswe2025group5/issues/92) |
|Research of deployment systems-Setup of environment, creation of connections to individuals|[#124](https://github.com/bounswe/bounswe2025group5/issues/124)|
|Creation of the deployment environment and deployment of the backend with docker container |[#165](https://github.com/bounswe/bounswe2025group5/issues/165)|

### Database Related Significant Issues  
| Issue Explanation| Issue Link|
|-------------|---------------|
|write user related sql queries    |[#93](https://github.com/bounswe/bounswe2025group5/issues/93) |
|create profile trigger after register for each user     |[#203](https://github.com/bounswe/bounswe2025group5/issues/203) |

## Documentation Related Significant Issues
| Issue Explanation| Issue Link/Documentation Link|
|-------------|---------------|
|Back-end Information Documentation |[#97](https://github.com/bounswe/bounswe2025group5/issues/97) |
|Back-end Information Documentation New Additions|[#123](https://github.com/bounswe/bounswe2025group5/issues/123) |
| Meeting Notes of Backend Meeting 3 |[#122](https://github.com/bounswe/bounswe2025group5/issues/122) |
| keep track of backend meeting notes |[#156](https://github.com/bounswe/bounswe2025group5/issues/156) |
| Back-end Information Documentation   for wikidata |[#162](https://github.com/bounswe/bounswe2025group5/issues/162) |
|Back-end Information Documentation for deployment system |[#166](https://github.com/bounswe/bounswe2025group5/issues/166) |

### Pull Requests 
#### Created by Me
| PR Explanation|PR Link|
|-------------|---------------|
|Login And Register endpoint |[#98](https://github.com/bounswe/bounswe2025group5/pull/98) |
|Initial Setup|[#106](https://github.com/bounswe/bounswe2025group5/pull/106) |
|Database Creation|[#113](https://github.com/bounswe/bounswe2025group5/pull/113)|
|bug-fix , sending photo url in get Posts too |[#135](https://github.com/bounswe/bounswe2025group5/pull/135) |
|Endpoints for home page  |[#155](https://github.com/bounswe/bounswe2025group5/pull/155) |
|Wikidata api integration- generic usage |[#160](https://github.com/bounswe/bounswe2025group5/pull/160) |
|just arrange of exceptions |[#163](https://github.com/bounswe/bounswe2025group5/pull/163) |
|deployment of backend, dockerfile and docker compose file  |[#164](https://github.com/bounswe/bounswe2025group5/pull/164) |
|Challenge leaderboard essential parts  |[#176](https://github.com/bounswe/bounswe2025group5/pull/176) |
|Leaderboard part of challenge- triggers and endpoint |[#178](https://github.com/bounswe/bounswe2025group5/pull/178) |
|Get posts response change |[#182](https://github.com/bounswe/bounswe2025group5/pull/182)|
|make username optional, and modify the methods according to that |[#184](https://github.com/bounswe/bounswe2025group5/pull/184) |
|just return the user id in login response |[#201](https://github.com/bounswe/bounswe2025group5/pull/201) |
|there is a little issue about saving profile- it is solved |[#202](https://github.com/bounswe/bounswe2025group5/pull/202) |
|change the response of waste goal for progress of the user|[#213](https://github.com/bounswe/bounswe2025group5/pull/213) |
|upload of photos for profile and post |[#223](https://github.com/bounswe/bounswe2025group5/pull/223) |
|get Posts for user endpoint and its method in service|[#236](https://github.com/bounswe/bounswe2025group5/pull/236) |
|change user id to username for request and response|[#237](https://github.com/bounswe/bounswe2025group5/pull/237) |
|send photo url too in the response for the get saved posts, change the request to send username|[#241](https://github.com/bounswe/bounswe2025group5/pull/241) |
|comment count and creator username for saved posts|[#267](https://github.com/bounswe/bounswe2025group5/pull/267) |
|badge part|[#278](https://github.com/bounswe/bounswe2025group5/pull/278) |
|fix for editing goal or progress|[#291](https://github.com/bounswe/bounswe2025group5/pull/291) |



#### Reviewed-Modified/Merged By Me
| PR Explanation|PR Link|
|-------------|---------------|
|challenge, leaderboard, report, user-challenge entities|[#95](https://github.com/bounswe/bounswe2025group5/pull/95) |
|waste goal and waste log endpoints implementation|[#108](https://github.com/bounswe/bounswe2025group5/pull/108) |
|the response for forum page is added |[#111](https://github.com/bounswe/bounswe2025group5/pull/111) |
|Add user count endpoint - backend changes only |[#137](https://github.com/bounswe/bounswe2025group5/pull/137) |
|Like for posts and comment endpoints are added  |[#152](https://github.com/bounswe/bounswe2025group5/pull/152) |
|Save Post related endpoints and the database query |[#170](https://github.com/bounswe/bounswe2025group5/pull/170) |
|endpoint implementation for retrieving challenges  |[#187](https://github.com/bounswe/bounswe2025group5/pull/187) |
|getSavedPosts endpoint implementation |[#189](https://github.com/bounswe/bounswe2025group5/pull/189) |
|Main frontend |[#199](https://github.com/bounswe/bounswe2025group5/pull/199) |
|created get-motivated-endpoint  |[#240](https://github.com/bounswe/bounswe2025group5/pull/240) |
|external number trivia api, comment bugfix, unit tests|[#258](https://github.com/bounswe/bounswe2025group5/pull/258) |
|new design, latest frontend implementations|[#265](https://github.com/bounswe/bounswe2025group5/pull/265) |
|external air quality api, unit tests |[#269](https://github.com/bounswe/bounswe2025group5/pull/269) |
|created the unit tests for waste goal service and waste log service|[#273](https://github.com/bounswe/bounswe2025group5/pull/273) |
|main frontend |[#282](https://github.com/bounswe/bounswe2025group5/pull/282) |
|All mobile implementations (mobile-dev)  |[#286](https://github.com/bounswe/bounswe2025group5/pull/286) |
|main frontend|[#297](https://github.com/bounswe/bounswe2025group5/pull/297) |
|mobile dev |[#298](https://github.com/bounswe/bounswe2025group5/pull/298) |
|main frontend bug fixes|[#300](https://github.com/bounswe/bounswe2025group5/pull/300) |
|configuration files of deployed APK |[#301](https://github.com/bounswe/bounswe2025group5/pull/301) |
|fix load more in feed |[#303](https://github.com/bounswe/bounswe2025group5/pull/303) |


### Unit Tests  
| Unit Test Explanation|Unit Test Link|
|-------------|---------------|
| registerSuccessfulRegistrationReturnsResponse|[Auth-Tests-1](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java) |
| register_EmailAlreadyExists_ThrowsException|[Auth-Tests-2](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java) |
| register_UsernameAlreadyExists_ThrowsException|[Auth-Tests-3](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java) |
| login_Successful_ReturnsLoginResponse|[Auth-Tests-4](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java)|
| login_UserNotFound_ThrowsException|[Auth-Tests-5](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java) |
| login_InvalidPassword_ThrowsException|[Auth-Tests-6](https://github.com/bounswe/bounswe2025group5/blob/main/backend/src/test/java/com/example/CMPE352/service/AuthServiceTest.java) |

### External API 
Researched and implemented integration with Wikidata's public APIs to enable entity lookup and SPARQL query capabilities.
#### Implemented two main endpoints:
1. **Wikidata Entity Search API**
   - Endpoint: `https://www.wikidata.org/w/api.php`
   - Purpose: Find top matching Wikidata entity for a given search term
   - Parameters:
     - `action=wbsearchentities`
     - Supports language-specific searches
     - Returns first matching result with valid Q-ID
   - Timeout: 10 seconds
   - Error Handling: Custom WebClientResponseException with detailed error info

2. **Wikidata SPARQL Query API**  
   - Endpoint: `https://query.wikidata.org/sparql`
   - Purpose: Execute complex SPARQL queries against Wikidata knowledge base
   - Parameters:
     - Accepts raw SPARQL query strings
     - Returns JSON formatted results
   - Timeout: 10 seconds (for complex queries)
   - Error Handling: Detailed error response including headers and body

3. **Implementation Details**  
- Created `WikidataLookUpService` service class with two key methods:
  - `findTopEntity()` for entity search
  - `executeSparqlQuery()` for SPARQL execution
- Uses reactive WebClient for non-blocking HTTP calls
- Strict input validation (Q-ID format matching)
- Comprehensive error handling for API failures

4. **Response Models**  
- `WikidataSearchResponse`: Models search API JSON response
- `WikidataSearchResult`: Represents individual search results
- `SparqlResponse`: Models SPARQL query results

The implementation provides integration with Wikidata's knowledge graph while handling edge cases and timeouts appropriately.

## 3.6 [Osman Yusuf Tosun](https://github.com/bounswe/bounswe2025group5/wiki/Osman-Yusuf-Tosun)  

### Member  
Osman Yusuf Tosun, Group 5, Backend Team  

### Responsibilities  
Backend Developer, SQL Query Developer, API Endpoint Creator.  

### Main Contributions  
**For a detailed log of weekly contributions and time spent, please see [here](https://github.com/bounswe/bounswe2025group5/wiki/Osman-Yusuf-Tosun)**  

#### Issues  

##### Code-Related Significant Issues  
| Issue Explanation                         | Issue Link                          |
|-------------------------------------------|------------------------------------|
| Filling the roadmap of the project        | [#294](https://github.com/bounswe/bounswe2025group5/issues/294)   |
| Fill the data tables                      | [#288](https://github.com/bounswe/bounswe2025group5/issues/288)   |
| Create the endpoints for the like and comment features | [#128](https://github.com/bounswe/bounswe2025group5/issues/128) |
| Create post-related SQL queries           | [#96](https://github.com/bounswe/bounswe2025group5/issues/96)    |

---

### Pull Requests  
#### Created by Me  
| PR Explanation                                      | PR Link                             |
|-----------------------------------------------------|------------------------------------|
| Like for posts and comment endpoints are added      | [#152](https://github.com/bounswe/bounswe2025group5/pull/152)   |
| The response for the forum page is added            | [#111](https://github.com/bounswe/bounswe2025group5/pull/111)   |

---

## 3.7 [Ahmet Mert Balcı](https://github.com/bounswe/bounswe2025group5/wiki/Ahmet-Mert-Balcı)

### Member  
Ahmet Mert Balcı, Group 5, Backend Team (Spring Boot, MySQL)

### Responsibilities  
Backend Developer, PR Reviewer & Tester

### Main Contributions  

#### Backend Development  
* Implemented the complete service, controller, repository, and request/response layers for **Waste Goal** and **Waste Log** features in the Spring Boot backend.  
* Designed and maintained **MySQL database tables**, including writing **SQL triggers** for automated progress tracking and leaderboard updates.  
* Authored **unit tests** for `WasteLogService` and `WasteGoalService`, ensuring functionality and correctness.  
* Generated realistic **fake data** for project presentation:  
  - 200+ users  
  - 50+ forum posts  
  - 300+ waste goals  
  - 600+ waste logs and challenges  
* Conducted research on relevant **external APIs** and shared results with the team. Prepared sample endpoints and example request/response pairs in Postman to guide integration.

#### Documentation & Research Related Issues  
- [#55](https://github.com/bounswe/bounswe2025group5/issues/55): Created initial **Use Case Diagram drafts**, which were later finalized with team feedback.  
- [#66](https://github.com/bounswe/bounswe2025group5/issues/66): Authored a **user scenario** describing typical app interaction.  
- [#83](https://github.com/bounswe/bounswe2025group5/issues/83): Added **Sequence Diagrams** to visualize backend logic.  
- [#89](https://github.com/bounswe/bounswe2025group5/issues/89): Updated and finalized **Class Diagram** after team meeting #10 based on collective feedback.  
- [#215](https://github.com/bounswe/bounswe2025group5/issues/215): Conducted research and curated a list of **suitable external APIs** for project features like motivation, sustainability, and product recommendations.
- [#253](https://github.com/bounswe/bounswe2025group5/issues/253): Prepared the 3rd Milestone Report with the other team members. Assisted in creating Executive Summary, and general structure of the document. 

### Code-Related Issues  
- [#107](https://github.com/bounswe/bounswe2025group5/issues/107): Core implementation for Waste Goal and Waste Log services, repositories, controllers, and DTOs.  
- [#167](https://github.com/bounswe/bounswe2025group5/issues/167): Created and updated **SQL triggers**, modified schema to improve performance and enforce logic.  
- [#271](https://github.com/bounswe/bounswe2025group5/issues/271): Developed and committed **unit tests** for Waste Goal and Waste Log service layers.

### Pull Requests  

#### Created by Me  
- [PR #108](https://github.com/bounswe/bounswe2025group5/pull/108): Implemented all request/response models, repositories, services, and controllers for Waste Goal and Waste Log features. Also made a minor update to `User.java`.  
- [PR #240](https://github.com/bounswe/bounswe2025group5/pull/240): Created a `MotivationService` and `HomePageController` to fetch and return **motivational quotes** using the ZenQuotes API.  
- [PR #273](https://github.com/bounswe/bounswe2025group5/pull/273): Added **unit tests** for Waste Goal and Waste Log services, ensuring correctness of business logic.

#### Reviewed / Merged by Me  
Actively reviewed and tested backend-related pull requests from other team members:

- [PR #178](https://github.com/bounswe/bounswe2025group5/pull/178): Leaderboard endpoint and related triggers  
- [PR #182](https://github.com/bounswe/bounswe2025group5/pull/182): Changed response structure of Get Posts endpoint  
- [PR #184](https://github.com/bounswe/bounswe2025group5/pull/184): Made `username` optional in Get Posts request  
- [PR #201](https://github.com/bounswe/bounswe2025group5/pull/201): Added `user_id` to login response  
- [PR #202](https://github.com/bounswe/bounswe2025group5/pull/202): Fixed profile saving issues (biography & profile picture URL)  
- [PR #213](https://github.com/bounswe/bounswe2025group5/pull/213): Added `progress` attribute to Waste Goal response  
- [PR #223](https://github.com/bounswe/bounswe2025group5/pull/223): Implemented post and profile photo uploads  
- [PR #236](https://github.com/bounswe/bounswe2025group5/pull/236): Added post editing and deletion features  
- [PR #237](https://github.com/bounswe/bounswe2025group5/pull/237): Refactored request/response to use `username` instead of `user_id`  
- [PR #267](https://github.com/bounswe/bounswe2025group5/pull/267): Added comment count and author name to posts  
- [PR #278](https://github.com/bounswe/bounswe2025group5/pull/278): Implemented **badge system** based on user milestones  
- [PR #289](https://github.com/bounswe/bounswe2025group5/pull/289): Reviewed and corrected teammate’s external API implementation before merging

### Unit Tests  
- Developed unit tests for `WasteGoalService` and `WasteLogService`, covering expected behaviors and edge cases.  
- Ensured test coverage for all business logic, including progress calculation and data validation.

### External API  
Implemented a `GET` endpoint for motivational quotes:

- **Route:** `/api/home/getMotivated`  
- **Response Structure:**  
```json
{
  "content": "Life is tough",
  "author": "mertblc"
}
```
The response is fetched from ZenQuotes API and passed through MotivationService before returning to the frontend.

## 3.8 [Serdar Bahar](https://github.com/bounswe/bounswe2025group5/wiki/Serdar-Bahar)

### Member  
Serdar Bahar, Group 5, Mobile (React Native/Expo).

### Responsibilities  
Mobile Developer

### Main Contributions 

Throughout this milestone, I focused on developing key features for the mobile application, integrating backend services, ensuring application stability, and contributing to project documentation and planning.
 
#### Feature Implementation  

I was heavily involved in the mobile application's development from its early stages. My work began with implementing **foundational features like user login and registration** ([Issue #115](https://github.com/bounswe/bounswe2025group5/issues/115)) and quickly moved to **integrating critical backend APIs** for authentication, profile management, and post interactions (Issues [#127](https://github.com/bounswe/bounswe2025group5/issues/127), [#133](https://github.com/bounswe/bounswe2025group5/issues/133)).

A significant part of my efforts was dedicated to building out core engagement features. This included:

-   **Developing the "Challenge" and "Leaderboard" systems**: I implemented the backend endpoint for retrieving challenges ([Issue #186](https://github.com/bounswe/bounswe2025group5/issues/186), [PR #187](https://github.com/bounswe/bounswe2025group5/pull/187)) and then built the corresponding frontend "Challenge" tab and "Leaderboard" display on mobile, enabling users to view, join, and track progress (Issues [#172](https://github.com/bounswe/bounswe2025group5/issues/172), [#181](https://github.com/bounswe/bounswe2025group5/issues/127), [PR #191](https://github.com/bounswe/bounswe2025group5/pull/191)).
    
-   **Implementing interactive forum functionalities**: I added the ability for users to like/unlike posts and manage their comments (add, view, edit, delete) within the mobile forum ([Issue #230](https://github.com/bounswe/bounswe2025group5/issues/230), [PR #229](https://github.com/bounswe/bounswe2025group5/pull/229)).
    
-   **Integrating an external Air Quality API**: I researched and integrated an external API to display air quality information on the mobile homepage, which involved backend setup and frontend display ([Issue #268](https://github.com/bounswe/bounswe2025group5/issues/268), [PR #269](https://github.com/bounswe/bounswe2025group5/pull/269)).
    
-   **Enhancing application quality**: I addressed UI bugs, such as the "My Posts" page scrolling issue ([Issue #244](https://github.com/bounswe/bounswe2025group5/issues/244), [PR #251](https://github.com/bounswe/bounswe2025group5/pull/251)), and implemented comprehensive unit tests for key screens like Login, Profile, and Challenges to ensure stability and prevent regressions ([Issue #250](https://github.com/bounswe/bounswe2025group5/issues/250), [PR #269](https://github.com/bounswe/bounswe2025group5/pull/269)).

#### Project Management & Documentation  

My contributions also extended to project planning and documentation:

-   I conducted **initial research into mobile development tools and emulators** (Issues [#114](https://github.com/bounswe/bounswe2025group5/issues/114), [#205](https://github.com/bounswe/bounswe2025group5/issues/205)), which helped guide our technical choices and setup. This included configuring the API base URL for seamless cross-platform emulator testing ([Issue #205](https://github.com/bounswe/bounswe2025group5/issues/205), [PR #229](https://github.com/bounswe/bounswe2025group5/pull/229)).
    
-   I actively participated in **code reviews**, providing feedback and merging pull requests from teammates to maintain code quality and facilitate progress
    
-   I contributed to the **preparation of the initial draft of the milestone report** ([Issue #253](https://github.com/bounswe/bounswe2025group5/issues/253)), ensuring my work and the team's progress were accurately documented.

---

### Code-Related Significant Issues  

-   **[#114](https://github.com/bounswe/bounswe2025group5/issues/114) learn about mobile development:** I researched mobile development tools, React Native, and Expo to inform our framework selection.
    
-   **[#115](https://github.com/bounswe/bounswe2025group5/issues/115) mobile/ implement basic login and register functionality:** I built the initial mock "Login," "Register," and "Feed" screens.
    
-   **[#127](https://github.com/bounswe/bounswe2025group5/issues/127) API integration of login, register and profile:** I integrated backend APIs for user authentication and profile management.
    
-   **[#133](https://github.com/bounswe/bounswe2025group5/issues/133) mobile/ view post API implementations:** I implemented API calls for viewing posts and other related functionalities.
    
-   **[#172](https://github.com/bounswe/bounswe2025group5/issues/172) implement leaderboard feature:** I developed the mobile leaderboard component, fetching and displaying live data.
    
-   **[#181](https://github.com/bounswe/bounswe2025group5/issues/181) implement challenge tab:** I implemented the "Challenge" tab, allowing users to interact with challenges.
    
-   **[#186](https://github.com/bounswe/bounswe2025group5/issues/186) implement backend endpoint for retrieving challenges:** I designed and implemented a backend endpoint for challenge data.
    
-   **[#230](https://github.com/bounswe/bounswe2025group5/issues/230) mobile/ liking and commenting posts in forum:** I implemented like/unlike and a full comment system for forum posts.
    
-   **[#244](https://github.com/bounswe/bounswe2025group5/issues/244) mobile/ "my posts" page scroll down bug:** I diagnosed and fixed a UI scrolling bug on the "My Posts" page.
    
-   **[#250](https://github.com/bounswe/bounswe2025group5/issues/250) mobile/ unit tests for login, feed and challenges screens:** I wrote comprehensive unit tests for Login, Profile, and Challenge screens.
    
-   **[#268](https://github.com/bounswe/bounswe2025group5/issues/268) implementing an external API:** I researched and integrated an external Air Quality API, including backend and frontend work.

### Documentation-Related Significant Issues  

-   **[#205](https://github.com/bounswe/bounswe2025group5/issues/205) mobile/ research on mobile emulators for presentation:** I researched mobile emulators and documented findings, including an API_BASE configuration update.
    
-   **[#253](https://github.com/bounswe/bounswe2025group5/issues/253) preparation of 3rd milestone report:** I contributed to preparing the final milestone report by detailing my individual contributions.

### Pull Requests 
 
#### Created by Me

-   **[PR #187](https://github.com/bounswe/bounswe2025group5/pull/187): endpoint implementation for retrieving challenges:** I implemented the backend GET /api/challenges endpoint (resolves #186).
    
-   **[PR #191](https://github.com/bounswe/bounswe2025group5/pull/191): mobile/ milestone 2 improvements regarding challenges and leaderboards:** I delivered frontend implementations for the Challenge tab and Leaderboard modal (resolves #172, #181).
    
-   **[PR #229](https://github.com/bounswe/bounswe2025group5/pull/229): Like and comment post functionality in forum:** I implemented like, comment, and edit/delete comment features for forum posts, and included an emulator API base fix (resolves #230, part of #205).
    
-   **[PR #251](https://github.com/bounswe/bounswe2025group5/pull/251): scroll down bug in "manage posts" page:** I fixed a scrolling bug on the "Manage Posts" page (resolves #244).
    
-   **[PR #269](https://github.com/bounswe/bounswe2025group5/pull/269): external air quality api, unit tests:** I integrated an external Air Quality API and implemented unit tests for several screens (resolves #250, #268).

#### Reviewed / Merged by Me

-   **[PR #190](https://github.com/bounswe/bounswe2025group5/pull/190): mobile/ milestone 2 improvements regarding semantic search implementation and homepage graphics:** I reviewed and merged enhancements for mobile home screen and semantic search.
    
-   **[PR #224](https://github.com/bounswe/bounswe2025group5/pull/224): waste goal/log implementations and general improvements on emulator side:** I reviewed and merged Waste Goal/Log features and Android emulator UI improvements.
    
-   **[PR #232](https://github.com/bounswe/bounswe2025group5/pull/232): mobile/ add user_id:** I reviewed and merged the integration of userId into the global AuthContext.
    
-   **[PR #234](https://github.com/bounswe/bounswe2025group5/pull/234): Mobile dev refresh fix:** I reviewed and merged a bug fix for userId persistence on page refresh.
    
-   **[PR #248](https://github.com/bounswe/bounswe2025group5/pull/248): Mobile-kerim final implementations:** I reviewed and merged a large set of UI/UX polishings and feature enhancements for the mobile app.
    
-   **[PR #258](https://github.com/bounswe/bounswe2025group5/pull/258): external number trivia api, comment bugfix, unit tests:** I reviewed frontend changes for an external Number Trivia API and a comment scrolling bugfix.
    
-   **[PR #289](https://github.com/bounswe/bounswe2025group5/pull/289): external api for weather:** I reviewed and merged the integration of an external weather API for the mobile homepage.

### Unit Tests  

-   I significantly contributed to test coverage by writing comprehensive unit tests for core mobile screens: **Login, Profile, and Challenges** ([Issue #250](https://github.com/bounswe/bounswe2025group5/issues/250)).
    
-   These tests, using Jest and @testing-library/react-native, cover rendering, interactions, API mocking, and edge cases, delivered in [PR #269](https://github.com/bounswe/bounswe2025group5/pull/269).

### External API 

-   I successfully researched, implemented, and integrated an **external Air Quality API** ([Issue #268](https://github.com/bounswe/bounswe2025group5/issues/268)).
    
-   This involved creating backend DTO, service, and controller classes for a new /api/home/air-quality endpoint and rendering the data in the mobile UI, delivered in [PR #269](https://github.com/bounswe/bounswe2025group5/pull/269).



## 3.9 [Yusuf Onur Öksüz](https://github.com/bounswe/bounswe2025group5/wiki/Yusuf-Onur-Öksüz)

### Member  
Yusuf Onur Öksüz, Group 5, Mobile Team (React Native/Expo, MySQL)

### Responsibilities  
Mobile Developer, Data Generator, Documenter.

### Main Contributions 
The outline of my work is: implementing needed features in our code, fixing minor bugs, adding new ui elements, rewising our mobile-dev code branch with the updates from the main branch to keep the current working branch new, finding bugs and reporting them to my team members, testing in different devices, preparing my team for the presentation, adding scenario tips, preparing the database for the presentation.

#### Project Design, Presentation, Management and Documentation
* Generated realistic **fake data** for project presentation:  
  - 50+ real users with real biographies and 20+ users with profile photos
  - 15+ forum realistic forum posts with relevant interactions
  - 150+ waste goals for the users I've created  
* Documented git commands in our wikipage
* Documented use case diagram, sewuence diagram and reviewed my team members work on these diagrams.
* Documented a meeting note for the weekly meeting. 
* Reviewed and updated our status in the requirements for milestone 3 report.
* Added mobile team's work flow and summary in the milestone report. 

 
#### Mobile Development
* Set up mobile workspace and necessary development branches.
* Implemented the following pages, their functionalities, and testings.
   - Saved Posts
   - Badges
   - Explore Page, Profile Page, Log in Page. 
      - These are team efforts not a personal products.
      - Implemented save, unsave, enhanced like, dislike features in these pages, implemented a pre-version of comments, implemented a pre-release version of wastelog and wastegoal pages.
   - Reviewed @serdarbahar and @kerimkasar 's works and gave feedback on how to change things in their respective commits and pull requests. These can be found in their contribution pages.

#### Feature Implementation  
* Added unit tests for SaveLikeToggle.test.tsx using Jest & Testing-Library 
* Contributed to backend endpoints for external APIs (link can be found below). Gave feedback on use of endpoints under the headline : Saved Posts.

---

### Significant issues through the semester
- [#16](https://github.com/bounswe/bounswe2025group5/issues/16) Creation of Templates
- [#49](https://github.com/bounswe/bounswe2025group5/issues/49) Use Case Diagrams
- [#76](https://github.com/bounswe/bounswe2025group5/issues/76) Class UML Diagrams
- [#16](https://github.com/bounswe/bounswe2025group5/issues/82) Sequence Diagrams
- [#231](https://github.com/bounswe/bounswe2025group5/issues/231) Mobile/Backend Variable passing
- [#233](https://github.com/bounswe/bounswe2025group5/issues/233) Save/ Unsave Post feature and relevant page updates.
- [#275](https://github.com/bounswe/bounswe2025group5/issues/275) External API
- [#276](https://github.com/bounswe/bounswe2025group5/issues/276) Unit Test


### Pull Requests 
 
#### Created by Me
- [PR #198](https://github.com/bounswe/bounswe2025group5/pull/198) Adding comment feature for the explore page.  
- [PR #232](https://github.com/bounswe/bounswe2025group5/pull/232) Implementing user_id variable usage for mobile.
- [PR #234](https://github.com/bounswe/bounswe2025group5/pull/234) Fixing a bug that happens when a page is refreshed.
- [PR #246](https://github.com/bounswe/bounswe2025group5/pull/246) Adding save/unsave posts feature to the explore page. Adding saved posts page to the profile. Adding save unsave, and relevant data for the posts to the saved posts page.
- [PR #277](https://github.com/bounswe/bounswe2025group5/pull/277) Adding unit test for the features like and save.
- [PR #284](https://github.com/bounswe/bounswe2025group5/pull/284) Adding badges page for the profile. 
- [PR #289](https://github.com/bounswe/bounswe2025group5/pull/289) Implementing external API from open-weather.
- [PR #299](https://github.com/bounswe/bounswe2025group5/pull/299) Fixed a bug happening with the server IP's
 

#### Reviewed / Merged by Me
- [PR #286](https://github.com/bounswe/bounswe2025group5/pull/286) mobile team's multiple commits, several feature implementations that are tested . 
- [PR #140](https://github.com/bounswe/bounswe2025group5/pull/140) First milestone total work merge.
- [PR #285](https://github.com/bounswe/bounswe2025group5/pull/285) UI/UX enhancements.

### Unit Tests  
Unit tests for SaveLikeToggle.test.tsx  in `mobile/__tests__/` and were merged.
The relevant PR is [here](https://github.com/bounswe/bounswe2025group5/pull/277) and the bug fix, feature change commits are done in the PR.

### External API 
* Researched suitable external APIs and selected the open-weather API for its simplicity and the new developer friendly implementation. 
* Implemented a new backend route `/api/getCurrentWeather` by adding three Java files:  
  - `CurrentWeatherController.java` to expose the endpoint  
  - `CurrentWeatherService.java` to call the open weather API and handle fallbacks  
  - `CurrentWeatherResponse.java` to model the returned JSON  
* Implemented a safe API key usage to prevent potential miisuse by external users.
* On the mobile side, extended `HomeScreen` so that immediately after fetching mounting/refreshing it calls `/api/getCurrentWeather` and returns the necessary fields such as humidity and current weather.  
* Updated the UI in HomeScreen to show an emoji of the current weather, simple and attractive. 
* Relevant PR's are below, they include all the commits or these changes:
    - [External API Implementation PR](https://github.com/bounswe/bounswe2025group5/pull/289)





## 4 Tools Used
- [Postman](https://www.postman.com/) : An API platform for building, testing, and documenting RESTful APIs. It allows developers to send HTTP requests, inspect responses, and automate API testing workflows.
- [Figma](https://www.figma.com/) : A collaborative web-based design tool used for UI/UX design. It enables teams to create wireframes, prototypes, and interface mockups in real time.
- [Docker](https://www.docker.com/) : A containerization platform that packages applications and their dependencies into lightweight containers, ensuring consistent behavior across different environments.
- [Google-Cloud-SQL](https://cloud.google.com/sql?hl=en) : A fully managed relational database service by Google Cloud that supports MySQL, PostgreSQL, and SQL Server. It simplifies database management tasks like backups, patching, and scaling.
- [DigitalOcean](https://www.digitalocean.com/?refcode=30c7a0ab06b6&gad_source=1&gad_campaignid=254319895&gbraid=0AAAAADsJEUFcnRIrAs-7mh3xqJje5ikf5&gclid=CjwKCAjw56DBBhAkEiwAaFsG-oe8Othc0FquR2vt40fYXi4Z8foJEEy9w9vAWbQHfes_7NRmR--FYxoCRIAQAvD_BwE) : A cloud infrastructure provider offering scalable virtual machines (droplets), managed databases, and other tools for deploying and managing applications.
- [Expo](https://docs.expo.dev/build/setup/) is a framework and platform for universal React applications. It helps you develop, build, and deploy React Native apps quickly, often without needing to touch native code.   
- [Android-Studio](https://developer.android.com/studio/run/emulator) is the official IDE for Android development, and it includes tools to test Android apps on virtual devices called emulators.

## 3.10 [Ahmet Ege Tanrıverdi](https://github.com/bounswe/bounswe2025group5/wiki/Ahmet-Ege-Tanr%C4%B1verdi)
| Task | Effort | Actual Time | Related Issue |
|------|--------|-------------|---------------|
| Created my personal page using the template. | Low | 30 minutes | [#12](https://github.com/bounswe/bounswe2025group5/issues/12) |
| Created the Research and Resources sections of the wiki page. | Medium | 50 minutes | [#13](https://github.com/bounswe/bounswe2025group5/issues/13) |
| Learning git and github, focusing on terminal commands that are going to be used frequently | Medium | 1 hour | [#22](https://github.com/bounswe/bounswe2025group5/issues/22) |
| Created a section for git-hub commands.| High | 2 hour | [#22](https://github.com/bounswe/bounswe2025group5/issues/22) |
| Research on our project topic, this was required for all of us to do so that we could come up with ideas.| Medium | 2 hours| No issue related to individual research |
| Add a draft for functional requirements | Medium | 1 hour |[#31](https://github.com/bounswe/bounswe2025group5/issues/31) |
| Update the functional requirements and update the glossary accordingly, after the group discussion. | Medium | 1 hour |[#40](https://github.com/bounswe/bounswe2025group5/issues/40) |
| Create Draft Use Case Diagram | Medium | 2 hours | [#50](https://github.com/bounswe/bounswe2025group5/issues/50) |
| Review all the requirements and update them according to the customer meeting.| Medium | 1 hour | [#47](https://github.com/bounswe/bounswe2025group5/issues/47) |
| Add a User Scenario | Medium | 1 hour | [#57](https://github.com/bounswe/bounswe2025group5/issues/57) |
| Update Historical Records & Templates | High | 1 hour | [#68](https://github.com/bounswe/bounswe2025group5/issues/68) |
| Add new Requirements about post interactions  | High | 30 minutes | [#69](https://github.com/bounswe/bounswe2025group5/issues/69) |
| Improve Class Diagram Draft | Medium | 1 hour| [#71](https://github.com/bounswe/bounswe2025group5/issues/71) |
| Add Sequence Diagram | High | 2 hours | [#85](https://github.com/bounswe/bounswe2025group5/issues/85) |
| Sequence Diagram Drafts Uploaded by the team members and give feedback. | High | 3 hours | Example reviews: [#84](https://github.com/bounswe/bounswe2025group5/issues/84) [#88](https://github.com/bounswe/bounswe2025group5/issues/86) [#83](https://github.com/bounswe/bounswe2025group5/issues/83)  |
| Learning about backend development and the tools we are going to use - had no prior experience with backend. | Very High | 3 hours | No related issue for individual research|
| Setting up tools like Postman, Intellij, MySQL Workbench, SpringBoot | Very High | 3 hours |[#92](https://github.com/bounswe/bounswe2025group5/issues/92) |
| Set a local database, ensure connection, check functionality.| Medium | 2 hours  | [#105](https://github.com/bounswe/bounswe2025group5/issues/105)|
| Implement the database tables and queries for challanges, leaderboards and reports| Very High | 5 hours  | [#PR](https://github.com/bounswe/bounswe2025group5/pull/95) [#105](https://github.com/bounswe/bounswe2025group5/issues/105)|
|  Implement view profile endpoint(controllers, requests, responses, service, exceptions)  |  Very High  | 4 hours | [#PR](https://github.com/bounswe/bounswe2025group5/pull/108) [#109](https://github.com/bounswe/bounswe2025group5/issues/109)|
|  Implement edit profile endpoint(controllers, requests, responses, service, exceptions)  |  Very High  | 3 hours |[#PR](https://github.com/bounswe/bounswe2025group5/pull/108) [#109](https://github.com/bounswe/bounswe2025group5/issues/109)|
|  **Code review:** Review the codes for login and register endpoints. Merge the pull request.  |  Medium  | 1 hour |[#PR](https://github.com/bounswe/bounswe2025group5/pull/98)|
|  Implement database tables and queries for saved posts |  Very High  | 2 hours |[#169](https://github.com/bounswe/bounswe2025group5/issues/169) [#PR](https://github.com/bounswe/bounswe2025group5/pull/170)|
|  Implement endpoints for saving, getting, unsaving posts endpoint(controllers, requests, responses, service, exceptions)  |  Very High  | 4 hours |[#169](https://github.com/bounswe/bounswe2025group5/issues/169) [#PR](https://github.com/bounswe/bounswe2025group5/pull/170)|
| Update and push the unit tests |  Medium | 1.5 Hours  |[#280](https://github.com/bounswe/bounswe2025group5/issues/280)|
| Add an external API |  High | 2 hours |[#PR](https://github.com/bounswe/bounswe2025group5/pull/287) [#279](https://github.com/bounswe/bounswe2025group5/issues/279)|
| Create mock users, challanges, leaderboards, wastes, waste goals for the application demo and presentation. | Medium | 3 hours |[#288](https://github.com/bounswe/bounswe2025group5/issues/288)|




##  5 Acknowledgments

We extend our sincere gratitude to:

*   Our course instructors for their invaluable guidance and support throughout this project.
*   [The Zero Waste community on Reddit](https://www.reddit.com/r/ZeroWaste/) for providing inspiration and practical insights that have informed our platform's design and features.
*   The open-source community for the robust tools and libraries that have been instrumental in the development of WasteLess.
*   Our dedicated development team members for their hard work and commitment to this milestone.

