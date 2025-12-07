# Database ERD - Extended Entities

## Communication & Messages
```mermaid
erDiagram
    Company ||--|| WhatsappAccount : configures
    Company ||--o{ Message : sends
    
    Message }o--|| Lead : to
    Message }o--|| User : from
    Message }o--|| File : attachment
    
    Message {
        int id PK
        int companyId FK
        enum channel
        enum status
        string text
        int leadId FK
    }
    
    WhatsappAccount {
        int id PK
        int companyId FK UK
        string phoneNumberId UK
        string accessToken
    }
```

## Catalog (Products & Services)
```mermaid
erDiagram
    Company ||--o{ Category : manages
    Company ||--o{ Product : sells
    Company ||--o{ Service : offers
    
    Category ||--o{ Product : categorizes
    Category ||--o{ Service : categorizes
    Category ||--o{ Category : children
    
    Product {
        int id PK
        int companyId FK
        string name
        decimal price
        int categoryId FK
    }
    
    Service {
        int id PK
        int companyId FK
        string name
        decimal price
        int durationMinutes
    }
```

## Enterprise (Policies & Audit)
```mermaid
erDiagram
    Company ||--o{ Policy : defines
    Company ||--o{ AuditLog : tracks
    
    Policy ||--o{ PolicyStatement : contains
    Policy ||--o{ PolicyUser : applies
    
    User ||--o{ PolicyUser : has
    User ||--o{ AuditLog : actions
    
    Policy {
        int id PK
        int companyId FK
        string name
        enum scope
        int priority
    }
    
    AuditLog {
        int id PK
        int userId FK
        int companyId FK
        string action
        string tablename
    }
```
