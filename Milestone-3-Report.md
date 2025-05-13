# _DRAFT_

# Introduction

This is the milestone report for our group project, **bounswe2025group5**. We are a group of dedicated students, committed to building **WasteLess**, a comprehensive platform designed to empower users to track, manage, and reduce their environmental footprint through features like waste logging, community challenges, and a supportive forum.

Our team members that have contributed to the project:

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
        *   [A. Summary of Project Status](#a-summary-of-project-status)
        *   [B. Status of Deliverables](#b-status-of-deliverables)
    *   [1.3 Development Approach and Challenges](#13-development-approach-and-challenges)
    *   [1.4 Release Notes](#15-release-notes)
*   [2. Implementation Details](2#-implementation-details)
    *   [2.1 Status of Requirements](#21-status-of-requirements)
    *   [2.2 API Endpoints](#22-api-endpoints)
    *   [2.3 UI-UX](#23-ui-ux)
*   [3. Individual Contributions](#3-individual-contributions)
*   [4. Deliverables](#4-deliverables)

# 1. Executive Summary

## 1.1 Project Description

WasteLess is a comprehensive, gamified platform available on both web and mobile, designed to empower individuals and communities to actively track, manage, and reduce their environmental footprint. The core mission of WasteLess is to foster sustainable habits by providing users with intuitive tools to monitor their waste generation, engage in motivating challenges, and connect with a like-minded community.

Users begin their journey by registering an account, which unlocks a personalized experience including a profile page displaying waste reduction statistics, goals, and achievements. A key feature of WasteLess is its robust waste tracking system, allowing registered users to log their daily waste across predefined categories (e.g., plastic, organic, paper) using various units of measurement. This data is then visualized through insightful weekly and monthly reports, enabling users to monitor their progress and identify areas for improvement. Registered users can set personal waste reduction goals and strive to meet them, earning points and achievement badges for their efforts.

Beyond individual tracking, WasteLess cultivates a vibrant community through features like posts, where users can share tips, eco-friendly product recommendations, and sustainability stories. A significant aspect of the platform is its Community Sustainability Challenges, time-bound events where users compete to reduce waste, earn points, and climb leaderboards – including country-specific rankings to reflect varying waste management practices. Engagement is further incentivized through an eco-friendly rewards system, where accumulated points can be redeemed for tangible benefits.

For unregistered users, WasteLess offers read-only access to browse forum discussions and view community challenges, encouraging them to join the platform for full participation.

Overall, WasteLess aims to make waste reduction an engaging, measurable, and community-driven endeavor, providing users with the knowledge, motivation, and tools to make a tangible positive impact on the environment.

## 1.2 Project Status

### A. Summary of Project Status

During the current milestone period, development efforts on the WasteLess platform concentrated on the implementation and refinement of core functionalities, with a focus on enhancing user engagement and streamlining the overall user experience. Progress was made across user interaction features, backend infrastructure including Dockerization, and in achieving greater UI/UX consistency between the web and mobile applications. The primary objectives for this milestone have been addressed, resulting in an expanded set of operational features designed to improve platform utility.

Specific advancements include the completion of robust content management features, allowing users to create, share, and interact with posts now enriched with image upload capabilities, thereby fostering more dynamic community participation. User profile functionality was extended to include photo customization and an automated profile creation process post-registration, aiming for a more personalized user journey. The core waste tracking and goal management systems were implemented and stabilized to ensure a reliable experience for users monitoring their progress. Administrative controls for managing community challenges were developed, providing essential oversight tools. Furthermore, efforts were directed towards ensuring UI/UX parity between the web and mobile interfaces, contributing to a more cohesive and predictable user experience across different access points. Foundational work in backend containerization using Docker has also progressed, alongside the establishment of unit testing procedures. These developments collectively enhance the platform's interactivity, usability, and maintainability.

### B. Status of Deliverables

| Deliverable                | Status | Related Link |
|----------------------------|--------|--------------|
| Communication Plan         |        |              |
| Requirements               |        |              |
| Scenarios                  |        |              |
| Research                   |        |              |
| Meeting Notes              |        |              |
| Issues and PRs             |        |              |
| Implementation             |        |              |
| API Documentation          |        |              |
| UI/UX Documentation        |        |              |
| Project Plan               |        |              |
| Demo Video                 |        |              |
| Unit Tests                 |        |              |
| Dockerization              |        |              |

## 1.3 Development Approach and Challenges

The development process during this milestone continued to follow the established framework of parallel sub-teams for frontend (web), backend, and mobile components, as outlined in our initial project planning and detailed in previous milestone reports ([Milestone 1](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-1-Report) and [Milestone 2](https://github.com/bounswe/bounswe2025group5/wiki/Milestone-2-Report)). This structure facilitated focused work on distinct platform areas. Regular inter-team coordination meetings, documented in our [Link to Meeting Notes], were maintained to ensure alignment, address dependencies, and integrate functionalities progressively. The team adhered to the agreed-upon version control practices, utilizing separate branches for feature development to maintain the stability of the main codebase until features were ready for group-approved merges. This structured approach enabled concurrent progress across the different parts of the **WasteLess** platform, contributing to the timely completion of planned features for this period, all of which are tracked within our [issues](https://github.com/bounswe/bounswe2025group5/milestone/3) for this milestone.

Throughout this phase, the primary challenges encountered were typical of a multi-faceted software development project. These included ensuring seamless integration between the frontend, backend, and mobile components, and maintaining UI/UX consistency across the different user interfaces. Managing dependencies between sub-teams and coordinating feature rollouts required ongoing communication and agile adjustments, as reflected in our task management. Additionally, the team focused on adapting to new requirements and incorporating feedback effectively, informed by ongoing [research?](https://github.com/bounswe/bounswe2025group5/wiki/An-Analysis-of-Zero%E2%80%90Waste-Communities-Across-The-Web) and iterative development insights. This involved tasks such as implementing robust image handling capabilities across platforms and refining the user experience. Overcoming these challenges required collaborative problem-solving and a steadfast commitment to the project's core objectives.

### Webpage Development 

First We wanted plan the layout of register page , login page and main page (We planned to decide the layout of the other pages later.). So we used Figma in order to decide how these tree pages interract with each other and what their functionalities are. After a general zoom meeting (meeting with all 3 subgroups) , the home page was decided to be added. After implementing the home page, login page, register page and main page ; the profile page and the feed was implemented (which took more time). Finally the challenge page and waste goal page was implemented.  

### Webpage Challenges

The first chalenge was Ahmet Çağdaş and Abdurrahman not knowing react, so first they spend few days learning react. Then one of the big challenges was the feed page. It had multiple posts that needed to have a lot of interaction (like liking and commenting), also some backend bugs in regards to liking posts occurred. Currently the biggest challenge is managing to implement all the necessarry functions before the milestone. One of the biggest reoccuring issues for frontend team was many of the member being busy with something else. 


## 1.4 Release Notes

DOCKER????

This milestone release delivers a significant set of core features for the WasteLess platform, enabling users to actively engage with key functionalities such as waste logging, forum interactions, and participation in sustainability challenges. This version provides a functional foundation for user testing and further iterative development.

### System Requirements

*   **Mobile App:**
    *   Android 8.0 (API level 26) or higher.
    *   Active internet connection required for most features.
*   **Web Application:**
    *   ??

### Installation Guide

*   **Mobile App:**
    *   Download the APK from our releases page on GitHub: ??
    *   Enable "Installation from unknown sources" in your Android device settings if required.
    *   Open the downloaded APK file to install the application.
*   **Web Application:** ??

After accessing the mobile or web application, users can register for a new account or log in with existing credentials to begin using the platform's features.

### Known Limitations

No significant limitations impacting the core functionalities delivered in this milestone have been identified at this time. Further refinements and feature enhancements are planned for subsequent development cycles.

### Acknowledgments

We extend our sincere gratitude to:

*   Our course instructors for their invaluable guidance and support throughout this project.
*   [The Zero Waste community on Reddit](https://www.reddit.com/r/ZeroWaste/) for providing inspiration and practical insights that have informed our platform's design and features.
*   The open-source community for the robust tools and libraries that have been instrumental in the development of WasteLess.
*   Our dedicated development team members for their hard work and commitment to this milestone.

# 2. Implementation Details

## 2.1 Status of Requirements

Our [requirements](https://github.com/bounswe/bounswe2025group5/wiki/Requirements) are extensively documented and can be found in our Wiki page. We present the status of our requirements in the following table. The emojis symbolize three different states:
- ✅ is for requirements that we finished implementing it.
- ⚠️ is for requirements that we have started working on but not finished.
- ❌ is for requirements that we have not started.

| Requirement Number                     | Status |
|----------------------------------------|--------|
| **1.1 User Requirements**              |        |
| **1.1.1 Account Requirements**         |        |
| 1.1.1.1                                |Done    |
| 1.1.1.2                                |Done    |
| 1.1.1.3                                |        |
| 1.1.1.4                                |        |
| 1.1.1.5                                |Done    |
| 1.1.1.6                                |Done    |
| 1.1.1.7                                |Done    |
| 1.1.1.8                                |Done    |
| 1.1.1.9                                |        |
| 1.1.1.10                               |Done    |
| **1.1.2 Waste Tracking Requirements**  |        |
| 1.1.2.1                                |        |
| 1.1.2.2                                |Done    |
| 1.1.2.3                                |        |
| 1.1.2.4                                |        |
| 1.1.2.5                                |        |
| **1.1.3 Gamification and Challenge Requirements** |        |
| 1.1.3.1                                |Done    |
| 1.1.3.2                                |        |
| **1.1.4 Post Requirements**            |        |
| 1.1.4.1                                |Done    |
| 1.1.4.2                                |Done    |
| 1.1.4.3                                |        |
| 1.1.4.4                                |        |
| 1.1.4.5                                |Done    |
| 1.1.4.6                                |Done    |
| 1.1.4.7                                |Done    |
| 1.1.4.8                                |Done    |
| **1.1.5 Incentive and Reward Requirements** |        |
| 1.1.5.1                                |        |
| 1.1.5.2                                |        |
| 1.1.5.3                                |        |
| 1.1.5.4                                |        |
| **1.2 System Requirements**            |        |
| **1.2.1 Performance and Storage**      |        |
| 1.2.1.1                                |        |
| 1.2.1.2                                |        |
| **1.2.2 Waste Tracking Requirements**  |        |
| 1.2.2.1                                |        |
| 1.2.2.2                                |        |
| 1.2.2.3                                |        |
| **1.2.3 Gamification and Incentive Requirements** |        |
| 1.2.3.1                                |        |
| 1.2.3.2                                |        |
| 1.2.3.3                                |        |
| 1.2.3.4                                |        |
| 1.2.3.5                                |        |
| 1.2.3.6                                |        |
| **1.2.4 Notification System Requirements** |        |
| 1.2.4.1                                |        |
| 1.2.4.2                                |        |
| **1.2.5 Post Requirements**            |        |
| 1.2.5.1                                |        |
| 1.2.5.2                                |        |
| 1.2.5.3                                |        |
| **2. Non-Functional Requirements**     |        |
| **2.1 User Experience Requirements**   |        |
| **2.1.1 Performance Requirements**     |        |
| 2.1.1.1                                |        |
| **2.1.2 Usability Requirements**       |        |
| 2.1.2.1                                |        |
| 2.1.2.2                                |        |
| 2.1.2.3                                |        |
| **2.1.3 Waste Tracking Requirements**  |        |
| 2.1.3.1                                |        |
| 2.1.3.2                                |        |
| **2.1.4 Gamification and Challenge Requirements** |        |
| 2.1.4.1                                |        |
| **2.2 Scalability Requirements**       |        |
| 2.2.1                                  |        |
| **2.3 Security Requirements**          |        |
| 2.3.1                                  |        |
| 2.3.2                                  |        |
| 2.3.3                                  |        |
| 2.3.4                                  |        |
| **2.4 Portability & Compatibility Requirements** |        |
| 2.4.1                                  |        |
| 2.4.2                                  |        |
| **2.5 Eco-Requirements**               |        |
| 2.5.1                                  |        |

## 2.2 API Endpoints
Documentation can be found here. Link to API?
Some example API endpoints are listed below:

### User Registration etc.
Endpoint: ??
Base URL: ??
Description: Registers a new user with the system.
Required Body Content:
Request Example:
Response Example:

## 2.3 UI-UX
### Code Repository Links
### Mobile Interface
- Provide key features with images and link to code
- Home screen, forum, challenge page, etc...
### Web Interface
-Provide key features with images and link to code

# 3. Individual Contributions

### Ahmet Çağdaş Girit

1- Implemented [register page](https://github.com/bounswe/bounswe2025group5/tree/frontend-cagdas)

2- Implemented [waste goal page](https://github.com/bounswe/bounswe2025group5/tree/frontend-cagdas)

### Abdurrahman Arslan

1- Implemented [login page](https://github.com/bounswe/bounswe2025group5/tree/frontend-arslan)

2- Implemented [feed page](https://github.com/bounswe/bounswe2025group5/tree/frontend-arslan)

3- Implemented [posts](https://github.com/bounswe/bounswe2025group5/tree/frontend-arslan)

4- Implemented [chalenge page](https://github.com/bounswe/bounswe2025group5/tree/frontend-arslan)

### Yüksel Eren Şen

1- Implemented [home page](https://github.com/bounswe/bounswe2025group5/tree/frontend-eren)

2- Implemented [main page](https://github.com/bounswe/bounswe2025group5/tree/frontend-eren)

3- Implemented [profile page](https://github.com/bounswe/bounswe2025group5/tree/frontend-eren)

## Name Surname
### Responsibilities
### Main Contributions
### Pull Requests
#### Own PR's
#### Reviews
### Unit Tests
### Additional Information (delete if none)

# 4. Deliverables

### Webpage Deliverables

1- A home page: This is the what the user sees first when he/she enter the website. 

2- Login page: This is page that enables registered users to enter as a registered user.

3- Register page: This page lets unregistered users to register. There are some rules for passwords and e-mails.

4- Main page: This page is like a glue, holding other pages together. It has various statistics and information from other pages.

5- Feed page: This page contains all the posts made my the user and other registereed user. Unregistered users can also enter this page but they cannot give comment, like or report any post.

6- Profile page: This page shows, badges, ranks in leaderboard , and waste reduction statistics of a registered user.

7- Challenge page: This page has few challenges the user attent to. These challenges are uploaded by admins that are selected by the developers.

8- Waste goal page: This page enables registered users to give waste reduction goals. These goals include : duration in days , due date, waste type , unit type and a progress showing how much of it has been achieved.

9- Waste log page: This page enables registered users to enter what type of waste they reduced and how much. The units are predetermined.

## 4.1 Communication Plan
communication plan guided us through this milestone bla bla. can be found here bla.
### Frontend Plan 
As of writing this report ,  we managed to deploy the frontend. Our current goal is to finish the implementation, write the unit tests and fix any bugs that might occur.

## 4.2 Tools Used

### Webpage Tools Used
We used react js for our project. At the start of the project only Yüksel Eren knew react. So Ahmet Çağdaş and Abdurrahman needed to spend few days to learn react before implementing anything.


