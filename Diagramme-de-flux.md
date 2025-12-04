```mermaid
flowchart LR
    user[Utilisateur<br/>(navigateur web)]
    
    subgraph docker[Stack Docker]
        direction LR
        
        proxy[Reverse Proxy<br/>(NGINX / Traefik)]
        web[Next.js<br/>Frontend Web]
        api[NestJS<br/>API Backend]
        db[(Base de données<br/>SQL)]
    end

    user -->|HTTPS| proxy
    proxy -->|HTTP / HTTPS| web
    proxy -->|HTTP / HTTPS (API)| api
    web -->|HTTP REST / GraphQL| api
    api -->|SQL / ORM| db

```