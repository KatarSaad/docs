# Workshop Programs & Team Onboarding
## Complete Training Curriculum for the @creotn System

---

## 🎓 Part 4: Workshop Programs

### Workshop Format 1: Half-Day Intensive (4 Hours)

**Target Audience:** Developers who need to start using the system immediately

**Prerequisites:**
- TypeScript knowledge
- NestJS basics
- Git/GitHub familiarity

**Materials Needed:**
- Laptop with Node.js 18+
- VS Code or preferred IDE
- Access to system-monorepo repository
- Docker Desktop (for database)

---

#### Hour 1: Foundation (60 minutes)

**Segment 1: Introduction & Setup (10 minutes)**

**Instructor Script:**
```
"Welcome! Today you'll learn to build production features in minutes instead of weeks.

By end of today, you will:
1. Understand the Result pattern
2. Use 5+ packages confidently
3. Build a complete feature from scratch
4. Publish your first package

Let's start with setup..."
```

**Setup Checklist:**
```bash
# 1. Clone repository
git clone https://github.com/your-org/system-monorepo.git
cd system-monorepo

# 2. Install dependencies
pnpm install

# 3. Start database
docker run -d -p 3307:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=system_db \
  -e MYSQL_USER=system_user \
  -e MYSQL_PASSWORD=password \
  mysql:8

# 4. Setup environment
cd services/api
cp .env.example .env

# 5. Generate Prisma client
pnpm db:generate
pnpm db:push

# 6. Start API
pnpm dev
```

**Verify Setup:**
- API running on http://localhost:3000
- Database connected
- Prisma client generated

---

**Segment 2: System Overview (15 minutes)**

**Presentation:**

Show architecture diagram:
```
system-monorepo/
├── packages/              (30 packages)
│   ├── core/             → Result, BaseService, Logger
│   ├── infrastructure/   → PrismaService, Database
│   ├── security/         → Password, JWT, RBAC
│   ├── notifications/    → Email, SMS, Push, In-App
│   ├── audit/            → Audit logging
│   ├── monitoring/       → Metrics, tracing
│   └── ... 24 more
│
└── services/
    └── api/              → Main application
```

**Key Concepts:**
1. **Package Independence** - Each package is self-contained
2. **Dependency Layers** - Foundation → Enterprise → Business
3. **Result Pattern** - No exceptions, explicit error handling
4. **BaseService** - Consistent logging and utilities

**Interactive Demo:**
```bash
# Show package structure
cd packages/core
ls -la src/

# Show exports
cat src/index.ts

# Show a real service
cat src/services/base.service.ts
```

**Reference Files:**
- `packages/core/src/index.ts` - All core exports
- `packages/core/src/common/result.ts` - Result pattern
- `packages/core/src/services/base.service.ts` - BaseService
- `services/api/src/app.module.ts` - Package imports

---

**Segment 3: Result Pattern Exercise (15 minutes)**

**Learning Objective:** Understand and use Result<T> pattern

**Instructor Demo (5 minutes):**

```typescript
// File: exercises/01-result-pattern/demo.ts

// ❌ OLD WAY: Exception-based
async function getUserOld(id: string): Promise<User> {
  const user = await db.user.findUnique({ where: { id } });
  if (!user) throw new Error('User not found');
  if (!user.isActive) throw new Error('User inactive');
  return user;
}

// Caller must use try-catch
try {
  const user = await getUserOld('123');
  console.log(user.name);
} catch (error) {
  console.error(error.message); // What type of error?
}

// ✅ NEW WAY: Result pattern
import { Result } from '@creotn/core';

async function getUser(id: string): Promise<Result<User>> {
  const user = await db.user.findUnique({ where: { id } });
  if (!user) return Result.fail('User not found');
  if (!user.isActive) return Result.fail('User inactive');
  return Result.ok(user);
}

// Caller has explicit error handling
const result = await getUser('123');
if (result.isFailure) {
  console.error(result.error); // Clear error message
  return;
}
const user = result.value; // TypeScript knows this is User
console.log(user.name);
```

**Hands-On Exercise (10 minutes):**

**Task:** Convert existing function to use Result pattern

```typescript
// File: exercises/01-result-pattern/exercise.ts

// TODO: Convert this function to use Result pattern
async function getOrderById(orderId: string): Promise<Order> {
  const order = await prisma.order.findUnique({ where: { id: orderId } });
  if (!order) throw new Error('Order not found');
  if (order.status === 'CANCELLED') throw new Error('Order cancelled');
  return order;
}

// TODO: Update this caller code
async function processOrder(orderId: string) {
  try {
    const order = await getOrderById(orderId);
    console.log('Processing order:', order.id);
  } catch (error) {
    console.error('Error:', error.message);
  }
}
```

**Solution:**
```typescript
// File: exercises/01-result-pattern/solution.ts
import { Result } from '@creotn/core';

async function getOrderById(orderId: string): Promise<Result<Order>> {
  const order = await prisma.order.findUnique({ where: { id: orderId } });
  if (!order) return Result.fail('Order not found');
  if (order.status === 'CANCELLED') return Result.fail('Order cancelled');
  return Result.ok(order);
}

async function processOrder(orderId: string): Promise<Result<void>> {
  const orderResult = await getOrderById(orderId);
  if (orderResult.isFailure) {
    console.error('Error:', orderResult.error);
    return Result.fail(orderResult.error);
  }
  
  const order = orderResult.value;
  console.log('Processing order:', order.id);
  return Result.ok();
}
```

**Instructor Review:**
- Check each participant's solution
- Explain common mistakes
- Show how TypeScript helps catch errors

---

**Segment 4: BaseService Exercise (20 minutes)**

**Learning Objective:** Extend BaseService for automatic logging and utilities

**Instructor Demo (8 minutes):**

```typescript
// File: exercises/02-base-service/demo.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { PrismaService } from '@creotn/infrastructure';

@Injectable()
export class ProductService extends BaseService {
  constructor(private prisma: PrismaService) {
    super('ProductService'); // Automatic logger setup
  }

  // Method 1: Using executeWithLogging
  async createProduct(data: CreateProductDto): Promise<Result<Product>> {
    return this.executeWithLogging(
      'createProduct',
      async () => {
        const product = await this.prisma.product.create({ data });
        return product;
      },
      { name: data.name, price: data.price } // Context for logs
    );
  }

  // Method 2: Using retry for external API
  async syncWithExternalAPI(productId: string): Promise<Result<void>> {
    return this.executeWithLogging('syncWithExternalAPI', async () => {
      await this.retry(async () => {
        // This will retry 3 times with exponential backoff
        await externalAPI.updateProduct(productId);
      });
    }, { productId });
  }

  // Method 3: Using validateInput
  async updatePrice(productId: string, newPrice: number): Promise<Result<Product>> {
    // Validate input first
    const validation = this.validateInput({ productId, newPrice }, (input) => {
      const errors: string[] = [];
      if (!input.productId) errors.push('Product ID required');
      if (input.newPrice <= 0) errors.push('Price must be positive');
      return errors;
    });

    if (validation.isFailure) {
      return Result.fail(validation.error);
    }

    return this.executeWithLogging('updatePrice', async () => {
      return await this.prisma.product.update({
        where: { id: productId },
        data: { price: newPrice }
      });
    }, { productId, newPrice });
  }
}
```

**Show Console Output:**
```
[ProductService] INFO: Starting createProduct { name: 'Laptop', price: 999.99 }
[ProductService] INFO: Completed createProduct { name: 'Laptop', price: 999.99, duration: 45 }

[ProductService] INFO: Starting syncWithExternalAPI { productId: 'prod_123' }
[ProductService] WARN: Attempt 1 failed, retrying in 1000ms { error: 'Network timeout' }
[ProductService] WARN: Attempt 2 failed, retrying in 2000ms { error: 'Network timeout' }
[ProductService] INFO: Completed syncWithExternalAPI { productId: 'prod_123', duration: 3250 }
```

**Hands-On Exercise (12 minutes):**

**Task:** Create a service that extends BaseService

```typescript
// File: exercises/02-base-service/exercise.ts

// TODO: Create CustomerService that extends BaseService
// TODO: Implement these methods using BaseService utilities:
// 1. createCustomer(data) - use executeWithLogging
// 2. sendWelcomeEmail(customerId) - use retry (external email API)
// 3. updateCustomer(id, data) - use validateInput + executeWithLogging

interface CreateCustomerDto {
  email: string;
  name: string;
  phone?: string;
}

interface UpdateCustomerDto {
  name?: string;
  phone?: string;
}

// Your implementation here:
```

**Solution:**
```typescript
// File: exercises/02-base-service/solution.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { PrismaService } from '@creotn/infrastructure';

@Injectable()
export class CustomerService extends BaseService {
  constructor(private prisma: PrismaService) {
    super('CustomerService');
  }

  async createCustomer(data: CreateCustomerDto): Promise<Result<Customer>> {
    return this.executeWithLogging(
      'createCustomer',
      async () => {
        const customer = await this.prisma.customer.create({ data });
        return customer;
      },
      { email: data.email, name: data.name }
    );
  }

  async sendWelcomeEmail(customerId: string): Promise<Result<void>> {
    return this.executeWithLogging('sendWelcomeEmail', async () => {
      await this.retry(async () => {
        await externalEmailAPI.send({
          to: customerId,
          template: 'welcome'
        });
      });
    }, { customerId });
  }

  async updateCustomer(
    id: string,
    data: UpdateCustomerDto
  ): Promise<Result<Customer>> {
    const validation = this.validateInput({ id, data }, (input) => {
      const errors: string[] = [];
      if (!input.id) errors.push('Customer ID required');
      if (input.data.name && input.data.name.length < 2) {
        errors.push('Name must be at least 2 characters');
      }
      return errors;
    });

    if (validation.isFailure) {
      return Result.fail(validation.error);
    }

    return this.executeWithLogging(
      'updateCustomer',
      async () => {
        return await this.prisma.customer.update({
          where: { id },
          data
        });
      },
      { customerId: id }
    );
  }
}
```

**Instructor Review:**
- Verify each participant's implementation
- Test the logging output
- Explain retry behavior with network failures

---

#### Hour 2: Using Packages (60 minutes)

**Segment 1: Package Ecosystem Tour (10 minutes)**

**Interactive Demo:**

```bash
# Show all packages
ls packages/

# Explore core package
cd packages/core
cat package.json
cat src/index.ts

# Explore notifications package
cd ../notifications
cat package.json
cat src/index.ts
cat src/services/notification.service.ts
```

**Package Overview Table:**

| Package | Purpose | Key Exports | Use When |
|---------|---------|-------------|----------|
| @creotn/core | Foundation patterns | Result, BaseService, Logger | Every service |
| @creotn/infrastructure | Database access | PrismaService | Need database |
| @creotn/security | Auth & encryption | PasswordService, JwtService | Authentication |
| @creotn/notifications | Multi-channel alerts | NotificationService | Send messages |
| @creotn/audit | Compliance logging | AuditService | Track actions |
| @creotn/monitoring | Metrics & tracing | MetricsService | Performance tracking |
| @creotn/validation | Input validation | ValidationService | Validate data |
| @creotn/file-storage | File management | FileStorageService | Upload/download |
| @creotn/queue | Background jobs | QueueService | Async processing |
| @creotn/cache | Redis caching | CacheService | Performance |

**Reference Files:**
- `packages/*/package.json` - Package metadata
- `packages/*/src/index.ts` - Public API exports
- `services/api/src/app.module.ts` - How packages are imported

---

**Segment 2: Build User Profile Service (25 minutes)**

**Learning Objective:** Compose multiple packages to build a feature

**Instructor Demo (10 minutes):**

```typescript
// File: exercises/03-user-profile/demo.ts
import { Injectable } from '@nestjs/common';
import { BaseService, Result } from '@creotn/core';
import { PrismaService } from '@creotn/infrastructure';
import { NotificationService } from '@creotn/notifications';
import { AuditService } from '@creotn/audit';
import { FileStorageService } from '@creotn/file-storage';

@Injectable()
export class UserProfileService extends BaseService {
  constructor(
    private prisma: PrismaService,
    private notifications: NotificationService,
    private audit: AuditService,
    private fileStorage: FileStorageService
  ) {
    super('UserProfileService');
  }

  async updateProfile(
    userId: string,
    data: {
      name?: string;
      bio?: string;
      avatar?: Buffer;
    }
  ): Promise<Result<User>> {
    return this.executeWithLogging(
      'updateProfile',
      async () => {
        let avatarUrl: string | undefined;

        // 1. Upload avatar if provided
        if (data.avatar) {
          const uploadResult = await this.fileStorage.upload({
            file: data.avatar,
            path: `avatars/${userId}`,
            contentType: 'image/jpeg'
          });

          if (uploadResult.isFailure) {
            throw new Error('Failed to upload avatar');
          }

          avatarUrl = uploadResult.value.url;
        }

        // 2. Update database
        const user = await this.prisma.user.update({
          where: { id: userId },
          data: {
            name: data.name,
            bio: data.bio,
            avatarUrl
          }
        });

        // 3. Send notification
        await this.notifications.send({
          userId,
          type: 'PROFILE_UPDATED',
          channel: 'IN_APP',
          title: 'Profile Updated',
          body: 'Your profile has been successfully updated'
        });

        // 4. Audit log
        await this.audit.log({
          userId,
          action: 'PROFILE_UPDATED',
          resource: 'User',
          resourceId: userId,
          timestamp: new Date(),
          metadata: { fields: Object.keys(data) }
        });

        return user;
      },
      { userId, fields: Object.keys(data) }
    );
  }
}
```

**Hands-On Exercise (15 minutes):**

**Task:** Build a complete user settings service

```typescript
// File: exercises/03-user-profile/exercise.ts

// TODO: Create UserSettingsService that:
// 1. Updates user email preferences
// 2. Sends confirmation notification
// 3. Logs the change in audit
// 4. Uses Result pattern for all operations

// Packages to use:
// - @creotn/core (BaseService, Result)
// - @creotn/infrastructure (PrismaService)
// - @creotn/notifications (NotificationService)
// - @creotn/audit (AuditService)

interface EmailPreferences {
  marketing: boolean;
  productUpdates: boolean;
  weeklyDigest: boolean;
}

// Your implementation here:
```

**Solution provided in exercises/03-user-profile/solution.ts**

---

**Segment 3: Add Notifications (15 minutes)**

**Learning Objective:** Use NotificationService for multi-channel messaging

**Instructor Demo:**

```typescript
// File: exercises/04-notifications/demo.ts
import { NotificationService } from '@creotn/notifications';

// Example 1: Send email
await this.notifications.send({
  userId: user.id,
  email: user.email,
  type: 'WELCOME',
  channel: 'EMAIL',
  title: 'Welcome!',
  body: `Hi ${user.name}, welcome to our platform!`
});

// Example 2: Send SMS
await this.notifications.send({
  userId: user.id,
  phone: user.phone,
  type: 'VERIFICATION',
  channel: 'SMS',
  title: 'Verify Phone',
  body: `Your code is: ${code}`
});

// Example 3: Send push notification
await this.notifications.send({
  userId: user.id,
  type: 'ORDER_SHIPPED',
  channel: 'PUSH',
  title: 'Order Shipped!',
  body: 'Your order is on the way',
  metadata: { orderId: order.id }
});

// Example 4: Send in-app notification
await this.notifications.send({
  userId: user.id,
  type: 'NEW_MESSAGE',
  channel: 'IN_APP',
  title: 'New Message',
  body: 'You have a new message from John'
});

// Example 5: Bulk notifications
const users = await this.prisma.user.findMany();
const notifications = users.map(user => ({
  userId: user.id,
  email: user.email,
  type: 'ANNOUNCEMENT',
  channel: 'EMAIL',
  title: 'New Feature Released',
  body: 'Check out our new dashboard!'
}));

await this.notifications.sendBulk(notifications);
```

**Hands-On Exercise:**
- Add notification to previous exercise
- Test different channels
- Handle notification failures

---

**Segment 4: Add Audit Logging (10 minutes)**

**Learning Objective:** Track all important actions for compliance

**Instructor Demo:**

```typescript
// File: exercises/05-audit/demo.ts
import { AuditService } from '@creotn/audit';

// Example 1: Simple audit log
await this.audit.log({
  userId: user.id,
  action: 'USER_LOGIN',
  resource: 'User',
  resourceId: user.id,
  timestamp: new Date()
});

// Example 2: Audit with metadata
await this.audit.log({
  userId: user.id,
  action: 'ORDER_CREATED',
  resource: 'Order',
  resourceId: order.id,
  timestamp: new Date(),
  metadata: {
    total: order.total,
    itemCount: order.items.length,
    paymentMethod: order.paymentMethod
  }
});

// Example 3: Audit with old/new values
await this.audit.log({
  userId: user.id,
  action: 'PRICE_UPDATED',
  resource: 'Product',
  resourceId: product.id,
  oldValues: { price: 99.99 },
  newValues: { price: 89.99 },
  timestamp: new Date()
});

// Example 4: Query audit logs
const logs = await this.audit.query({
  userId: user.id,
  action: 'ORDER_CREATED',
  startDate: new Date('2024-01-01'),
  endDate: new Date('2024-12-31')
});

// Example 5: Compliance report
const report = await this.audit.getComplianceReport(
  new Date('2024-01-01'),
  new Date('2024-12-31')
);
```

**Hands-On Exercise:**
- Add audit logging to all CRUD operations
- Query audit logs
- Generate compliance report

---

#### Break (15 minutes)

**Activities:**
- Stretch
- Coffee/snacks
- Network with other participants
- Ask questions

---

