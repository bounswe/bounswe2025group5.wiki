Draft 1 by AHMET ÇAĞDAŞ GİRİT : sequence of updating profile photo
```mermaid
sequenceDiagram
    actor User
    participant Profile
    participant Database

    User->>User: editProfile(flag)
    User->>Profile: setPhoto(photo)
    activate Profile


        Profile->>Database: update data
      activate Database

        Database-->>Profile: response
    deactivate Database
    alt Response: response = True
        Profile-->>User: Your photo is changed !!

    else Response : response = False
        Profile-->>User: Error: Photo does not meet requirements
    end
deactivate Profile