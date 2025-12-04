```mermaid
flowchart LR
    actor(User)

    User --> UC1["Créer un album"]
    User --> UC2["Uploader une photo"]
    User --> UC3["Partager un album"]
    User --> UC4["Générer un lien public"]
    User --> UC5["Gérer ses photos"]
    User --> UC6["Consulter un album partagé"]

    UC3 --> UC4
    UC5 --> UC2

```