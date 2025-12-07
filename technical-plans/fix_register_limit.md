# Fix Register Limit Context Fields

## Problem
The database has `contextFields: ["email","ip"]` but decorator specifies `["lastName"]`.

## Solution

### Option 1: Update Database (Recommended)
```sql
-- Connect to your database and run:
UPDATE action_limits 
SET "contextFields" = ARRAY['lastName', 'ip']
WHERE action = 'register-attempt';

-- Clear the block
DELETE FROM action_blocks WHERE action = 'register-attempt';
```

### Option 2: Use Prisma Studio
```bash
npx prisma studio
```
Then:
1. Open `action_limits` table
2. Find `register-attempt` record
3. Change `contextFields` to `["lastName", "ip"]`
4. Save

### Option 3: Delete and Recreate via API
```bash
# Delete the limit
curl -X DELETE http://localhost:3000/v1/api/action-limits/register-attempt \
  -H "Authorization: Bearer YOUR_TOKEN"

# Create new one
curl -X POST http://localhost:3000/v1/api/action-limits \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "register-attempt",
    "scope": "GLOBAL",
    "maxAttempts": 5,
    "windowMs": 900000,
    "blockDurationMs": 1800000,
    "contextFields": ["lastName", "ip"],
    "description": "Register rate limit by lastName"
  }'
```

### Option 4: Quick SQL via psql
```bash
psql -U postgres -d your_database -c "UPDATE action_limits SET \"contextFields\" = ARRAY['lastName', 'ip'] WHERE action = 'register-attempt'; DELETE FROM action_blocks WHERE action = 'register-attempt';"
```

## Verify
```sql
SELECT action, "contextFields" FROM action_limits WHERE action = 'register-attempt';
```

Should show: `["lastName", "ip"]`
