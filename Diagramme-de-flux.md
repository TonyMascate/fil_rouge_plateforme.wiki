```mermaid
flowchart LR
    user[Utilisateur]

    subgraph docker[Docker Stack]
        direction LR
        proxy[Reverse Proxy]
        frontend[Next.js Frontend]
        backend[NestJS Backend]
        db[(Database)]
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP_web| frontend
    proxy -->|HTTP_api| backend
    frontend -->|HTTP_api| backend
    backend -->|SQL| db


```