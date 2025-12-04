```mermaid
classDiagram
    direction LR

    class Media {
        <<abstract>>
        +title: string
        +createdAt: \DateTime
        +rename(newTitle)
    }

    class Photo {
        +uuid: string
        +size: float
        +typeMime: string
    }

    class Album {
        +id: int
        +title: string
        +shared: bool
        +createdAt: \DateTime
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
    }

    Media <|-- Photo
    User "1" --> "0..*" Album
    User "1" --> "0..*" Photo
    Album "1" --> "0..*" Lien
    Album "0..*" --> "0..*" Photo

```