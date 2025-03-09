### Draft 1 by Abdülkerim Kasar

![image](https://github.com/user-attachments/assets/80b7bd32-185d-46c4-bc08-f2e8dc8995cc)


Here is the full PlantUML Code:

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