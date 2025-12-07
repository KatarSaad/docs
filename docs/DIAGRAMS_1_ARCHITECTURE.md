# Architecture Diagrams

## System Architecture
```mermaid
graph TB
    Client[Client Apps] --> Gateway[API Gateway]
    Gateway --> Auth[Auth Module]
    Gateway --> Core[Core Modules]
    
    Core --> Users[Users]
    Core --> Companies[Companies]
    Core --> Leads[Leads]
    Core --> Messages[Messages]
    Core --> Tasks[Tasks]
    Core --> Products[Products]
    Core --> Policies[Policies]
    
    Core --> DB[(PostgreSQL)]
    Core --> Redis[(Redis)]
    Core --> Queue[Bull Queue]
    Core --> WhatsApp[WhatsApp API]
```

## Module Dependencies
```mermaid
graph LR
    Auth --> Users
    Companies --> Users
    Leads --> Companies
    Leads --> Users
    Messages --> Leads
    Messages --> WhatsApp
    Tasks --> Leads
    Products --> Companies
    Policies --> Companies
    Policies --> Users
```

## Request Flow
```mermaid
sequenceDiagram
    Client->>Gateway: HTTP Request
    Gateway->>RateLimit: Check Limits
    RateLimit->>Auth: Validate JWT
    Auth->>Guard: Check Permissions
    Guard->>Controller: Route Request
    Controller->>Service: Business Logic
    Service->>DB: Query Data
    DB-->>Service: Return Data
    Service-->>Controller: Result
    Controller-->>Client: Response
```
