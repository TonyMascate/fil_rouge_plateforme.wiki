```mermaid
classDiagram
    direction LR

    class Media {
        <<abstract>>
        +id
        +title
        +created_at
    }

    class Photo {
        +uuid
        +size
        +type_mime
    }

    class Album {
        +shared
        +toggleShare()
    }

    class User {
        +id
        +firstname
        +lastname
        +email
    }

    class Lien {
        +token
        +expire_at
        +isExpired()
    }

    Media <|-- Photo
    Media <|-- Album
    User "1" --> "0..*" Album : possede
    User "1" --> "0..*" Photo : possede
    Album "1" --> "0..*" Lien : genere
    Album "0..*" --> "0..*" Photo : contient

```