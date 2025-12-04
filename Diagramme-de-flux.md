```mermaid
flowchart LR
    user[Utilisateur]

    subgraph docker[Docker Stack]
        direction LR
        proxy[Reverse Proxy]
        frontend[Next.js Frontend]
        backend[NestJS API Backend]
        db[(Base de donnees)]
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP pages| frontend
    proxy -->|HTTP API| backend
    frontend -->|HTTP(S) requests| backend
    backend -->|SQL queries| db


```