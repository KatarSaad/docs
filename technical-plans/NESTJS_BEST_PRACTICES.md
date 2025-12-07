# NestJS Best Practices: @core Setup & Dependency Injection

## 🎯 Core Principles for Scalable NestJS Applications

### 1. Module Architecture Pattern

#### ✅ Use Global Modules Sparingly
```typescript
// ❌ BAD: Making everything global
@Global()
@Module({})
export class EveryModule {}

// ✅ GOOD: Only infrastructure/shared services
@Global()
@Module({})
export class CoreModule {}
```

**Rule**: Only mark as `@Global()` if used by 80%+ of your modules (Database, Config, Cache, Logger).

---

### 2. Dynamic Module Pattern (forRoot/forRootAsync)

#### ✅ Always Use Dynamic Modules for Configurable Services

```typescript
// ✅ BEST PRACTICE: Dynamic module with configuration
@Global()
@Module({})
export class CoreModule {
  static forRoot(options?: CoreModuleOptions): DynamicModule {
    return {
      module: CoreModule,
      providers: [
        {
          provide: 'CORE_OPTIONS',
          useValue: options || {},
        },
        CacheService,
        EventBusService,
      ],
      exports: [CacheService, EventBusService],
    };
  }
}

// Usage in AppModule
@Module({
  imports: [
    CoreModule.forRoot({
      cache: { ttl: 3600, maxSize: 1000 }
    })
  ]
})
export class AppModule {}
```

---

### 3. Dependency Injection Best Practices

#### ✅ Constructor Injection (Preferred)
```typescript
@Injectable()
export class UserService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly cache: CacheService,
    @Optional() private readonly logger?: LoggerService,
  ) {}
}
```

#### ✅ Use @Optional() for Non-Critical Dependencies
```typescript
@Injectable()
export class AuditService {
  constructor(
    @Optional() private eventBus?: EventBusService,
    @Optional() private metrics?: MetricsService,
  ) {
    // Service works even if optional deps are missing
  }
}
```

#### ✅ Interface-Based Injection
```typescript
// Define interface
export interface ICacheService {
  get(key: string): Promise<any>;
  set(key: string, value: any): Promise<void>;
}

// Provide with token
@Module({
  providers: [
    {
      provide: 'ICacheService',
      useClass: CacheService,
    },
  ],
})

// Inject using @Inject()
@Injectable()
export class UserService {
  constructor(
    @Inject('ICacheService') private cache: ICacheService,
  ) {}
}
```

---

### 4. Circular Dependency Prevention

#### ❌ AVOID: Direct Circular Dependencies
```typescript
// ❌ BAD: CoreModule imports AuditModule, AuditModule imports CoreModule
@Module({
  imports: [AuditModule],
})
export class CoreModule {}

@Module({
  imports: [CoreModule],
})
export class AuditModule {}
```

#### ✅ SOLUTION 1: Use forwardRef()
```typescript
@Module({
  imports: [forwardRef(() => AuditModule)],
})
export class CoreModule {}
```

#### ✅ SOLUTION 2: Extract Shared Module (BEST)
```typescript
// Create SharedModule with common services
@Global()
@Module({
  providers: [EventBusService, CacheService],
  exports: [EventBusService, CacheService],
})
export class SharedModule {}

// Both modules import SharedModule
@Module({
  imports: [SharedModule],
})
export class CoreModule {}

@Module({
  imports: [SharedModule],
})
export class AuditModule {}
```

#### ✅ SOLUTION 3: Use Interfaces (RECOMMENDED)
```typescript
// AuditModule doesn't import CoreModule, uses interfaces
@Injectable()
export class AuditService {
  constructor(
    @Optional() private eventBus?: { publish(event: any): void },
    @Optional() private cache?: { get(key: string): Promise<any> },
  ) {}
}
```

---

### 5. @core Package Integration Strategy

#### ✅ Proper Setup in AppModule

```typescript
@Module({
  imports: [
    // 1. Config first (needed by others)
    ConfigModule.forRoot({ isGlobal: true }),
    
    // 2. Core infrastructure
    CoreModule.forRoot({
      cache: { ttl: 3600 }
    }),
    
    // 3. Enterprise features (optional)
    ActionLimitsModule.forRoot({
      storage: 'prisma',
      defaultLimits: {
        login_attempt: { maxAttempts: 5, windowMs: 900000 }
      }
    }),
    
    FeatureFlagsModule.forRoot({
      cacheEnabled: true,
      defaultEnvironment: 'production'
    }),
    
    SystemSettingsModule.forRoot(),
    
    // 4. Utilities (if needed)
    CoreUtilsModule,
    
    // 5. Your business modules
    UsersModule,
    CompaniesModule,
  ],
})
export class AppModule {}
```

---

### 6. Provider Patterns

#### ✅ Factory Provider (for complex initialization)
```typescript
{
  provide: 'DATABASE_CONNECTION',
  useFactory: async (config: ConfigService) => {
    return await createConnection({
      host: config.get('DB_HOST'),
      port: config.get('DB_PORT'),
    });
  },
  inject: [ConfigService],
}
```

#### ✅ Async Provider (for async initialization)
```typescript
@Module({})
export class DatabaseModule {
  static forRootAsync(options: {
    useFactory: (...args: any[]) => Promise<DatabaseConfig>,
    inject?: any[],
  }): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        {
          provide: 'DATABASE_CONFIG',
          useFactory: options.useFactory,
          inject: options.inject || [],
        },
      ],
    };
  }
}
```

---

### 7. Module Organization for 1000+ Modules

```
src/
├── core/                    # Global infrastructure
│   ├── database/
│   ├── cache/
│   └── core.module.ts
│
├── shared/                  # Shared utilities (not global)
│   ├── utils/
│   ├── decorators/
│   └── shared.module.ts
│
├── features/                # Business modules
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.service.ts
│   │   └── users.controller.ts
│   ├── companies/
│   └── orders/
│
└── app.module.ts
```

#### ✅ Feature Module Pattern
```typescript
@Module({
  imports: [
    // Only import what you need
    SharedModule,  // If needed
  ],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],  // Only if other modules need it
})
export class UsersModule {}
```

---

### 8. Guards, Interceptors & Filters Setup

#### ✅ Global Providers (in AppModule)
```typescript
@Module({
  providers: [
    // Global exception filter
    {
      provide: APP_FILTER,
      useClass: GlobalExceptionFilter,
    },
    // Global interceptor
    {
      provide: APP_INTERCEPTOR,
      useClass: LoggingInterceptor,
    },
    // Global guard
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

#### ✅ Module-Specific Guards
```typescript
@Module({
  providers: [
    ActionLimitGuard,  // Available for injection
  ],
  exports: [ActionLimitGuard],
})
export class ActionLimitsModule {}

// Use in controller
@UseGuards(ActionLimitGuard)
@Controller('users')
export class UsersController {}
```

---

### 9. Testing Strategy

#### ✅ Unit Test with Mocks
```typescript
describe('UserService', () => {
  let service: UserService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: PrismaService,
          useValue: {
            user: {
              findUnique: jest.fn(),
              create: jest.fn(),
            },
          },
        },
      ],
    }).compile();

    service = module.get<UserService>(UserService);
    prisma = module.get<PrismaService>(PrismaService);
  });
});
```

---

### 10. Common Pitfalls & Solutions

#### ❌ Problem: "Cannot resolve dependencies"
```typescript
// Missing provider in module
@Module({
  providers: [UserService],  // ❌ Missing PrismaService
})
```

**✅ Solution**: Add all dependencies
```typescript
@Module({
  imports: [PrismaModule],  // Provides PrismaService
  providers: [UserService],
})
```

#### ❌ Problem: Circular dependency
**✅ Solution**: Use one of the 3 strategies from Section 4

#### ❌ Problem: Provider not found in child module
**✅ Solution**: Export from parent, import in child
```typescript
// ParentModule
@Module({
  providers: [SharedService],
  exports: [SharedService],  // ✅ Export it
})

// ChildModule
@Module({
  imports: [ParentModule],  // ✅ Import parent
})
```

---

## 📋 Checklist for @core Integration

- [ ] Import `CoreModule.forRoot()` in AppModule
- [ ] Import `ConfigModule.forRoot({ isGlobal: true })` first
- [ ] Use `@Optional()` for non-critical dependencies
- [ ] Avoid circular dependencies (use interfaces or forwardRef)
- [ ] Only mark infrastructure modules as `@Global()`
- [ ] Export services that other modules need
- [ ] Use dynamic modules (forRoot) for configurable services
- [ ] Test with `Test.createTestingModule()`

---

## 🚀 Performance Tips

1. **Lazy Loading**: Use dynamic imports for large modules
2. **Scope**: Use `@Injectable({ scope: Scope.REQUEST })` only when needed
3. **Caching**: Cache expensive operations in services
4. **Async Initialization**: Use `onModuleInit()` for async setup

```typescript
@Injectable()
export class UserService implements OnModuleInit {
  async onModuleInit() {
    // Initialize connections, warm up cache, etc.
  }
}
```

---

## 📚 Summary

**Golden Rules:**
1. **Global modules**: Only for infrastructure (Database, Config, Cache)
2. **Circular deps**: Use interfaces or extract shared module
3. **DI**: Constructor injection + @Optional() for flexibility
4. **Modules**: Import only what you need
5. **Testing**: Mock dependencies in tests
6. **Organization**: Core → Shared → Features

This architecture scales from 10 to 10,000 modules without dependency issues.
