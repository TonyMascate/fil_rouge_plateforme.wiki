```mermaid
erDiagram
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

    USER ||--o{ ALBUM : "possède"
    USER ||--o{ PHOTO : "possède"
    ALBUM ||--o{ LIEN : "possède"
    ALBUM ||--o{ PHOTO_ALBUM : ""
    PHOTO ||--o{ PHOTO_ALBUM : ""
    ALBUM ||--o{ PHOTO : "contient"
