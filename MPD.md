```mermaid
erDiagram
    %% rangée 1
    USER
    ALBUM
    PHOTO
    LIEN

    %% rangée 2 (association)
    PHOTO_ALBUM

    USER ||--o{ ALBUM : possede
    USER ||--o{ PHOTO : possede
    ALBUM ||--o{ LIEN : possede
    ALBUM ||--o{ PHOTO_ALBUM : ""
    PHOTO ||--o{ PHOTO_ALBUM : ""
    
    USER {
        INT id_utilisateur PK
        VARCHAR firstname
        VARCHAR lastname
        VARCHAR email
        VARCHAR password_hash
        DATETIME inscription_date
    }
    ...
```