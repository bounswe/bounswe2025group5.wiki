Draft 1 by AHMET ÇAĞDAŞ GİRİT : sequence of updating profile photo
```mermaid
sequenceDiagram
    actor User
    participant Profile
    participant Database

    User->>User: editProfile(flag)
    activate Profile
    User->>Profile: setPhoto(photo)
    Profile-->>User: response

    alt Response: response = True
        activate Database
        Profile->>Database: update data
        Database-->>Profile: response
        deactivate Database
    else Response : response = False
        Profile-->>User: Error: Photo does not meet requirements
        deactivate Profile   
    end
