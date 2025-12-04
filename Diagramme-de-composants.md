```mermaid
classDiagram
    direction LR

    class "NextJsApp" {
        <<component>>
        +Pages React
        +App Router / API Routes
        +SSR / SSG
    }

    class "NestJsApi" {
        <<component>>
        +Controllers
        +Services
        +Repositories
    }

    class "Database" {
        <<database>>
        +Tables
        +Indexes
        +Constraints
    }

    class "ReverseProxy" {
        <<component>>
        +Routing
        +TLS termination
        +Static assets
    }

    class "BrowserClient" {
        <<external>>
        +HTTP client
        +Fetch / Axios
    }

    BrowserClient --> ReverseProxy : HTTP(S)
    ReverseProxy --> NextJsApp : HTTP(S)
    ReverseProxy --> NestJsApi : HTTP(S) API
    NextJsApp --> NestJsApi : Appels API
    NestJsApi --> Database : Requêtes SQL / ORM

```