# Lab 5: MVP Implementation & Planning

### 1. Goals/Objectives for MVP


### 2. Implementation Plan

#### 2.1 Critical Points:

* After the customer presentation for milestone 1, it is decided that emphasizing the **impact** of the application and effort of users using the application is important for the customer. Therefore showing the impact of the application on environment became one of the most important aspects of the MVP. In particular, features such as showing waste goal statistics and closed challenges are among our most crucial features for the upcoming milestone.

* Accessibility features are among the most important aspects for MVP as well. In the first milestone, implementation of necessary accessibility features such as keyboard navigation and maintaining a color contrast ratio were postponed to following milestones. Complying accessibility guidelines is an important aspect of this project and it is needed to be implemented in a large extent for the MVP.

#### 2.2 Issue Tracking:
* 

#### 2.3 Execution Practice:

We maintain an active WhatsApp group for our main CMPE451 team (10 members) as well as for each subteam: backend, frontend-web, and frontend-mobile. For less urgent discussions, we use Slack, where we document decisions and async updates. 
In addition to our weekly in-person lab sessions, we schedule at least one extra Zoom meeting every week to ensure alignment. We strictly follow our [Communication Plan](https://github.com/bounswe/bounswe2025group5/wiki/451-Communication-Plan), which helps us stay consistent and efficient.

Each subteam has a designated team communicator who can make and debate quick decisions when needed. During every meeting, we open and assign GitHub issues, ensuring each task has a clear owner. This prevents confusion and keeps execution smooth, just like a well-organized ant colony. Tasks are often passed and completed efficiently within or across teams.

After every one or two pull requests, we perform comprehensive manual testing of the application to detect regressions early. This approach, combined with our upcoming unit tests, maintains code reliability. Whenever we face uncertainties, we directly reach out to TAs, either during lab sessions or through scheduled meetings.

#### 2.4 Progress Tracking:

We rely heavily on GitHub issue tracking and milestones to monitor progress. Each issue is labeled, filtered, and assigned to a specific team member, making ownership and progress transparent. The milestone view allows us to see the overall completion rate and identify which parts of development are on track or delayed. 

By combining regular communication, systematic issue management, and consistent testing, we ensure that we’re meeting milestones and maintaining a cohesive workflow throughout the project.


### 3. Lessons Learned & Mitigation


### 4. Testing Strategy
**Current Status:**

This report outlines the current status of our unit test coverage for the project.

---

#### Quantity:

- **Total Tests:** We currently have no unit tests implemented, we have unit tests that implemented at CMPE352 which has the main features. For these term, we will implement the unit tests for the main functionalities that we will implement at Milestone 2.
- ** Reviewer Test From Postman** We did the tests from the postman by developer and reviewer, all collections (endpoints) with the  **%100** coverage are at the postman, and our PR reviewers use postman as test tool and tried the implementation.
- **Code Coverage:** Our unit test achieves **10%** line coverage across the core application logic (at the archive, we delete them for the new project), our reviewer and developer test from postman achieves **%100** coverage for backend. Since it is not a automated test, we will increase the unit tests for this milestone.

---
#### Quality:
-  The quality of the tests at postman are valuable for us since it uses the real db and the reviewer tries all the possible issues.
- The automation of the codes for our project is not as good as unit tests, so we need to focus on that part.

- **Meaningful Tests:** Our testing philosophy emphasizes the checking of all possible issues,errors . Tests are designed to validate specific edge cases, and integration points between services.

- **Effectiveness:** The effectiveness should be the main goal of the testing structure for us at milestone 2 since testing from postman by reviewer is not a automated system.

These bullet points validate that our tests are targeting real-world scenarios and potential failure points.

---

### 5. Acceptance Test Plan


### Deliverables
