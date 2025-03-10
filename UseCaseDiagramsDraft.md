**Draft 1** by Cengiz Bilal Sarı
![PlantUml](https://github.com/user-attachments/assets/60855f87-6cbb-40d4-8eaa-6d5958ef5535)

**Draft 2** by Ege Tanriverdi
<img width="1064" alt="UseCaseDiagramDraft" src="https://github.com/user-attachments/assets/74950f3c-804b-46cd-a62f-1bc47d0188af" />
```plantuml
@startuml
left to right direction

actor UnregisteredUser as "Unregistered User"
actor RegisteredUser as "Registered User"
actor Moderator as "Moderator"

skinparam usecase {
  BorderColor Black
  BackgroundColor White
  RoundCorner 15
  Margin 20
}

skinparam actorMargin 30
skinparam usecaseMargin 30

rectangle "Identity and Access Management (IAM) System" {
usecase UC11 as "Register"
usecase UC12 as "Set Up Credentials"
usecase UC13 as "Create username"
usecase UC14 as "Create password"
usecase UC15 as "Verify Credentials"
usecase UC21 as "Login"
usecase UC22 as "Enter Username and Password"
usecase UC23 as "Approve Credentials"
usecase UC24 as "Reject Credentials"
}

rectangle "Profile Management System" {
Usecase viewProfile as "View Profile"
usecase up as "Add/Change Profile Picture"
usecase bio as "Add/Change Bio Section"
Usecase display as "Select Badges to Display"
Usecase addText as "Add/Change Descriptive Text"
Usecase set as "Set Waste Management Goals"
Usecase view as "View Goals" 
Usecase selectType as "Select the Goal Type"
Usecase select as "Select Goal"
Usecase log as "Log Waste"
Usecase removeGoal as "Remove Goal"
Usecase visualize as "Visualize Progress"
Usecase seePosts as "See Posted Content"
Usecase deletePosts as "Delete Posted Content"
Usecase logout as "Log Out"
Usecase edit as "Edit Profile"
}

RegisteredUser --> UC21
Moderator --> UC21
UC21 -.> UC22 :<<includes>>
UC22 <-. UC15 :<<extends>>
UC15 <-. UC23 :<<extends>>
UC15 <-. UC24 :<<extends>>

UnregisteredUser --> UC11
UC11 -.> UC12 :<<includes>>
UC12 -.> UC13 :<<includes>>
UC12 -.> UC14 :<<includes>>

RegisteredUser --> viewProfile
bio <-. display :<<extends>>
bio <-. addText :<<extends>>
viewProfile <-. view :<<extends>>
view <-. set :<<extends>>
set -.> selectType :<<includes>>
view <-. select :<<extends>>
select <-. removeGoal:<<extends>>
select <-. visualize :<<extends>>
select <-. log :<<extends>>
viewProfile <-. seePosts :<<extends>>
seePosts <-. deletePosts :<<extends>>
viewProfile <-. logout :<<extends>>
viewProfile <-. edit :<<extends>>
edit <-. bio :<<extends>>
edit <-. up :<<extends>>

rectangle "Community Forum System" {
Usecase scroll as "Scroll Through Feed"
Usecase createpost as "Create a Post"
Usecase post as "Post the Content"
Usecase viewChallange as "View Community Challanges"
Usecase participate as "Join A Community Challange"
Usecase viewLeaderBoard as "View Leaderboard"
Usecase report as "Report A Post"
usecase selectChallange as "Select A Community Challange"
usecase deletePostMod as "Delete Post"
usecase postACommunity as "Start A Community Challange"
}

Moderator --> scroll
Moderator --> viewChallange
RegisteredUser --> viewChallange
RegisteredUser --> report
RegisteredUser --> scroll
UnregisteredUser --> scroll
RegisteredUser --> createpost
Moderator --> deletePostMod
Moderator --> postACommunity

viewChallange <-. selectChallange :<<extends>>
selectChallange <-. viewLeaderBoard :<<extends>>
selectChallange <-. participate :<<extends>>
createpost <-. post :<<extends>>

@enduml
```

**Draft 3** by Serdar Bahar

![usecase-diagram](https://github.com/user-attachments/assets/5d04292f-93c3-480d-80be-18fb0321419b)

(I will upload by UML code)


**Draft 4** by Abdurrahman Arslan

![plantuml-diagram](https://github.com/user-attachments/assets/79275bc4-a0f5-4ff4-99bb-926d50a11c8d)
