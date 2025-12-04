```mermaid
flowchart LR
    user[Utilisateur]

    subgraph docker[Docker Stack]
        direction LR
        proxy[Reverse Proxy]
        web[Next.js Frontend]
        api[NestJS Backend API]
        db[(Base de donnees)]
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP| web
    proxy -->|HTTP API| api
    web -->|Appels API| api
    api -->|Requetes SQL| db


```