---
name: api-contract-review
description: Review REST API contracts for HTTP semantics, versioning, backward compatibility, and response consistency. Use when user asks "review API", "check endpoints", "REST review", or before releasing API changes.
---

# API Contract Review Skill

Audit REST API design for correctness, consistency, and compatibility.

## When to Use
- User asks "review this API" / "check REST endpoints"
- Before releasing API changes
- Reviewing PR with route changes
- Checking backward compatibility

---

## Quick Reference: Common Issues

| Issue | Symptom | Impact |
|-------|---------|--------|
| Wrong HTTP verb | POST for idempotent operation | Confusion, caching issues |
| Missing versioning | `/users` instead of `/v1/users` | Breaking changes affect all clients |
| Model leak | Prisma model in response | Exposes internals, over-fetching |
| 200 with error | `{ status: 200, error: "..." }` | Breaks error handling |
| Inconsistent naming | `/getUsers` vs `/users` | Hard to learn API |

---

## HTTP Verb Semantics

### Verb Selection Guide

| Verb | Use For | Idempotent | Safe | Request Body |
|------|---------|------------|------|--------------|
| GET | Retrieve resource | Yes | Yes | No |
| POST | Create new resource | No | No | Yes |
| PUT | Replace entire resource | Yes | No | Yes |
| PATCH | Partial update | No* | No | Yes |
| DELETE | Remove resource | Yes | No | Optional |

### Common Mistakes

```typescript
// ❌ POST for retrieval
router.post('/users/search', async (req, res) => {
  const users = await userService.search(req.body.criteria);
  res.json(users);
});

// ✅ GET with query params
router.get('/users', async (req, res) => {
  const users = await userService.search({
    name: req.query.name as string,
    email: req.query.email as string,
  });
  res.json({ data: users });
});

// ❌ GET for state change
router.get('/users/:id/activate', async (req, res) => {
  await userService.activate(req.params.id);
  res.json({ ok: true });
});

// ✅ POST or PATCH for state change
router.post('/users/:id/activate', authMiddleware, async (req, res, next) => {
  try {
    await userService.activate(req.params.id);
    res.status(200).json({ data: { activated: true } });
  } catch (err) { next(err); }
});
```

---

## API Versioning

### Recommended: URL Path

```typescript
// routes/index.ts
import { Router } from 'express';
import v1Routes from './v1';
import v2Routes from './v2';

const router = Router();
router.use('/v1', v1Routes);
router.use('/v2', v2Routes);

export default router;

// ❌ No versioning
app.use('/api/users', userRoutes);  // Breaking changes affect everyone

// ✅ Versioned
app.use('/api/v1/users', userRoutesV1);
app.use('/api/v2/users', userRoutesV2);
```

---

## Request/Response Design

### DTO vs Prisma Model

```typescript
// ❌ Returning Prisma model directly (leaks internals)
router.get('/:id', async (req, res) => {
  const user = await prisma.user.findUnique({ where: { id: req.params.id } });
  res.json(user);  // Exposes password hash, internal fields
});

// ✅ Map to response type
router.get('/:id', async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);
    res.json({ data: user });  // Only public fields via toResponse()
  } catch (err) { next(err); }
});
```

### Response Consistency

```typescript
// ✅ Consistent wrapper for all responses
// Success: { data: T }
// Success list: { data: T[], meta: { total, page, limit } }
// Error: { error: { code: string, message: string } }

// Collections
res.json({ data: users, meta: { total: 150, page: 1, limit: 20 } });

// Single item
res.json({ data: user });

// Error
res.status(404).json({ error: { code: 'NOT_FOUND', message: 'User not found' } });
```

### Pagination

```typescript
// ❌ No pagination on collections
router.get('/users', async (req, res) => {
  const users = await prisma.user.findMany();  // Could be millions
  res.json(users);
});

// ✅ Cursor-based pagination
router.get('/users', async (req, res) => {
  const { cursor, take = '20' } = req.query;
  const users = await prisma.user.findMany({
    take: Number(take),
    ...(cursor ? { skip: 1, cursor: { id: String(cursor) } } : {}),
    orderBy: { createdAt: 'desc' },
  });
  res.json({
    data: users,
    meta: { nextCursor: users[users.length - 1]?.id ?? null },
  });
});
```

---

## HTTP Status Codes

### Success Codes

| Code | When to Use | Response Body |
|------|-------------|---------------|
| 200 OK | Successful GET, PUT, PATCH | Resource or result |
| 201 Created | Successful POST (created) | Created resource + Location header |
| 204 No Content | Successful DELETE | Empty |

### Error Codes

| Code | When to Use | Common Mistake |
|------|-------------|----------------|
| 400 Bad Request | Invalid input, validation failed | Using for "not found" |
| 401 Unauthorized | Not authenticated | Confusing with 403 |
| 403 Forbidden | Authenticated but not allowed | Using 401 instead |
| 404 Not Found | Resource doesn't exist | Using 400 |
| 409 Conflict | Duplicate, concurrent modification | Using 400 |
| 422 Unprocessable | Valid syntax, invalid meaning | Using 400 |
| 429 Too Many Requests | Rate limit exceeded | No Retry-After header |
| 500 Internal Error | Unexpected server error | Exposing stack traces |

### Anti-Pattern: 200 with Error Body

```typescript
// ❌ NEVER DO THIS
router.get('/:id', async (req, res) => {
  const user = await prisma.user.findUnique({ where: { id: req.params.id } });
  if (!user) {
    return res.status(200).json({ status: 'error', message: 'Not found' });
  }
  res.json({ status: 'success', data: user });
});

// ✅ Use proper status codes
router.get('/:id', async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);
    res.json({ data: user });
  } catch (err) { next(err); }  // NotFoundError → 404 via error middleware
});
```

---

## Error Response Format

```typescript
// ✅ Consistent error structure via middleware
export const errorMiddleware = (err: Error, req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: {
        code: err.constructor.name.replace('Error', '').toUpperCase(),
        message: err.message,
        timestamp: new Date().toISOString(),
        path: req.path,
      },
    });
  }

  if (err instanceof ZodError) {
    return res.status(400).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid request data',
        details: err.errors,
      },
    });
  }

  // Generic — don't expose internals
  logger.error({ err }, 'Unexpected error');
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'An unexpected error occurred' },
  });
};
```

---

## Backward Compatibility

### Breaking Changes (Avoid in Same Version)

| Change | Breaking? | Migration |
|--------|-----------|-----------|
| Remove endpoint | Yes | Deprecate first, remove in next version |
| Remove field from response | Yes | Keep field, return null/default |
| Add required field to request | Yes | Make optional with default |
| Change field type | Yes | Add new field, deprecate old |
| Rename field | Yes | Support both temporarily |
| Change URL path | Yes | Redirect old to new |

### Non-Breaking Changes (Safe)
- Add optional field to request
- Add field to response
- Add new endpoint
- Add new optional query parameter

---

## API Review Checklist

### 1. HTTP Semantics
- [ ] GET for retrieval only (no side effects)
- [ ] POST for creation (returns 201)
- [ ] PUT for full replacement (idempotent)
- [ ] PATCH for partial updates
- [ ] DELETE for removal (idempotent, returns 204)

### 2. URL Design
- [ ] Versioned (`/api/v1/`)
- [ ] Nouns, not verbs (`/users`, not `/getUsers`)
- [ ] Plural for collections
- [ ] Hierarchical for relationships (`/users/:id/orders`)
- [ ] Consistent naming (kebab-case)

### 3. Request Handling
- [ ] Zod validation middleware on all endpoints
- [ ] Clear error messages for validation failures
- [ ] Request DTOs (not raw Prisma types)
- [ ] Reasonable size limits (`express.json({ limit: '10kb' })`)

### 4. Response Design
- [ ] Response DTOs (not Prisma models)
- [ ] Consistent structure across endpoints
- [ ] Pagination for collections
- [ ] Proper status codes (not 200 for errors)

### 5. Error Handling
- [ ] Consistent error format `{ error: { code, message } }`
- [ ] Machine-readable error codes
- [ ] Human-readable messages
- [ ] No stack traces exposed
- [ ] Proper 4xx vs 5xx distinction

### 6. Compatibility
- [ ] No breaking changes in current version
- [ ] Deprecated endpoints documented
- [ ] Migration path for breaking changes

---

## Token Optimization

For large APIs:
1. List all route files: `find src/routes -name "*.routes.ts"`
2. Sample 2-3 routes for pattern analysis
3. Check error middleware once
4. Grep for specific anti-patterns:
   ```bash
   # Find potential Prisma model leaks
   grep -r "res.json.*prisma\." --include="*.ts" src/
   # Find unversioned APIs
   grep -r "app.use.*'/api/" --include="*.ts" src/ | grep -v "/v[0-9]"
   # Find missing validation
   grep -r "router.post\|router.put\|router.patch" --include="*.ts" src/ | grep -v "validate"
   ```
