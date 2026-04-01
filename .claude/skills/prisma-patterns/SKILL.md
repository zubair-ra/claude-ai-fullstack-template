---
name: prisma-patterns
description: Prisma ORM patterns and common pitfalls (N+1, connection pooling, transactions, queries). Use when user has Prisma performance issues, query optimization needs, or asks about database relations and migration strategies.
---

# Prisma Patterns Skill

Best practices and common pitfalls for Prisma in Node.js/TypeScript applications.

## When to Use
- User mentions "N+1 problem" / "too many queries"
- Connection pool issues
- Questions about relations (1:1, 1:N, M:N)
- Transaction management
- Query optimization
- Migration workflow

---

## Quick Reference: Common Problems

| Problem | Symptom | Solution |
|---------|---------|----------|
| N+1 queries | Many SELECT statements | `include` or `select` with relations |
| Connection pool exhaustion | "Too many connections" | Singleton client, `connection_limit` |
| Slow queries | High response times | `select`, indexes, cursor pagination |
| Missing indexes | Full table scans | `@@index` in schema |
| Transaction deadlocks | Timeout errors | Shorter transactions, consistent order |
| Type mismatch | Runtime errors | `z.infer` + Zod validation |

---

## N+1 Problem

> The #1 ORM performance killer

### The Problem

```typescript
// ❌ BAD: N+1 queries (1 query for users + N queries for orders)
const users = await prisma.user.findMany();
for (const user of users) {
  const orders = await prisma.order.findMany({
    where: { userId: user.id },
  });
  console.log(user.name, orders.length);
}
```

### The Solution

```typescript
// ✅ GOOD: Single query with include
const users = await prisma.user.findMany({
  include: { orders: true },
});
users.forEach(user => console.log(user.name, user.orders.length));

// ✅ GOOD: Select only needed fields
const users = await prisma.user.findMany({
  select: {
    name: true,
    _count: { select: { orders: true } },
  },
});
```

---

## Schema Design

### Model Basics

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  role      Role     @default(USER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  posts     Post[]
  profile   Profile?

  @@index([email])
  @@map("users")  // Table name in database
}

enum Role {
  USER
  ADMIN
  MODERATOR
}
```

### Relations

```prisma
// 1:1 — User has one Profile
model Profile {
  id     String @id @default(cuid())
  bio    String?
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String @unique
}

// 1:N — User has many Posts
model Post {
  id       String   @id @default(cuid())
  title    String
  author   User     @relation(fields: [authorId], references: [id])
  authorId String
  tags     Tag[]    // M:N implicit

  @@index([authorId])
}

// M:N implicit (Prisma manages join table)
model Tag {
  id    String @id @default(cuid())
  name  String @unique
  posts Post[]
}

// M:N explicit (when join table needs extra fields)
model PostCategory {
  post       Post     @relation(fields: [postId], references: [id])
  postId     String
  category   Category @relation(fields: [categoryId], references: [id])
  categoryId String
  assignedAt DateTime @default(now())

  @@id([postId, categoryId])
}
```

### Index Best Practices

```prisma
model Order {
  id         String      @id @default(cuid())
  status     OrderStatus
  customerId String
  total      Decimal     @db.Decimal(10, 2)
  createdAt  DateTime    @default(now())

  @@index([customerId])                    // Single column
  @@index([status, createdAt])             // Composite for filtered queries
  @@unique([customerId, status])           // Unique constraint
}
```

---

## Migrations

### Development Workflow

```bash
# Create and apply migration
pnpm prisma migrate dev --name add_user_role

# Reset database (drops all data!)
pnpm prisma migrate reset

# Generate Prisma Client after schema changes
pnpm prisma generate
```

### Production Deployment

```bash
# Apply pending migrations (non-interactive)
pnpm prisma migrate deploy

# Check migration status
pnpm prisma migrate status
```

### Handling Breaking Changes

```prisma
// Renaming a field? Use @map to avoid data loss
model User {
  fullName String @map("name")  // Column stays as "name" in DB
}
```

---

## Transactions

### Interactive Transaction

```typescript
// ✅ Multiple operations in one transaction
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: { email: 'john@example.com', name: 'John' },
  });

  const order = await tx.order.create({
    data: { customerId: user.id, total: 99.99 },
  });

  if (order.total > 1000) {
    throw new Error('Order too large');  // Rolls back everything
  }

  return { user, order };
});
```

### Batch Transaction

```typescript
// Multiple independent operations — all or nothing
const [user, post] = await prisma.$transaction([
  prisma.user.create({ data: { name: 'Alice', email: 'alice@example.com' } }),
  prisma.post.create({ data: { title: 'Hello', authorId: 'existing-id' } }),
]);
```

### Transaction Options

```typescript
await prisma.$transaction(
  async (tx) => { /* ... */ },
  {
    maxWait: 5000,       // Max time to wait for transaction slot (ms)
    timeout: 10000,      // Max time for transaction to complete (ms)
    isolationLevel: 'Serializable',  // ReadCommitted, RepeatableRead, Serializable
  }
);
```

---

## Query Optimization

### Select Only Needed Fields

```typescript
// ❌ Fetches all fields
const users = await prisma.user.findMany();

// ✅ Select only what you need
const users = await prisma.user.findMany({
  select: { id: true, name: true, email: true },
});
```

### Cursor-Based Pagination

```typescript
// ✅ Efficient for large datasets
async function getUsers(cursor?: string, take = 20) {
  const users = await prisma.user.findMany({
    take,
    ...(cursor ? { skip: 1, cursor: { id: cursor } } : {}),
    orderBy: { createdAt: 'desc' },
  });

  return {
    data: users,
    nextCursor: users.length === take ? users[users.length - 1].id : null,
  };
}
```

### Aggregations

```typescript
// Count
const count = await prisma.user.count({ where: { role: 'ADMIN' } });

// Aggregate
const stats = await prisma.order.aggregate({
  _avg: { total: true },
  _sum: { total: true },
  _count: true,
  where: { status: 'COMPLETED' },
});

// Group by
const byStatus = await prisma.order.groupBy({
  by: ['status'],
  _count: true,
  _sum: { total: true },
});
```

### Raw Queries (When Needed)

```typescript
// ✅ Parameterized — safe from SQL injection
const users = await prisma.$queryRaw<User[]>`
  SELECT * FROM users WHERE email LIKE ${`%${domain}%`}
`;

// ❌ NEVER interpolate directly
const users = await prisma.$queryRawUnsafe(`SELECT * FROM users WHERE name = '${name}'`);
```

---

## Connection Pooling

### Default Configuration

```
# .env
DATABASE_URL="postgresql://user:pass@localhost:5432/mydb?connection_limit=10"
```

### PgBouncer (Production)

```
# With PgBouncer, add pgbouncer=true
DATABASE_URL="postgresql://user:pass@pgbouncer:6432/mydb?pgbouncer=true&connection_limit=10"
```

### Serverless

For serverless (Vercel, Lambda), use Prisma Accelerate or Data Proxy to manage connection pooling externally.

---

## Prisma Client Singleton

```typescript
// utils/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === 'development'
      ? ['query', 'warn', 'error']
      : ['error'],
  });

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

> **Why?** Without this, dev hot-reload creates a new `PrismaClient` each time, exhausting connections.

---

## Seeding

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  await prisma.user.upsert({
    where: { email: 'admin@example.com' },
    update: {},
    create: {
      email: 'admin@example.com',
      name: 'Admin',
      role: 'ADMIN',
    },
  });
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

```json
// package.json
{
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

```bash
pnpm prisma db seed
```

---

## Error Handling

```typescript
import { Prisma } from '@prisma/client';

try {
  await prisma.user.create({ data: { email: 'existing@email.com', name: 'X' } });
} catch (error) {
  if (error instanceof Prisma.PrismaClientKnownRequestError) {
    switch (error.code) {
      case 'P2002':  // Unique constraint violation
        throw new ConflictError('Email already exists');
      case 'P2025':  // Record not found
        throw new NotFoundError('User');
      case 'P2003':  // Foreign key constraint
        throw new BadRequestError('Referenced record does not exist');
      default:
        throw error;
    }
  }
  throw error;
}
```

---

## Soft Delete (Middleware)

```typescript
// Using Prisma Client Extension (recommended)
const prisma = new PrismaClient().$extends({
  query: {
    user: {
      async findMany({ args, query }) {
        args.where = { ...args.where, deletedAt: null };
        return query(args);
      },
      async delete({ args }) {
        return prisma.user.update({
          where: args.where,
          data: { deletedAt: new Date() },
        });
      },
    },
  },
});
```

---

## Drizzle Alternative

| Criteria | Prisma | Drizzle |
|----------|--------|---------|
| Approach | Schema-first (.prisma) | Code-first (TypeScript) |
| Bundle size | ~2MB | ~7KB |
| Cold start | Higher | Negligible |
| Best for | DX, migrations, rapid dev | Edge, serverless, raw SQL control |
| Type safety | Generated types | Inferred from schema |

Consider Drizzle when: deploying to edge/serverless, bundle size is critical, or you want SQL-like query building.

---

## Quick Reference Card

| Operation | Pattern |
|-----------|---------|
| Find one | `prisma.user.findUnique({ where: { id } })` |
| Find many | `prisma.user.findMany({ where, select, orderBy, take })` |
| Create | `prisma.user.create({ data })` |
| Update | `prisma.user.update({ where: { id }, data })` |
| Delete | `prisma.user.delete({ where: { id } })` |
| Upsert | `prisma.user.upsert({ where, create, update })` |
| Count | `prisma.user.count({ where })` |
| Transaction | `prisma.$transaction(async (tx) => { ... })` |
| Raw SQL | `` prisma.$queryRaw`SELECT ...` `` |
| Paginate | `findMany({ take, skip: 1, cursor: { id } })` |
