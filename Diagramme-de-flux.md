```mermaid
flowchart LR
    user[Utilisateur]

    subgraph host[Machine hôte]
        subgraph docker[Docker / Docker Compose]
            direction LR
            proxy[Reverse Proxy Container]
            frontend[Next.js Container]
            backend[NestJS API Container]
            database[(Database Container)]
        end
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP| frontend
    proxy -->|HTTP / API| backend
    frontend -->|API Calls| backend
    backend -->|SQL Query| database

```