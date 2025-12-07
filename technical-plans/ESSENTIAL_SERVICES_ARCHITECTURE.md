# CXUP-BACKEND Essential Services Architecture
## 🎯 World-Class Enterprise Backend Blueprint

Based on CREO System Analysis & Current CXUP-BACKEND Structure

---

## 📊 CURRENT STATE ANALYSIS

### ✅ What You Already Have

**Core Modules:**
- ✅ Authentication (JWT, Local, Refresh Token, WebSocket)
- ✅ Users Management
- ✅ Companies Management
- ✅ Company Users (Multi-tenancy)
- ✅ Company Services (Products, Categories, Services)
- ✅ Tasks Management
- ✅ Appointments Management
- ✅ Files Management (S3)
- ✅ Mail System (Queue-based)
- ✅ SMS System (Queue-based)
- ✅ WhatsApp Integration
- ✅ Events System
- ✅ Action Limits (Rate Limiting)
- ✅ Settings Management
- ✅ Statistics/Analytics
- ✅ Health Checks
- ✅ Prometheus Metrics

**Infrastructure:**
- ✅ Prisma ORM
- ✅ Bull Queue (Redis)
- ✅ AutoMapper
- ✅ Swagger/OpenAPI
- ✅ Winston Logger
- ✅ Cache Manager

---

## 🚨 CRITICAL GAPS TO FILL

### 1. **Audit & Compliance Service** 🔍
**Priority:** CRITICAL | **Effort:** 3 days

**Why Critical:**
- Legal compliance (GDPR, SOC2)
- Security incident investigation
- User activity tracking
- Regulatory requirements

**Implementation:**

```typescript
// src/audit/audit.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/service/prisma.service';

@Injectable()
export class AuditService {
  constructor(private prisma: PrismaService) {}

  async logAction(data: {
    userId: number;
    companyId: number;
    action: string;
    resource: string;
    resourceId?: string;
    metadata?: any;
    ipAddress?: string;
    userAgent?: string;
  }) {
    return this.prisma.auditLog.create({
      data: {
        ...data,
        timestamp: new Date(),
      },
    });
  }

  async getAuditTrail(filters: {
    userId?: number;
    companyId?: number;
    action?: string;
    startDate?: Date;
    endDate?: Date;
  }) {
    return this.prisma.auditLog.findMany({
      where: filters,
      orderBy: { timestamp: 'desc' },
    });
  }

  async getCriticalActions(companyId: number, hours = 24) {
    const since = new Date(Date.now() - hours * 60 * 60 * 1000);
    return this.prisma.auditLog.findMany({
      where: {
        companyId,
        timestamp: { gte: since },
        action: { in: ['DELETE', 'TRANSFER_OWNERSHIP', 'ROLE_CHANGE'] },
      },
    });
  }
}
```

**Prisma Schema Addition:**
```prisma
model AuditLog {
  id          Int      @id @default(autoincrement())
  userId      Int
  companyId   Int
  action      String   // CREATE, UPDATE, DELETE, LOGIN, etc.
  resource    String   // User, Company, Task, etc.
  resourceId  String?
  metadata    Json?
  ipAddress   String?
  userAgent   String?
  timestamp   DateTime @default(now())
  
  user        User     @relation(fields: [userId], references: [id])
  company     Company  @relation(fields: [companyId], references: [id])
  
  @@index([userId, timestamp])
  @@index([companyId, timestamp])
  @@index([action, timestamp])
  @@map("audit_logs")
}
```

**Decorator for Auto-Audit:**
```typescript
// src/audit/decorators/auditable.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const AUDIT_KEY = 'audit';

export const Auditable = (action: string, resource: string) =>
  SetMetadata(AUDIT_KEY, { action, resource });
```

**Interceptor:**
```typescript
// src/audit/interceptors/audit.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import { AuditService } from '../audit.service';
import { AUDIT_KEY } from '../decorators/auditable.decorator';

@Injectable()
export class AuditInterceptor implements NestInterceptor {
  constructor(
    private reflector: Reflector,
    private auditService: AuditService,
  ) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const auditMetadata = this.reflector.get(AUDIT_KEY, context.getHandler());
    
    if (!auditMetadata) return next.handle();

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    return next.handle().pipe(
      tap(() => {
        this.auditService.logAction({
          userId: user.id,
          companyId: user.companyId,
          action: auditMetadata.action,
          resource: auditMetadata.resource,
          resourceId: request.params.id,
          ipAddress: request.ip,
          userAgent: request.headers['user-agent'],
        });
      }),
    );
  }
}
```

**Usage:**
```typescript
@Controller('users')
export class UserController {
  @Delete(':id')
  @Auditable('DELETE_USER', 'User')
  async deleteUser(@Param('id') id: string) {
    return this.userService.delete(id);
  }
}
```

---

### 2. **Enhanced Logging Service** 📝
**Priority:** CRITICAL | **Effort:** 2 days

**Current:** Basic Winston logger
**Needed:** Structured logging with context, correlation IDs, log levels

**Implementation:**

```typescript
// src/logging/logging.service.ts
import { Injectable, LoggerService } from '@nestjs/common';
import * as winston from 'winston';
import { AsyncLocalStorage } from 'async_hooks';

interface LogContext {
  correlationId?: string;
  userId?: number;
  companyId?: number;
  requestId?: string;
}

@Injectable()
export class EnhancedLoggingService implements LoggerService {
  private logger: winston.Logger;
  private als = new AsyncLocalStorage<LogContext>();

  constructor() {
    this.logger = winston.createLogger({
      level: process.env.LOG_LEVEL || 'info',
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.errors({ stack: true }),
        winston.format.json(),
      ),
      transports: [
        new winston.transports.Console(),
        new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
        new winston.transports.File({ filename: 'logs/combined.log' }),
      ],
    });
  }

  setContext(context: LogContext) {
    this.als.enterWith(context);
  }

  private getContext(): LogContext {
    return this.als.getStore() || {};
  }

  log(message: string, meta?: any) {
    this.logger.info(message, { ...this.getContext(), ...meta });
  }

  error(message: string, trace?: string, meta?: any) {
    this.logger.error(message, { ...this.getContext(), trace, ...meta });
  }

  warn(message: string, meta?: any) {
    this.logger.warn(message, { ...this.getContext(), ...meta });
  }

  debug(message: string, meta?: any) {
    this.logger.debug(message, { ...this.getContext(), ...meta });
  }

  verbose(message: string, meta?: any) {
    this.logger.verbose(message, { ...this.getContext(), ...meta });
  }
}
```

**Middleware for Request Context:**
```typescript
// src/logging/middleware/logging.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { EnhancedLoggingService } from '../logging.service';
import { v4 as uuidv4 } from 'uuid';

@Injectable()
export class LoggingMiddleware implements NestMiddleware {
  constructor(private logger: EnhancedLoggingService) {}

  use(req: Request, res: Response, next: NextFunction) {
    const correlationId = (req.headers['x-correlation-id'] as string) || uuidv4();
    const requestId = uuidv4();

    this.logger.setContext({
      correlationId,
      requestId,
      userId: req.user?.id,
      companyId: req.user?.companyId,
    });

    const startTime = Date.now();

    res.on('finish', () => {
      const duration = Date.now() - startTime;
      this.logger.log('HTTP Request', {
        method: req.method,
        url: req.url,
        statusCode: res.statusCode,
        duration,
      });
    });

    next();
  }
}
```

---

### 3. **Advanced Monitoring Service** 📊
**Priority:** CRITICAL | **Effort:** 3 days

**Current:** Basic Prometheus metrics
**Needed:** Business metrics, custom metrics, alerting

**Implementation:**

```typescript
// src/monitoring/monitoring.service.ts
import { Injectable } from '@nestjs/common';
import { Counter, Gauge, Histogram, Registry } from 'prom-client';

@Injectable()
export class MonitoringService {
  private registry: Registry;
  
  // Business Metrics
  private ordersCounter: Counter;
  private revenueGauge: Gauge;
  private activeUsersGauge: Gauge;
  
  // Technical Metrics
  private httpRequestDuration: Histogram;
  private dbQueryDuration: Histogram;
  private cacheHitRate: Counter;
  
  constructor() {
    this.registry = new Registry();
    this.initializeMetrics();
  }

  private initializeMetrics() {
    // Business Metrics
    this.ordersCounter = new Counter({
      name: 'business_orders_total',
      help: 'Total number of orders',
      labelNames: ['status', 'companyId'],
      registers: [this.registry],
    });

    this.revenueGauge = new Gauge({
      name: 'business_revenue_total',
      help: 'Total revenue',
      labelNames: ['companyId', 'currency'],
      registers: [this.registry],
    });

    this.activeUsersGauge = new Gauge({
      name: 'business_active_users',
      help: 'Number of active users',
      labelNames: ['companyId'],
      registers: [this.registry],
    });

    // Technical Metrics
    this.httpRequestDuration = new Histogram({
      name: 'http_request_duration_ms',
      help: 'HTTP request duration in milliseconds',
      labelNames: ['method', 'route', 'status'],
      buckets: [10, 50, 100, 200, 500, 1000, 2000, 5000],
      registers: [this.registry],
    });

    this.dbQueryDuration = new Histogram({
      name: 'db_query_duration_ms',
      help: 'Database query duration in milliseconds',
      labelNames: ['operation', 'model'],
      buckets: [1, 5, 10, 25, 50, 100, 250, 500, 1000],
      registers: [this.registry],
    });

    this.cacheHitRate = new Counter({
      name: 'cache_operations_total',
      help: 'Cache operations',
      labelNames: ['operation', 'result'],
      registers: [this.registry],
    });
  }

  // Business Metrics Methods
  incrementOrders(companyId: number, status: string) {
    this.ordersCounter.inc({ companyId, status });
  }

  setRevenue(companyId: number, amount: number, currency = 'SAR') {
    this.revenueGauge.set({ companyId, currency }, amount);
  }

  setActiveUsers(companyId: number, count: number) {
    this.activeUsersGauge.set({ companyId }, count);
  }

  // Technical Metrics Methods
  recordHttpRequest(method: string, route: string, status: number, duration: number) {
    this.httpRequestDuration.observe({ method, route, status }, duration);
  }

  recordDbQuery(operation: string, model: string, duration: number) {
    this.dbQueryDuration.observe({ operation, model }, duration);
  }

  recordCacheOperation(operation: 'get' | 'set' | 'delete', result: 'hit' | 'miss' | 'success') {
    this.cacheHitRate.inc({ operation, result });
  }

  getMetrics() {
    return this.registry.metrics();
  }
}
```

**Decorator for Metric Tracking:**
```typescript
// src/monitoring/decorators/track-metric.decorator.ts
export function TrackMetric(metricName: string, metricType: 'counter' | 'gauge' | 'histogram') {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    const originalMethod = descriptor.value;

    descriptor.value = async function (...args: any[]) {
      const startTime = Date.now();
      
      try {
        const result = await originalMethod.apply(this, args);
        const duration = Date.now() - startTime;
        
        // Track success metric
        this.monitoringService?.recordMetric(metricName, metricType, duration);
        
        return result;
      } catch (error) {
        // Track error metric
        this.monitoringService?.recordError(metricName);
        throw error;
      }
    };

    return descriptor;
  };
}
```

---

### 4. **Notification Orchestration Service** 📬
**Priority:** HIGH | **Effort:** 4 days

**Current:** Separate Mail, SMS, WhatsApp services
**Needed:** Unified notification service with preferences, templates, delivery tracking

**Implementation:**

```typescript
// src/notifications/notification.service.ts
import { Injectable } from '@nestjs/common';
import { MailProducerService } from '../mail/services/mail.producer.service';
import { SmsProducerService } from '../sms/services/sms.producer.service';
import { WhatsappProducerService } from '../whatsapp/services/whatsapp.producer.service';
import { PrismaService } from '../prisma/service/prisma.service';

export enum NotificationChannel {
  EMAIL = 'email',
  SMS = 'sms',
  WHATSAPP = 'whatsapp',
  IN_APP = 'in_app',
  PUSH = 'push',
}

export enum NotificationPriority {
  LOW = 'low',
  NORMAL = 'normal',
  HIGH = 'high',
  URGENT = 'urgent',
}

interface NotificationPayload {
  userId: number;
  companyId: number;
  type: string;
  channels: NotificationChannel[];
  priority?: NotificationPriority;
  template: string;
  data: Record<string, any>;
  scheduledFor?: Date;
}

@Injectable()
export class NotificationService {
  constructor(
    private prisma: PrismaService,
    private mailProducer: MailProducerService,
    private smsProducer: SmsProducerService,
    private whatsappProducer: WhatsappProducerService,
  ) {}

  async send(payload: NotificationPayload) {
    // Get user preferences
    const preferences = await this.getUserPreferences(payload.userId);
    
    // Filter channels based on preferences
    const allowedChannels = payload.channels.filter(channel =>
      preferences[channel]?.enabled !== false
    );

    // Create notification record
    const notification = await this.prisma.notification.create({
      data: {
        userId: payload.userId,
        companyId: payload.companyId,
        type: payload.type,
        priority: payload.priority || NotificationPriority.NORMAL,
        template: payload.template,
        data: payload.data,
        scheduledFor: payload.scheduledFor,
        status: 'pending',
      },
    });

    // Send through each channel
    const deliveryPromises = allowedChannels.map(channel =>
      this.sendThroughChannel(channel, notification.id, payload)
    );

    await Promise.allSettled(deliveryPromises);

    return notification;
  }

  private async sendThroughChannel(
    channel: NotificationChannel,
    notificationId: number,
    payload: NotificationPayload,
  ) {
    try {
      switch (channel) {
        case NotificationChannel.EMAIL:
          await this.mailProducer.sendMail({
            to: payload.data.email,
            template: payload.template,
            context: payload.data,
          });
          break;

        case NotificationChannel.SMS:
          await this.smsProducer.sendSms({
            to: payload.data.phone,
            message: this.renderTemplate(payload.template, payload.data),
          });
          break;

        case NotificationChannel.WHATSAPP:
          await this.whatsappProducer.sendMessage({
            to: payload.data.phone,
            message: this.renderTemplate(payload.template, payload.data),
          });
          break;

        case NotificationChannel.IN_APP:
          await this.createInAppNotification(payload);
          break;
      }

      await this.recordDelivery(notificationId, channel, 'sent');
    } catch (error) {
      await this.recordDelivery(notificationId, channel, 'failed', error.message);
    }
  }

  private async getUserPreferences(userId: number) {
    const prefs = await this.prisma.notificationPreference.findUnique({
      where: { userId },
    });

    return prefs || {
      email: { enabled: true },
      sms: { enabled: true },
      whatsapp: { enabled: true },
      in_app: { enabled: true },
      push: { enabled: true },
    };
  }

  private renderTemplate(template: string, data: Record<string, any>): string {
    // Simple template rendering - replace with Handlebars in production
    return template.replace(/\{\{(\w+)\}\}/g, (match, key) => data[key] || match);
  }

  private async createInAppNotification(payload: NotificationPayload) {
    return this.prisma.inAppNotification.create({
      data: {
        userId: payload.userId,
        title: payload.data.title,
        message: payload.data.message,
        type: payload.type,
        read: false,
      },
    });
  }

  private async recordDelivery(
    notificationId: number,
    channel: string,
    status: string,
    error?: string,
  ) {
    return this.prisma.notificationDelivery.create({
      data: {
        notificationId,
        channel,
        status,
        error,
        deliveredAt: status === 'sent' ? new Date() : null,
      },
    });
  }

  async markAsRead(notificationId: number, userId: number) {
    return this.prisma.inAppNotification.updateMany({
      where: { id: notificationId, userId },
      data: { read: true, readAt: new Date() },
    });
  }

  async getUnreadCount(userId: number) {
    return this.prisma.inAppNotification.count({
      where: { userId, read: false },
    });
  }
}
```

**Prisma Schema:**
```prisma
model Notification {
  id          Int      @id @default(autoincrement())
  userId      Int
  companyId   Int
  type        String
  priority    String   @default("normal")
  template    String
  data        Json
  scheduledFor DateTime?
  status      String   @default("pending")
  createdAt   DateTime @default(now())
  
  user        User     @relation(fields: [userId], references: [id])
  company     Company  @relation(fields: [companyId], references: [id])
  deliveries  NotificationDelivery[]
  
  @@index([userId, status])
  @@index([companyId, createdAt])
  @@map("notifications")
}

model NotificationDelivery {
  id             Int      @id @default(autoincrement())
  notificationId Int
  channel        String
  status         String
  error          String?
  deliveredAt    DateTime?
  createdAt      DateTime @default(now())
  
  notification   Notification @relation(fields: [notificationId], references: [id])
  
  @@index([notificationId, channel])
  @@map("notification_deliveries")
}

model NotificationPreference {
  id        Int      @id @default(autoincrement())
  userId    Int      @unique
  email     Json     @default("{\"enabled\": true}")
  sms       Json     @default("{\"enabled\": true}")
  whatsapp  Json     @default("{\"enabled\": true}")
  inApp     Json     @default("{\"enabled\": true}")
  push      Json     @default("{\"enabled\": true}")
  updatedAt DateTime @updatedAt
  
  user      User     @relation(fields: [userId], references: [id])
  
  @@map("notification_preferences")
}

model InAppNotification {
  id        Int      @id @default(autoincrement())
  userId    Int
  title     String
  message   String
  type      String
  read      Boolean  @default(false)
  readAt    DateTime?
  createdAt DateTime @default(now())
  
  user      User     @relation(fields: [userId], references: [id])
  
  @@index([userId, read])
  @@map("in_app_notifications")
}
```

---

### 5. **Backup & Recovery Service** 💾
**Priority:** HIGH | **Effort:** 2 days

```typescript
// src/backup/backup.service.ts
import { Injectable } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { exec } from 'child_process';
import { promisify } from 'util';
import * as AWS from 'aws-sdk';

const execAsync = promisify(exec);

@Injectable()
export class BackupService {
  private s3: AWS.S3;

  constructor() {
    this.s3 = new AWS.S3({
      accessKeyId: process.env.AWS_ACCESS_KEY_ID,
      secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
      region: process.env.AWS_REGION,
    });
  }

  @Cron(CronExpression.EVERY_DAY_AT_2AM)
  async performDailyBackup() {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const filename = `backup-${timestamp}.sql`;

    try {
      // Create database backup
      await this.createDatabaseBackup(filename);

      // Upload to S3
      await this.uploadToS3(filename);

      // Verify backup
      await this.verifyBackup(filename);

      // Clean old backups (keep last 30 days)
      await this.cleanOldBackups(30);

      console.log(`Backup completed successfully: ${filename}`);
    } catch (error) {
      console.error('Backup failed:', error);
      // Send alert
    }
  }

  private async createDatabaseBackup(filename: string) {
    const command = `pg_dump ${process.env.DATABASE_URL} > /tmp/${filename}`;
    await execAsync(command);
  }

  private async uploadToS3(filename: string) {
    const fileContent = require('fs').readFileSync(`/tmp/${filename}`);
    
    await this.s3.upload({
      Bucket: process.env.BACKUP_BUCKET,
      Key: `backups/${filename}`,
      Body: fileContent,
      ServerSideEncryption: 'AES256',
    }).promise();
  }

  private async verifyBackup(filename: string) {
    const headObject = await this.s3.headObject({
      Bucket: process.env.BACKUP_BUCKET,
      Key: `backups/${filename}`,
    }).promise();

    if (!headObject.ContentLength || headObject.ContentLength < 1000) {
      throw new Error('Backup file is too small or empty');
    }
  }

  private async cleanOldBackups(daysToKeep: number) {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - daysToKeep);

    const objects = await this.s3.listObjectsV2({
      Bucket: process.env.BACKUP_BUCKET,
      Prefix: 'backups/',
    }).promise();

    const oldBackups = objects.Contents.filter(
      obj => obj.LastModified < cutoffDate
    );

    for (const backup of oldBackups) {
      await this.s3.deleteObject({
        Bucket: process.env.BACKUP_BUCKET,
        Key: backup.Key,
      }).promise();
    }
  }

  async restoreFromBackup(filename: string) {
    // Download from S3
    const backup = await this.s3.getObject({
      Bucket: process.env.BACKUP_BUCKET,
      Key: `backups/${filename}`,
    }).promise();

    // Write to temp file
    require('fs').writeFileSync(`/tmp/${filename}`, backup.Body);

    // Restore database
    const command = `psql ${process.env.DATABASE_URL} < /tmp/${filename}`;
    await execAsync(command);
  }
}
```

---

## 📋 COMPLETE SERVICES CHECKLIST

### Core Business Services (Already Have ✅)
- [x] User Management
- [x] Company Management
- [x] Company Users (Multi-tenancy)
- [x] Authentication & Authorization
- [x] Tasks Management
- [x] Appointments Management
- [x] Products/Services Catalog
- [x] Statistics & Analytics

### Infrastructure Services

#### Critical (Implement Now)
- [ ] **Audit Service** - Track all actions
- [ ] **Enhanced Logging** - Structured logs with context
- [ ] **Advanced Monitoring** - Business + technical metrics
- [ ] **Notification Orchestration** - Unified notifications
- [ ] **Backup & Recovery** - Automated backups

#### High Priority (Next Sprint)
- [ ] **Security Service** - Encryption, hashing, token management
- [ ] **Validation Service** - Advanced validation rules
- [ ] **Cache Service** - Multi-level caching strategy
- [ ] **Search Service** - Full-text search (Elasticsearch)
- [ ] **Report Generation** - PDF/Excel reports

#### Medium Priority (Future)
- [ ] **i18n Service** - Multi-language support
- [ ] **Feature Flags** - A/B testing, gradual rollouts
- [ ] **Webhook Service** - External integrations
- [ ] **Export/Import Service** - Data migration
- [ ] **Scheduler Service** - Advanced job scheduling

---

## 🎯 NEXT STEPS

### Week 1: Foundation
1. Implement Audit Service
2. Enhance Logging Service
3. Add correlation IDs to all requests

### Week 2: Monitoring
1. Implement Advanced Monitoring
2. Add business metrics tracking
3. Set up alerting

### Week 3: Notifications
1. Build Notification Orchestration
2. Implement user preferences
3. Add delivery tracking

### Week 4: Reliability
1. Implement Backup Service
2. Add health checks for all dependencies
3. Document disaster recovery procedures

---

**Status:** Ready for Implementation
**Version:** 1.0
**Last Updated:** 2025
