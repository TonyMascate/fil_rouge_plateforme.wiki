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

    user --> proxy
    proxy --> frontend
    proxy --> backend
    frontend --> backend
    backend --> db

```