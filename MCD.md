```mermaid
classDiagram
    direction LR

    class USER {
        id_utilisateur
        firstname
        lastname
        email
        password_hash
        inscription_date
    }

    class ALBUM {
        id_album
        title
        shared
        created_at
    }

    class PHOTO {
        id_photo
        uuid
        size
        type_mime
        title
        created_at
    }

    class LIEN {
        id_lien
        token
        created_at
        expire_at
    }

    %% Relations Merise reproduites en UML

    %% USER (1) --- (0,n) ALBUM
    USER "1" --> "0..*" ALBUM : POSSEDER

    %% USER (1) --- (0,n) PHOTO
    USER "1" --> "0..*" PHOTO : POSSEDER

    %% ALBUM (1) --- (0,n) LIEN
    ALBUM "1" --> "0..*" LIEN : POSSEDER

    %% ALBUM (0,n) --- (0,n) PHOTO
    ALBUM "0..*" --> "0..*" PHOTO : CONTENIR
```