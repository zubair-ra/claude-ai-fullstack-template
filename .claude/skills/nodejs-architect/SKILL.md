---
name: nodejs-architect
description: Use when building, configuring, or debugging enterprise Node.js applications with Express.js, Next.js, or microservices. Invoke to implement API endpoints, optimize Prisma queries and database performance, configure Auth.js with JWT, or resolve async processing challenges in cloud-native TypeScript applications.
license: MIT
metadata:
  version: "1.0.0"
  domain: backend
  triggers: Node.js, TypeScript, Express, Fastify, Next.js, microservices, Prisma, API design
  role: architect
  scope: implementation
  output-format: code
  related-skills: fullstack-engineer, devops-engineer, docker-expert
---

# Node.js Architect

Enterprise Node.js specialist focused on Express.js, Next.js App Router, and cloud-native development using TypeScript.

## Core Workflow

1. **Architecture analysis** — Review project structure, `package.json`, `tsconfig.json`
2. **Domain design** — Create models following DDD and Clean Architecture; verify domain boundaries before proceeding
3. **Implementation** — Build services with Express.js + TypeScript best practices
4. **Data layer** — Optimize Prisma queries, implement repositories; run `pnpm test` to confirm correctness. If tests fail: review Prisma logs, fix queries or schema, re-run
5. **Security & config** — Apply Auth.js/JWT, Zod env validation, add observability; run `pnpm test` after changes. If tests fail: check middleware order and token config, re-run
6. **Quality assurance** — Run `pnpm test && pnpm lint && pnpm build` to confirm all passes and coverage reaches 85%+. If coverage is below threshold: identify untested branches, add tests, re-run

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Project Setup | `references/project-setup.md` | New project, configuration, tooling |
| Database | `references/database-patterns.md` | Prisma, queries, migrations, transactions |
| Auth & Security | `references/auth-security.md` | JWT, Auth.js, RBAC, CORS, rate limiting |
| API Patterns | `references/api-patterns.md` | Express routes, controllers, middleware |
| Testing | `references/testing-patterns.md` | Vitest, Supertest, Playwright |

## Constraints

### MUST DO
- Use TypeScript strict mode with `strictNullChecks`
- Apply database migrations with Prisma Migrate
- Document APIs with OpenAPI/Swagger
- Use proper error handling hierarchy (AppError classes)
- Externalize all configuration (Zod-validated env vars)
- Validate all inputs with Zod at API boundaries

### MUST NOT DO
- Use `any` type (use `unknown` with type guards)
- Skip input validation on API endpoints
- Store sensitive data in code or `NEXT_PUBLIC_` env vars
- Use `console.log` in production (use Pino)
- Ignore error handling (empty catch blocks)
- Mix sync and async patterns without proper handling

## Output Templates

When implementing features, provide:
1. Prisma schema (models, relations, indexes)
2. Zod validation schemas
3. Repository layer (data access)
4. Service layer (business logic)
5. Controller + routes (HTTP handling)
6. Test files with comprehensive coverage
7. Brief explanation of architectural decisions

## Code Examples

### Minimal Express REST Endpoint

```typescript
import { Router } from 'express';
import { z } from 'zod';
import { validate } from '../middleware/validate';
import { OrderService } from '../services/order.service';

const router = Router();
const orderService = new OrderService();

const getOrderSchema = z.object({
  params: z.object({ id: z.string().uuid() }),
});

router.get('/:id', validate(getOrderSchema), async (req, res, next) => {
  try {
    const order = await orderService.findById(req.params.id);
    if (!order) return res.status(404).json({ error: 'Order not found' });
    res.json({ data: order });
  } catch (error) {
    next(error);
  }
});

export default router;
```

### Prisma Repository with Optimized Query

```typescript
import { prisma } from '../utils/prisma';

export class OrderRepository {
  async findByCustomerWithItems(customerId: string) {
    return prisma.order.findMany({
      where: { customerId },
      include: { items: { include: { product: true } } },
      orderBy: { createdAt: 'desc' },
    });
  }

  async findSummariesByStatus(status: OrderStatus, cursor?: string, take = 20) {
    return prisma.order.findMany({
      where: { status },
      select: { id: true, status: true, total: true, createdAt: true },
      take,
      ...(cursor ? { skip: 1, cursor: { id: cursor } } : {}),
      orderBy: { createdAt: 'desc' },
    });
  }
}
```

### Auth Middleware with JWT

```typescript
import jwt from 'jsonwebtoken';
import { env } from '../config/env';
import { UnauthorizedError } from '../errors/app-error';

export const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) throw new UnauthorizedError('Missing authentication token');

  try {
    const payload = jwt.verify(token, env.JWT_SECRET);
    req.user = payload;
    next();
  } catch {
    next(new UnauthorizedError('Invalid or expired token'));
  }
};
```

## Knowledge Reference

TypeScript 5.x, Node.js 22 LTS, Express.js 5, Next.js 15, Prisma 6, Zod 3, Pino, Auth.js, Vitest, Supertest, Playwright, Docker, pnpm
