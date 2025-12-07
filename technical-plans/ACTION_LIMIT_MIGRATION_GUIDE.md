# Enterprise Action Limit System - Migration Guide

## Changes Made

### 1. Schema Changes (schema.prisma)

**Before:**
```prisma
model ActionLimit {
  id               String   @id @default(cuid())
  action           String   @unique
  maxAttempts      Int
  windowMs         Int
  blockDurationMs  Int?
  escalationFactor Float    @default(1.0)
  isActive         Boolean  @default(true)
  contextFields    Json?    // ❌ Wrong type
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
}
```

**After:**
```prisma
model ActionLimit {
  id               String   @id @default(cuid())
  action           String   @unique
  scope            ActionLimitScope @default(GLOBAL) // ✅ NEW: Scoping
  companyId        Int?     // ✅ NEW: For TENANT scope
  userId           Int?     // ✅ NEW: For USER scope
  maxAttempts      Int
  windowMs         Int
  blockDurationMs  Int?
  escalationFactor Float    @default(1.0)
  isActive         Boolean  @default(true)
  contextFields    String[] @default(["email", "ip"]) // ✅ FIXED: Proper array
  bypassIps        String[] @default([]) // ✅ NEW: IP whitelist
  bypassEmails     String[] @default([]) // ✅ NEW: Email whitelist
  description      String?  // ✅ NEW: Documentation
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt

  @@index([action, scope])
  @@index([companyId])
}

enum ActionLimitScope {
  GLOBAL  // System-wide
  TENANT  // Per company
  USER    // Per user
}
```

### 2. Service Logic Improvements

**Key Features Added:**
- ✅ **Scope-based limits**: GLOBAL → TENANT → USER (most specific wins)
- ✅ **Bypass mechanism**: Whitelist IPs and emails
- ✅ **Proper escalation**: Block duration increases with violations
- ✅ **Better logging**: Comprehensive debug information
- ✅ **Violation tracking**: Count repeated violations
- ✅ **Graceful fallback**: Allow requests if no limit configured

### 3. Migration Steps

#### Step 1: Backup Database
```bash
pg_dump -U postgres -d your_database > backup_before_migration.sql
```

#### Step 2: Drop Existing Tables (if needed)
```sql
DROP TABLE IF EXISTS "action_blocks" CASCADE;
DROP TABLE IF EXISTS "action_attempts" CASCADE;
DROP TABLE IF EXISTS "action_limits" CASCADE;
```

#### Step 3: Generate Migration
```bash
cd CXUP-BACKEND
npx prisma migrate dev --name enterprise_action_limits
```

#### Step 4: Verify Migration
```bash
npx prisma migrate status
```

#### Step 5: Seed Default Limits
The service will auto-create these on first run:
- `login_attempt`: 5 attempts per 15 min, 30 min block, 2x escalation
- `api_call`: 1000 attempts per 1 min

### 4. Usage Examples

#### Example 1: Global Login Limit
```typescript
@Public()
@UseGuards(ActionLimitGuard)
@ActionLimit('login_attempt', { contextFields: ['email', 'ip'] })
@UseGuards(LocalAuthGuard)
@Post('signin')
async login(@Req() request: any, @Body() dto: SignInDto) {
  return this.authenticationService.signIn(request.user);
}
```

#### Example 2: Create Tenant-Specific Limit
```typescript
await actionLimitsService.createLimit({
  action: 'api_call',
  scope: 'TENANT',
  companyId: 123,
  maxAttempts: 5000, // Higher limit for this company
  windowMs: 60000,
  contextFields: ['userId', 'ip'],
  bypassIps: ['192.168.1.100'], // Office IP
  description: 'Premium tier API limit'
});
```

#### Example 3: Create User-Specific Limit
```typescript
await actionLimitsService.createLimit({
  action: 'export_data',
  scope: 'USER',
  userId: 456,
  maxAttempts: 10,
  windowMs: 3600000, // 1 hour
  blockDurationMs: 7200000, // 2 hours
  contextFields: ['userId'],
  description: 'Data export limit for user'
});
```

### 5. Context Fields

The guard automatically extracts these from the request:

```typescript
const availableContext = {
  email: body?.email || user?.email,
  userId: user?.id,
  companyId: user?.companyId, // ✅ NEW
  ip: request.ip,
  userAgent: request.headers['user-agent']
};
```

### 6. Testing

#### Test 1: Verify Limit Works
```bash
# Make 6 login attempts with same email
for i in {1..6}; do
  curl -X POST http://localhost:3000/v1/api/auth/signin \
    -H "Content-Type: application/json" \
    -d '{"email":"test@example.com","password":"wrong"}'
done
```

Expected: First 5 succeed, 6th returns 429 with block message

#### Test 2: Verify Bypass Works
```sql
UPDATE action_limits 
SET "bypassEmails" = ARRAY['admin@company.com'] 
WHERE action = 'login_attempt';
```

Then test with admin@company.com - should never be blocked

#### Test 3: Verify Escalation
```bash
# Wait for block to expire, then violate again
# Block duration should double: 30min → 60min → 120min
```

### 7. Monitoring Queries

#### Check Current Blocks
```sql
SELECT 
  action,
  context->>'email' as email,
  context->>'ip' as ip,
  "expiresAt",
  "violationCount",
  reason
FROM action_blocks
WHERE "expiresAt" > NOW()
ORDER BY "expiresAt" DESC;
```

#### Check Attempt Stats
```sql
SELECT 
  action,
  COUNT(*) as total_attempts,
  COUNT(*) FILTER (WHERE blocked = true) as blocked_attempts,
  COUNT(*) FILTER (WHERE success = true) as successful_attempts
FROM action_attempts
WHERE "createdAt" > NOW() - INTERVAL '1 hour'
GROUP BY action;
```

#### Check Top Violators
```sql
SELECT 
  context->>'email' as email,
  context->>'ip' as ip,
  COUNT(*) as attempt_count,
  MAX("createdAt") as last_attempt
FROM action_attempts
WHERE action = 'login_attempt'
  AND "createdAt" > NOW() - INTERVAL '24 hours'
GROUP BY context->>'email', context->>'ip'
ORDER BY attempt_count DESC
LIMIT 10;
```

### 8. Troubleshooting

#### Issue: "No limit configured" error
**Solution:** The service now allows requests if no limit exists. Check logs to verify limit was created.

#### Issue: contextFields not working
**Solution:** Ensure the field exists in the request context. Add logging:
```typescript
this.logger.log(`Context: ${JSON.stringify(context)}`);
```

#### Issue: Bypass not working
**Solution:** Check exact match (case-sensitive):
```sql
SELECT "bypassIps", "bypassEmails" FROM action_limits WHERE action = 'login_attempt';
```

### 9. Best Practices

1. **Use GLOBAL for system-wide limits** (login, register, password reset)
2. **Use TENANT for company-specific limits** (API calls, exports)
3. **Use USER for individual user limits** (premium features, special cases)
4. **Set escalationFactor > 1.0** for progressive blocking (recommended: 1.5-2.0)
5. **Always include 'ip' in contextFields** for security
6. **Use bypass lists sparingly** (only for trusted IPs/emails)
7. **Monitor violation counts** to detect attacks

### 10. Next Steps

1. ✅ Run migration: `npx prisma migrate dev`
2. ✅ Restart application
3. ✅ Test login with rate limiting
4. ✅ Monitor logs for proper behavior
5. ✅ Create company-specific limits as needed
6. ✅ Set up monitoring dashboard

## Summary

The new enterprise action limit system provides:
- **Multi-level scoping** (Global/Tenant/User)
- **Bypass mechanisms** (IP/Email whitelists)
- **Progressive blocking** (Escalating penalties)
- **Better tracking** (Violation counts, detailed logs)
- **Proper context handling** (Fixed array types)
- **Graceful degradation** (Allow if no limit configured)

This is production-ready and follows enterprise best practices.
