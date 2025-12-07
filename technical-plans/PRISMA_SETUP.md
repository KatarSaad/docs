# PrismaService Setup for CXUP-BACKEND

## Problem
`ActionLimitsService` needs `PrismaService` but it's undefined because the DI isn't properly configured.

## Solution

### 1. Install Infrastructure Package
```bash
pnpm add @creotn/infrastructure@1.0.0
```

### 2. Update app.module.ts

```typescript
import { Module } from '@nestjs/common';
import { PrismaService } from '@creotn/infrastructure';
import {
  ActionLimitsModule,
  FeatureFlagsModule,
  SystemSettingsModule,
  GlobalExceptionFilter,
  LoggingInterceptor,
} from '@creotn/core';

@Module({
  imports: [
    // Enterprise modules
    ActionLimitsModule.forRoot(),
    FeatureFlagsModule.forRoot(),
    SystemSettingsModule.forRoot(),
    // ... other modules
  ],
  providers: [
    // Provide PrismaService
    PrismaService,
    {
      provide: 'PRISMA_SERVICE',
      useExisting: PrismaService,
    },
    // Global filters and interceptors
    {
      provide: 'APP_FILTER',
      useClass: GlobalExceptionFilter,
    },
    {
      provide: 'APP_INTERCEPTOR',
      useClass: LoggingInterceptor,
    },
  ],
  exports: [PrismaService],
})
export class AppModule {}
```

### 3. Use ActionLimits in Controllers

```typescript
import { Controller, Post, UseGuards } from '@nestjs/common';
import { ActionLimitsService } from '@creotn/core';

@Controller('auth')
export class AuthController {
  constructor(
    private authService: AuthService,
    private actionLimits: ActionLimitsService
  ) {}

  @Post('signin')
  async login(@Body() dto: SignInDto, @Ip() ip: string) {
    // Check limit manually
    const limitCheck = await this.actionLimits.checkLimit('login_attempt', {
      email: dto.email,
      ip
    });

    if (limitCheck.isSuccess) {
      const status = limitCheck.getValue();
      if (status.isBlocked) {
        throw new ForbiddenException('Too many attempts');
      }
    }

    // Perform login
    const result = await this.authService.signIn(dto);

    // Record attempt
    await this.actionLimits.recordAttempt('login_attempt', {
      email: dto.email,
      ip
    }, { success: true });

    return result;
  }
}
```

## Current Status

✅ PrismaService provided in app.module.ts
✅ PRISMA_SERVICE token configured
✅ ActionLimitsModule imported
✅ FeatureFlagsModule imported
✅ SystemSettingsModule imported

## Next: Use ActionLimits Properly

Don't use `@UseGuards(ActionLimitGuard)` decorator yet - it has issues.
Instead, inject `ActionLimitsService` and call methods manually.
