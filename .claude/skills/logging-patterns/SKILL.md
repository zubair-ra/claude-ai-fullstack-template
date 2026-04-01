---
name: logging-patterns
description: Node.js logging best practices with Pino, structured logging (JSON), and request context tracing. Includes AI-friendly log formats for Claude Code debugging. Use when user asks about logging, debugging application flow, or analyzing logs.
---

# Logging Patterns Skill

Effective logging for Node.js applications with focus on structured, AI-parsable formats.

## When to Use
- User says "add logging" / "improve logs" / "debug this"
- Analyzing application flow from logs
- Setting up structured logging (JSON)
- Request tracing with correlation IDs

---

## AI-Friendly Logging

> **Key insight:** JSON logs are better for AI analysis — faster parsing, fewer tokens, direct field access.

```
# Text format — AI must interpret the string
2026-01-29 10:15:30 INFO OrderService - Order 12345 created for user-789, total: 99.99

# JSON format — AI extracts fields directly
{"level":30,"time":1706518530000,"msg":"Order created","orderId":12345,"userId":"user-789","total":99.99}
```

| Aspect | Text | JSON |
|--------|------|------|
| Parsing | Regex/interpretation | Direct field access |
| Token usage | Higher (repeated patterns) | Lower (structured) |
| Error extraction | Parse stack trace text | `err` field |
| Filtering | grep patterns | `jq` queries |

---

## Quick Setup (Pino)

```typescript
// utils/logger.ts
import pino from 'pino';

export const logger = pino({
  level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
  transport: process.env.NODE_ENV !== 'production'
    ? { target: 'pino-pretty', options: { colorize: true } }
    : undefined,
  redact: ['req.headers.authorization', 'password', 'token', 'secret'],
});
```

### Express Integration (pino-http)

```typescript
import { pinoHttp } from 'pino-http';
import { logger } from './utils/logger';

app.use(pinoHttp({ logger }));
// Every request/response is automatically logged with status, duration, etc.
```

### Fastify (built-in)

```typescript
import Fastify from 'fastify';
const app = Fastify({ logger: true }); // Pino built-in
```

---

## Structured Logging with Child Loggers

```typescript
// Create module-scoped loggers with bound context
const orderLogger = logger.child({ module: 'orders' });

// All logs from this logger include { module: 'orders' }
orderLogger.info({ orderId: 123, userId: 'u-789', total: 99.99 }, 'Order created');
// Output: {"level":30,"module":"orders","orderId":123,"userId":"u-789","total":99.99,"msg":"Order created"}

// Nest further for sub-operations
const paymentLogger = orderLogger.child({ operation: 'payment' });
paymentLogger.info({ amount: 99.99 }, 'Payment processed');
// Output: {"level":30,"module":"orders","operation":"payment","amount":99.99,"msg":"Payment processed"}
```

---

## Request Context / Correlation IDs

### AsyncLocalStorage Approach

```typescript
// utils/request-context.ts
import { AsyncLocalStorage } from 'node:async_hooks';

interface RequestContext {
  requestId: string;
  userId?: string;
}

export const requestContext = new AsyncLocalStorage<RequestContext>();

// Middleware
export const requestContextMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const requestId = (req.headers['x-request-id'] as string) || crypto.randomUUID();
  res.setHeader('x-request-id', requestId);

  requestContext.run({ requestId }, () => next());
};
```

### Using Context in Logging

```typescript
// Anywhere in the call chain — no need to pass requestId through params
import { requestContext } from '../utils/request-context';

function processOrder(orderId: string) {
  const ctx = requestContext.getStore();
  logger.info({ requestId: ctx?.requestId, orderId }, 'Processing order');
}
```

### Add User Context After Auth

```typescript
// In auth middleware, after verifying token
const ctx = requestContext.getStore();
if (ctx) ctx.userId = payload.sub;

// All subsequent logs can include userId
logger.info({ userId: ctx?.userId }, 'User action performed');
```

---

## Log Levels

| Level | Value | When | Example |
|-------|-------|------|---------|
| **fatal** | 60 | App cannot continue | Unrecoverable startup failure |
| **error** | 50 | Failures needing attention | Unhandled exception, service down |
| **warn** | 40 | Unexpected but handled | Retry succeeded, deprecated API used |
| **info** | 30 | Business events | Order created, payment processed |
| **debug** | 20 | Technical details | Method params, query results |
| **trace** | 10 | Very detailed | Loop iterations (rarely used) |

```typescript
logger.fatal({ err }, 'Database connection failed, shutting down');
logger.error({ err, orderId }, 'Payment processing failed');
logger.warn({ attempt: 3, orderId }, 'Retry succeeded after failures');
logger.info({ orderId, total }, 'Order shipped');
logger.debug({ query: 'findById', id }, 'Fetching from database');
```

---

## Error Logging

### Log Once at Boundary

```typescript
// ❌ BAD: Logs same error multiple times
async function methodA() {
  try { await methodB(); }
  catch (err) { logger.error({ err }, 'Error in A'); throw err; } // Log #1
}
async function methodB() {
  try { await methodC(); }
  catch (err) { logger.error({ err }, 'Error in B'); throw err; } // Log #2
}

// ✅ GOOD: Log at service boundary only (error middleware)
export const errorMiddleware = (err: Error, req: Request, res: Response, _next: NextFunction) => {
  logger.error({
    err,
    path: req.path,
    method: req.method,
    requestId: requestContext.getStore()?.requestId,
  }, 'Request failed');

  res.status(500).json({ error: 'Internal error' });
};
```

### Pino Serializes Errors Automatically

```typescript
// Pino extracts message, stack, type from Error objects
logger.error({ err: new Error('Connection refused') }, 'DB failed');
// Output includes: "err":{"type":"Error","message":"Connection refused","stack":"..."}
```

---

## What to Log

### Business Events (INFO)

```typescript
logger.info({ orderId, userId, total, itemCount: items.length, step: 'order_created' }, 'Order created');
logger.info({ orderId, trackingNumber, step: 'order_shipped' }, 'Order shipped');
```

### External Calls (with timing)

```typescript
const start = Date.now();
try {
  const result = await paymentGateway.charge(amount);
  logger.info({
    service: 'PaymentGateway',
    operation: 'charge',
    duration_ms: Date.now() - start,
  }, 'External call succeeded');
  return result;
} catch (err) {
  logger.error({
    err,
    service: 'PaymentGateway',
    operation: 'charge',
    duration_ms: Date.now() - start,
  }, 'External call failed');
  throw err;
}
```

### Flow Steps (for AI tracing)

```typescript
async function processOrder(request: CreateOrderInput) {
  logger.info({ step: 'start' }, 'Processing started');

  const order = await createOrder(request);
  logger.info({ step: 'order_created', orderId: order.id }, 'Order created');

  await validateInventory(order);
  logger.info({ step: 'inventory_ok', orderId: order.id }, 'Inventory validated');

  await processPayment(order);
  logger.info({ step: 'payment_done', orderId: order.id }, 'Payment processed');

  logger.info({ step: 'complete', orderId: order.id }, 'Processing completed');
  return order;
}
```

---

## What NOT to Log

```typescript
// ❌ NEVER log sensitive data
logger.info({ password }, 'Login attempt');
logger.info({ cardNumber: card }, 'Payment');
logger.info({ token: jwtToken }, 'Auth request');
logger.info({ ssn }, 'User created');

// ✅ Safe alternatives
logger.info({ userId }, 'Login attempted');
logger.info({ cardLast4: card.slice(-4) }, 'Payment processed');
logger.info({ sub: payload.sub, exp: payload.exp }, 'Token validated');
```

### Use Pino's Redact Option

```typescript
const logger = pino({
  redact: {
    paths: ['req.headers.authorization', '*.password', '*.token', '*.secret'],
    censor: '[REDACTED]',
  },
});
```

---

## Next.js Logging

### Server Components

```typescript
// app/orders/page.tsx (Server Component)
import { logger } from '@/utils/logger';

export default async function OrdersPage() {
  logger.info('Fetching orders page');
  const orders = await getOrders();
  logger.info({ count: orders.length }, 'Orders fetched');
  return <OrderList orders={orders} />;
}
```

### Server Actions

```typescript
'use server';
import { logger } from '@/utils/logger';

export async function createOrder(formData: FormData) {
  logger.info({ action: 'createOrder' }, 'Server action invoked');
  // ... create order
}
```

### Route Handlers

```typescript
// app/api/orders/route.ts
import { logger } from '@/utils/logger';

export async function GET() {
  logger.info('GET /api/orders');
  const orders = await prisma.order.findMany();
  return Response.json(orders);
}
```

---

## Production Patterns

### Log Rotation

```typescript
import pino from 'pino';
import { multistream } from 'pino-multi-stream';

// Or use pino-rotating-file-stream for file rotation
// Or pipe to a log aggregator (ELK, Datadog, Grafana Loki)
```

### Log Aggregation

| Service | Integration |
|---------|------------|
| ELK Stack | Pipe JSON logs to Filebeat → Logstash → Elasticsearch |
| Datadog | Use `pino-datadog-transport` |
| Grafana Loki | Use `pino-loki` transport |

### Performance

Pino is ~5-10x faster than Winston because it:
- Uses worker threads for transport (non-blocking)
- Minimizes serialization overhead
- Defers formatting to transports

---

## Analyzing Logs (AI/Human)

```bash
# Pretty print JSON logs
tail -f app.log | pnpm pino-pretty

# Filter errors (level 50+)
cat app.log | jq 'select(.level >= 50)'

# Follow request flow
cat app.log | jq 'select(.requestId == "abc123")'

# Find slow operations (>1s)
cat app.log | jq 'select(.duration_ms > 1000)'

# Get timeline of steps
cat app.log | jq 'select(.requestId == "abc123") | {time: .time, step: .step, msg: .msg}'
```

---

## Quick Reference

```typescript
// === Setup ===
import pino from 'pino';
const logger = pino();

// === Structured logging ===
logger.info({ orderId, userId }, 'Order created');
logger.error({ err, orderId }, 'Order failed');

// === Child loggers ===
const moduleLogger = logger.child({ module: 'payments' });

// === Request context ===
import { AsyncLocalStorage } from 'node:async_hooks';
const ctx = new AsyncLocalStorage<{ requestId: string }>();

// === Levels ===
logger.trace()  // Very detailed
logger.debug()  // Technical details
logger.info()   // Business events
logger.warn()   // Handled issues
logger.error()  // Failures
logger.fatal()  // App cannot continue
```

---

## Related Skills

- `nodejs-patterns` — Express.js middleware and error handling setup
- `prisma-patterns` — Database query logging
