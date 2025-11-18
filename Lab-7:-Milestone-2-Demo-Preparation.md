# Lab 7: Milestone 2 Demo Preparation

## Demo data strategy

### Data

The application should be populated with a reasonable amount of high-quality data to best reflect the core characteristics of our system during the **Milestone 2 demonstration**. A well-populated dataset is also essential for testing all features thoroughly, especially those related to waste tracking, challenges, user interaction, and community features.

#### Quality

For demonstration purposes, the data should be **high quality** and should show realistic, meaningful interactions that align with the app’s sustainability mission. This includes:

- Users actively interacting about **waste reduction**, recycling tips, and eco-friendly habits through the **forum**.  
- **Challenges** with good titles and descriptions, along with populated and competitive **leaderboards**.  
- **Waste goals** that make sense and show real user progress.  
- Users **following** each other, forming a small but active network.  
- Posts that reflect our core content style: sustainability discussions, waste reduction stories, recommendations, and community support.

For **testing**, the dataset should include enough volume to push system limits:

- Heavy amounts of waste logs to test **logging overload** and analytics stability.  
- Dense follow networks (many users following one another).  
- A spread of **likes, comments, saves, reports**, and other post interactions.  
- High variation in post content to test semantic search, tagging, and moderation workflows.  

#### Quantity

- **50–100 posts**, each containing interactions (likes/comments/saves), with some posts highly active and others less active.  
- **~3 personal waste goals** per test user where applicable.  
- **~10 challenges**, each with a description, duration, and a leaderboard with many competitors within.  
- **100–200 users**, each following **at least 1–10 people**, ensuring the follow network graph is realistic and not empty.

These quantities ensure the system can be demonstrated meaningfully while also being stressed enough to uncover bugs and performance issues.

### Data Population

To facilitate data generation, we frequently sought insights from communities like Reddit that align with our objectives. Since we had previously analyzed similar communities in our research [linked here](https://github.com/bounswe/bounswe2025group5/wiki/An-Analysis-of-Zero%E2%80%90Waste-Communities-Across-The-Web), we encountered no difficulties in generating synthetic part of our data. We implemented the following steps to incorporate both synthetic and organic data:

#### Postman

In the first stage, a curated set of meaningful and high-quality seed data will be generated (with the help of AI tools where appropriate).  
This chunk of well structured data will be inserted into the database using Postman and the associated backend endpoints.  
The goal is to ensure that the app opens with a realistic, populated environment from the very first load.

#### Friends & Organic New User Interaction

Parallel to the Postman population, we will recommend the app to friends and close network groups to gather **organic usage** for at least one week.  
This will naturally increase both the amount and quality of data, especially in areas such as:

- post interactions (likes/comments/saves)  
- following/unfollowing  
- joining and completing challenges  
- organic waste logging  
- real behavior patterns for semantic search and tagging  

Organic usage increases authenticity and helps us observe real user flows before the milestone demo.

---

## Demo cases


## Demo plan (presentation flow, key scenarios)


## Status of software requirements compliance