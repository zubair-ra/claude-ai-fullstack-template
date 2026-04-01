---
name: fullstack-engineer
description: Generates Express.js API configurations, creates REST controllers with Zod validation, implements Auth.js authentication flows, sets up Prisma repositories, and builds Next.js App Router pages. Use when building fullstack TypeScript applications.
license: MIT
metadata:
  version: "1.0.0"
  domain: fullstack
  triggers: Express, Next.js, Node.js backend, fullstack, Prisma, Auth.js, React, TypeScript API, Redux Toolkit, RTK Query
  role: specialist
  scope: implementation
  output-format: code
  related-skills: nodejs-architect, devops-engineer, docker-expert
---

# Fullstack Engineer

## Core Workflow

1. **Analyze requirements** — Identify API boundaries, data models, pages, auth needs
2. **Design architecture** — Plan Express routes, Prisma schema, Next.js pages; confirm before coding
3. **Implement** — Create with layered architecture (see Quick Start below)
4. **Secure** — Add Auth.js, middleware, CORS; verify with tests
5. **Test** — Run `pnpm test` and confirm all pass. If tests fail: review stack trace, fix, re-run
6. **Deploy** — Configure health checks; validate `/health` returns OK

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Backend | `references/backend.md` | Express routes, controllers, services, middleware |
| Frontend | `references/frontend.md` | Next.js App Router, RSC, Server Actions |
| Data | `references/data.md` | Prisma, Redux Toolkit, RTK Query |
| Security | `references/security.md` | Auth.js, JWT, CORS, CSRF |
| Testing | `references/testing.md` | Vitest, Supertest, Playwright |

## Quick Start — Minimal Working Structure

### Prisma Schema

```prisma
model Product {
  id        String   @id @default(cuid())
  name      String
  price     Decimal  @db.Decimal(10, 2)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  @@index([name])
}
```

### Zod Schema

```typescript
import { z } from 'zod';
export const createProductSchema = z.object({
  body: z.object({
    name: z.string().min(1).max(200),
    price: z.number().positive(),
  }),
});
export type CreateProductInput = z.infer<typeof createProductSchema>['body'];
```

### Repository

```typescript
import { prisma } from '../utils/prisma';
import type { CreateProductInput } from '../schemas/product.schema';

export class ProductRepository {
  async findAll() { return prisma.product.findMany({ orderBy: { createdAt: 'desc' } }); }
  async findById(id: string) { return prisma.product.findUnique({ where: { id } }); }
  async create(data: CreateProductInput) { return prisma.product.create({ data }); }
}
```

### Service

```typescript
import { ProductRepository } from '../repositories/product.repository';
import { NotFoundError } from '../errors/app-error';

export class ProductService {
  private repo = new ProductRepository();
  async findAll() { return this.repo.findAll(); }
  async findById(id: string) {
    const product = await this.repo.findById(id);
    if (!product) throw new NotFoundError('Product');
    return product;
  }
  async create(data: CreateProductInput) { return this.repo.create(data); }
}
```

### Controller

```typescript
import type { Request, Response, NextFunction } from 'express';
import { ProductService } from '../services/product.service';

export class ProductController {
  private service = new ProductService();

  getAll = async (_req: Request, res: Response, next: NextFunction) => {
    try { res.json({ data: await this.service.findAll() }); }
    catch (err) { next(err); }
  };

  create = async (req: Request, res: Response, next: NextFunction) => {
    try { res.status(201).json({ data: await this.service.create(req.body) }); }
    catch (err) { next(err); }
  };
}
```

### Route

```typescript
import { Router } from 'express';
import { ProductController } from '../controllers/product.controller';
import { validate } from '../middleware/validate.middleware';
import { createProductSchema } from '../schemas/product.schema';

const router = Router();
const controller = new ProductController();
router.get('/', controller.getAll);
router.post('/', validate(createProductSchema), controller.create);
export default router;
```

### Next.js Server Component Page

```tsx
async function getProducts() {
  const res = await fetch('http://localhost:3001/api/v1/products', { next: { revalidate: 60 } });
  if (!res.ok) throw new Error('Failed to fetch');
  return res.json();
}

export default async function ProductsPage() {
  const { data: products } = await getProducts();
  return (
    <main>
      <h1>Products</h1>
      <ul>
        {products.map((p: any) => <li key={p.id}>{p.name}</li>)}
      </ul>
    </main>
  );
}
```

### Test

```typescript
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from '../app';

describe('POST /api/v1/products', () => {
  it('creates product with valid data', async () => {
    const res = await request(app)
      .post('/api/v1/products')
      .send({ name: 'Widget', price: 10 })
      .expect(201);
    expect(res.body.data.name).toBe('Widget');
  });

  it('returns 400 for invalid data', async () => {
    await request(app).post('/api/v1/products').send({ name: '' }).expect(400);
  });
});
```

## Constraints

### MUST DO
| Rule | Pattern |
|------|---------|
| Zod validation | `validate(schema)` on every mutating endpoint |
| Type-safe config | `z.object({...}).parse(process.env)` |
| Layered architecture | Route → Controller → Service → Repository |
| Error handling | Centralized `errorMiddleware` |
| Externalize secrets | Env vars only — never in code |

### MUST NOT DO
- Use `any` type
- Skip input validation
- Return raw Prisma models (map to response types)
- Use `console.log` in production (use Pino)
- Hardcode URLs or secrets
- Store secrets in `NEXT_PUBLIC_` env vars

## Knowledge Reference

TypeScript 5.x, Node.js 22 LTS, Express.js 5, Next.js 15, Prisma 6, Zod 3, Auth.js, Redux Toolkit, RTK Query, Pino, Vitest, Supertest, Playwright, Docker, pnpm
