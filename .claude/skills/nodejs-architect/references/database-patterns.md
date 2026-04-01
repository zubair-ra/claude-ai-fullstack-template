# Database Patterns — Prisma ORM

## Schema Conventions

```prisma
// Use cuid() for IDs, @map for table names, @@index for common queries
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  role      Role     @default(USER)
  posts     Post[]
  profile   Profile?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([email])
  @@map("users")
}

// 1:1 relation
model Profile {
  id     String  @id @default(cuid())
  bio    String?
  avatar String?
  user   User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String  @unique
}

// 1:N relation
model Post {
  id       String    @id @default(cuid())
  title    String
  content  String?
  author   User      @relation(fields: [authorId], references: [id])
  authorId String
  tags     Tag[]     // M:N implicit
  @@index([authorId])
}

// M:N implicit
model Tag {
  id    String @id @default(cuid())
  name  String @unique
  posts Post[]
}

enum Role { USER ADMIN MODERATOR }
```

## Migration Workflow

```bash
# Development — creates migration + applies + generates client
pnpm prisma migrate dev --name add_posts_table

# Production — applies pending migrations (non-interactive)
pnpm prisma migrate deploy

# Check status
pnpm prisma migrate status

# Fix failed migration
pnpm prisma migrate resolve --applied "20240101_migration_name"
```

## Transactions

```typescript
// Interactive — multiple dependent operations
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({ data: { name: 'Alice', email: 'alice@test.com' } });
  const post = await tx.post.create({ data: { title: 'Hello', authorId: user.id } });
  return { user, post };
}, { timeout: 10000, isolationLevel: 'Serializable' });

// Batch — independent operations
const [users, posts] = await prisma.$transaction([
  prisma.user.findMany(),
  prisma.post.findMany(),
]);
```

## Query Optimization

```typescript
// Select only needed fields
const users = await prisma.user.findMany({
  select: { id: true, name: true, email: true },
});

// Cursor-based pagination
async function paginate(cursor?: string, take = 20) {
  return prisma.user.findMany({
    take,
    ...(cursor ? { skip: 1, cursor: { id: cursor } } : {}),
    orderBy: { createdAt: 'desc' },
  });
}

// Aggregations
const stats = await prisma.order.aggregate({
  _count: true, _avg: { total: true }, _sum: { total: true },
});
```

## Raw Queries

```typescript
// Always parameterized — safe from injection
const users = await prisma.$queryRaw<User[]>`
  SELECT id, name, email FROM users WHERE role = ${role} LIMIT ${limit}
`;
```

## Connection Pooling

```
DATABASE_URL="postgresql://user:pass@host:5432/db?connection_limit=10"
# With PgBouncer
DATABASE_URL="postgresql://user:pass@pgbouncer:6432/db?pgbouncer=true&connection_limit=10"
```

## Error Handling

```typescript
import { Prisma } from '@prisma/client';

try { await prisma.user.create({ data }); }
catch (e) {
  if (e instanceof Prisma.PrismaClientKnownRequestError) {
    if (e.code === 'P2002') throw new ConflictError('Already exists');
    if (e.code === 'P2025') throw new NotFoundError('Record');
    if (e.code === 'P2003') throw new BadRequestError('Invalid reference');
  }
  throw e;
}
```

## Singleton Pattern

```typescript
import { PrismaClient } from '@prisma/client';
const g = globalThis as unknown as { prisma: PrismaClient };
export const prisma = g.prisma || new PrismaClient();
if (process.env.NODE_ENV !== 'production') g.prisma = prisma;
```

## Seeding

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

async function main() {
  await prisma.user.upsert({
    where: { email: 'admin@app.com' },
    update: {},
    create: { email: 'admin@app.com', name: 'Admin', role: 'ADMIN' },
  });
}
main().finally(() => prisma.$disconnect());
```
