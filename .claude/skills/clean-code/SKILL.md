---
name: clean-code
description: Clean Code principles (DRY, KISS, YAGNI), naming conventions, function design, and refactoring. Use when user says "clean this code", "refactor", "improve readability", or when reviewing code quality.
---

# Clean Code Skill

Write readable, maintainable TypeScript code following Clean Code principles.

## When to Use
- User says "clean this code" / "refactor" / "improve readability"
- Code review focusing on maintainability
- Reducing complexity
- Improving naming

---

## Core Principles

| Principle | Meaning | Violation Sign |
|-----------|---------|----------------|
| **DRY** | Don't Repeat Yourself | Copy-pasted code blocks |
| **KISS** | Keep It Simple, Stupid | Over-engineered solutions |
| **YAGNI** | You Aren't Gonna Need It | Features "just in case" |

---

## DRY - Don't Repeat Yourself

### Violation

```typescript
// ❌ BAD: Same validation logic repeated
async function createUser(data: unknown) {
  if (!data || typeof data !== 'object') throw new Error('Invalid');
  const { email } = data as any;
  if (!email || !email.includes('@')) throw new Error('Invalid email');
  // ... create user
}

async function updateUser(id: string, data: unknown) {
  if (!data || typeof data !== 'object') throw new Error('Invalid');
  const { email } = data as any;
  if (!email || !email.includes('@')) throw new Error('Invalid email');
  // ... update user
}
```

### Refactored

```typescript
// ✅ GOOD: Single source of truth with Zod
const emailSchema = z.object({
  email: z.string().email('Invalid email format'),
});

async function createUser(data: CreateUserInput) {
  // Zod validation happens in middleware — no duplication
}

async function updateUser(id: string, data: UpdateUserInput) {
  // Same validation schema reused
}
```

### DRY Exceptions

Not all duplication is bad. Avoid premature abstraction:

```typescript
// These look similar but serve different purposes — OK to duplicate
function calculateShippingCost(weight: number): number {
  return weight * SHIPPING_RATE;
}

function calculateInsuranceCost(value: number): number {
  return value * INSURANCE_RATE;
}
// Don't force these into one function — they'll evolve differently
```

---

## KISS - Keep It Simple

```typescript
// ❌ BAD: Over-engineered for a simple check
function isEmpty(str: string | null | undefined): boolean {
  return new Optional(str)
    .map(s => s.trim())
    .map(s => s.length === 0)
    .orElse(true);
}

// ✅ GOOD: Simple and clear
function isEmpty(str: string | null | undefined): boolean {
  return !str?.trim();
}
```

### KISS Checklist
- Can a junior developer understand this in 30 seconds?
- Is there a simpler way using built-in methods?
- Am I adding complexity for edge cases that may never happen?

---

## YAGNI - You Aren't Gonna Need It

```typescript
// ❌ BAD: Building for hypothetical future
interface Repository<T> {
  findById(id: string): Promise<T | null>;
  findAll(): Promise<T[]>;
  findAllPaginated(page: number, size: number): Promise<T[]>;
  findByCriteria(criteria: Record<string, unknown>): Promise<T[]>;
  create(data: Partial<T>): Promise<T>;
  createMany(data: Partial<T>[]): Promise<T[]>;
  update(id: string, data: Partial<T>): Promise<T>;
  upsert(id: string, data: Partial<T>): Promise<T>;
  delete(id: string): Promise<void>;
  softDelete(id: string): Promise<void>;
  count(): Promise<number>;
  exists(id: string): Promise<boolean>;
  // ... 10 more methods "just in case"
}
// Current usage: only findById and create

// ✅ GOOD: Only what's needed now
class UserRepository {
  async findById(id: string) { return prisma.user.findUnique({ where: { id } }); }
  async create(data: CreateUserInput) { return prisma.user.create({ data }); }
  // Add methods when actually needed, not before
}
```

---

## Naming Conventions

### Variables and Functions

```typescript
// ❌ BAD
const d = 0;                    // What is d?
const s = '';                   // Meaningless
const list: User[] = [];        // What kind of list?
const m = new Map();            // What does it map?

// ✅ GOOD
const elapsedDays = 0;
const customerName = '';
const activeUsers: User[] = [];
const sessionsByToken = new Map<string, Session>();
```

### Booleans

```typescript
// ❌ BAD
let flag = false;
let status = true;

// ✅ GOOD — Use is/has/can/should prefix
let isActive = false;
let hasPermission = true;
let canEdit = false;
let shouldNotify = true;
```

### TypeScript Naming Table

| Element | Convention | Example |
|---------|------------|---------|
| Variable | camelCase | `userName` |
| Function | camelCase | `calculateTotal()` |
| Type / Interface | PascalCase | `UserResponse` |
| Component | PascalCase | `OrderList` |
| Constant | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| File | kebab-case | `user.service.ts` |
| Enum value | PascalCase | `OrderStatus.Pending` |

---

## Functions

### Keep Functions Small

```typescript
// ❌ BAD: 50+ line function doing multiple things
async function processOrder(input: CreateOrderInput) {
  // validate (10 lines)
  // calculate totals (15 lines)
  // check inventory (10 lines)
  // process payment (10 lines)
  // send notifications (10 lines)
}

// ✅ GOOD: Small, focused functions
async function processOrder(input: CreateOrderInput) {
  const order = await createOrder(input);
  await validateInventory(order);
  const total = calculateTotal(order);
  await processPayment(order, total);
  await sendNotifications(order);
  return order;
}
```

### Limit Parameters

```typescript
// ❌ BAD: Too many parameters
function createUser(
  firstName: string, lastName: string,
  email: string, phone: string,
  address: string, city: string
) { }

// ✅ GOOD: Use parameter object
function createUser(input: CreateUserInput) { }

// With Zod inference
type CreateUserInput = z.infer<typeof createUserSchema>;
```

### Avoid Flag Arguments

```typescript
// ❌ BAD: Boolean flag changes behavior
function sendMessage(message: string, isUrgent: boolean) {
  if (isUrgent) { /* send immediately */ }
  else { /* queue for later */ }
}

// ✅ GOOD: Separate functions
function sendUrgentMessage(message: string) { /* send immediately */ }
function queueMessage(message: string) { /* queue for later */ }
```

---

## Comments

```typescript
// ❌ BAD: Noise comments
// Set the user's name
user.name = name;
// Increment counter
counter++;

// ✅ GOOD: Explain WHY, not WHAT
// Retry with exponential backoff to avoid overwhelming
// the payment gateway during high-load periods (incident #1234)
for (let attempt = 0; attempt < MAX_RETRIES; attempt++) {
  await sleep(Math.pow(2, attempt) * 1000);
}

// TODO: Replace with Redis cache after infrastructure upgrade (Q2 2026)
const userCache = new Map<string, User>();
```

---

## Common Code Smells

| Smell | Description | Refactoring |
|-------|-------------|-------------|
| **Long Function** | Function > 20 lines | Extract Function |
| **Long Parameter List** | > 3 parameters | Parameter Object |
| **Duplicate Code** | Same code in multiple places | Extract Function |
| **Dead Code** | Unused imports, variables, functions | Delete it |
| **Magic Numbers** | Unexplained literals | Named Constants |
| **God Module** | File doing too much | Split into modules |
| **Feature Envy** | Function uses another module's data heavily | Move Function |
| **Primitive Obsession** | Strings for emails, IDs, etc. | Branded Types or Zod |

### Magic Numbers

```typescript
// ❌ BAD
if (user.age >= 18) { }
if (order.total > 100) { }
await sleep(86400000);

// ✅ GOOD
const ADULT_AGE = 18;
const FREE_SHIPPING_THRESHOLD = 100;
const ONE_DAY_MS = 24 * 60 * 60 * 1000;

if (user.age >= ADULT_AGE) { }
if (order.total > FREE_SHIPPING_THRESHOLD) { }
await sleep(ONE_DAY_MS);
```

### Primitive Obsession

```typescript
// ❌ BAD: Easy to mix up string parameters
function createUser(email: string, phone: string, zipCode: string) { }
createUser('12345', 'john@email.com', '555-1234');  // Wrong order, compiles!

// ✅ GOOD: Zod schemas enforce type safety
const createUserSchema = z.object({
  email: z.string().email(),
  phone: z.string().regex(/^\+?[\d-]+$/),
  zipCode: z.string().regex(/^\d{5}$/),
});

// Or branded types for internal use
type Email = string & { readonly __brand: 'Email' };
function validateEmail(input: string): Email {
  if (!input.includes('@')) throw new Error('Invalid email');
  return input as Email;
}
```

---

## Guard Clauses

```typescript
// ❌ BAD: Deeply nested
async function processOrder(order: Order | null) {
  if (order) {
    if (order.isValid) {
      if (order.items.length > 0) {
        // actual logic buried here
      }
    }
  }
}

// ✅ GOOD: Guard clauses — early returns
async function processOrder(order: Order | null) {
  if (!order) return;
  if (!order.isValid) return;
  if (order.items.length === 0) return;

  // actual logic at top level
}
```

---

## Clean Code Checklist

When reviewing code, check:

- [ ] Are names meaningful and pronounceable?
- [ ] Are functions small and focused?
- [ ] Is there any duplicated code?
- [ ] Are there magic numbers or strings?
- [ ] Are comments explaining "why" not "what"?
- [ ] Is the code at consistent abstraction level?
- [ ] Can any code be simplified?
- [ ] Is there dead/unused code?

---

## Related Skills

- `design-patterns` — Common solutions to recurring problems
- `typescript-code-review` — Comprehensive review checklist
- `nodejs-patterns` — Express.js architecture patterns
