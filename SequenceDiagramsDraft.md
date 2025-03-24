## "Updating Profile Picture" Sequence by AHMET ÇAĞDAŞ GİRİT
```mermaid
sequenceDiagram
    actor Registered User
    participant Profile
    participant Database

    Registered User->>Registered User: editProfile(flag)
    Registered User->>Profile: setPhoto(photo)
    activate Profile


        Profile->>Database: update data
      activate Database

        Database-->>Profile: response
    deactivate Database
    alt Response: response = True
        Profile-->>Registered User: Your photo is changed !!

    else Response : response = False
        Profile-->>Registered User: Error: Photo does not meet requirements
    end
deactivate Profile


``````


## "Register" Sequence Draft by Cengiz Bilal Sarı

![XP5FJZCn3CNtEONLLJ-flS18NrKaO8sAE819N1Gfamos0-Bsa9bEe65eb_xpVizvsOiYQ-w3CMWrCJm9iHcGrLi_O5HO7UZ5YnAJAxCLeC1Pgrc_HSLd51eNvyAOiWZRNIFjQWrhwj673MGXZjZJ1WOKUK_i_fNJ_1igjSRcl5xYCycGej1_U3ZXRgpDZFPZ_Sqt6BHkTd3486G005](https://github.com/user-attachments/assets/1fa69500-3b70-47c8-81f3-d84d622769b6)
```plantuml
@startuml

actor User
participant "RegisteredUser" as RegisteredUser
participant "Database" as Database

User -> RegisteredUser: Register (email, username, password)
activate RegisteredUser

RegisteredUser -> RegisteredUser: response= PasswordAccuracy(password)

alt response: false
    RegisteredUser --> User: Error: Password does not meet requirements
    deactivate RegisteredUser
else response: true
    RegisteredUser -> Database: addUser(email, username, password)
    activate Database
    Database --> RegisteredUser: databaseResponse
    deactivate Database

    alt databaseResponse: Success
        RegisteredUser --> User: Registration Successful
    else databaseResponse: Failure
        RegisteredUser --> User: Error: Registration Failed
    end
    deactivate RegisteredUser
end
@enduml
```

## "Moderate and Approve Challenge" Sequence Draft by Cengiz Bilal Sarı


```mermaid
sequenceDiagram
    actor Moderator
    participant ModeratorClass as Moderator Class
    participant Database

    Moderator->>ModeratorClass: approveRequestedChallenge(challengeId)
    activate ModeratorClass
    ModeratorClass->>Database: activate(challengeId)
    activate Database
    Database-->>ModeratorClass: status
    deactivate Database


    alt status = 2
        ModeratorClass-->>Moderator: Already active challenge
    else status = 0
        ModeratorClass-->>Moderator: No requested challenge
    else status = 1
        ModeratorClass-->>Moderator: Activated
    end
    deactivate ModeratorClass
```````   

## "Join a Challenge" Sequence Draft by Yusuf Onur Öksüz


```mermaid
sequenceDiagram
    participant User
    participant App
    participant Challenge
    participant Database

    User ->> App: Request to Join Challenge (challengeId)
    App ->> Database: Check if Challenge Exists (challengeId)
    Database -->> App: Challenge Exists? (Yes/No)
    
    alt Challenge Not Found
        App -->> User: Error: Challenge Not Found
    else Challenge Exists
        App ->> Challenge: addParticipant(userId)
        Challenge ->> Database: Store Participant Entry
        Database -->> Challenge: Confirmation
        Challenge -->> App: Success
        App -->> User: Successfully Joined Challenge
    end
```````  

## "Create Post" Sequence by Abdülkerim Kasar

![image](https://github.com/user-attachments/assets/0848343e-ccc5-4e54-8b51-4e3c2264a9ab)


``` plantuml
@startuml
actor "Registered User" as RU
participant "Forum Feed" as FF
participant "Post" as P
database "Database" as DB

RU -> FF: createPost(content, attachments)
activate FF
FF -> P: newPost(content, attachments, timestamp)
activate P
note right of P: Creates a new Post instance with provided data
P -> DB: savePost(post)
activate DB
DB --> P: confirmation (postId)
deactivate DB
P --> FF: return Post instance
deactivate P
FF -> FF: add Post to posts list
FF --> RU: return true (post created)
deactivate FF
@enduml



```


## "Set Waste Management Goals" Sequence by Ahmet Mert Balcı

```mermaid
sequenceDiagram
    participant User
    participant UI as Profile
    participant GC as Goal Controller
    participant DB as Database

    User->>UI: viewGoals(user_id)
    UI->>GC: setGoal(user_id, goal_id, goal_value)
    GC->>GC: checkGoalValidity(goal_id)
    alt Valid Goal
        GC->>DB: updateGoal(userId, goal_id, goal_value)
        alt Database Update Successful
            DB-->>GC: returnStatus(goal_id)
            GC-->>UI: goalSetSuccess(userId, goal_id)
            UI-->>User: displayStatusMessage(user_id)
        else Database Update Fails
            DB-->>GC: returnError("DB error")
            GC-->>UI: goalUpdateFailed(userId, goal_id)
            UI-->>User: displayError("Failed to update goal")
        end
    else Invalid Goal
        GC-->>UI: goalInvalid(userId, goal_id)
        UI-->>User: displayError("Invalid goal")
    end
```````

## Semantic Search by Abdurrahman Arslan
```mermaid
sequenceDiagram
    actor Registered User
    participant ForumFeed as ForumFeed
    participant Wikidata

    Registered User->>ForumFeed: search(prompt)
    activate ForumFeed
    ForumFeed->>Wikidata: semanticSearch(prompt)
    activate Wikidata
    
    alt nothing found
        Wikidata-->>ForumFeed: No result found
        ForumFeed-->>Registered User: display("No result found")
    else result
        Wikidata-->>ForumFeed: Successful
        ForumFeed-->>Registered User: display(results)
    end
    deactivate Wikidata
    
    deactivate ForumFeed

```````

## "Select Badges to Display" Sequence Draft by Ege Tanriverdi
<p align="center">
  <img src="https://github.com/user-attachments/assets/f3e59073-0c1e-478e-804a-6ad39a448784" 
       alt="sequence_diagram_select_badges_to_display" 
       width="750">
</p>



```plantuml
@startuml

actor "Registered User" as RU
participant "Profile" as Profile
participant "Database" as Database

RU -> Profile: selectBadges(badges)
activate Profile
Profile -> Database: saveBadges(badges)
deactivate Profile
activate Database
Database --> Profile: databaseResponse
deactivate Database

alt databaseResponse: Success
    Profile -> Profile: updateDispBadges(badges)
    Profile --> RU: msg: New badges selected for display
else databaseResponse: Failure
    
    Profile --> RU: msg: Error
end
@enduml
```

## "View Leaderboard" Sequence Draft by Serdar Bahar

![sequence_serdar](https://github.com/user-attachments/assets/18360dfc-82ac-4486-b279-1e4b11bb0efd)

```
@startuml

actor "Registered User" as RU
participant "Challenge Controller" as CC
participant "Leaderboard" as LC
participant "Database" as Database

note right of CC: Views challenges
RU -> CC: viewChallenges()
activate CC
CC -> Database: fetchChallenges()
activate Database
Database --> CC: databaseResponse
deactivate Database

alt databaseResponse: Failure
    CC -> RU: error("Try again later.")
else databaseResponse: Success
    CC -> RU: display(challenges)
deactivate CC

note right of CC: Selects a challenge among displayed challenges
RU -> CC: selectChallenge(challengeID)
activate CC
CC -> Database: fetchChallenge(challengeID)
activate Database
Database --> CC: databaseResponse
deactivate Database

alt databaseResponse: Failure
    CC -> RU: error("Try again later.")
else databaseResponse: Success
    CC -> RU: display(challenge)
deactivate CC

note right of CC: Views the leaderboard of the selected challenge
RU -> LC: viewLeaderboard(leaderboardID)
activate LC
LC -> Database: fetchLeaderboard(leaderboardID)
activate Database
Database --> LC: databaseResponse
deactivate Database

alt databaseResponse: Failure
    LC -> RU: error("Try again later.")
else databaseResponse: Success
    LC -> RU: display(leaderboard)
deactivate LC

end
end
end
@enduml
```

## "Log Waste" Sequence Draft by Osman Yusuf Tosun
![a](https://github.com/user-attachments/assets/406b9657-85c9-4fa4-93bc-8cf7a94fcfea)

```
@startuml
actor RegisteredUser
participant "WasteLogManager" as WasteLogManager
participant "Database" as Database

RegisteredUser -> WasteLogManager: LogWaste (wasteAmount, category, unit)
activate WasteLogManager

WasteLogManager -> WasteLogManager: validateWasteEntry(wasteAmount, category, unit)

alt invalid entry
    WasteLogManager --> RegisteredUser: Error: Invalid Waste Data
    deactivate WasteLogManager
else valid entry
    WasteLogManager -> Database: storeWasteLog(wasteAmount, category, unit)
    activate Database
    Database --> WasteLogManager: storageResponse
    deactivate Database

    alt storageResponse: Success
        WasteLogManager --> RegisteredUser: Waste Log Successful
    else storageResponse: Failure
        WasteLogManager --> RegisteredUser: Error: Logging Failed
    end
    deactivate WasteLogManager
end
@enduml
```