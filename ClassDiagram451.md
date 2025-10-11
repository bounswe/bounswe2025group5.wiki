``` mermaid

%% Updated per NEW requirements (badges-focused incentives, feedback, notifications, localization, standardization/ActivityStreams, semantic search, kindness reminder cue, leaderboard metric change, logs with unit)
classDiagram

%% ---------------------------
%% Package: User Management
%% ---------------------------
class RegisteredUser {
  - email: String
  - username: String
  - password: String
  - userId: int
  - posts: List~Post~
  - badges: List~Badge~
  - goals: List~WasteGoal~
  + login(email: String, password: String): boolean
  + resetPassword(email: String): void
  + deleteAccount(): boolean  %% 1.1.1.4 irreversible deletion handled by service layer
  + logout(): void
  + createWasteGoal(name: String, duration: double, type: String, amount: double, unit: String): void
  + logWaste(amount: double, type: String, unit: String): void
  + deleteWasteGoal(goalId: int): boolean
  + completeWasteGoal(goalId: int): Badge
  + viewChallenges(): List~Challenge~
  + selectChallenge(challengeId: int): Challenge
  + follow(userId: int): boolean                 %% 1.2.4.4 follow to get notifications on posts
  + unfollow(userId: int): boolean
}

class Moderator {
  + moderatePost(postId: int): void
  + reviewReports(reportId: int): void
  + approveRequestedChallenge(challengeId: int): int
}

RegisteredUser <|-- Moderator

%% Follow graph (self-association via Follow entity)
class Follow {
  - followerId: int
  - followeeId: int
  - since: Date
}
RegisteredUser "1" -- "*" Follow : follows >
Follow "*" -- "1" RegisteredUser : > followee

%% ---------------------------
%% Package: Preferences & Profile
%% ---------------------------
class Profile {
  - userName: String
  - photo: Image
  - biography: String
  - displayedBadges: List~Badge~
  - locale: String  %% 1.2.7.1, 1.2.7.2 (e.g., "en", "tr")
  + getPhoto(): Image
  + setPhoto(photo: Image): boolean
  + getBiography(): String
  + setBiography(biography: String): String
  + editProfile(flag: String): void
  + saveBadges(badges: List~Badge~): List~Badge~
  + selectBadges(badges: List~Badge~): List~Badge~
  + updateDispBadges(badges: List~Badge~): void
}
RegisteredUser --> Profile : has

%% ---------------------------
%% Package: Post & Forum (with semantic search + kindness reminder cue)
%% ---------------------------
class Post {
  - postId: int
  - content: String
  - attachments: List~String~
  - tags: List~String~                 %% 1.2.5.2 tagging/categorization
  - timestamp: Date
  - authorUserId: int
  - likeCount: int
  - shareCount: int
  - savedBy: List~int~
}

class Comment {
  - commentId: int
  - content: String
  - timestamp: Date
  - authorUserId: int
  + editComment(newContent: String): boolean
}

class Like {
  - likeId: int
  - userId: int
  - postId: int
  - timestamp: Date
}

class ForumFeed {
  - feedId: int
  - posts: List~Post~
  + getPosts(): List~Post~
  + createPost(content: String, attachments: List~String~, tags: List~String~): boolean
  + selectPost(postId: int): Post
  + deletePost(userId: int, postId: int): boolean
  + likePost(userId: int, postId: int): void
  + commentOnPost(userId: int, postId: int, comment: Comment): void
  + savePost(userId: int, postId: int): boolean
  + sharePost(userId: int, postId: int): boolean
  + reportPost(postId: int, reason: String): void
  + semanticSearch(prompt: String): List~Post~   %% 1.2.5.3 semantic search
  + showKindnessReminder(): void                 %% 1.2.5.4 respectful communication reminder
}

Post "1" --> "*" Comment : has
Post "1" --> "*" Like : has
ForumFeed "1" --> "*" Post : contains
RegisteredUser --> ForumFeed : accesses
User --> "*" ForumFeed : views

%% ---------------------------
%% Package: Waste Tracking
%% ---------------------------
class WasteGoal {
  - goalId: int
  - startDate: Date
  - unit: String                         %% e.g., "g","kg","item","L"
  - wasteType: String                    %% Plastic, Organic, Paper, Metal, Glass
  - percentOfProgress: double
  - ownerId: int
  - duration: double
  - completed: boolean
  + visualize(): Image
  + checkCompletion(): boolean
}

class WasteLog {
  - logId: int
  - amount: double
  - unit: String                         %% 1.1.2.1, 1.1.2.3 logs store units explicitly
  - wasteType: String                    %% Plastic, Organic, Paper, Metal, Glass
  - goalId: int
  - userId: int
  + updateChallengeProgress(challengeId: int, amount: double, unit: String): void
  + updateGoalProgress(): void
}

RegisteredUser --> "*" WasteGoal : creates
RegisteredUser --> "*" WasteLog : logs

%% ---------------------------
%% Package: Reporting, Feedback & Challenges
%% ---------------------------
class Report {
  - reportId: int
  - postId: int
  - reason: String
  - reportDate: Date
  - status: String
  + resolve(reportId: int): boolean
}

class Feedback {
  - feedbackId: int
  - userId: int
  - type: String          %% "bug", "improvement", "category-suggestion"
  - message: String
  - createdAt: Date
  - status: String        %% "open","triaged","closed"
}
RegisteredUser --> "*" Report : submits
RegisteredUser --> "*" Feedback : submits
Moderator --> "*" Report : reviews

class Challenge {
  - challengeId: int
  - title: String
  - description: String
  - startDate: Date
  - endDate: Date
  - status: String           %% Active, Requested, Ended
  - participants: Map~int, double~  %% userId -> recyclingPerformance
  + joinChallenge(challengeId: int): boolean
  + leaveChallenge(challengeId: int): boolean
  + requestChallenge(description: String, userId: int): int
  + getLoggedAmounts(userId: int, amount: double): void
  + updateLoggedAmounts(userId: int, loggedWaste: double): void
  + deleteUserProgress(userId: int): int
  + rewardWinners(): void    %% assigns badges to top 3 at end per 1.2.3.4
  + viewLeaderboard(leaderboardId: int): Leaderboard
}

class Leaderboard {
  - leaderboardId: int
  - type: String            %% Plastic, Organic, Paper, Metal, Glass
  - metric: String          %% "recyclingPerformance" (1.2.3.1 basis)
  - rankedUsers: List~int~
  + updateRanking(userId: int): void
}

Moderator --> "*" Challenge : approves
RegisteredUser --> "*" Challenge : participates
RegisteredUser --> "*" Challenge : requests
Challenge --> "1" Leaderboard : maintains

%% ---------------------------
%% Package: Badges (catalog + assignment)
%% ---------------------------
class Badge {
  - badgeId: int
  - name: String
  - description: String
  - criteria: String        %% e.g., "5kg reduced", "Top-3 finish", "Helpful commenter"
}

class BadgeCatalog {
  - badges: List~Badge~
  + listBadges(): List~Badge~           %% 1.2.3.3 badge catalog
  + getBadge(badgeId: int): Badge
}

WasteGoal --> Badge : awards                    %% milestone-based badges (1.2.3.2)
Challenge --> Badge : awardsTop3                %% top-3 finish (1.2.3.4)
RegisteredUser --> "*" Badge : earns
Profile --> "*" Badge : displays
BadgeCatalog --> "*" Badge : contains

%% ---------------------------
%% Package: Notifications
%% ---------------------------
class Notification {
  - notificationId: int
  - userId: int
  - type: String        %% "progressWarning","leaderboardUpdate","like","comment","followedUserPost"
  - sourceId: int       %% e.g., postId/challengeId
  - message: String
  - timestamp: Date
  - read: Boolean
  + markAsRead(notificationId: int): void
}


RegisteredUser --> "*" Notification : receives

%% ---------------------------
%% Package: Standardization (W3C Activity Streams 2.0)
%% ---------------------------
class Activity {
  - activityId: int
  - type: String     %% "Create","Like","Announce(Share)","Add(Save)","Join","Follow","Comment"
  - actorId: int
  - objectType: String  %% "Post","Comment","Challenge","Profile"
  - objectId: int
  - targetId: int
  - timestamp: Date
}


RegisteredUser --> "*" Activity : performs
Activity --> Notification : triggers

%% ---------------------------
%% Cross-Package Associations
%% ---------------------------
User --> "*" Profile : views


```
---

## (delete after review)

---

## 1) Structural Updates
- **Removed:** `Reward` class and all reward-related methods/fields.
- **Added classes:**
  - `Feedback` — user feedback & suggestions (**1.1.5.3**).
  - `Follow` — follower–followee relationship to support social notifications (**1.2.4.4**).
  - `BadgeCatalog` — browse/describe badges (**1.2.3.3**).
  - `Activity` — models actions per **W3C Activity Streams 2.0** (**1.2.6.1–1.2.6.2**).

---

## 2) Incentives: Rewards → Badges
- **Replaced rewards with badges** to reflect new incentive model.
- **Links & behavior:**
  - `WasteGoal → Badge` (milestone badges, **1.2.3.2**).
  - `Challenge → Badge` (awards top-3 at end, **1.2.3.4**).
  - `RegisteredUser → * Badge : earns`, `Profile → * Badge : displays` (**1.1.5.1–1.1.5.2**).
  - Introduced `BadgeCatalog` for listing and retrieval (**1.2.3.3**).
- **Removed methods/fields:** `redeemReward`, `returnPoints`, `WasteGoal.reward`, `RegisteredUser.totalXp`.

---

## 3) Feedback Feature
- **New:** `Feedback` class with `type`, `message`, `status`.
- **Association:** `RegisteredUser → * Feedback : submits`.
- **Covers:** **1.1.5.3** (feedback, improvements, bug reports).

---
## 4 -

## 5) Localization
- **Profile enhancement:** `Profile.locale : String` (e.g., `"en"`, `"tr"`).
- **Satisfies:** **1.2.7.1–1.2.7.2** (locale switch + default).

---

## 6) Standardization (W3C Activity Streams 2.0)
- **New:** `Activity` class with fields `type`, `actorId`, `objectType`, `objectId`, `targetId`, `timestamp`.
- **Association:** `RegisteredUser → * Activity : performs`.
- **Integration:** `Activity → Notification : triggers`.
- **Meets:** **1.2.6.1–1.2.6.2**.

---

## 7) Forum & Post Enhancements
- **Semantic search:** `ForumFeed.semanticSearch(prompt)` (**1.2.5.3**).
- **Kindness reminder:** `ForumFeed.showKindnessReminder()` before posting/commenting (**1.2.5.4**).
- **Sharing:** `ForumFeed.sharePost(...)` + `Post.shareCount`.

---

## 8) Waste Tracking Precision
- **Units captured explicitly:**
  - `WasteLog.unit : String` and `WasteGoal.unit : String` (e.g., `g`, `kg`, `item`, `L`) (**1.1.2.1–1.1.2.3**).
---

## 9) Challenges & Leaderboards
- **Country-specific boards deleted
- **Awarding top-3:** `Challenge.rewardWinners()` clarified to assign **badges** (**1.2.3.4**).

---

## 10) Account & Profile Adjustments
- **Delete account:** Retained `deleteAccount()`; irreversible deletion handled in service layer (**1.1.1.4**).
- **Social:** Added `RegisteredUser.follow()` / `unfollow()` (**1.2.4.4**).

---



