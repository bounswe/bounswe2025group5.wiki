Draft 1 by AHMET ÇAĞDAŞ GİRİT : sequence of updating profile photo
```mermaid
sequenceDiagram
    actor User
    participant Profile
    participant Database

    User->>User: editProfile(flag)
    User->>Profile: setPhoto(photo)
    Profile-->>User: response

    alt Response: response = True
        Profile->>Database: update data
        Database-->>Profile: response
    else Response : response = False
        Profile-->>User: Error: Photo does not meet requirements
    end

