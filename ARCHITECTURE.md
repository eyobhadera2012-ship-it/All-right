```mermaid
    graph LR
        A[Client] --> B{Load Balancer}
        B --> C[Web Server 1]
        B --> D[Web Server 2]
        C --> E[Application Server]
        D --> E
        E --> F[Database]
```