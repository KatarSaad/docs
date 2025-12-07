# MERMAID DIAGRAMS — Summary & Extracts

> Purpose: concise index of Mermaid diagrams, recommended usages, and key extracted diagrams for quick reference in developer docs and architecture discussions.

## Diagram Index (priority order)
1. System Architecture (global call flows, infra)
2. Database ERD - Phase 1: Core Foundation
3. Database ERD - Phase 2: Communication
4. Multi-Tenancy Data Isolation
5. Lead Lifecycle Flow
6. Authentication Flow
7. WhatsApp Message Flow
8. CI/CD Pipeline
9. Module Dependency Graph
10. Data Flow and Event-Driven Architecture

Use the numbered index above to reference diagrams in design reviews and PRs.

---

## Extract: System Architecture
```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App]
        MOBILE[Mobile App]
        API_CLIENT[Third-party APIs]
    end
    
    subgraph "API Gateway"
        NGINX[NGINX/Load Balancer]
        RATE_LIMIT[Rate Limiter]
        AUTH_MW[Auth Middleware]
    end
    
    subgraph "Application Layer"
        NESTJS[NestJS Application]
        
        subgraph "Core Modules"
            USERS[Users Module]
            COMPANIES[Companies Module]
            LEADS[Leads Module]
            MESSAGES[Messages Module]
            TASKS[Tasks Module]
            PRODUCTS[Products Module]
        end
        
        subgraph "Core Services"
            CACHE[Cache Service]
            EVENTS[Event Bus]
            CRYPTO[Crypto Service]
            VALIDATION[Validation]
        end
    end
    
    subgraph "Infrastructure Layer"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis Cache)]
        BULL[Bull Queue]
        S3[AWS S3]
        SMTP[Email SMTP]
        WHATSAPP[WhatsApp API]
    end
    
    WEB --> NGINX
    MOBILE --> NGINX
    API_CLIENT --> NGINX
    
    NGINX --> RATE_LIMIT
    RATE_LIMIT --> AUTH_MW
    AUTH_MW --> NESTJS
    
    NESTJS --> USERS
    NESTJS --> COMPANIES
    NESTJS --> LEADS
    NESTJS --> MESSAGES
    NESTJS --> TASKS
    NESTJS --> PRODUCTS
    
    USERS --> CACHE
    COMPANIES --> CACHE
    LEADS --> EVENTS
    MESSAGES --> EVENTS
    
    NESTJS --> POSTGRES
    CACHE --> REDIS
    EVENTS --> BULL
    MESSAGES --> WHATSAPP
    MESSAGES --> SMTP
    PRODUCTS --> S3
```

---

## Extract: DB ERD — Phase 1 (Core Foundation)
```mermaid
erDiagram
    Company ||--o{ CompanyUser : has
    Company ||--o{ Lead : owns
    Company ||--o{ Campaign : runs
    Company ||--o{ Task : manages
    Company ||--o{ Message : sends
    Company ||--|| Address : "has address"
    Company ||--|| Image : "has logo"
    Company ||--|| WhatsappAccount : "has account"
    
    User ||--o{ CompanyUser : "member of"
    User ||--o{ Task : "owns/assigned"
    User ||--o{ Appointment : owns
    User ||--o{ Message : sends
    User ||--|| Address : "has address"
    User ||--|| Image : "has avatar"
    
    Lead ||--o{ Task : generates
    Lead ||--o{ Appointment : schedules
    Lead ||--o{ Message : receives
    Lead }o--|| Campaign : "from campaign"
    Lead }o--|| LeadForm : "from form"
    Lead }o--|| User : "assigned to"
```

---

## Extract: Multi-Tenancy
```mermaid
graph TB
    subgraph "Tenant 1: Company A"
        C1[Company A]
        U1[Users A]
        L1[Leads A]
        M1[Messages A]
    end
    
    subgraph "Tenant 2: Company B"
        C2[Company B]
        U2[Users B]
        L2[Leads B]
        M2[Messages B]
    end
    
    subgraph "Shared Infrastructure"
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end
    
    C1 --> DB
    U1 --> DB
    L1 --> DB
    M1 --> DB
    
    C2 --> DB
    U2 --> DB
    L2 --> DB
    M2 --> DB
    
    C1 -.->|Isolated| CACHE
    C2 -.->|Isolated| CACHE
```

---

## Extract: Lead Lifecycle Flow
```mermaid
stateDiagram-v2
    [*] --> NEW: Lead Captured
    NEW --> CONTACTED: Sales Rep Reaches Out
    NEW --> DISQUALIFIED: Not Qualified
    CONTACTED --> QUALIFIED: Interest Confirmed
    CONTACTED --> DISQUALIFIED: No Interest
    QUALIFIED --> CONVERTED: Deal Closed
    QUALIFIED --> DISQUALIFIED: Lost Deal
    CONVERTED --> [*]: Customer Created
    DISQUALIFIED --> [*]: Archived
```

---

## Extract: Authentication Flow
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant AuthService
    participant Database
    participant Redis
    
    Client->>API: POST /auth/login {email, password}
    API->>AuthService: validateCredentials()
    AuthService->>Database: findUser(email)
    Database-->>AuthService: User data
    AuthService->>AuthService: verifyPassword()
    
    alt Valid Credentials
        AuthService->>AuthService: generateJWT()
        AuthService->>Redis: storeRefreshToken()
        AuthService-->>API: {accessToken, refreshToken}
        API-->>Client: 200 OK {tokens, user}
    else Invalid Credentials
        AuthService-->>API: Unauthorized
        API-->>Client: 401 Unauthorized
    end
```

---

## Usage Notes & Best Practices
- Reference MERMAID_DIAGRAMS.md for full set of 20 diagrams when deep-diving.  
- Use MERMAID_SUMMARY for quick visual references in PRs and architecture discussions.  
- When editing diagrams, keep IDs and table names aligned with Prisma schema for consistency.

_Last updated: auto-generated from CXUP-BACKEND/MERMAID_DIAGRAMS.md on creation._
