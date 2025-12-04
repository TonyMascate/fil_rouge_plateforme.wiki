```mermaid
flowchart LR

    %% ENTITES MERISE
    USER["USER<br>
    ----------------<br>
    id_utilisateur<br>
    firstname<br>
    lastname<br>
    email<br>
    password_hash<br>
    inscription_date"]

    ALBUM["ALBUM<br>
    ----------------<br>
    id_album<br>
    title<br>
    shared<br>
    created_at"]

    PHOTO["PHOTO<br>
    ----------------<br>
    id_photo<br>
    uuid<br>
    size<br>
    type_mime<br>
    title<br>
    created_at"]

    LIEN["LIEN<br>
    ----------------<br>
    id_lien<br>
    token<br>
    created_at<br>
    expire_at"]

    %% ASSOCIATIONS MERISE
    USER -- "POSSEDER<br>1 .. 0,n" --- ALBUM
    USER -- "POSSEDER<br>1 .. 0,n" --- PHOTO
    ALBUM -- "POSSEDER<br>1 .. 0,n" --- LIEN

    %% N..N
    ALBUM -- "CONTENIR<br>0,n .. 0,n" --- PHOTO

```