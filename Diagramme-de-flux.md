```mermaid
flowchart LR
    user[Utilisateur]

    subgraph docker[Docker Stack]
        direction LR
        proxy[Reverse Proxy]
        frontend[Next.js Frontend]
        backend[NestJS Backend API]
        db[(Base de donnees)]
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP web| frontend
    proxy -->|HTTP api| backend
    frontend -->|HTTP requests| backend
    backend -->|SQL queries| db

```