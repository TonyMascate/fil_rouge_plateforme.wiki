```mermaid
erDiagram
    %% rangée 1 : disposition horizontale
    USER
    ALBUM
    PHOTO
    LIEN

    %% rangée 2 : table associative
    PHOTO_ALBUM

    %% Relations
    USER ||--o{ ALBUM : possede
    USER ||--o{ PHOTO : possede
    ALBUM ||--o{ LIEN : possede
    ALBUM ||--o{ PHOTO_ALBUM : contient
    PHOTO ||--o{ PHOTO_ALBUM : appartient

    %% Tables
    USER {
        INT id_utilisateur PK
        VARCHAR firstname
        VARCHAR lastname
        VARCHAR email
        VARCHAR password_hash
        DATETIME inscription_date
    }

    ALBUM {
        INT id_album PK
        INT id_utilisateur FK
        VARCHAR title
        BOOLEAN shared
        DATETIME created_at
    }

    PHOTO {
        INT id_photo PK
        INT id_utilisateur FK
        VARCHAR uuid
        FLOAT size
        VARCHAR type_mime
        VARCHAR title
        DATETIME created_at
    }

    LIEN {
        INT id_lien PK
        INT album_id FK
        VARCHAR uuid
        DATETIME created_at
        DATETIME expire_at
    }

    PHOTO_ALBUM {
        INT id_album PK, FK
        INT id_photo PK, FK
    }

```