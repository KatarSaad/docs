# Database ERD - Core Entities

## Phase 1: Foundation
```mermaid
erDiagram
    Company ||--o{ CompanyUser : has
    Company ||--o{ Lead : owns
    Company ||--o{ Campaign : runs
    Company ||--o{ Task : manages
    Company ||--|| Address : has
    Company ||--|| Image : logo
    
    User ||--o{ CompanyUser : member
    User ||--|| Address : has
    User ||--|| Image : avatar
    User ||--o{ Lead : assigned
    User ||--o{ Task : owns
    
    Lead }o--|| Campaign : from
    Lead }o--|| LeadForm : from
    Lead ||--o{ Task : generates
    Lead ||--o{ Message : receives
    
    Company {
        int id PK
        string pubkey UK
        string name
        int addressId FK
    }
    
    User {
        int id PK
        string pubkey UK
        string phone UK
        string email UK
        enum role
    }
    
    Lead {
        int id PK
        string pubkey UK
        int companyId FK
        string firstName
        string phone
        enum status
    }
```

## Multi-Tenancy
```mermaid
graph TB
    subgraph Tenant1[Company A]
        C1[Company] --> U1[Users]
        C1 --> L1[Leads]
        C1 --> M1[Messages]
    end
    
    subgraph Tenant2[Company B]
        C2[Company] --> U2[Users]
        C2 --> L2[Leads]
        C2 --> M2[Messages]
    end
    
    DB[(PostgreSQL)]
    
    Tenant1 --> DB
    Tenant2 --> DB
```
