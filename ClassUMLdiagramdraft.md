### Draft 1 by Abdülkerim Kasar

![image](https://github.com/user-attachments/assets/80b7bd32-185d-46c4-bc08-f2e8dc8995cc)

<details> 
<summary> Here is the full PlantUML Code: </summary>

```markdown
@startuml
'--------------------------
' User and Account Classes
'--------------------------
abstract class User {
  - email: String
  - username: String
  - password: String
}

class RegisteredUser {
  - wasteReductionGoal: double
  - goalUnit: String
  - points: int
  - profilePhoto: String
  + register()
  + login()
  + resetPassword()
  + deleteAccount()
  + logout()
  + editProfile()
}

User <|-- RegisteredUser

class Moderator {
  + moderatePost()
  + reviewReports()
}

RegisteredUser <|-- Moderator

'--------------------------
' Waste Tracking
'--------------------------
class WasteLog {
  - logId: int
  - date: Date
  - amount: double
  - unit: String
  - wasteType: WasteType
  + logWaste()
}

RegisteredUser "1" -- "*" WasteLog : logs

enum WasteType {
  Plastic
  Organic
  Paper
  Metal
  Glass
}

'--------------------------
' Post and Reporting
'--------------------------
class Post {
  - postId: int
  - content: String
  - attachments: List<String>
  - timestamp: Date
  + createPost()
  + deletePost()
  + savePost()
}

RegisteredUser "1" -- "*" Post : creates

class Report {
  - reportId: int
  - reason: String
  - reportDate: Date
  - status: String
  + reportPost()
  + resolve()
}

Post "1" -- "*" Report : has
Moderator "1" -- "*" Report : reviews

'--------------------------
' Challenges and Participation
'--------------------------
class Challenge {
  - challengeId: int
  - title: String
  - description: String
  - startDate: Date
  - endDate: Date
  + joinChallenge()
}

class ChallengeParticipation {
  - participationDate: Date
  - pointsEarned: int
}

RegisteredUser "1" -- "*" ChallengeParticipation : participates
Challenge "1" -- "*" ChallengeParticipation : involves

'--------------------------
' Leaderboard
'--------------------------
class Leaderboard {
  - leaderboardId: int
  - location: String
  + updateRanking()
}

Leaderboard "1" -- "*" RegisteredUser : "ranks in"

'--------------------------
' Rewards
'--------------------------
class Reward {
  - rewardId: int
  - description: String
  - pointsRequired: int
  + redeemReward()
}

RegisteredUser "1" -- "*" Reward : redeems

'--------------------------
' Notifications
'--------------------------
class Notification {
  - notificationId: int
  - message: String
  - timestamp: Date
  - read: Boolean
  + markAsRead()
}

RegisteredUser "1" -- "*" Notification : receives
@enduml
```

</details> 



### Draft 2 by Cengiz Bilal Sarı
![ZLPThzis37tthn3oKdStUTYhKGpzw51SuBOBiXPxvhLOHwijUHATeDZstolJIcBQJPm2ZItwy4Wy9CNxEX1uwfewUx6v-YzxeRu4z0giLc_AqdMMrBiQGi1mqotBoXwbTbYPGEXHCys_cL8g_jyeRC3KXVgJlB4LMxe8iD2WCBQHvEYydY4VfUa8WN27kYl9EFl1GUJMhdkkaJzNqV35](https://github.com/user-attachments/assets/9518ac0d-8bcb-46d8-8eae-addb22a107c7)

<details> 
<summary> Here is the full PlantUML Code: </summary>

```markdown

@startuml
'--------------------------
' User and Account Classes
'--------------------------


class RegisteredUser {
   
  - email: String
  - username: String
  - password: String
  - userId: String
  - wasteReductionGoal: double
  - goalUnit: String
  - points: int
  - profilePhoto: String
  + register(email: String, password:String): boolean
  + login(email: String, password: String): boolean
  + resetPassword(email: String): void
  + deleteAccount(): boolean
  + logout(): void
}


class Moderator {
  + moderatePost(postId: int): void
  + reviewReports(reportId: int): void
}

RegisteredUser <|-- Moderator

'--------------------------
' Waste Tracking
'--------------------------
class WasteLog {
  - logId: int
  - date: Date
  - amount: double
  - unit: String
  - wasteType: WasteType
  + logWaste(amount: double, unit: String, type: WasteType): boolean
}

RegisteredUser "1" -- "*" WasteLog : logs

enum WasteType {
  Plastic
  Organic
  Paper
  Metal
  Glass
}

'--------------------------
' Post and Reporting
'--------------------------
class Post {
  - postId: int
  - content: String
  - attachments: List<String>
  - timestamp: Date
  + createPost(content: String, attachments: List<String>): boolean
  + deletePost(postId: int): boolean
  + savePost(postId: int): boolean
}

RegisteredUser "1" -- "*" Post : creates
RegisteredUser "1" -- "*" Profile: has

class Report {
  - reportId: int
  - reason: String
  - reportDate: Date
  - status: String
  + reportPost(postId: int, reason: String): boolean
  + resolve(reportId: int): boolean
}

Post "1" -- "*" Report : has
Moderator "1" -- "*" Report : reviews

'--------------------------
' Challenges and Participation
'--------------------------
class Challenge {
  - challengeId: int
  - title: String
  - description: String
  - startDate: Date
  - endDate: Date
  + joinChallenge(challengeId: int, userId: string): boolean
}

class ChallengeParticipation {
  - participationDate: Date
  - pointsEarned: int
}

class Profile{
  - userName: String
  - photo: Image
  -biography: String
  + getPhoto():Image
  + setPhoto(photo:Image):boolean
  + getBiography(): String
  + setBiography(biography:String) :String
}

RegisteredUser "1" -- "*" ChallengeParticipation : participates
Challenge "1" -- "*" ChallengeParticipation : involves

'--------------------------
' Leaderboard
'--------------------------
class Leaderboard {
  - leaderboardId: int
  - location: String
  - type : WasteType
  + updateRanking(userId: String, leaderboardId: int): void
}

Leaderboard "1" -- "*" RegisteredUser : "ranks in"

'--------------------------
' Rewards
'--------------------------
class Reward {
  - rewardId: int
  - description: String
  - pointsRequired: int
  + redeemReward(rewardId: int): boolean
}

RegisteredUser "1" -- "*" Reward : redeems

'--------------------------
' Notifications
'--------------------------
class Notification {
  - notificationId: int
  - message: String
  - timestamp: Date
  - read: Boolean
  + markAsRead(notificationId: int): void
}

RegisteredUser "1" -- "*" Notification : receives
@enduml
```

</details>



### Draft 3 by Ege Tanriverdi
<img width="1507" alt="class_diagram_draft_png" src="https://github.com/user-attachments/assets/c9d3c3db-2ac2-4504-be20-3a25cfe082b0" />

<details> 
<summary> Here is the full PlantUML Code: </summary>

```markdown

@startuml
'--------------------------
' User and Account Classes
'--------------------------

class RegisteredUser {
   
  - email: String
  - username: String
  - password: String
  - userId: String
  - points: int
  - posts: List<String>
  + register(email: String, password:String): boolean
  + login(email: String, password: String): boolean
  + resetPassword(email: String): void
  + deleteAccount(): boolean
  + logout(): void
  + createPost(content: String, attachments: List<String>)
  + deletePost(postId: int): boolean
  + likePost(postId: int): void
  + commentOnPost(postId: int, comment: String): void
  + reportPost(postId: int, reason: String): void
  + editProfile(flag: String): void
  + createWasteGoal(name:String, duration:double, type:WasteType, amount: double): void
  + logWaste(wasteGoalId: String, amount: double): void
  + joinChallenge(challengeId: int): boolean
  + leaveChallenge(challengeId: int): boolean
  + redeemReward(rewardId: int): boolean
}


class Moderator {
  + moderatePost(postId: int): void
  + reviewReports(reportId: int): void
}

RegisteredUser <|-- Moderator

'--------------------------
' Waste Tracking
'--------------------------
class WasteGoal {
  - goalId: int
  - date: Date
  - unit: String
  - wasteType: WasteType
  - progress: double
  - reward: int
  - ownerUserId: String
  - duration: double
  + log(amount: double): boolean
  + visualize(): Image
  + returnPoints(pointAmount: int)
}

RegisteredUser "1" -- "*" WasteGoal : creates

enum WasteType {
  Plastic
  Organic
  Paper
  Metal
  Glass
}

'--------------------------
' Post and Reporting
'--------------------------
class Post {
  - postId: int
  - content: String
  - attachments: List<String>
  - timestamp: Date
  - authorName: String 
  - likes: int
  - comments: List<String>
  + create(content: String, attachments: List<String>): boolean
  + savePost(postId: int): boolean
}

RegisteredUser "1" -- "*" Post : creates
RegisteredUser "1" -- "1" Profile: has

class Report {
  - reportId: int
  - reason: String
  - reportDate: Date
  - status: String
  + resolve(reportId: int): boolean
}

Post "1" -- "*" Report : has
Moderator "1" -- "*" Report : reviews

'--------------------------
' Challenges and Participation
'--------------------------
class Challenge {
  - challengeId: int
  - title: String
  - description: String
  - startDate: Date
  - endDate: Date
  - type: WasteType
  + getLoggedAmounts(userId, amount: double): void
  + updateLoggedAmounts(userId:int, loggedWaste: double): void
  + sendLoggedAmounts(userId:int, leaderboardId: int): double
  + deleteUserProgress(userId: int): int
}

RegisteredUser "1" -- "*" Challenge : participates
Challenge "1" -- "1" Leaderboard: communicates


class Profile{
  - userName: String
  - photo: Image
  -biography: String
  + getPhoto():Image
  + setPhoto(photo:Image):boolean
  + getBiography(): String
  + setBiography(biography:String) :String
}


'--------------------------
' Leaderboard
'--------------------------
class Leaderboard {
  - leaderboardId: int
  - location: String
  - type : WasteType
  - usersList: List<int>
  + updateRanking(userId: String, leaderboardId: int): void
}

Leaderboard "1" -- "*" RegisteredUser : "ranks in"

'--------------------------
' Rewards
'--------------------------
class Reward {
  - rewardId: int
  - description: String
  - pointsRequired: int
  + redeem(userId: int, points:int, rewardId: int): boolean
}

RegisteredUser "1" -- "*" Reward : redeems

'--------------------------
' Notifications
'--------------------------
class Notification {
  - notificationId: int
  - message: String
  - timestamp: Date
  - read: Boolean
  + sendNotification(notificationId: int, userId: int, content: String): boolean
  + markAsRead(notificationId: int): void
}

RegisteredUser "1" -- "*" Notification : receives
@enduml
```

</details>



### Draft 4 by Serdar Bahar

![class_diagram](https://github.com/user-attachments/assets/b7f40708-2ff9-49e2-aedb-03ce3cafa9f1)

<details> 
<summary> Here is the full PlantUML Code: </summary>

```
'--------------------------
' User and Account Classes
'--------------------------
skinparam linetype ortho

class RegisteredUser {
  - email: String
  - username: String
  - password: String
  - userId: String
  - points: int
  - posts: List<String>
  - badges: List<Badge>
  - goals: List<WasteGoal>
  + register(email: String, password:String): boolean
  + login(email: String, password: String): boolean
  + resetPassword(email: String): void
  + deleteAccount(): boolean
  + logout(): void
  + createPost(content: String, attachments: List<String>)
  + deletePost(postId: int): boolean
  + likePost(postId: int): void
  + commentOnPost(postId: int, comment: String): void
  + reportPost(postId: int, reason: String): void
  + editProfile(flag: String): void
  + createWasteGoal(name:String, duration:double, type:WasteType, amount: double): void
  + logWaste(amount: double, type: WasteType): void
  + deleteWasteGoal(goalId: int): boolean
  + joinChallenge(challengeId: int): boolean
  + leaveChallenge(challengeId: int): boolean
  + redeemReward(rewardId: int): boolean
  + completeWasteGoal(goalId: int): Badge
  + assignBadge(badge: Badge): void
}

class Moderator {
  + moderatePost(postId: int): void
  + reviewReports(reportId: int): void
}

RegisteredUser <|-- Moderator

'--------------------------
' Waste Tracking
'--------------------------

class WasteGoal {
  - goalId: int
  - date: Date
  - unit: String
  - wasteType: WasteType
  - progress: double
  - reward: int
  - ownerUserId: String
  - duration: double
  - completed: boolean
  + visualize(): Image
  + returnPoints(pointAmount: int)
  + checkCompletion(): boolean
}

RegisteredUser "1" -- "*" WasteGoal : creates

class WasteLog {
  - logId: int
  - amount: double
  - wasteType: WasteType
  - goalId: int
  - userId: int
  + updateChallengeProgress(challengeId: int, amount: double): void
  + updateGoalProgress(): void
}

RegisteredUser "1" -- "*" WasteLog : logs

enum WasteType {
  Plastic
  Organic
  Paper
  Metal
  Glass
}

'--------------------------
' Post and Reporting
'--------------------------

class Post {
  - postId: int
  - content: String
  - attachments: List<String>
  - timestamp: Date
  - authorName: String 
  - likes: int
  - comments: List<String>
  + create(content: String, attachments: List<String>): boolean
  + savePost(postId: int): boolean
}

RegisteredUser "1" -- "*" Post : creates
RegisteredUser "1" -- "1" Profile: has

class Report {
  - reportId: int
  - reason: String
  - reportDate: Date
  - status: String
  + resolve(reportId: int): boolean
}

RegisteredUser "1" -- "*" Report : submits
Moderator "1" -- "*" Report : reviews

'--------------------------
' Challenges and Participation
'--------------------------

class Challenge {
  - challengeId: int
  - title: String
  - description: String
  - startDate: Date
  - endDate: Date
  - type: WasteType
  - participants: Map<int, double>
  + addParticipant(userId: int): boolean
  + removeParticipant(userId: int): boolean
  + getLoggedAmounts(userId, amount: double): void
  + updateLoggedAmounts(userId:int, loggedWaste: double): void
  + sendLoggedAmounts(userId:int, leaderboardId: int): double
  + deleteUserProgress(userId: int): int
  + rewardWinners(): void
}

RegisteredUser "1" -- "*" Challenge : participates
Challenge "1" -- "1" Leaderboard: communicates

class Profile {
  - userName: String
  - photo: Image
  - biography: String
  + getPhoto():Image
  + setPhoto(photo:Image):boolean
  + getBiography(): String
  + setBiography(biography:String) :String
}

'--------------------------
' Leaderboard
'--------------------------

class Leaderboard {
  - leaderboardId: int
  - location: String
  - type : WasteType
  - usersList: List<int>
  + updateRanking(userId: String, leaderboardId: int): void
}

Leaderboard "1" -- "*" RegisteredUser : "ranks in"

'--------------------------
' Rewards
'--------------------------

class Reward {
  - rewardId: int
  - description: String
  - pointsRequired: int
  + redeem(userId: int, points:int, rewardId: int): boolean
}

RegisteredUser "1" -- "*" Reward : redeems

'--------------------------
' Badges
'--------------------------

class Badge {
  - badgeId: int
  - description: String
  - criteria: String
}

RegisteredUser "1" -- "*" Badge : earns
WasteGoal "1" -- "1" Badge : awards

'--------------------------
' Notifications
'--------------------------

class Notification {
  - notificationId: int
  - message: String
  - timestamp: Date
  - read: Boolean
  + sendNotification(notificationId: int, userId: int, content: String): boolean
  + markAsRead(notificationId: int): void
}

RegisteredUser "1" -- "*" Notification : receives
```

</details>

