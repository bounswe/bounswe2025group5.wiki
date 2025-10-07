``` mermaid

classDiagram
    %% ===========================
    %% Package: User Management
    %% ===========================
    class RegisteredUser {
      - userId: int
      - email: String
      - username: String
      - password: String
      - totalReducedWeightKg: double        %% cumulative historical reduction (badge logic)
      - totalReducedVolumeL: double         %% e.g., food waste diverted
      - posts: List~Post~
      - badges: List~Badge~
      - goals: List~WasteGoal~
      + login(email: String, password: String): boolean
      + viewGoals(userId: int): List~WasteGoal~
      + resetPassword(email: String): void
      + deleteAccount(): boolean
      + logout(): void
      + createWasteGoal(name: String, durationWeeks: int, type: String, amount: double, unit: String): WasteGoal
      + logWaste(amount: double, type: String, unit: String): WasteLog
      + deleteWasteGoal(goalId: int): boolean
      + completeWasteGoal(goalId: int): Badge
      + viewChallenges(): List~Challenge~
      + selectChallenge(challengeId: int): Challenge
      + getChallenge(challengeId: int): Challenge
      + requestChallenge(description: String): int
      + evaluateBadges(): List~Badge~        %% recompute from overall historical data
    }

    class Moderator {
      + moderatePost(postId: int): void
      + reviewReports(queueFilter: String): List~Report~
      + resolveReport(reportId: int, action: String): boolean
      + approveRequestedChallenge(challengeId: int): int
      + banUser(userId: int, reason: String): boolean
    }

    RegisteredUser <|-- Moderator

    RegisteredUser --> ForumFeed : accesses

    %% ===========================
    %% Package: Post Management
    %% ===========================
    class Post {
      - postId: int
      - content: String
      - attachments: List~String~
      - timestamp: Date
      - authorUserId: int
      - authorName: String
      - likes: int
      - tags: List~String~
      - comments: List~Comment~
    }

    class Comment {
      - commentId: int
      - content: String
      - timestamp: Date
      - authorUserId: int
      + editComment(newContent: String): boolean
    }

    Post "1" --> "*" Comment : has

    %% ===========================
    %% Package: Forum Feed
    %% ===========================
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
      + reportPost(postId: int, reason: String): void
      + semanticSearch(query: String): List~Post~
      + filterByTags(tags: List~String~): List~Post~
    }

    ForumFeed "1" --> "*" Post : contains

    %% ===========================
    %% Package: Waste Tracking
    %% ===========================
    class WasteGoal {
      - goalId: int
      - startDate: Date
      - durationWeeks: int
      - unit: String                     %% g, kg, items, L
      - wasteType: String                %% Plastic, Organic, Paper, Metal, Glass
      - targetAmount: double
      - percentOfProgress: double
      - ownerId: int
      - completed: boolean
      + visualize(): Image
      + checkCompletion(): boolean
      + updateProgress(deltaAmount: double, unit: String): void
    }

    class WasteLog {
      - logId: int
      - amount: double
      - unit: String                     %% aligns with goal and category rules
      - wasteType: String                %% Plastic, Organic, Paper, Metal, Glass
      - goalId: int
      - userId: int
      - timestamp: Date
      + updateChallengeProgress(challengeId: int, amount: double, unit: String): void
      + updateGoalProgress(): void
    }

    %% ===========================
    %% Package: Reporting & Challenges
    %% ===========================
    class Report {
      - reportId: int
      - postId: int
      - reporterUserId: int
      - reason: String
      - reportDate: Date
      - status: String                   %% Pending, Resolved, Dismissed
      - moderatorNotes: String
      + resolve(action: String, moderatorId: int, notes: String): boolean
    }

    class Challenge {
      - challengeId: int
      - title: String
      - description: String
      - startDate: Date
      - endDate: Date
      - status: String                   %% Active, Requested, Ended
      - country: String                  %% leaderboard by country
      - participants: Map~int, double~   %% userId -> cumulative reduced (normalized)
      + joinChallenge(challengeId: int): boolean
      + leaveChallenge(challengeId: int): boolean
      + requestChallenge(description: String, userId: int): int
      + updateLoggedAmounts(userId: int, amount: double, unit: String): void
      + deleteUserProgress(userId: int): int
      + viewLeaderboard(): Leaderboard
      + endAndAwardTop3(): List~Badge~   %% assigns top-3 badges at end
    }

    class Leaderboard {
      - leaderboardId: int
      - country: String
      - type: String                     %% Plastic, Organic, Paper, Metal, Glass, Overall
      - usersList: List~int~
      + updateRanking(userId: int): void
      + getTop(n: int): List~int~
    }

    RegisteredUser --> "*" Report : submits
    Moderator --> "*" Report : reviews
    Moderator --> "*" Challenge : approves
    RegisteredUser --> "*" Challenge : participates
    RegisteredUser --> "*" Challenge : requests
    Challenge --> "1" Leaderboard : displays

    %% ===========================
    %% Package: Profile & Badges
    %% ===========================
    class Profile {
      - userId: int
      - userName: String
      - photo: Image
      - biography: String
      - displayedBadges: List~Badge~
      + getPhoto(): Image
      + setPhoto(photo: Image): boolean
      + getBiography(): String
      + setBiography(biography: String): String
      + editProfile(field: String, value: String): void
      + saveBadges(badges: List~Badge~): List~Badge~
      + selectBadges(badges: List~Badge~): List~Badge~
      + updateDispBadges(badges: List~Badge~): void
    }

    class Badge {
      - badgeId: int
      - name: String
      - description: String
      - criteria: String                 %% e.g., "5kg total reduced", "Top 3 in challenge"
      - awardedDate: Date
    }

    class Notification {
      - notificationId: int
      - userId: int
      - message: String
      - timestamp: Date
      - read: Boolean
      + send(userId: int, content: String): boolean
      + markAsRead(): void
    }

    %% NOTE: Reward & point-balance system removed per new requirements.
    %% (If eco-rewards return later, reintroduce as separate bounded context.)

    class User {
      + register(email: String, username: String, password: String): boolean
      + viewForum(): void
      + viewProfiles(): void
      + passwordAccuracy(password: String): boolean
    }

    User --> "*" Profile : views
    RegisteredUser --> Profile : has
    RegisteredUser --> "*" Badge : earns
    WasteGoal --> Badge : awards (on completion)
    RegisteredUser --> "*" Notification : receives

    %% ===========================
    %% Cross-Package Associations
    %% ===========================
    RegisteredUser --> "*" WasteGoal : creates
    RegisteredUser --> "*" WasteLog : logs
    User --> "*" ForumFeed : views

```