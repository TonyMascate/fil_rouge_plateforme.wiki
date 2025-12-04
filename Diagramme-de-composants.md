```mermaid
classDiagram
    direction LR

    class NextJsApp {
        <<component>>
        Pages React
        AppRouter
        SSR_SSG
    }

    class NestJsApi {
        <<component>>
        Controllers
        Services
        Repositories
    }

    class Database {
        <<database>>
        Tables
        Indexes
        Constraints
    }

    class ReverseProxy {
        <<component>>
        Routing
        TLS_termination
    }

    class BrowserClient {
        <<external>>
        HTTP_client
    }

    BrowserClient --> ReverseProxy : HTTP(S)
    ReverseProxy --> NextJsApp : Web
    ReverseProxy --> NestJsApi : API
    NextJsApp --> NestJsApi : fetch_API
    NestJsApi --> Database : SQL

```