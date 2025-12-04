```mermaid
classDiagram
    direction LR

    class Media {
        <<abstract>>
        +title: string
        +createdAt: \DateTime
    }

    class Photo {
        +uuid: string
        +size: float
        +typeMime: string
    }

    class Album {
        +shared: bool
        +addPhoto(photo)
        +removePhoto(photo)
        +toggleShare()
    }

    class User {
        +id: int
        +firstname: string
        +lastname: string
        +email: string
        +passwordHash: string
        +inscriptionDate: \DateTime
    }

    class Lien {
        +id: int
        +token: string
        +createdAt: \DateTime
        +expireAt: \DateTime
        +isExpired()
    }

    Media <|-- Photo
    Media <|-- Album

    User "1" --> "0..*" Album : possede
    User "1" --> "0..*" Photo : possede
    Album "1" --> "0..*" Lien : genere
    Album "0..*" --> "0..*" Photo : contient

```