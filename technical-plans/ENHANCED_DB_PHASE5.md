# 🏗️ CXUP CRM - ENHANCED DATABASE ARCHITECTURE
## PHASE 5: AUTOMATION & INTELLIGENCE (ENTERPRISE-LEVEL)

> **AI-Powered | Workflow Automation | Predictive Analytics | Smart Recommendations**

---

## 📋 PHASE 5 OVERVIEW

### Core Deliverables
✅ **Lead Scoring Engine** - AI-powered scoring  
✅ **Predictive Analytics** - Deal forecasting  
✅ **Workflow Automation** - Rule-based actions  
✅ **AI Recommendations** - Smart suggestions  
✅ **Trigger System** - Event-driven automation  
✅ **Scoring Models** - Custom algorithms  
✅ **ML Training Data** - Historical patterns  
✅ **Automation Logs** - Audit trail

---

## 🎯 ENTITY 1: LEAD SCORING MODEL

### Purpose
AI-powered lead scoring with customizable criteria and weights.

### Schema

```prisma
model LeadScoringModel {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  
  isActive        Boolean @default(true)
  isDefault       Boolean @default(false)
  
  // Scoring Configuration
  criteria        LeadScoringCriteria[]
  
  // Model Performance
  accuracy        Decimal? @db.Decimal(5, 2)
  lastTrainedAt   DateTime?
  trainingDataCount Int @default(0)
  
  // Thresholds
  hotThreshold    Int @default(80)
  warmThreshold   Int @default(50)
  coldThreshold   Int @default(20)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive])
  @@map("CXUP_LEAD_SCORING_MODELS")
}

model LeadScoringCriteria {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  modelId         Int
  model           LeadScoringModel @relation(fields: [modelId], references: [id], onDelete: Cascade)
  
  category        ScoringCategoryEnum
  field           String
  operator        ScoringOperatorEnum
  value           String?
  weight          Int      // Points to add/subtract
  
  isActive        Boolean @default(true)
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([modelId, isActive])
  @@map("CXUP_LEAD_SCORING_CRITERIA")
}

model LeadScoreHistory {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  leadId          Int?
  lead            Lead? @relation(fields: [leadId], references: [id])
  
  modelId         Int
  model           LeadScoringModel @relation(fields: [modelId], references: [id])
  
  previousScore   Int
  newScore        Int
  scoreDelta      Int
  
  reason          String?  @db.Text
  triggeredBy     String?
  
  createdAt       DateTime @default(now())

  @@index([companyId, contactId])
  @@index([leadId])
  @@map("CXUP_LEAD_SCORE_HISTORY")
}

enum ScoringCategoryEnum {
  DEMOGRAPHIC
  FIRMOGRAPHIC
  BEHAVIORAL
  ENGAGEMENT
  SOCIAL
}

enum ScoringOperatorEnum {
  EQUALS
  NOT_EQUALS
  CONTAINS
  NOT_CONTAINS
  GREATER_THAN
  LESS_THAN
  IN_LIST
  NOT_IN_LIST
}
```

---

## 🎯 ENTITY 2: PREDICTIVE ANALYTICS

### Purpose
ML-powered predictions for deal outcomes and revenue forecasting.

### Schema

```prisma
model PredictionModel {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  type            PredictionTypeEnum
  algorithm       String?
  
  isActive        Boolean @default(true)
  
  // Model Metrics
  accuracy        Decimal? @db.Decimal(5, 2)
  precision       Decimal? @db.Decimal(5, 2)
  recall          Decimal? @db.Decimal(5, 2)
  f1Score         Decimal? @db.Decimal(5, 2)
  
  // Training
  lastTrainedAt   DateTime?
  trainingDataCount Int @default(0)
  features        String[] // Fields used for prediction
  
  predictions     Prediction[]
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive, type])
  @@map("CXUP_PREDICTION_MODELS")
}

model Prediction {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  modelId         Int
  model           PredictionModel @relation(fields: [modelId], references: [id])
  
  // Target Entity
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  
  // Prediction Results
  predictionType  PredictionTypeEnum
  predictedValue  String
  confidence      Decimal @db.Decimal(5, 2)
  
  // Deal-specific
  winProbability  Decimal? @db.Decimal(5, 2)
  expectedCloseDate DateTime?
  predictedValue  Decimal? @db.Decimal(15, 2)
  
  // Churn-specific
  churnRisk       Decimal? @db.Decimal(5, 2)
  churnReasons    String[]
  
  // Actual Outcome (for model training)
  actualValue     String?
  actualDate      DateTime?
  wasAccurate     Boolean?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, predictionType])
  @@index([dealId])
  @@index([contactId])
  @@map("CXUP_PREDICTIONS")
}

enum PredictionTypeEnum {
  DEAL_WIN_PROBABILITY
  DEAL_CLOSE_DATE
  DEAL_VALUE
  CHURN_RISK
  UPSELL_OPPORTUNITY
  NEXT_BEST_ACTION
}
```

---

## 🎯 ENTITY 3: WORKFLOW AUTOMATION

### Purpose
Rule-based automation for repetitive tasks and processes.

### Schema

```prisma
model Workflow {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  
  triggerType     TriggerTypeEnum
  triggerEntity   TriggerEntityEnum
  
  isActive        Boolean @default(true)
  
  // Conditions
  conditions      WorkflowCondition[]
  
  // Actions
  actions         WorkflowAction[]
  
  // Execution
  executions      WorkflowExecution[]
  
  // Stats
  executionCount  Int @default(0)
  successCount    Int @default(0)
  failureCount    Int @default(0)
  lastExecutedAt  DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive, triggerType])
  @@map("CXUP_WORKFLOWS")
}

model WorkflowCondition {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  workflowId      Int
  workflow        Workflow @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  
  field           String
  operator        ConditionOperatorEnum
  value           String?
  
  logicalOperator LogicalOperatorEnum @default(AND)
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([workflowId])
  @@map("CXUP_WORKFLOW_CONDITIONS")
}

model WorkflowAction {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  workflowId      Int
  workflow        Workflow @relation(fields: [workflowId], references: [id], onDelete: Cascade)
  
  actionType      ActionTypeEnum
  
  // Action Configuration
  config          Json     @db.JsonB
  
  // Delay
  delayMinutes    Int @default(0)
  
  order           Int @default(0)
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([workflowId, order])
  @@map("CXUP_WORKFLOW_ACTIONS")
}

model WorkflowExecution {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  workflowId      Int
  workflow        Workflow @relation(fields: [workflowId], references: [id])
  
  status          ExecutionStatusEnum
  
  // Target Entity
  entityType      String
  entityId        Int
  
  // Results
  actionsExecuted Int @default(0)
  actionsSucceeded Int @default(0)
  actionsFailed   Int @default(0)
  
  errorMessage    String?  @db.Text
  executionLog    Json?    @db.JsonB
  
  startedAt       DateTime @default(now())
  completedAt     DateTime?
  
  createdAt       DateTime @default(now())

  @@index([workflowId, status])
  @@index([startedAt])
  @@map("CXUP_WORKFLOW_EXECUTIONS")
}

enum TriggerTypeEnum {
  RECORD_CREATED
  RECORD_UPDATED
  RECORD_DELETED
  FIELD_CHANGED
  STAGE_CHANGED
  TIME_BASED
  MANUAL
  WEBHOOK
}

enum TriggerEntityEnum {
  CONTACT
  ACCOUNT
  DEAL
  LEAD
  TASK
  ACTIVITY
}

enum ConditionOperatorEnum {
  EQUALS
  NOT_EQUALS
  CONTAINS
  NOT_CONTAINS
  STARTS_WITH
  ENDS_WITH
  GREATER_THAN
  LESS_THAN
  GREATER_THAN_OR_EQUAL
  LESS_THAN_OR_EQUAL
  IS_EMPTY
  IS_NOT_EMPTY
  IN_LIST
  NOT_IN_LIST
}

enum LogicalOperatorEnum {
  AND
  OR
}

enum ActionTypeEnum {
  SEND_EMAIL
  SEND_SMS
  SEND_WHATSAPP
  CREATE_TASK
  UPDATE_FIELD
  ASSIGN_OWNER
  ADD_TAG
  REMOVE_TAG
  CHANGE_STAGE
  CREATE_ACTIVITY
  SEND_NOTIFICATION
  WEBHOOK
  WAIT
}

enum ExecutionStatusEnum {
  PENDING
  RUNNING
  COMPLETED
  FAILED
  CANCELLED
}
```

---

## 🎯 ENTITY 4: AI RECOMMENDATIONS

### Purpose
Smart suggestions for next best actions and opportunities.

### Schema

```prisma
model Recommendation {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  type            RecommendationTypeEnum
  priority        RecommendationPriorityEnum @default(MEDIUM)
  
  title           String
  description     String   @db.Text
  reasoning       String?  @db.Text
  
  // Target Entity
  contactId       Int?
  contact         Contact? @relation(fields: [contactId], references: [id])
  accountId       Int?
  account         Account? @relation(fields: [accountId], references: [id])
  dealId          Int?
  deal            Deal? @relation(fields: [dealId], references: [id])
  
  // Assigned To
  userId          Int?
  user            User? @relation(fields: [userId], references: [id])
  
  // Action
  suggestedAction String?
  actionUrl       String?
  actionData      Json?    @db.JsonB
  
  // Confidence & Impact
  confidence      Decimal @db.Decimal(5, 2)
  potentialImpact Decimal? @db.Decimal(15, 2)
  
  // Status
  status          RecommendationStatusEnum @default(PENDING)
  viewedAt        DateTime?
  acceptedAt      DateTime?
  rejectedAt      DateTime?
  completedAt     DateTime?
  
  // Feedback
  feedback        String?
  wasHelpful      Boolean?
  
  expiresAt       DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([companyId, status, priority])
  @@index([userId, status])
  @@index([contactId])
  @@index([dealId])
  @@map("CXUP_RECOMMENDATIONS")
}

enum RecommendationTypeEnum {
  FOLLOW_UP
  UPSELL
  CROSS_SELL
  CHURN_PREVENTION
  ENGAGEMENT
  MEETING_SCHEDULE
  CONTENT_SHARE
  PRICE_NEGOTIATION
  COMPETITOR_ALERT
  DEAL_ACCELERATION
}

enum RecommendationPriorityEnum {
  LOW
  MEDIUM
  HIGH
  URGENT
}

enum RecommendationStatusEnum {
  PENDING
  VIEWED
  ACCEPTED
  REJECTED
  COMPLETED
  EXPIRED
}
```

---

## 🎯 ENTITY 5: AUTOMATION TRIGGER

### Purpose
Event-driven triggers for real-time automation.

### Schema

```prisma
model AutomationTrigger {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  name            String
  description     String?  @db.Text
  
  eventType       TriggerEventEnum
  entityType      TriggerEntityEnum
  
  isActive        Boolean @default(true)
  
  // Filters
  filters         Json?    @db.JsonB
  
  // Linked Workflows
  workflowId      Int?
  workflow        Workflow? @relation(fields: [workflowId], references: [id])
  
  // Stats
  triggerCount    Int @default(0)
  lastTriggeredAt DateTime?
  
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime? @db.Timestamp()

  @@unique([companyId, name])
  @@index([companyId, isActive, eventType])
  @@map("CXUP_AUTOMATION_TRIGGERS")
}

model TriggerLog {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  triggerId       Int
  trigger         AutomationTrigger @relation(fields: [triggerId], references: [id])
  
  entityType      String
  entityId        Int
  
  eventData       Json?    @db.JsonB
  
  workflowExecutionId Int?
  
  createdAt       DateTime @default(now())

  @@index([triggerId, createdAt])
  @@map("CXUP_TRIGGER_LOGS")
}

enum TriggerEventEnum {
  LEAD_CREATED
  LEAD_QUALIFIED
  DEAL_CREATED
  DEAL_STAGE_CHANGED
  DEAL_WON
  DEAL_LOST
  CONTACT_CREATED
  CONTACT_UPDATED
  EMAIL_OPENED
  EMAIL_CLICKED
  EMAIL_REPLIED
  FORM_SUBMITTED
  MEETING_SCHEDULED
  TASK_COMPLETED
  SCORE_THRESHOLD_REACHED
  INACTIVITY_DETECTED
}
```

---

## 🎯 ENTITY 6: ML TRAINING DATA

### Purpose
Store historical data for machine learning model training.

### Schema

```prisma
model MLTrainingData {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  modelType       PredictionTypeEnum
  
  // Features
  features        Json     @db.JsonB
  
  // Label (actual outcome)
  label           String
  labelValue      Decimal? @db.Decimal(15, 2)
  
  // Source
  entityType      String
  entityId        Int
  
  // Quality
  isValidated     Boolean @default(false)
  qualityScore    Decimal? @db.Decimal(5, 2)
  
  createdAt       DateTime @default(now())

  @@index([companyId, modelType])
  @@index([isValidated])
  @@map("CXUP_ML_TRAINING_DATA")
}
```

---

## 🎯 ENTITY 7: AUTOMATION ANALYTICS

### Purpose
Track automation performance and ROI.

### Schema

```prisma
model AutomationMetric {
  id              Int      @id @default(autoincrement())
  pubkey          String   @unique @default(uuid())
  companyId       Int
  company         Company  @relation(fields: [companyId], references: [id])
  
  metricType      AutomationMetricTypeEnum
  
  workflowId      Int?
  workflow        Workflow? @relation(fields: [workflowId], references: [id])
  
  // Metrics
  value           Decimal  @db.Decimal(15, 2)
  count           Int @default(0)
  
  // Time Period
  periodStart     DateTime
  periodEnd       DateTime
  
  createdAt       DateTime @default(now())

  @@index([companyId, metricType, periodStart])
  @@index([workflowId])
  @@map("CXUP_AUTOMATION_METRICS")
}

enum AutomationMetricTypeEnum {
  TIME_SAVED
  TASKS_AUTOMATED
  EMAILS_SENT
  LEADS_SCORED
  DEALS_CREATED
  REVENUE_INFLUENCED
  ERROR_RATE
  SUCCESS_RATE
}
```

---

## 📊 PHASE 5 METRICS

```
┌──────────────────────────┬─────────────────────────┐
│ Lead Score Accuracy      │ Correct / Total         │
│ Prediction Accuracy      │ Accurate / Total        │
│ Workflow Success Rate    │ Success / Executions    │
│ Automation Time Saved    │ Hours per Month         │
│ Recommendation Acceptance│ Accepted / Total        │
│ Model Training Frequency │ Retrains per Month      │
│ AI-Influenced Revenue    │ $ from AI Actions       │
│ Automation ROI           │ Value / Cost            │
└──────────────────────────┴─────────────────────────┘
```

## 🎯 USE CASES

### Lead Scoring
```
1. Contact visits pricing page → +10 points
2. Opens 3+ emails in 7 days → +15 points
3. Job title = "VP" or "Director" → +20 points
4. Company size > 100 employees → +15 points
5. Score > 80 → Auto-assign to sales rep
```

### Predictive Analytics
```
1. Deal in "Proposal" stage for 30+ days → 65% win probability
2. Contact engagement dropped 50% → 80% churn risk
3. Account fit score + engagement → Upsell opportunity
```

### Workflow Automation
```
TRIGGER: Deal stage changed to "Closed Won"
CONDITIONS: Deal value > $10,000
ACTIONS:
  1. Send congratulations email to team
  2. Create onboarding task
  3. Notify customer success
  4. Update account tier
  5. Schedule kickoff meeting
```

### AI Recommendations
```
"Contact John Doe hasn't been reached in 14 days.
Suggested Action: Schedule follow-up call
Confidence: 87%
Potential Impact: $25,000 deal value"
```

---

**Document Version**: 2.0 | **Phase**: 5 of 5 | **Status**: Enhanced ✅
