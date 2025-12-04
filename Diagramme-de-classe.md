```mermaid
classDiagram
    direction LR

    class Media {
        <<abstract>>
        +id
        +title
        +created_at
        +rename(newTitle)
    }

    class Photo {
        +uuid
        +size
        +type_mime
        +resize()
        +delete()
    }

    class Album {
        +shared
        +addPhoto(photo)
        +removePhoto(photo)
        +share()
        +unshare()
    }

    class User {
        +id
        +firstname
        +lastname
        +email
        +login()
        +logout()
        +createAlbum()
        +uploadPhoto()
    }

    class Lien {
        +token
        +expire_at
        +generate()
        +isExpired()
    }

    Media <|-- Photo
    Media <|-- Album
    User "1" --> "0..*" Album : possede
    User "1" --> "0..*" Photo : possede
    Album "1" --> "0..*" Lien : genere
    Album "0..*" --> "0..*" Photo : contient

```