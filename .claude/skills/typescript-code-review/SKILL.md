---
name: typescript-code-review
description: Systematic code review for TypeScript with type safety, async patterns, error handling, and performance checks. Use when user says "review code", "check this PR", "code review", or before merging changes.
---

# TypeScript Code Review Skill

## Review Process

1. Read ALL changed files before commenting
2. Understand the intent — check PR description or ask
3. Review in order: Types > Errors > Async > Security > React > Performance > Style > Tests
4. Assign severity: CRITICAL / WARNING / SUGGESTION
5. Always provide the fix, not just the problem

## Severity Guidelines

| Severity | Meaning | Action |
|----------|---------|--------|
| CRITICAL | Bugs, security holes, data loss risk | Must fix before merge |
| WARNING | Performance issues, poor patterns, tech debt | Should fix, or create ticket |
| SUGGESTION | Style, readability, minor improvements | Nice to have |

---

## 1. Type Safety

### 1.1 Avoid `any`

```typescript
// ❌ BAD: Using `any` defeats the purpose of TypeScript
function processData(data: any): any {
  return data.items.map((item: any) => item.name);
}

// ✅ GOOD: Use proper types
interface DataPayload {
  items: Array<{ name: string; id: number }>;
}

function processData(data: DataPayload): string[] {
  return data.items.map((item) => item.name);
}
```

### 1.2 Use `unknown` for External Data

```typescript
// ❌ BAD: Trusting external data
function handleWebhook(body: any) {
  const userId = body.user.id;
  await processUser(userId);
}

// ✅ GOOD: Validate with Zod
import { z } from "zod";

const WebhookSchema = z.object({
  user: z.object({
    id: z.string().uuid(),
  }),
});

function handleWebhook(body: unknown) {
  const parsed = WebhookSchema.parse(body);
  await processUser(parsed.user.id);
}
```

### 1.3 Strict Null Checks

```typescript
// ❌ BAD: Ignoring possible null
function getUsername(user: User | null): string {
  return user.name; // Runtime error if null
}

// ✅ GOOD: Handle null explicitly
function getUsername(user: User | null): string {
  if (!user) {
    throw new AppError("User not found", 404);
  }
  return user.name;
}

// ✅ ALSO GOOD: Optional chaining with fallback
function getDisplayName(user: User | null): string {
  return user?.displayName ?? user?.name ?? "Anonymous";
}
```

### 1.4 Discriminated Unions

```typescript
// ❌ BAD: String-based type checking
interface ApiResponse {
  status: string;
  data?: unknown;
  error?: string;
}

function handle(res: ApiResponse) {
  if (res.status === "success") {
    console.log(res.data); // data might still be undefined
  }
}

// ✅ GOOD: Discriminated union with exhaustive check
type ApiResponse =
  | { status: "success"; data: unknown }
  | { status: "error"; error: string; code: number };

function handle(res: ApiResponse) {
  switch (res.status) {
    case "success":
      console.log(res.data); // TypeScript knows data exists
      break;
    case "error":
      console.error(res.error); // TypeScript knows error exists
      break;
    default:
      const _exhaustive: never = res;
      throw new Error(`Unhandled status: ${_exhaustive}`);
  }
}
```

### 1.5 Prefer `const` Assertions and Enums

```typescript
// ❌ BAD: Magic strings everywhere
function setRole(role: string) {
  if (role === "admin" || role === "user" || role === "moderator") {
    // ...
  }
}

// ✅ GOOD: Union type or const object
const ROLES = {
  ADMIN: "admin",
  USER: "user",
  MODERATOR: "moderator",
} as const;

type Role = (typeof ROLES)[keyof typeof ROLES];

function setRole(role: Role) {
  // TypeScript enforces valid values at compile time
}
```

### 1.6 Return Types on Public Functions

```typescript
// ❌ BAD: Inferred return type can change accidentally
export function getUser(id: string) {
  // If someone adds a field, the return type changes silently
  return prisma.user.findUnique({ where: { id } });
}

// ✅ GOOD: Explicit return type catches accidental changes
export function getUser(id: string): Promise<UserDTO | null> {
  return prisma.user.findUnique({
    where: { id },
    select: { id: true, name: true, email: true },
  });
}
```

---

## 2. Error Handling

### 2.1 Custom Error Classes

```typescript
// ❌ BAD: Generic errors with no structure
throw new Error("User not found");
// Later: how do we know the status code? Is it operational?

// ✅ GOOD: Custom error hierarchy
export class AppError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number = 500,
    public readonly isOperational: boolean = true,
    public readonly code?: string
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string, id: string) {
    super(`${resource} with id '${id}' not found`, 404, true, "NOT_FOUND");
  }
}

export class ValidationError extends AppError {
  constructor(
    message: string,
    public readonly fields: Record<string, string>
  ) {
    super(message, 400, true, "VALIDATION_ERROR");
  }
}

export class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409, true, "CONFLICT");
  }
}
```

### 2.2 No Empty Catch Blocks

```typescript
// ❌ BAD: Swallowing errors
try {
  await sendEmail(user.email);
} catch (error) {
  // silently fails — no one knows email didn't send
}

// ✅ GOOD: Log and decide
try {
  await sendEmail(user.email);
} catch (error) {
  logger.error({ err: error, userId: user.id }, "Failed to send email");
  // Decide: rethrow? retry? continue with degraded experience?
}
```

### 2.3 Operational vs Programmer Errors

```typescript
// ❌ BAD: Treating all errors the same
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  res.status(500).json({ error: err.message });
});

// ✅ GOOD: Differentiate error types
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  if (err instanceof AppError && err.isOperational) {
    // Operational: send meaningful response
    res.status(err.statusCode).json({
      error: { message: err.message, code: err.code },
    });
  } else {
    // Programmer error: log full details, send generic message
    logger.fatal({ err }, "Unexpected error — possible bug");
    res.status(500).json({
      error: { message: "Internal server error", code: "INTERNAL_ERROR" },
    });
    // Optionally: process.exit(1) to restart via process manager
  }
});
```

---

## 3. Async Patterns

### 3.1 No Floating Promises

```typescript
// ❌ BAD: Floating promise — errors silently lost
app.post("/users", (req, res) => {
  createUser(req.body); // no await, no .catch
  res.json({ ok: true });
});

// ✅ GOOD: Await or handle
app.post("/users", async (req, res, next) => {
  try {
    const user = await createUser(req.body);
    res.status(201).json(user);
  } catch (error) {
    next(error);
  }
});
```

### 3.2 Use Promise.all for Independent Operations

```typescript
// ❌ BAD: Sequential when operations are independent
const user = await getUser(id);
const orders = await getOrders(id);
const preferences = await getPreferences(id);
// Total: time(user) + time(orders) + time(preferences)

// ✅ GOOD: Parallel execution
const [user, orders, preferences] = await Promise.all([
  getUser(id),
  getOrders(id),
  getPreferences(id),
]);
// Total: max(time(user), time(orders), time(preferences))
```

### 3.3 Use Promise.allSettled When Partial Failure Is OK

```typescript
// ❌ BAD: Promise.all fails fast — one failure kills all
const results = await Promise.all(
  userIds.map((id) => sendNotification(id))
);

// ✅ GOOD: Promise.allSettled handles partial failures
const results = await Promise.allSettled(
  userIds.map((id) => sendNotification(id))
);

const succeeded = results.filter((r) => r.status === "fulfilled");
const failed = results.filter((r) => r.status === "rejected");

logger.info({ succeeded: succeeded.length, failed: failed.length },
  "Notification batch complete"
);
```

### 3.4 AbortController for Timeouts

```typescript
// ❌ BAD: No timeout on external calls
const response = await fetch("https://api.example.com/data");

// ✅ GOOD: Timeout with AbortController
async function fetchWithTimeout(url: string, timeoutMs: number = 5000) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url, { signal: controller.signal });
    return response;
  } catch (error) {
    if (error instanceof DOMException && error.name === "AbortError") {
      throw new AppError(`Request to ${url} timed out after ${timeoutMs}ms`, 504);
    }
    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

---

## 4. Security

### 4.1 Input Validation with Zod

```typescript
// ❌ BAD: Trusting user input
app.post("/users", async (req, res) => {
  const user = await prisma.user.create({ data: req.body });
  res.json(user);
});

// ✅ GOOD: Validate and transform
const CreateUserSchema = z.object({
  name: z.string().min(1).max(100).trim(),
  email: z.string().email().toLowerCase(),
  role: z.enum(["user", "admin"]).default("user"),
});

app.post("/users", validate(CreateUserSchema), async (req, res) => {
  const user = await userService.create(req.validated);
  res.status(201).json(user);
});
```

### 4.2 SQL Injection Prevention

```typescript
// ❌ BAD: String interpolation in queries
const users = await prisma.$queryRaw`
  SELECT * FROM users WHERE name = '${name}'
`;

// ✅ GOOD: Parameterized queries (Prisma handles this)
const users = await prisma.$queryRaw`
  SELECT * FROM users WHERE name = ${name}
`;
// Prisma uses tagged templates — ${name} is parameterized, not interpolated

// ✅ ALSO GOOD: Use Prisma's query builder
const users = await prisma.user.findMany({
  where: { name },
});
```

### 4.3 XSS Prevention

```typescript
// ❌ BAD: Rendering raw HTML from user input
function Comment({ text }: { text: string }) {
  return <div dangerouslySetInnerHTML={{ __html: text }} />;
}

// ✅ GOOD: React auto-escapes by default
function Comment({ text }: { text: string }) {
  return <div>{text}</div>;
}

// ✅ GOOD: If you MUST render HTML, sanitize first
import DOMPurify from "isomorphic-dompurify";

function RichComment({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

### 4.4 Environment Variable Validation

```typescript
// ❌ BAD: process.env without validation
const dbUrl = process.env.DATABASE_URL; // string | undefined

// ✅ GOOD: Validate at startup
const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
});

export const env = EnvSchema.parse(process.env);
// App crashes immediately on startup if env is invalid
```

---

## 5. React / Next.js Specifics

### 5.1 Server vs Client Components

```typescript
// ❌ BAD: "use client" when not needed (larger bundle)
"use client";
export default function UserProfile({ user }: { user: User }) {
  return <div>{user.name}</div>; // No interactivity — no need for client
}

// ✅ GOOD: Default to Server Component
export default function UserProfile({ user }: { user: User }) {
  return <div>{user.name}</div>;
}

// ✅ GOOD: Extract client parts
// InteractiveButton.tsx
"use client";
export function LikeButton({ userId }: { userId: string }) {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>Like</button>;
}

// UserProfile.tsx (Server Component)
export default function UserProfile({ user }: { user: User }) {
  return (
    <div>
      {user.name}
      <LikeButton userId={user.id} />
    </div>
  );
}
```

### 5.2 Stable Keys

```typescript
// ❌ BAD: Index as key
{items.map((item, index) => (
  <Item key={index} data={item} />
))}

// ❌ BAD: Randomly generated key
{items.map((item) => (
  <Item key={crypto.randomUUID()} data={item} />
))}

// ✅ GOOD: Stable unique identifier
{items.map((item) => (
  <Item key={item.id} data={item} />
))}
```

### 5.3 Prevent Unnecessary Re-renders

```typescript
// ❌ BAD: New object reference on every render
function Parent() {
  const style = { color: "red" }; // New ref each render
  return <Child style={style} />;
}

// ✅ GOOD: Stable references
const redStyle = { color: "red" } as const;

function Parent() {
  return <Child style={redStyle} />;
}

// ✅ GOOD: useMemo for computed values
function Parent({ items }: { items: Item[] }) {
  const sorted = useMemo(
    () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
    [items]
  );
  return <List items={sorted} />;
}
```

### 5.4 Server Actions

```typescript
// ❌ BAD: Client-side fetch to API route for mutations
"use client";
function CreateForm() {
  const handleSubmit = async (data: FormData) => {
    await fetch("/api/users", { method: "POST", body: data });
  };
  // ...
}

// ✅ GOOD: Server Action
// actions/user.ts
"use server";
import { revalidatePath } from "next/cache";

export async function createUser(formData: FormData) {
  const parsed = CreateUserSchema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!parsed.success) {
    return { error: parsed.error.flatten() };
  }

  await prisma.user.create({ data: parsed.data });
  revalidatePath("/users");
}
```

---

## 6. Performance

### 6.1 Prisma N+1

```typescript
// ❌ BAD: N+1 query
const users = await prisma.user.findMany();
for (const user of users) {
  const posts = await prisma.post.findMany({ where: { authorId: user.id } });
  // 1 query for users + N queries for posts
}

// ✅ GOOD: Include relation
const users = await prisma.user.findMany({
  include: { posts: true },
});
// 2 queries total (users + posts via JOIN)
```

### 6.2 Select Only What You Need

```typescript
// ❌ BAD: Fetching entire model
const users = await prisma.user.findMany();
// Returns all fields including passwordHash, tokens, etc.

// ✅ GOOD: Select specific fields
const users = await prisma.user.findMany({
  select: { id: true, name: true, email: true },
});
```

### 6.3 React Memoization

```typescript
// ❌ BAD: Expensive computation on every render
function Dashboard({ transactions }: Props) {
  const stats = computeStats(transactions); // Runs every render
  return <StatsPanel stats={stats} />;
}

// ✅ GOOD: Memoize expensive computations
function Dashboard({ transactions }: Props) {
  const stats = useMemo(() => computeStats(transactions), [transactions]);
  return <StatsPanel stats={stats} />;
}
```

### 6.4 Bundle Size

```typescript
// ❌ BAD: Import entire library
import _ from "lodash";
const unique = _.uniq(items);

// ✅ GOOD: Import specific function or use native
const unique = [...new Set(items)];

// ✅ GOOD: If you must use lodash, import specific module
import uniq from "lodash/uniq";
const unique = uniq(items);
```

---

## 7. Code Style

### 7.1 Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Variables, functions | camelCase | `getUserById`, `isActive` |
| Types, interfaces, classes | PascalCase | `UserService`, `CreateUserInput` |
| Constants | UPPER_SNAKE | `MAX_RETRIES`, `API_BASE_URL` |
| Files (components) | PascalCase | `UserProfile.tsx` |
| Files (utilities) | kebab-case | `date-utils.ts` |
| Directories | kebab-case | `user-profile/` |
| Boolean variables | `is`, `has`, `can`, `should` prefix | `isActive`, `hasPermission` |

### 7.2 Import Order

```typescript
// ✅ GOOD: Organized imports
// 1. Node built-ins
import { readFile } from "node:fs/promises";

// 2. External packages
import express from "express";
import { z } from "zod";

// 3. Internal aliases
import { prisma } from "@/lib/prisma";
import { logger } from "@/lib/logger";

// 4. Relative imports
import { UserService } from "./user.service";
import type { CreateUserInput } from "./user.types";
```

### 7.3 Function Length

```typescript
// ❌ BAD: 80-line function doing everything
async function handleOrder(req: Request) {
  // validate... fetch user... check inventory...
  // calculate price... apply discounts... charge payment...
  // send email... update analytics... return response...
}

// ✅ GOOD: Composed from focused functions
async function handleOrder(req: Request) {
  const input = validateOrderInput(req.body);
  const user = await getVerifiedUser(input.userId);
  const inventory = await checkInventory(input.items);
  const price = calculateTotal(input.items, user.discountTier);
  const order = await chargeAndCreateOrder(user, input.items, price);
  await notifyOrderCreated(order);
  return order;
}
```

---

## 8. Testing

### 8.1 Test Isolation

```typescript
// ❌ BAD: Tests depend on each other
let userId: string;

it("creates a user", async () => {
  const res = await request(app).post("/users").send(userData);
  userId = res.body.id; // Used by next test
});

it("gets the user", async () => {
  const res = await request(app).get(`/users/${userId}`);
  expect(res.status).toBe(200);
});

// ✅ GOOD: Each test is independent
it("creates a user", async () => {
  const res = await request(app).post("/users").send(userData);
  expect(res.status).toBe(201);
  expect(res.body).toMatchObject({ name: userData.name });
});

it("gets a user by id", async () => {
  const user = await createTestUser();
  const res = await request(app).get(`/users/${user.id}`);
  expect(res.status).toBe(200);
  expect(res.body.id).toBe(user.id);
});
```

### 8.2 Mocking with vi.mock

```typescript
// ❌ BAD: Testing implementation details
it("calls prisma.user.findUnique", async () => {
  const spy = vi.spyOn(prisma.user, "findUnique");
  await userService.getById("1");
  expect(spy).toHaveBeenCalledWith({ where: { id: "1" } });
});

// ✅ GOOD: Test behavior, not implementation
it("returns user when found", async () => {
  vi.spyOn(prisma.user, "findUnique").mockResolvedValue(mockUser);
  const result = await userService.getById("1");
  expect(result).toEqual(expect.objectContaining({ id: "1", name: "Test" }));
});

it("throws NotFoundError when user doesn't exist", async () => {
  vi.spyOn(prisma.user, "findUnique").mockResolvedValue(null);
  await expect(userService.getById("1")).rejects.toThrow(NotFoundError);
});
```

### 8.3 Edge Cases Checklist

```typescript
// ✅ GOOD: Test edge cases for every function
describe("parseAge", () => {
  it("handles valid positive integer", () => { /* ... */ });
  it("rejects negative numbers", () => { /* ... */ });
  it("rejects zero if minimum is 1", () => { /* ... */ });
  it("rejects non-numeric strings", () => { /* ... */ });
  it("rejects NaN", () => { /* ... */ });
  it("rejects Infinity", () => { /* ... */ });
  it("handles boundary value (max age)", () => { /* ... */ });
  it("rejects floating point numbers", () => { /* ... */ });
  it("handles null/undefined input", () => { /* ... */ });
});
```

---

## Quick Reference Card

```
REVIEW ORDER:
1. Types    → any? unknown? null checks? unions?
2. Errors   → AppError? empty catch? operational vs programmer?
3. Async    → floating promises? Promise.all? timeouts?
4. Security → Zod input? SQL params? XSS? env validated?
5. React    → Server default? stable keys? memo? Server Actions?
6. Perf     → N+1? select fields? bundle imports?
7. Style    → naming? imports? function size?
8. Tests    → isolated? behavior not impl? edge cases?

SEVERITY:
🔴 CRITICAL  → security, data loss, crashes
🟡 WARNING   → perf, bad patterns, tech debt
🔵 SUGGESTION → style, readability
```

## Token-Efficient Review Commands

When reviewing, search for common issues:

```bash
# Find `any` usage
grep -rn ": any" --include="*.ts" --include="*.tsx" src/

# Find empty catch blocks
grep -rn "catch.*{" --include="*.ts" -A1 src/ | grep -B1 "^.*}$"

# Find console.log (should use logger)
grep -rn "console\.\(log\|error\|warn\)" --include="*.ts" src/

# Find TODO/FIXME/HACK
grep -rn "TODO\|FIXME\|HACK\|XXX" --include="*.ts" src/

# Find floating promises (functions called without await)
grep -rn "^\s*[a-zA-Z]*\.\(create\|update\|delete\|send\|save\)(" --include="*.ts" src/
```
