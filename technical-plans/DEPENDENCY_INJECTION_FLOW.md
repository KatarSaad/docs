# 🔍 Dependency Injection Flow - How Services Are Injected

## 📊 The Complete Flow

```
AppModule (app.module.ts)
    ↓ imports
CoreModule.forRoot() → @Global() → Provides: CacheService, EventBusService, CryptoService
CoreUtilsModule → @Global() → Provides: CronService, CsvService, EmailService, etc.
ActionLimitsModule.forRoot() → @Global() → Provides: ActionLimitsService
FeatureFlagsModule.forRoot() → @Global() → Provides: FeatureFlagsService
PrismaModule → @Global() → Provides: PrismaService
    ↓
DemoModule (demo.module.ts)
    ↓ providers
DemoService (demo.service.ts)
    ↓ constructor injection
All services are automatically available!
```

---

## 🎯 Where Services Are Provided

### 1. **CacheService, EventBusService, CryptoService**
**Provided by:** `CoreModule.forRoot()`

```typescript
// In AppModule
CoreModule.forRoot()

// CoreModule definition (in @creotn/core)
@Global()
@Module({})
export class CoreModule {
  static forRoot(): DynamicModule {
    return {
      module: CoreModule,
      providers: [
        CacheService,      // ← Injected here
        EventBusService,   // ← Injected here
        CryptoService,     // ← Injected here
      ],
      exports: [CacheService, EventBusService, CryptoService],
    };
  }
}
```

---

### 2. **CronService, CsvService, EmailService, NotificationService, ValidatedConfigService**
**Provided by:** `CoreUtilsModule`

```typescript
// In AppModule
CoreUtilsModule

// CoreUtilsModule definition (in @creotn/core)
@Global()
@Module({
  providers: [
    CronService,              // ← Injected here
    CsvService,               // ← Injected here
    EmailService,             // ← Injected here
    NotificationService,      // ← Injected here
    ValidatedConfigService,   // ← Injected here
  ],
  exports: [
    CronService,
    CsvService,
    EmailService,
    NotificationService,
    ValidatedConfigService,
  ],
})
export class CoreUtilsModule {}
```

---

### 3. **ActionLimitsService**
**Provided by:** `ActionLimitsModule.forRoot()`

```typescript
// In AppModule
ActionLimitsModule.forRoot()

// ActionLimitsModule definition (in @creotn/core)
@Global()
@Module({})
export class ActionLimitsModule {
  static forRoot(): DynamicModule {
    return {
      module: ActionLimitsModule,
      providers: [
        ActionLimitsService,  // ← Injected here
        ActionLimitGuard,
      ],
      exports: [ActionLimitsService, ActionLimitGuard],
    };
  }
}
```

---

### 4. **FeatureFlagsService**
**Provided by:** `FeatureFlagsModule.forRoot()`

```typescript
// In AppModule
FeatureFlagsModule.forRoot()

// FeatureFlagsModule definition (in @creotn/core)
@Global()
@Module({})
export class FeatureFlagsModule {
  static forRoot(): DynamicModule {
    return {
      module: FeatureFlagsModule,
      providers: [
        FeatureFlagsService,  // ← Injected here
        FeatureFlagGuard,
      ],
      exports: [FeatureFlagsService, FeatureFlagGuard],
    };
  }
}
```

---

### 5. **PrismaService**
**Provided by:** `PrismaModule`

```typescript
// In AppModule
PrismaModule

// PrismaModule definition (in @creotn/infrastructure)
@Global()
@Module({
  providers: [PrismaService],  // ← Injected here
  exports: [PrismaService],
})
export class PrismaModule {}
```

---

## 🔑 Key Concept: @Global() Decorator

**Why DemoModule doesn't need imports:**

```typescript
@Module({
  imports: [],  // ← EMPTY! No imports needed
  providers: [DemoService],
})
export class DemoModule {}
```

**Because all provider modules are marked `@Global()`:**

```typescript
@Global()  // ← This makes providers available everywhere
@Module({
  providers: [CacheService],
  exports: [CacheService],
})
export class CoreModule {}
```

---

## 📝 The Injection Process

### Step 1: AppModule imports global modules
```typescript
@Module({
  imports: [
    CoreModule.forRoot(),        // Registers CacheService globally
    CoreUtilsModule,             // Registers CronService globally
    ActionLimitsModule.forRoot(), // Registers ActionLimitsService globally
    // ... more global modules
    DemoModule,                  // Your feature module
  ],
})
export class AppModule {}
```

### Step 2: DemoService requests dependencies
```typescript
@Injectable()
export class DemoService {
  constructor(
    private readonly cacheService: CacheService,  // ← NestJS finds this in global scope
    private readonly cronService?: CronService,   // ← NestJS finds this in global scope
  ) {}
}
```

### Step 3: NestJS Dependency Injection Container
```
1. DemoService requests CacheService
2. NestJS checks DemoModule providers → Not found
3. NestJS checks parent module (AppModule) → Not found
4. NestJS checks @Global() modules → Found in CoreModule!
5. NestJS injects CacheService instance into DemoService
```

---

## 🎓 Why This Works

### Traditional Approach (Without @Global)
```typescript
// ❌ Would need this:
@Module({
  imports: [
    CoreModule,
    CoreUtilsModule,
    ActionLimitsModule,
    FeatureFlagsModule,
    PrismaModule,
  ],
  providers: [DemoService],
})
export class DemoModule {}
```

### With @Global Approach
```typescript
// ✅ Clean and simple:
@Module({
  imports: [],  // Nothing needed!
  providers: [DemoService],
})
export class DemoModule {}
```

---

## 🔍 Verification: Check What's Injected

Run this endpoint to see all injected services:

```bash
GET http://localhost:8080/demo/all
```

Response shows which services are available:
```json
{
  "cache": { "cached": {...}, "stats": {...} },           // ✅ CacheService injected
  "eventBus": { "message": "Event published" },           // ✅ EventBusService injected
  "crypto": { "hashed": "...", "isValid": true },         // ✅ CryptoService injected
  "csv": { "error": "CSV service not available" },        // ⚠️ CsvService optional
  "email": { "error": "Email service not available" },    // ⚠️ EmailService optional
  "actionLimits": { "canProceed": {...} },                // ✅ ActionLimitsService injected
  "featureFlags": { "isEnabled": false },                 // ✅ FeatureFlagsService injected
  "prisma": { "count": [...] }                            // ✅ PrismaService injected
}
```

---

## 📋 Summary

| Service | Provided By | Decorator | Available In |
|---------|-------------|-----------|--------------|
| CacheService | CoreModule.forRoot() | @Global() | All modules |
| EventBusService | CoreModule.forRoot() | @Global() | All modules |
| CryptoService | CoreModule.forRoot() | @Global() | All modules |
| CronService | CoreUtilsModule | @Global() | All modules |
| CsvService | CoreUtilsModule | @Global() | All modules |
| EmailService | CoreUtilsModule | @Global() | All modules |
| NotificationService | CoreUtilsModule | @Global() | All modules |
| ValidatedConfigService | CoreUtilsModule | @Global() | All modules |
| ActionLimitsService | ActionLimitsModule.forRoot() | @Global() | All modules |
| FeatureFlagsService | FeatureFlagsModule.forRoot() | @Global() | All modules |
| PrismaService | PrismaModule | @Global() | All modules |

---

## 🚀 Best Practice

**Use @Global() for:**
- Infrastructure services (Database, Cache, Config)
- Cross-cutting concerns (Logging, Monitoring, Events)
- Services used by 80%+ of modules

**Don't use @Global() for:**
- Business logic services
- Feature-specific services
- Services used by only a few modules

---

**Key Takeaway:** `@Global()` + `exports` = Available everywhere without imports! 🎯
