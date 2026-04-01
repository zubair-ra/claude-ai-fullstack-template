---
name: design-patterns
description: Common design patterns with TypeScript examples (Factory, Builder, Strategy, Observer, Decorator, etc.). Use when user asks "implement pattern", "use factory", "strategy pattern", or when designing extensible components.
---

# Design Patterns Skill

Practical design patterns reference for TypeScript with modern examples.

## When to Use
- User asks to implement a specific pattern
- Designing extensible/flexible components
- Refactoring rigid code structures
- Code review suggests pattern usage

---

## Quick Reference: When to Use What

| Problem | Pattern |
|---------|---------|
| Complex object construction | **Builder** |
| Create objects without specifying class | **Factory** |
| Multiple algorithms, swap at runtime | **Strategy** |
| Add behavior without changing class | **Decorator** |
| Notify multiple objects of changes | **Observer** |
| Ensure single instance | **Singleton** |
| Convert incompatible interfaces | **Adapter** |
| Define algorithm skeleton | **Template Method** |
| Chain of processing steps | **Middleware** |

---

## Creational Patterns

### Builder

**Use when:** Object has many parameters, some optional.

```typescript
// ✅ Builder with fluent interface
class QueryBuilder {
  private table = '';
  private conditions: string[] = [];
  private orderField = '';
  private limitValue = 0;

  from(table: string) { this.table = table; return this; }
  where(condition: string) { this.conditions.push(condition); return this; }
  orderBy(field: string) { this.orderField = field; return this; }
  limit(n: number) { this.limitValue = n; return this; }

  build(): string {
    let query = `SELECT * FROM ${this.table}`;
    if (this.conditions.length) query += ` WHERE ${this.conditions.join(' AND ')}`;
    if (this.orderField) query += ` ORDER BY ${this.orderField}`;
    if (this.limitValue) query += ` LIMIT ${this.limitValue}`;
    return query;
  }
}

// Usage
const query = new QueryBuilder()
  .from('users')
  .where('active = true')
  .where('age > 18')
  .orderBy('name')
  .limit(10)
  .build();
```

**Simpler Alternative — Object Spread:**
```typescript
// For simple config objects, just use defaults + spread
interface UserConfig {
  name: string;
  email: string;
  role?: string;
  notifications?: boolean;
}

function createUser(config: UserConfig) {
  const defaults = { role: 'user', notifications: true };
  return { ...defaults, ...config };
}
```

---

### Factory

**Use when:** Need to create objects without specifying exact class.

```typescript
// ✅ Factory with discriminated unions
type NotificationType = 'email' | 'sms' | 'push';

interface Notification {
  send(message: string): Promise<void>;
}

class EmailNotification implements Notification {
  async send(message: string) { console.log(`Email: ${message}`); }
}

class SmsNotification implements Notification {
  async send(message: string) { console.log(`SMS: ${message}`); }
}

class PushNotification implements Notification {
  async send(message: string) { console.log(`Push: ${message}`); }
}

// Map-based factory (extensible)
const notificationFactories: Record<NotificationType, () => Notification> = {
  email: () => new EmailNotification(),
  sms: () => new SmsNotification(),
  push: () => new PushNotification(),
};

function createNotification(type: NotificationType): Notification {
  const factory = notificationFactories[type];
  if (!factory) throw new Error(`Unknown notification type: ${type}`);
  return factory();
}

// Usage
const notification = createNotification('email');
await notification.send('Hello!');
```

---

### Singleton

**Use when:** Exactly one instance needed (use sparingly).

```typescript
// ✅ Node.js module cache IS a singleton
// utils/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };
export const prisma = globalForPrisma.prisma || new PrismaClient();
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;

// Every import gets the same instance:
// import { prisma } from './utils/prisma';
```

> **Node.js modules are singletons by default.** When you `import` a module, Node.js caches it. Every subsequent `import` returns the same cached instance. Use the `globalThis` trick only when dev hot-reload creates new module instances.

---

## Behavioral Patterns

### Strategy

**Use when:** Multiple algorithms for same operation, swap at runtime.

```typescript
// ✅ Strategy with function types (simplest in TypeScript)
type PricingStrategy = (basePrice: number, quantity: number) => number;

const regularPricing: PricingStrategy = (price, qty) => price * qty;
const bulkPricing: PricingStrategy = (price, qty) =>
  qty >= 10 ? price * qty * 0.9 : price * qty;
const premiumPricing: PricingStrategy = (price, qty) => price * qty * 0.85;

// Usage
function calculateTotal(
  items: Array<{ price: number; quantity: number }>,
  strategy: PricingStrategy
): number {
  return items.reduce((sum, item) => sum + strategy(item.price, item.quantity), 0);
}

const total = calculateTotal(cartItems, bulkPricing);
```

**Class-based (for complex strategies):**
```typescript
interface PaymentStrategy {
  pay(amount: number): Promise<PaymentResult>;
  validate(): boolean;
}

class CreditCardPayment implements PaymentStrategy {
  constructor(private cardNumber: string) {}
  validate() { return this.cardNumber.length === 16; }
  async pay(amount: number) { /* charge card */ return { success: true }; }
}

class PayPalPayment implements PaymentStrategy {
  constructor(private email: string) {}
  validate() { return this.email.includes('@'); }
  async pay(amount: number) { /* PayPal API */ return { success: true }; }
}
```

---

### Observer

**Use when:** Objects need to be notified of changes in another object.

```typescript
// ✅ Node.js EventEmitter (built-in)
import { EventEmitter } from 'node:events';

interface OrderEvents {
  'order:created': [order: Order];
  'order:shipped': [order: Order, trackingNumber: string];
  'order:cancelled': [orderId: string, reason: string];
}

class OrderEventBus extends EventEmitter {
  emit<K extends keyof OrderEvents>(event: K, ...args: OrderEvents[K]): boolean {
    return super.emit(event, ...args);
  }
  on<K extends keyof OrderEvents>(event: K, listener: (...args: OrderEvents[K]) => void): this {
    return super.on(event, listener as any);
  }
}

const orderEvents = new OrderEventBus();

// Register listeners
orderEvents.on('order:created', (order) => {
  console.log('Reduce inventory for order', order.id);
});
orderEvents.on('order:created', (order) => {
  console.log('Send confirmation email for order', order.id);
});

// Emit event
orderEvents.emit('order:created', newOrder);
```

---

### Template Method

**Use when:** Define algorithm skeleton, let subclasses fill in steps.

```typescript
// ✅ Abstract class
abstract class DataProcessor {
  // Template method — defines the algorithm
  async process(): Promise<void> {
    const data = await this.readData();
    const result = await this.processData(data);
    await this.writeData(result);
    if (this.shouldNotify()) await this.notifyCompletion();
  }

  protected abstract readData(): Promise<unknown>;
  protected abstract processData(data: unknown): Promise<unknown>;
  protected abstract writeData(data: unknown): Promise<void>;

  // Hook — optional override
  protected shouldNotify(): boolean { return true; }
  protected async notifyCompletion() { console.log('Done!'); }
}

class CsvProcessor extends DataProcessor {
  protected async readData() { return readCsvFile('data.csv'); }
  protected async processData(data: unknown) { return transformCsv(data); }
  protected async writeData(data: unknown) { await saveToDB(data); }
}

class ApiProcessor extends DataProcessor {
  protected async readData() { return fetch('https://api.example.com/data'); }
  protected async processData(data: unknown) { return transformApiResponse(data); }
  protected async writeData(data: unknown) { await cache.set('api-data', data); }
  protected shouldNotify() { return false; }  // Override hook
}
```

---

## Structural Patterns

### Decorator

**Use when:** Add behavior dynamically without modifying existing code.

```typescript
// ✅ Higher-order functions as decorators
function withLogging<T extends (...args: any[]) => any>(fn: T, name: string): T {
  return ((...args: Parameters<T>) => {
    console.log(`Calling ${name} with`, args);
    const result = fn(...args);
    console.log(`${name} returned`, result);
    return result;
  }) as T;
}

function withRetry<T extends (...args: any[]) => Promise<any>>(
  fn: T, maxRetries = 3
): T {
  return (async (...args: Parameters<T>) => {
    for (let i = 0; i < maxRetries; i++) {
      try { return await fn(...args); }
      catch (err) {
        if (i === maxRetries - 1) throw err;
        await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
      }
    }
  }) as T;
}

// Usage — compose decorators
const fetchData = withRetry(withLogging(
  async (url: string) => fetch(url).then(r => r.json()),
  'fetchData'
));
```

**Express middleware IS the decorator pattern:**
```typescript
// Each middleware decorates the request handling
app.use(helmet());      // Adds security headers
app.use(cors());         // Adds CORS headers
app.use(pinoHttp());     // Adds logging
app.use(authMiddleware); // Adds user to request
```

---

### Adapter

**Use when:** Make incompatible interfaces work together.

```typescript
// ✅ Adapt a third-party payment SDK to your interface
interface PaymentGateway {
  charge(amount: number, currency: string): Promise<{ id: string; status: string }>;
}

// Third-party SDK with different interface
class StripeSDK {
  createPaymentIntent(params: { amount: number; currency: string }) {
    return { id: 'pi_123', status: 'succeeded' };
  }
}

// Adapter
class StripeAdapter implements PaymentGateway {
  private stripe = new StripeSDK();

  async charge(amount: number, currency: string) {
    const result = this.stripe.createPaymentIntent({ amount, currency });
    return { id: result.id, status: result.status };
  }
}

// Your code depends on PaymentGateway, not Stripe directly
const gateway: PaymentGateway = new StripeAdapter();
```

---

## Node.js-Specific Patterns

### Middleware Pattern

Express middleware is a powerful pattern for composing behavior:

```typescript
// Each middleware handles one concern
type Middleware = (req: Request, res: Response, next: NextFunction) => void;

const authenticate: Middleware = (req, res, next) => { /* verify token */ next(); };
const authorize = (role: string): Middleware => (req, res, next) => { /* check role */ next(); };
const validate = (schema: ZodSchema): Middleware => (req, res, next) => { /* validate */ next(); };

// Compose into route
router.post('/admin/users',
  authenticate,
  authorize('admin'),
  validate(createUserSchema),
  createUserHandler
);
```

### Module Pattern

ES modules provide natural encapsulation:

```typescript
// user.service.ts — only export the public API
const cache = new Map<string, User>();  // Private — not exported

export async function findUser(id: string): Promise<User> {
  if (cache.has(id)) return cache.get(id)!;
  const user = await prisma.user.findUnique({ where: { id } });
  if (user) cache.set(id, user);
  return user;
}
// Internal helpers stay private to this module
```

---

## Pattern Selection Guide

| Situation | Consider |
|-----------|----------|
| Object creation is complex | Builder, Factory |
| Need to add features dynamically | Decorator (HOF) |
| Multiple implementations of algorithm | Strategy (function types) |
| React to state changes | Observer (EventEmitter) |
| Integrate with third-party code | Adapter |
| Common algorithm, varying steps | Template Method |
| Need single instance | Module-level export (Singleton) |
| Chain of processing steps | Middleware pattern |

---

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Better Approach |
|--------------|---------|-----------------|
| Singleton abuse | Global state, hard to test | Dependency injection |
| Factory everywhere | Over-engineering | Simple `new` if type is known |
| Deep decorator chains | Hard to debug | Keep chains short |
| Over-abstraction | Premature patterns | Wait until you need it (YAGNI) |
| God object | One class does everything | Split by responsibility |

---

## Related Skills

- `clean-code` — Code-level best practices
- `typescript-code-review` — Comprehensive review checklist
- `nodejs-patterns` — Express.js architecture patterns
