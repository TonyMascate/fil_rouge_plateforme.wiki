```mermaid
erDiagram

    %% Entités
    USER {
        id_utilisateur
        firstname
        lastname
        email
        password_hash
        inscription_date
    }

    ALBUM {
        id_album
        title
        shared
        created_at
    }

    PHOTO {
        id_photo
        uuid
        size
        type_mime
        title
        created_at
    }

    LIEN {
        id_lien
        token
        created_at
        expire_at
    }

    %% Associations issues du MCD (Merise)
    USER ||--o{ ALBUM : "POSSEDER"
    USER ||--o{ PHOTO : "POSSEDER"

    ALBUM ||--o{ LIEN : "POSSEDER"

    ALBUM ||--o{ PHOTO : "CONTENIR"

```