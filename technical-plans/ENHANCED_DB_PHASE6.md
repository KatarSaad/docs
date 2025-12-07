# 🏗️ CXUP CRM - ENHANCED DATABASE ARCHITECTURE
## PHASE 6: CUSTOMIZATION & SETTINGS (ENTERPRISE-LEVEL)

> **Flexible Configuration | White-Label | Multi-Language | Role-Based Access**

---

## 📋 PHASE 6 OVERVIEW

### Core Deliverables
✅ **Custom Fields** - Dynamic field extensions  
✅ **Custom Objects** - User-defined entities  
✅ **Page Layouts** - Configurable UI  
✅ **Permissions** - Granular access control  
✅ **Branding** - White-label customization  
✅ **Localization** - Multi-language support  
✅ **Integrations** - Third-party connections  
✅ **API Keys** - Secure access management

---

## 🎯 ENTITY 1: CUSTOM FIELDS

### Purpose
Dynamic field extensions for any entity without schema changes.

### Schema

```prisma
model CustomField {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])

  entityType      CustomFieldEntityEnum
  fieldName       String
  fieldLabel      String
  fieldType       CustomFieldTypeEnum
  
  description     String?  @db.Text
  helpText        String?
  placeholder     String?
  
  isRequired      Boolean @default(false)
  isUnique        Boolean @default(false)
  isSearchable    Boolean @default(false)
  isVisible       Boolean @default(true)
  
  // Validation
  minLength       Int?
  maxLength       Int?
  minValue        Decimal? @db.Decimal(15, 2)
  maxValue        Decimal? @db.Decimal(15, 2)
  pattern         String?
  
  // Options for dropdown/multi-select
  options         Json?    @db.JsonB
  defaultValue    String?
  
  // Display
  order           Int @default(0)
  section         String?
  
  // Values
  contactValues   ContactCustomFieldValue[]
  accountValues   AccountCustomFieldValue[]
  dealValues      DealCustomFieldValue[]
  leadValues      LeadCustomFieldValue[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, entityType, fieldName])
  @@index([companyId, entityType, isVisible])
  @@map("CXUP_CUSTOM_FIELDS")
}

model ContactCustomFieldValue {
  id              Int      @id @default(autoincrement())
  contactId       Int
  contact         Contact @relation(fields: [contactId], references: [id], onDelete: Cascade)
  fieldId         Int
  field           CustomField @relation(fields: [fieldId], references: [id], onDelete: Cascade)
  
  value           String?  @db.Text
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([contactId, fieldId])
  @@map("CXUP_CONTACT_CUSTOM_FIELD_VALUES")
}

model AccountCustomFieldValue {
  id              Int      @id @default(autoincrement())
  accountId       Int
  account         Account @relation(fields: [accountId], references: [id], onDelete: Cascade)
  fieldId         Int
  field           CustomField @relation(fields: [fieldId], references: [id], onDelete: Cascade)
  
  value           String?  @db.Text
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([accountId, fieldId])
  @@map("CXUP_ACCOUNT_CUSTOM_FIELD_VALUES")
}

model DealCustomFieldValue {
  id              Int      @id @default(autoincrement())
  dealId          Int
  deal            Deal @relation(fields: [dealId], references: [id], onDelete: Cascade)
  fieldId         Int
  field           CustomField @relation(fields: [fieldId], references: [id], onDelete: Cascade)
  
  value           String?  @db.Text
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([dealId, fieldId])
  @@map("CXUP_DEAL_CUSTOM_FIELD_VALUES")
}

model LeadCustomFieldValue {
  id              Int      @id @default(autoincrement())
  leadId          Int
  lead            Lead @relation(fields: [leadId], references: [id], onDelete: Cascade)
  fieldId         Int
  field           CustomField @relation(fields: [fieldId], references: [id], onDelete: Cascade)
  
  value           String?  @db.Text
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([leadId, fieldId])
  @@map("CXUP_LEAD_CUSTOM_FIELD_VALUES")
}

enum CustomFieldEntityEnum {
  CONTACT
  ACCOUNT
  DEAL
  LEAD
  TASK
  PRODUCT
  SERVICE
}

enum CustomFieldTypeEnum {
  TEXT
  TEXTAREA
  NUMBER
  DECIMAL
  DATE
  DATETIME
  BOOLEAN
  DROPDOWN
  MULTI_SELECT
  EMAIL
  PHONE
  URL
  CURRENCY
  PERCENTAGE
  FILE
}
```

---

## 🎯 ENTITY 2: CUSTOM OBJECTS

### Purpose
User-defined entities for industry-specific needs.

### Schema

```prisma
model CustomObject {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  pluralName      String
  apiName         String
  description     String?  @db.Text
  
  icon            String?
  color           String?
  
  isActive        Boolean @default(true)
  
  fields          CustomObjectField[]
  records         CustomObjectRecord[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, apiName])
  @@index([companyId, isActive])
  @@map("CXUP_CUSTOM_OBJECTS")
}

model CustomObjectField {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  objectId        Int
  object          CustomObject @relation(fields: [objectId], references: [id], onDelete: Cascade)
  
  fieldName       String
  fieldLabel      String
  fieldType       CustomFieldTypeEnum
  
  isRequired      Boolean @default(false)
  isUnique        Boolean @default(false)
  
  options         Json?    @db.JsonB
  defaultValue    String?
  
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([objectId, fieldName])
  @@map("CXUP_CUSTOM_OBJECT_FIELDS")
}

model CustomObjectRecord {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  objectId        Int
  object          CustomObject @relation(fields: [objectId], references: [id], onDelete: Cascade)
  
  data            Json     @db.JsonB
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@index([objectId])
  @@map("CXUP_CUSTOM_OBJECT_RECORDS")
}
```

---

## 🎯 ENTITY 3: PAGE LAYOUTS

### Purpose
Configurable UI layouts for different user roles and profiles.

### Schema

```prisma
model PageLayout {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  entityType      CustomFieldEntityEnum
  
  isDefault       Boolean @default(false)
  
  sections        PageLayoutSection[]
  assignments     PageLayoutAssignment[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name, entityType])
  @@index([companyId, entityType])
  @@map("CXUP_PAGE_LAYOUTS")
}

model PageLayoutSection {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  layoutId        Int
  layout          PageLayout @relation(fields: [layoutId], references: [id], onDelete: Cascade)
  
  name            String
  columns         Int @default(2)
  order           Int @default(0)
  
  fields          PageLayoutField[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([layoutId, order])
  @@map("CXUP_PAGE_LAYOUT_SECTIONS")
}

model PageLayoutField {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  sectionId       Int
  section         PageLayoutSection @relation(fields: [sectionId], references: [id], onDelete: Cascade)
  
  fieldName       String
  isRequired      Boolean @default(false)
  isReadOnly      Boolean @default(false)
  isVisible       Boolean @default(true)
  
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([sectionId, order])
  @@map("CXUP_PAGE_LAYOUT_FIELDS")
}

model PageLayoutAssignment {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  layoutId        Int
  layout          PageLayout @relation(fields: [layoutId], references: [id], onDelete: Cascade)
  
  roleId          Int?
  role            Role? @relation(fields: [roleId], references: [id])
  userId          Int?
  user            User? @relation(fields: [userId], references: [id])
  
  createdAt       DateTime @default(now())

  @@unique([layoutId, roleId])
  @@unique([layoutId, userId])
  @@map("CXUP_PAGE_LAYOUT_ASSIGNMENTS")
}
```

---

## 🎯 ENTITY 4: PERMISSIONS & ROLES

### Purpose
Granular access control with role-based permissions.

### Schema

```prisma
model Role {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  
  isSystem        Boolean @default(false)
  
  permissions     RolePermission[]
  users           UserRole[]
  layoutAssignments PageLayoutAssignment[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId])
  @@map("CXUP_ROLES")
}

model RolePermission {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  roleId          Int
  role            Role @relation(fields: [roleId], references: [id], onDelete: Cascade)
  
  resource        PermissionResourceEnum
  action          PermissionActionEnum
  
  scope           PermissionScopeEnum @default(OWN)
  
  conditions      Json?    @db.JsonB
  
  createdAt       DateTime @default(now())

  @@unique([roleId, resource, action])
  @@index([roleId])
  @@map("CXUP_ROLE_PERMISSIONS")
}

model UserRole {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  userId          Int
  user            User @relation(fields: [userId], references: [id], onDelete: Cascade)
  roleId          Int
  role            Role @relation(fields: [roleId], references: [id], onDelete: Cascade)
  
  createdAt       DateTime @default(now())

  @@unique([userId, roleId])
  @@map("CXUP_USER_ROLES")
}

enum PermissionResourceEnum {
  CONTACT
  ACCOUNT
  DEAL
  LEAD
  TASK
  ACTIVITY
  QUOTE
  PRODUCT
  SERVICE
  REPORT
  DASHBOARD
  SETTINGS
  USER
  WORKFLOW
}

enum PermissionActionEnum {
  CREATE
  READ
  UPDATE
  DELETE
  EXPORT
  IMPORT
  SHARE
}

enum PermissionScopeEnum {
  OWN
  TEAM
  TERRITORY
  ALL
}
```

---

## 🎯 ENTITY 5: BRANDING & WHITE-LABEL

### Purpose
Customize appearance and branding per company.

### Schema

```prisma
model CompanyBranding {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int      @unique
  company         Company  @relation(fields: [companyId], references: [id])
  
  // Logo
  logoUrl         String?
  logoLightUrl    String?
  logoDarkUrl     String?
  faviconUrl      String?
  
  // Colors
  primaryColor    String?
  secondaryColor  String?
  accentColor     String?
  
  // Typography
  fontFamily      String?
  fontSize        String?
  
  // Custom CSS
  customCss       String?  @db.Text
  
  // Email Branding
  emailLogoUrl    String?
  emailFooter     String?  @db.Text
  
  // Domain
  customDomain    String?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@map("CXUP_COMPANY_BRANDING")
}
```

---

## 🎯 ENTITY 6: LOCALIZATION

### Purpose
Multi-language support with custom translations.

### Schema

```prisma
model Translation {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int?
  company         Company? @relation(fields: [companyId], references: [id])
  
  locale          String
  namespace       String
  key             String
  value           String   @db.Text
  
  isSystem        Boolean @default(false)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([companyId, locale, namespace, key])
  @@index([companyId, locale])
  @@map("CXUP_TRANSLATIONS")
}

model Locale {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  code            String
  name            String
  nativeName      String
  
  isActive        Boolean @default(true)
  isDefault       Boolean @default(false)
  isRTL           Boolean @default(false)
  
  dateFormat      String @default("MM/DD/YYYY")
  timeFormat      String @default("HH:mm")
  currency        String @default("USD")
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@unique([companyId, code])
  @@index([companyId, isActive])
  @@map("CXUP_LOCALES")
}
```

---

## 🎯 ENTITY 7: INTEGRATIONS

### Purpose
Third-party integrations and API connections.

### Schema

```prisma
model Integration {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  provider        IntegrationProviderEnum
  
  isActive        Boolean @default(true)
  
  // OAuth
  accessToken     String?  @db.Text
  refreshToken    String?  @db.Text
  tokenExpiresAt  DateTime?
  
  // API Keys
  apiKey          String?  @db.Text
  apiSecret       String?  @db.Text
  
  // Webhook
  webhookUrl      String?
  webhookSecret   String?
  
  // Configuration
  config          Json?    @db.JsonB
  
  // Sync
  lastSyncAt      DateTime?
  syncStatus      SyncStatusEnum @default(PENDING)
  syncError       String?  @db.Text
  
  logs            IntegrationLog[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, provider])
  @@index([companyId, isActive])
  @@map("CXUP_INTEGRATIONS")
}

model IntegrationLog {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  integrationId   Int
  integration     Integration @relation(fields: [integrationId], references: [id], onDelete: Cascade)
  
  action          String
  status          IntegrationLogStatusEnum
  
  request         Json?    @db.JsonB
  response        Json?    @db.JsonB
  errorMessage    String?  @db.Text
  
  duration        Int?
  
  createdAt       DateTime @default(now())

  @@index([integrationId, createdAt])
  @@map("CXUP_INTEGRATION_LOGS")
}

enum IntegrationProviderEnum {
  ZAPIER
  MAKE
  SLACK
  MICROSOFT_TEAMS
  GOOGLE_WORKSPACE
  SALESFORCE
  HUBSPOT
  STRIPE
  QUICKBOOKS
  XERO
  CALENDLY
  ZOOM
  CUSTOM
}

enum IntegrationLogStatusEnum {
  SUCCESS
  FAILED
  PENDING
}
```

---

## 🎯 ENTITY 8: API KEYS

### Purpose
Secure API access management.

### Schema

```prisma
model ApiKey {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  key             String   @unique
  
  userId          Int?
  user            User? @relation(fields: [userId], references: [id])
  
  isActive        Boolean @default(true)
  
  // Permissions
  scopes          String[]
  
  // Rate Limiting
  rateLimit       Int @default(1000)
  ratePeriod      String @default("hour")
  
  // Usage
  lastUsedAt      DateTime?
  usageCount      Int @default(0)
  
  // Expiration
  expiresAt       DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive])
  @@index([key])
  @@map("CXUP_API_KEYS")
}
```

---

## 🎯 ENTITY 9: NOTIFICATION PREFERENCES

### Purpose
User-specific notification settings.

### Schema

```prisma
model NotificationPreference {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  userId          Int      @unique
  user            User @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  // Channels
  emailEnabled    Boolean @default(true)
  smsEnabled      Boolean @default(false)
  pushEnabled     Boolean @default(true)
  inAppEnabled    Boolean @default(true)
  
  // Event Types
  dealUpdates     Boolean @default(true)
  taskReminders   Boolean @default(true)
  mentions        Boolean @default(true)
  assignments     Boolean @default(true)
  
  // Frequency
  digestFrequency DigestFrequencyEnum @default(DAILY)
  quietHoursStart String?
  quietHoursEnd   String?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@map("CXUP_NOTIFICATION_PREFERENCES")
}

enum DigestFrequencyEnum {
  REALTIME
  HOURLY
  DAILY
  WEEKLY
  NEVER
}
```

---

## 📊 PHASE 6 METRICS

```
┌──────────────────────────┬─────────────────────────┐
│ Custom Fields Created    │ Per Entity Type         │
│ Custom Objects Active    │ Total Count             │
│ Page Layouts Configured  │ Per Role                │
│ Roles & Permissions      │ Total Roles             │
│ Active Integrations      │ By Provider             │
│ API Key Usage            │ Requests per Day        │
│ Translation Coverage     │ % Complete per Locale   │
│ Branding Customization   │ % Configured            │
└──────────────────────────┴─────────────────────────┘
```

---

**Document Version**: 2.0 | **Phase**: 6 of 6 | **Status**: Enhanced ✅
