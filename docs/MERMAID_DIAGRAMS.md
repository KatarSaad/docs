# 📊 CXUP CRM - Complete Mermaid Diagrams

> **Purpose:** Visual documentation for architecture, database, flows, and processes

---

## 1. System Architecture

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

## 2. Database ERD - Phase 1: Core Foundation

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
    
    Company {
        int id PK
        string pubkey UK
        string name
        int addressId FK
        int imageId FK
        datetime createdAt
    }
    
    User {
        int id PK
        string pubkey UK
        string firstName
        string lastName
        string phone UK
        string email UK
        string password
        enum role
        datetime createdAt
    }
    
    Lead {
        int id PK
        string pubkey UK
        int companyId FK
        string firstName
        string lastName
        string phone
        string email
        enum status
        int assigneeUserId FK
        datetime createdAt
    }
```

---

## 3. Database ERD - Phase 2: Communication

```mermaid
erDiagram
    Company ||--o{ Message : sends
    Company ||--|| WhatsappAccount : configures
    
    Message }o--|| Lead : "to lead"
    Message }o--|| User : "sent by"
    Message }o--|| File : "has attachment"
    
    User ||--o{ Mail : sends
    User ||--o{ Sms : sends
    
    Message {
        int id PK
        string pubkey UK
        int companyId FK
        enum channel
        enum type
        enum status
        string chatRef
        string text
        int fileId FK
        int senderUserId FK
        int leadId FK
        datetime createdAt
    }
    
    WhatsappAccount {
        int id PK
        string pubkey UK
        int companyId FK UK
        string phoneNumberId UK
        string businessPhone
        string accessToken
        datetime createdAt
    }
    
    File {
        int id PK
        string pubkey UK
        int companyId FK
        string filename
        string path
        string mimetype
        int size
        datetime createdAt
    }
```

---

## 4. Database ERD - Phase 3: Catalog

```mermaid
erDiagram
    Company ||--o{ Category : manages
    Company ||--o{ Product : sells
    Company ||--o{ Service : offers
    
    Category ||--o{ Product : categorizes
    Category ||--o{ Service : categorizes
    Category ||--o{ Category : "has children"
    
    Category {
        int id PK
        string pubkey UK
        int companyId FK
        string name
        enum kind
        int parentId FK
        datetime createdAt
    }
    
    Product {
        int id PK
        string pubkey UK
        int companyId FK
        string name
        string description
        decimal price
        string currency
        int categoryId FK
        datetime createdAt
    }
    
    Service {
        int id PK
        string pubkey UK
        int companyId FK
        string name
        string code
        decimal price
        int durationMinutes
        int categoryId FK
        datetime createdAt
    }
```

---

## 5. Database ERD - Phase 4: Enterprise Features

```mermaid
erDiagram
    Company ||--o{ Policy : defines
    Company ||--o{ AuditLog : tracks
    
    Policy ||--o{ PolicyStatement : contains
    Policy ||--o{ PolicyUser : "applies to"
    
    User ||--o{ PolicyUser : "has policies"
    User ||--o{ AuditLog : "actions logged"
    
    ActionLimit ||--o{ ActionAttempt : tracks
    ActionLimit ||--o{ ActionBlock : creates
    
    SystemSetting ||--o{ SettingHistory : "has history"
    
    Policy {
        int id PK
        string pubkey UK
        int companyId FK
        string name
        enum scope
        enum role
        int priority
        boolean disabled
        datetime createdAt
    }
    
    ActionLimit {
        string id PK
        string action UK
        enum scope
        int maxAttempts
        int windowMs
        boolean isActive
        datetime createdAt
    }
    
    AuditLog {
        int id PK
        string pubkey UK
        int userId FK
        int companyId FK
        string action
        string tablename
        int recordId
        datetime createdAt
    }
```

---

## 6. Multi-Tenancy Data Isolation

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
    
    style C1 fill:#e1f5ff
    style U1 fill:#e1f5ff
    style L1 fill:#e1f5ff
    style M1 fill:#e1f5ff
    
    style C2 fill:#fff4e1
    style U2 fill:#fff4e1
    style L2 fill:#fff4e1
    style M2 fill:#fff4e1
```

---

## 7. Lead Lifecycle Flow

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
    
    note right of NEW
        Source: Campaign, Form, Manual
        Auto-assign to sales rep
    end note
    
    note right of CONTACTED
        Activities: Call, Email, WhatsApp
        Track engagement
    end note
    
    note right of QUALIFIED
        Create tasks & appointments
        Move to pipeline
    end note
```

---

## 8. Authentication Flow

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
    
    Note over Client,Redis: Subsequent Requests
    
    Client->>API: GET /users (Authorization: Bearer token)
    API->>AuthService: validateToken()
    AuthService->>Redis: checkTokenBlacklist()
    
    alt Valid Token
        Redis-->>AuthService: Token valid
        AuthService-->>API: User context
        API->>Database: fetchData()
        Database-->>API: Data
        API-->>Client: 200 OK {data}
    else Invalid/Expired Token
        AuthService-->>API: Unauthorized
        API-->>Client: 401 Unauthorized
    end
```

---

## 9. Authorization Flow (RBAC + ABAC)

```mermaid
graph TB
    REQUEST[Incoming Request] --> JWT_GUARD{JWT Valid?}
    
    JWT_GUARD -->|No| REJECT_401[401 Unauthorized]
    JWT_GUARD -->|Yes| EXTRACT_USER[Extract User Context]
    
    EXTRACT_USER --> ROLES_GUARD{Has Required Role?}
    
    ROLES_GUARD -->|No| REJECT_403[403 Forbidden]
    ROLES_GUARD -->|Yes| POLICY_GUARD{Check Policies}
    
    POLICY_GUARD --> LOAD_POLICIES[Load User Policies]
    LOAD_POLICIES --> EVAL_STATEMENTS[Evaluate Statements]
    
    EVAL_STATEMENTS --> CHECK_EFFECT{Effect = Allow?}
    CHECK_EFFECT -->|No| REJECT_403
    CHECK_EFFECT -->|Yes| ACTION_LIMIT{Check Rate Limit}
    
    ACTION_LIMIT --> CHECK_ATTEMPTS[Check Attempts]
    CHECK_ATTEMPTS --> WITHIN_LIMIT{Within Limit?}
    
    WITHIN_LIMIT -->|No| REJECT_429[429 Too Many Requests]
    WITHIN_LIMIT -->|Yes| ALLOW[Allow Request]
    
    ALLOW --> CONTROLLER[Execute Controller]
    CONTROLLER --> RESPONSE[Return Response]
```

---

## 10. WhatsApp Message Flow

```mermaid
sequenceDiagram
    participant Lead
    participant WhatsApp
    participant Webhook
    participant MessageService
    participant Database
    participant Queue
    participant User
    
    Lead->>WhatsApp: Sends Message
    WhatsApp->>Webhook: POST /whatsapp/webhook
    Webhook->>MessageService: processIncoming()
    
    MessageService->>Database: findOrCreateLead()
    MessageService->>Database: saveMessage()
    MessageService->>Queue: enqueueNotification()
    
    Queue->>User: Push Notification
    
    Note over User: Sales Rep Responds
    
    User->>MessageService: POST /messages/send
    MessageService->>Database: saveMessage()
    MessageService->>WhatsApp: Send via API
    WhatsApp->>Lead: Delivers Message
    
    WhatsApp->>Webhook: Status Update (delivered/read)
    Webhook->>MessageService: updateStatus()
    MessageService->>Database: updateMessage()
```

---

## 11. Task Management Flow

```mermaid
graph LR
    CREATE[Create Task] --> ASSIGN[Assign to User]
    ASSIGN --> TODO[Status: TODO]
    
    TODO --> IN_PROGRESS[Status: IN_PROGRESS]
    TODO --> BLOCKED[Status: BLOCKED]
    
    IN_PROGRESS --> DONE[Status: DONE]
    IN_PROGRESS --> BLOCKED
    
    BLOCKED --> IN_PROGRESS
    BLOCKED --> CANCELED[Status: CANCELED]
    
    DONE --> COMPLETE[Task Complete]
    CANCELED --> ARCHIVE[Archived]
    
    TODO -.->|Reminder| NOTIFY[Send Notification]
    IN_PROGRESS -.->|Overdue| ESCALATE[Escalate to Manager]
```

---

## 12. Module Dependency Graph

```mermaid
graph TD
    APP[AppModule] --> CONFIG[ConfigModule]
    APP --> CORE[CoreModule]
    APP --> UTILS[CoreUtilsModule]
    APP --> PRISMA[PrismaModule]
    
    APP --> USERS[UsersModule]
    APP --> COMPANIES[CompaniesModule]
    APP --> LEADS[LeadsModule]
    APP --> MESSAGES[MessagesModule]
    APP --> TASKS[TasksModule]
    APP --> PRODUCTS[ProductsModule]
    
    USERS --> CORE
    USERS --> PRISMA
    
    COMPANIES --> CORE
    COMPANIES --> PRISMA
    
    LEADS --> CORE
    LEADS --> PRISMA
    LEADS --> MESSAGES
    
    MESSAGES --> CORE
    MESSAGES --> PRISMA
    MESSAGES --> WHATSAPP[WhatsappModule]
    
    TASKS --> CORE
    TASKS --> PRISMA
    TASKS --> LEADS
    
    PRODUCTS --> CORE
    PRODUCTS --> PRISMA
    
    style CORE fill:#4CAF50
    style UTILS fill:#4CAF50
    style PRISMA fill:#2196F3
```

---

## 13. Request/Response Flow

```mermaid
graph LR
    CLIENT[Client Request] --> MW1[Logging Middleware]
    MW1 --> MW2[CORS Middleware]
    MW2 --> MW3[Helmet Security]
    MW3 --> GUARD1[JWT Auth Guard]
    
    GUARD1 --> GUARD2[Roles Guard]
    GUARD2 --> GUARD3[Action Limit Guard]
    
    GUARD3 --> INTERCEPTOR1[Logging Interceptor]
    INTERCEPTOR1 --> PIPE[Validation Pipe]
    
    PIPE --> CONTROLLER[Controller Method]
    CONTROLLER --> SERVICE[Service Layer]
    SERVICE --> REPO[Repository/Prisma]
    
    REPO --> DB[(Database)]
    DB --> REPO
    
    REPO --> SERVICE
    SERVICE --> CONTROLLER
    
    CONTROLLER --> INTERCEPTOR2[Transform Interceptor]
    INTERCEPTOR2 --> FILTER{Exception?}
    
    FILTER -->|Yes| ERROR_FILTER[Exception Filter]
    FILTER -->|No| SUCCESS[Success Response]
    
    ERROR_FILTER --> CLIENT
    SUCCESS --> CLIENT
```

---

## 14. CI/CD Pipeline

```mermaid
graph LR
    COMMIT[Git Commit] --> PUSH[Push to GitHub]
    PUSH --> TRIGGER[Trigger CI/CD]
    
    TRIGGER --> LINT[ESLint Check]
    LINT --> TEST[Run Tests]
    TEST --> BUILD[Build Application]
    
    BUILD --> DOCKER[Build Docker Image]
    DOCKER --> SCAN[Security Scan]
    
    SCAN --> PUSH_REGISTRY[Push to Registry]
    PUSH_REGISTRY --> DEPLOY_STAGING[Deploy to Staging]
    
    DEPLOY_STAGING --> E2E[E2E Tests]
    E2E --> APPROVE{Manual Approval}
    
    APPROVE -->|Yes| DEPLOY_PROD[Deploy to Production]
    APPROVE -->|No| ROLLBACK[Rollback]
    
    DEPLOY_PROD --> HEALTH[Health Check]
    HEALTH --> MONITOR[Monitor Metrics]
```

---

## 15. Testing Strategy Pyramid

```mermaid
graph TB
    subgraph "Testing Pyramid"
        E2E[E2E Tests - 10%<br/>Full user journeys]
        INTEGRATION[Integration Tests - 30%<br/>Module interactions]
        UNIT[Unit Tests - 60%<br/>Individual functions]
    end
    
    E2E --> INTEGRATION
    INTEGRATION --> UNIT
    
    style E2E fill:#ff6b6b
    style INTEGRATION fill:#ffd93d
    style UNIT fill:#6bcf7f
```

---

## 16. Data Flow Diagram

```mermaid
graph TB
    USER[User/Client] -->|HTTP Request| API[API Gateway]
    API -->|Authenticated| APP[Application Layer]
    
    APP -->|Query| CACHE{Cache Hit?}
    CACHE -->|Yes| RETURN[Return Cached Data]
    CACHE -->|No| DB_QUERY[Query Database]
    
    DB_QUERY --> DB[(PostgreSQL)]
    DB --> TRANSFORM[Transform Data]
    TRANSFORM --> CACHE_STORE[Store in Cache]
    CACHE_STORE --> RETURN
    
    APP -->|Write| VALIDATE[Validate Data]
    VALIDATE --> DB_WRITE[Write to Database]
    DB_WRITE --> DB
    DB_WRITE --> EVENT[Emit Event]
    EVENT --> QUEUE[Message Queue]
    QUEUE --> WORKER[Background Worker]
    
    WORKER --> NOTIFY[Send Notification]
    WORKER --> AUDIT[Audit Log]
    WORKER --> EXTERNAL[External API]
    
    RETURN --> API
    API --> USER
```

---

## 17. Deployment Architecture

```mermaid
graph TB
    subgraph "Load Balancer"
        LB[NGINX Load Balancer]
    end
    
    subgraph "Application Servers"
        APP1[NestJS Instance 1]
        APP2[NestJS Instance 2]
        APP3[NestJS Instance 3]
    end
    
    subgraph "Data Layer"
        MASTER[(PostgreSQL Master)]
        REPLICA1[(PostgreSQL Replica 1)]
        REPLICA2[(PostgreSQL Replica 2)]
        REDIS[(Redis Cluster)]
    end
    
    subgraph "External Services"
        S3[AWS S3]
        SES[AWS SES]
        WHATSAPP[WhatsApp API]
    end
    
    LB --> APP1
    LB --> APP2
    LB --> APP3
    
    APP1 --> MASTER
    APP2 --> MASTER
    APP3 --> MASTER
    
    APP1 --> REPLICA1
    APP2 --> REPLICA2
    APP3 --> REPLICA1
    
    APP1 --> REDIS
    APP2 --> REDIS
    APP3 --> REDIS
    
    APP1 --> S3
    APP2 --> SES
    APP3 --> WHATSAPP
    
    MASTER -.->|Replication| REPLICA1
    MASTER -.->|Replication| REPLICA2
```

---

## 18. Event-Driven Architecture

```mermaid
graph LR
    subgraph "Event Publishers"
        USER_SVC[User Service]
        LEAD_SVC[Lead Service]
        MSG_SVC[Message Service]
    end
    
    subgraph "Event Bus"
        EMITTER[Event Emitter]
    end
    
    subgraph "Event Subscribers"
        AUDIT[Audit Logger]
        NOTIFY[Notification Service]
        ANALYTICS[Analytics Service]
        WEBHOOK[Webhook Service]
    end
    
    USER_SVC -->|user.created| EMITTER
    LEAD_SVC -->|lead.converted| EMITTER
    MSG_SVC -->|message.received| EMITTER
    
    EMITTER -->|Subscribe| AUDIT
    EMITTER -->|Subscribe| NOTIFY
    EMITTER -->|Subscribe| ANALYTICS
    EMITTER -->|Subscribe| WEBHOOK
    
    AUDIT --> DB[(Audit Logs)]
    NOTIFY --> QUEUE[Notification Queue]
    ANALYTICS --> METRICS[(Metrics DB)]
    WEBHOOK --> EXTERNAL[External Systems]
```

---

## 19. Development Phases Timeline

```mermaid
gantt
    title CXUP CRM Development Phases
    dateFormat YYYY-MM-DD
    section Phase 1: Foundation
    Core Models (User, Company, Auth)           :done, p1, 2024-01-01, 30d
    Multi-tenancy Setup                         :done, p1a, 2024-01-15, 15d
    section Phase 2: Lead Management
    Lead & Campaign Models                      :done, p2, 2024-02-01, 20d
    Lead Forms Integration                      :done, p2a, 2024-02-15, 15d
    section Phase 3: Communication
    WhatsApp Integration                        :active, p3, 2024-03-01, 25d
    Email & SMS                                 :p3a, 2024-03-15, 20d
    section Phase 4: Task Management
    Tasks & Appointments                        :p4, 2024-04-01, 20d
    Notifications                               :p4a, 2024-04-15, 15d
    section Phase 5: Catalog
    Products & Services                         :p5, 2024-05-01, 20d
    Categories                                  :p5a, 2024-05-15, 10d
    section Phase 6: Enterprise
    Action Limits & Feature Flags               :p6, 2024-06-01, 15d
    Policies & Audit                            :p6a, 2024-06-10, 20d
```

---

## 20. Database Schema Evolution

```mermaid
graph LR
    PHASE1[Phase 1: Core<br/>Users, Companies<br/>Auth, Address] --> PHASE2[Phase 2: Leads<br/>Leads, Campaigns<br/>Forms, UTM]
    
    PHASE2 --> PHASE3[Phase 3: Communication<br/>Messages, WhatsApp<br/>Email, SMS]
    
    PHASE3 --> PHASE4[Phase 4: Tasks<br/>Tasks, Appointments<br/>Notifications, Events]
    
    PHASE4 --> PHASE5[Phase 5: Catalog<br/>Products, Services<br/>Categories]
    
    PHASE5 --> PHASE6[Phase 6: Enterprise<br/>Action Limits<br/>Policies, Audit]
    
    style PHASE1 fill:#4CAF50
    style PHASE2 fill:#2196F3
    style PHASE3 fill:#FF9800
    style PHASE4 fill:#9C27B0
    style PHASE5 fill:#F44336
    style PHASE6 fill:#607D8B
```

---

**Total Diagrams:** 20  
**Categories:** Architecture (5), Database (5), Flows (6), Development (4)  
**Format:** Mermaid.js (GitHub/GitLab compatible)
