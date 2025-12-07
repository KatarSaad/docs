# @creotn Packages - Complete Usage Guide for CXUP-BACKEND

## 📦 Available Packages

### 1. @creotn/core
**Main package with domain primitives, enterprise features, and utilities**

#### Installation
```typescript
import { 
  // Action Limits
  ActionLimit, ActionLimitGuard, ActionLimitsService,
  
  // Feature Flags
  FeatureFlag, FeatureFlagGuard, FeatureFlagsService,
  
  // System Settings
  SystemSettingsService,
  
  // Domain
  Entity, AggregateRoot, ValueObject, DomainEvent,
  
  // Common
  Result, Logger, Guard, Mapper,
  
  // Services
  CacheService, CryptoService, EventBusService,
  
  // Decorators
  Public, Retry, Cache, CurrentUser,
  
  // Guards
  JwtAuthGuard, RolesGuard,
  
  // Filters
  GlobalExceptionFilter, HttpExceptionFilter,
  
  // Interceptors
  LoggingInterceptor, TransformInterceptor, TimeoutInterceptor,
  
  // Pipes
  ValidationPipe, ParseObjectIdPipe,
  
  // Utils
  ArrayUtils, CryptoUtils, DateUtils, ObjectUtils, StringUtils
} from '@creotn/core';
```

---

## 🔐 Action Limits (Rate Limiting)

### Setup

#### 1. Import Module
```typescript
// app.module.ts
import { ActionLimitsModule } from '@creotn/core';

@Module({
  imports: [
    ActionLimitsModule.forRoot({
      prisma: prismaService, // Your Prisma instance
    }),
  ],
})
export class AppModule {}
```

#### 2. Use in Controllers
```typescript
import { ActionLimit, ActionLimitGuard } from '@creotn/core';

@Controller('auth')
export class AuthController {
  
  // Example 1: Login rate limiting
  @Public()
  @UseGuards(ActionLimitGuard)
  @ActionLimit('login_attempt', { contextFields: ['email', 'ip'] })
  @Post('signin')
  async login(@Body() dto: SignInDto) {
    return this.authService.signIn(dto);
  }

  // Example 2: Register rate limiting
  @Public()
  @UseGuards(ActionLimitGuard)
  @ActionLimit('register_attempt', { contextFields: ['email', 'ip'] })
  @Post('register')
  async register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  // Example 3: Custom context fields
  @UseGuards(ActionLimitGuard)
  @ActionLimit('export_data', { contextFields: ['userId', 'companyId'] })
  @Get('export')
  async export(@CurrentUser() user: User) {
    return this.dataService.export(user.id);
  }
}
```

#### 3. Create Limits via API
```typescript
// action-limits.controller.ts
import { ActionLimitsService } from '@creotn/core';

@Controller('action-limits')
export class ActionLimitsController {
  constructor(private actionLimitsService: ActionLimitsService) {}

  @Post()
  async createLimit(@Body() dto: CreateActionLimitDto) {
    return this.actionLimitsService.createLimit({
      action: 'login_attempt',
      scope: 'GLOBAL', // GLOBAL | TENANT | USER
      maxAttempts: 5,
      windowMs: 900000, // 15 minutes
      blockDurationMs: 1800000, // 30 minutes
      escalationFactor: 2.0, // Double block time on repeated violations
      contextFields: ['email', 'ip'],
      bypassIps: ['192.168.1.100'], // Whitelist
      bypassEmails: ['admin@company.com'],
      description: 'Login rate limit'
    });
  }
}
```

### Context Fields
Available fields you can use:
- `email` - From request body or user
- `userId` - From authenticated user
- `companyId` - From authenticated user
- `ip` - Request IP address
- `userAgent` - Browser/client info
- **Any field from request body** (e.g., `firstName`, `lastName`, `phone`)

### Scopes
- **GLOBAL**: System-wide limit (applies to everyone)
- **TENANT**: Company-specific limit (requires `companyId`)
- **USER**: User-specific limit (requires `userId`)

Priority: USER > TENANT > GLOBAL (most specific wins)

---

## 🚩 Feature Flags

### Setup

#### 1. Import Module
```typescript
import { FeatureFlagsModule } from '@creotn/core';

@Module({
  imports: [
    FeatureFlagsModule.forRoot({
      prisma: prismaService,
    }),
  ],
})
export class AppModule {}
```

#### 2. Use in Controllers
```typescript
import { FeatureFlag, FeatureFlagGuard } from '@creotn/core';

@Controller('features')
export class FeaturesController {
  
  // Example 1: Simple feature flag
  @UseGuards(FeatureFlagGuard)
  @FeatureFlag('new-dashboard')
  @Get('dashboard')
  async newDashboard() {
    return { message: 'New dashboard feature' };
  }

  // Example 2: With fallback
  @UseGuards(FeatureFlagGuard)
  @FeatureFlag('premium-export', { fallback: false })
  @Get('export-premium')
  async premiumExport() {
    return this.exportService.premiumExport();
  }
}
```

#### 3. Use in Services
```typescript
import { FeatureFlagsService } from '@creotn/core';

@Injectable()
export class PaymentService {
  constructor(private featureFlags: FeatureFlagsService) {}

  async processPayment(userId: number) {
    const isEnabled = await this.featureFlags.isEnabled('stripe-payment', {
      userId,
      companyId: user.companyId
    });

    if (isEnabled) {
      return this.stripePayment();
    } else {
      return this.legacyPayment();
    }
  }
}
```

---

## ⚙️ System Settings

### Setup

```typescript
import { SystemSettingsModule } from '@creotn/core';

@Module({
  imports: [
    SystemSettingsModule.forRoot({
      prisma: prismaService,
    }),
  ],
})
export class AppModule {}
```

### Usage

```typescript
import { SystemSettingsService } from '@creotn/core';

@Injectable()
export class ConfigService {
  constructor(private settings: SystemSettingsService) {}

  async getMaxUploadSize() {
    const result = await this.settings.getSetting('max_upload_size');
    return result.isSuccess ? result.value : 10485760; // 10MB default
  }

  async updateSetting() {
    await this.settings.updateSetting('max_upload_size', {
      value: 52428800, // 50MB
      type: 'number',
      category: 'uploads'
    });
  }
}
```

---

## 🛡️ Guards & Decorators

### Authentication

```typescript
import { JwtAuthGuard, RolesGuard, Public, CurrentUser } from '@creotn/core';

@Controller('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
export class AdminController {
  
  // Protected route
  @Get('dashboard')
  async dashboard(@CurrentUser() user: User) {
    return { user };
  }

  // Public route (bypass auth)
  @Public()
  @Get('health')
  async health() {
    return { status: 'ok' };
  }
}
```

### Caching

```typescript
import { Cache } from '@creotn/core';

@Controller('products')
export class ProductsController {
  
  // Cache for 5 minutes
  @Cache({ ttl: 300 })
  @Get()
  async findAll() {
    return this.productsService.findAll();
  }

  // Cache with custom key
  @Cache({ ttl: 600, key: 'product-{id}' })
  @Get(':id')
  async findOne(@Param('id') id: string) {
    return this.productsService.findOne(id);
  }
}
```

### Retry Logic

```typescript
import { Retry } from '@creotn/core';

@Injectable()
export class ExternalApiService {
  
  // Retry 3 times with 1s delay
  @Retry({ maxAttempts: 3, delay: 1000 })
  async fetchData() {
    return this.httpService.get('https://api.example.com/data');
  }

  // Retry with exponential backoff
  @Retry({ maxAttempts: 5, delay: 1000, backoff: 2 })
  async criticalOperation() {
    return this.externalService.call();
  }
}
```

---

## 🔍 Filters & Interceptors

### Global Exception Filter

```typescript
import { GlobalExceptionFilter } from '@creotn/core';

// main.ts
app.useGlobalFilters(new GlobalExceptionFilter());
```

### Logging Interceptor

```typescript
import { LoggingInterceptor } from '@creotn/core';

// main.ts
app.useGlobalInterceptors(new LoggingInterceptor());

// Or per controller
@UseInterceptors(LoggingInterceptor)
@Controller('users')
export class UsersController {}
```

### Transform Interceptor

```typescript
import { TransformInterceptor } from '@creotn/core';

// Wraps all responses in { data, statusCode, timestamp }
app.useGlobalInterceptors(new TransformInterceptor());
```

### Timeout Interceptor

```typescript
import { TimeoutInterceptor } from '@creotn/core';

// Timeout after 5 seconds
@UseInterceptors(new TimeoutInterceptor(5000))
@Get('slow-operation')
async slowOp() {
  return this.service.slowOperation();
}
```

---

## 🔧 Services

### CacheService

```typescript
import { CacheService } from '@creotn/core';

@Injectable()
export class UserService {
  constructor(private cache: CacheService) {}

  async getUser(id: string) {
    // Try cache first
    const cached = await this.cache.get(`user:${id}`);
    if (cached) return cached;

    // Fetch from DB
    const user = await this.db.user.findUnique({ where: { id } });
    
    // Cache for 10 minutes
    await this.cache.set(`user:${id}`, user, 600);
    
    return user;
  }

  async invalidateUser(id: string) {
    await this.cache.del(`user:${id}`);
  }
}
```

### CryptoService

```typescript
import { CryptoService } from '@creotn/core';

@Injectable()
export class AuthService {
  constructor(private crypto: CryptoService) {}

  async hashPassword(password: string) {
    return this.crypto.hash(password);
  }

  async verifyPassword(password: string, hash: string) {
    return this.crypto.compare(password, hash);
  }

  generateToken() {
    return this.crypto.generateRandomString(32);
  }
}
```

### EventBusService

```typescript
import { EventBusService, DomainEvent } from '@creotn/core';

// Define event
class UserCreatedEvent extends DomainEvent {
  constructor(public userId: string, public email: string) {
    super();
  }
}

// Publish event
@Injectable()
export class UserService {
  constructor(private eventBus: EventBusService) {}

  async createUser(dto: CreateUserDto) {
    const user = await this.db.user.create({ data: dto });
    
    // Publish event
    await this.eventBus.publish(
      new UserCreatedEvent(user.id, user.email)
    );
    
    return user;
  }
}

// Subscribe to event
@Injectable()
export class EmailService implements OnModuleInit {
  constructor(private eventBus: EventBusService) {}

  onModuleInit() {
    this.eventBus.subscribe(UserCreatedEvent, async (event) => {
      await this.sendWelcomeEmail(event.email);
    });
  }
}
```

---

## 🧰 Utilities

### ArrayUtils

```typescript
import { ArrayUtils } from '@creotn/core';

// Remove duplicates
const unique = ArrayUtils.unique([1, 2, 2, 3, 3, 4]);
// [1, 2, 3, 4]

// Chunk array
const chunks = ArrayUtils.chunk([1, 2, 3, 4, 5], 2);
// [[1, 2], [3, 4], [5]]

// Group by property
const grouped = ArrayUtils.groupBy(users, 'role');
// { admin: [...], user: [...] }

// Flatten nested arrays
const flat = ArrayUtils.flatten([[1, 2], [3, [4, 5]]]);
// [1, 2, 3, 4, 5]
```

### StringUtils

```typescript
import { StringUtils } from '@creotn/core';

// Slugify
StringUtils.slugify('Hello World!'); // 'hello-world'

// Truncate
StringUtils.truncate('Long text...', 10); // 'Long te...'

// Capitalize
StringUtils.capitalize('hello'); // 'Hello'

// Random string
StringUtils.random(16); // 'a1b2c3d4e5f6g7h8'
```

### DateUtils

```typescript
import { DateUtils } from '@creotn/core';

// Format date
DateUtils.format(new Date(), 'YYYY-MM-DD'); // '2025-11-07'

// Add days
DateUtils.addDays(new Date(), 7); // Date 7 days from now

// Difference in days
DateUtils.diffInDays(date1, date2); // 5

// Is past
DateUtils.isPast(new Date('2020-01-01')); // true
```

### ObjectUtils

```typescript
import { ObjectUtils } from '@creotn/core';

// Deep clone
const cloned = ObjectUtils.deepClone(obj);

// Deep merge
const merged = ObjectUtils.deepMerge(obj1, obj2);

// Pick properties
const picked = ObjectUtils.pick(user, ['id', 'email']);

// Omit properties
const omitted = ObjectUtils.omit(user, ['password']);
```

---

## 📊 Domain-Driven Design

### Entity

```typescript
import { Entity } from '@creotn/core';

export class User extends Entity<string> {
  private email: string;
  private name: string;

  constructor(id: string, email: string, name: string) {
    super(id);
    this.email = email;
    this.name = name;
  }

  getEmail(): string {
    return this.email;
  }

  changeName(newName: string): void {
    this.name = newName;
  }
}
```

### Value Object

```typescript
import { ValueObject } from '@creotn/core';

interface EmailProps {
  value: string;
}

export class Email extends ValueObject<EmailProps> {
  get value(): string {
    return this.props.value;
  }

  private constructor(props: EmailProps) {
    super(props);
  }

  static create(email: string): Email {
    if (!this.isValid(email)) {
      throw new Error('Invalid email');
    }
    return new Email({ value: email });
  }

  private static isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }
}
```

### Aggregate Root

```typescript
import { AggregateRoot, DomainEvent } from '@creotn/core';

class OrderCreatedEvent extends DomainEvent {
  constructor(public orderId: string) {
    super();
  }
}

export class Order extends AggregateRoot<string> {
  private items: OrderItem[] = [];
  private status: OrderStatus;

  addItem(item: OrderItem): void {
    this.items.push(item);
    this.addDomainEvent(new OrderCreatedEvent(this.id));
  }

  getTotal(): number {
    return this.items.reduce((sum, item) => sum + item.price, 0);
  }
}
```

---

## 🎯 Best Practices

### 1. Action Limits
- Use `['email', 'ip']` for login/register
- Use `['userId', 'companyId']` for API calls
- Set `escalationFactor: 2.0` for progressive blocking
- Whitelist office IPs in `bypassIps`

### 2. Feature Flags
- Use for gradual rollouts
- Test new features with specific users
- A/B testing scenarios

### 3. Caching
- Cache expensive DB queries
- Use short TTL for frequently changing data
- Invalidate cache on updates

### 4. Error Handling
- Use `Result<T>` pattern for operations that can fail
- Use `GlobalExceptionFilter` for consistent error responses
- Log errors with context

### 5. Security
- Always use `@UseGuards(JwtAuthGuard)` for protected routes
- Use `@Public()` explicitly for public routes
- Validate all inputs with `ValidationPipe`

---

## 📝 Complete Example

```typescript
// user.controller.ts
import {
  ActionLimit,
  ActionLimitGuard,
  JwtAuthGuard,
  RolesGuard,
  Public,
  CurrentUser,
  Cache,
  Retry,
  ValidationPipe,
  LoggingInterceptor,
} from '@creotn/core';

@Controller('users')
@UseGuards(JwtAuthGuard, RolesGuard)
@UseInterceptors(LoggingInterceptor)
export class UsersController {
  constructor(
    private usersService: UsersService,
    private cache: CacheService,
  ) {}

  // Public registration with rate limiting
  @Public()
  @UseGuards(ActionLimitGuard)
  @ActionLimit('register_attempt', { contextFields: ['email', 'ip'] })
  @Post('register')
  @UsePipes(new ValidationPipe())
  async register(@Body() dto: RegisterDto) {
    return this.usersService.register(dto);
  }

  // Cached user list
  @Cache({ ttl: 300 })
  @Get()
  async findAll() {
    return this.usersService.findAll();
  }

  // Get current user
  @Get('me')
  async getProfile(@CurrentUser() user: User) {
    return this.usersService.findOne(user.id);
  }

  // Rate limited export
  @UseGuards(ActionLimitGuard)
  @ActionLimit('export_users', { contextFields: ['userId', 'companyId'] })
  @Get('export')
  @Retry({ maxAttempts: 3, delay: 1000 })
  async export(@CurrentUser() user: User) {
    return this.usersService.exportData(user.companyId);
  }
}
```

---

## 🚀 Quick Start Checklist

- [ ] Install `@creotn/core` package
- [ ] Import required modules in `app.module.ts`
- [ ] Run Prisma migration for action limits
- [ ] Add `GlobalExceptionFilter` to main.ts
- [ ] Add `ValidationPipe` globally
- [ ] Configure action limits for login/register
- [ ] Set up caching for expensive queries
- [ ] Add logging interceptor
- [ ] Test rate limiting
- [ ] Monitor logs and adjust limits

---

## 📚 Additional Resources

- [Action Limits Migration Guide](./ACTION_LIMIT_MIGRATION_GUIDE.md)
- [Enterprise Features Guide](./packages/core/ENTERPRISE_FEATURES_GUIDE.md)
- [Package Analysis Report](./packages/docs/PACKAGES_ANALYSIS_REPORT.md)

---

**Need help?** Check the package README files or contact the team!
