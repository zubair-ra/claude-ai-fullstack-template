---
name: nodejs-patterns
description: Node.js backend best practices and patterns with Express.js. Use when creating routes, controllers, services, middleware, or when user asks about Node.js architecture, REST APIs, error handling, or Prisma integration.
---

# Node.js Patterns Skill

Best practices and patterns for Node.js backend applications with Express.js and TypeScript.

## When to Use
- User says "create route" / "add service" / "Node.js help"
- Reviewing Node.js backend code
- Setting up new Express.js project structure

## Project Structure

```
src/
├── index.ts                    # Entry point (starts server)
├── app.ts                      # Express app setup, middleware registration
├── config/
│   └── env.ts                  # Zod-validated environment variables
├── routes/
│   ├── index.ts                # Route aggregator
│   └── user.routes.ts          # User routes
├── controllers/
│   └── user.controller.ts      # Request/response handling
├── services/
│   └── user.service.ts         # Business logic
├── repositories/
│   └── user.repository.ts      # Data access (Prisma)
├── middleware/
│   ├── auth.middleware.ts       # JWT authentication
│   ├── validate.middleware.ts   # Zod validation
│   ├── error.middleware.ts      # Global error handler
│   └── logger.middleware.ts     # Request logging (Pino)
├── schemas/
│   └── user.schema.ts          # Zod validation schemas
├── types/
│   └── index.ts                # Shared TypeScript types
├── errors/
│   └── app-error.ts            # Custom error classes
└── utils/
    ├── logger.ts               # Pino logger setup
    └── prisma.ts               # Prisma client singleton
```

---

## App Setup

```typescript
// app.ts
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import { pinoHttp } from 'pino-http';
import routes from './routes';
import { errorMiddleware } from './middleware/error.middleware';
import { logger } from './utils/logger';
import { env } from './config/env';

const app = express();

app.use(helmet());
app.use(cors({ origin: env.CORS_ORIGIN }));
app.use(express.json({ limit: '10kb' }));
app.use(pinoHttp({ logger }));

app.get('/health', (_req, res) => res.json({ status: 'ok' }));
app.use('/api/v1', routes);
app.use(errorMiddleware);

export default app;
```

```typescript
// index.ts
import app from './app';
import { env } from './config/env';
import { logger } from './utils/logger';
import { prisma } from './utils/prisma';

const server = app.listen(env.PORT, () => {
  logger.info({ port: env.PORT }, 'Server started');
});

// Graceful shutdown
const shutdown = async () => {
  logger.info('Shutting down...');
  server.close();
  await prisma.$disconnect();
  process.exit(0);
};

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

---

## Route Patterns

### Route File

```typescript
// routes/user.routes.ts
import { Router } from 'express';
import { UserController } from '../controllers/user.controller';
import { authMiddleware } from '../middleware/auth.middleware';
import { validate } from '../middleware/validate.middleware';
import { createUserSchema, updateUserSchema } from '../schemas/user.schema';

const router = Router();
const controller = new UserController();

router.get('/', controller.getAll);
router.get('/:id', controller.getById);
router.post('/', validate(createUserSchema), controller.create);
router.put('/:id', authMiddleware, validate(updateUserSchema), controller.update);
router.delete('/:id', authMiddleware, controller.delete);

export default router;
```

### Route Aggregator

```typescript
// routes/index.ts
import { Router } from 'express';
import userRoutes from './user.routes';
import orderRoutes from './order.routes';

const router = Router();
router.use('/users', userRoutes);
router.use('/orders', orderRoutes);

export default router;
```

### Route Best Practices

| Practice | Example |
|----------|---------|
| Versioned API | `/api/v1/users` |
| Plural nouns | `/users` not `/user` |
| HTTP methods | GET=read, POST=create, PUT=update, DELETE=delete |
| Status codes | 200=OK, 201=Created, 204=NoContent, 404=NotFound |
| Validation | `validate(schema)` middleware on mutating routes |

### ❌ Anti-patterns

```typescript
// ❌ Business logic in route handler
router.post('/users', async (req, res) => {
  const existing = await prisma.user.findUnique({ where: { email: req.body.email } });
  if (existing) return res.status(409).json({ error: 'Email taken' });
  const user = await prisma.user.create({ data: req.body });
  res.json(user);  // Exposes Prisma model directly
});

// ❌ No validation
router.post('/users', async (req, res) => {
  const user = await prisma.user.create({ data: req.body });  // Trust user input!
  res.json(user);
});
```

---

## Controller Patterns

### Controller Template

```typescript
// controllers/user.controller.ts
import type { Request, Response, NextFunction } from 'express';
import { UserService } from '../services/user.service';

export class UserController {
  private service = new UserService();

  getAll = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const users = await this.service.findAll();
      res.json({ data: users });
    } catch (error) {
      next(error);
    }
  };

  getById = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.service.findById(req.params.id);
      res.json({ data: user });
    } catch (error) {
      next(error);
    }
  };

  create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.service.create(req.body);
      res.status(201).json({ data: user });
    } catch (error) {
      next(error);
    }
  };

  update = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.service.update(req.params.id, req.body);
      res.json({ data: user });
    } catch (error) {
      next(error);
    }
  };

  delete = async (req: Request, res: Response, next: NextFunction) => {
    try {
      await this.service.delete(req.params.id);
      res.status(204).send();
    } catch (error) {
      next(error);
    }
  };
}
```

### Controller Best Practices

- Controllers are **thin** — delegate all logic to services
- Always call `next(error)` in catch blocks
- Use arrow functions for methods (preserves `this` binding)
- Return proper status codes (201 for create, 204 for delete)
- Never access Prisma directly from controllers

---

## Service Patterns

### Service Template

```typescript
// services/user.service.ts
import { UserRepository } from '../repositories/user.repository';
import { NotFoundError, ConflictError } from '../errors/app-error';
import type { CreateUserInput, UpdateUserInput, UserResponse } from '../schemas/user.schema';

export class UserService {
  private repo = new UserRepository();

  async findAll(): Promise<UserResponse[]> {
    const users = await this.repo.findAll();
    return users.map(this.toResponse);
  }

  async findById(id: string): Promise<UserResponse> {
    const user = await this.repo.findById(id);
    if (!user) throw new NotFoundError('User');
    return this.toResponse(user);
  }

  async create(data: CreateUserInput): Promise<UserResponse> {
    const existing = await this.repo.findByEmail(data.email);
    if (existing) throw new ConflictError('Email already exists');
    const user = await this.repo.create(data);
    return this.toResponse(user);
  }

  async update(id: string, data: UpdateUserInput): Promise<UserResponse> {
    await this.findById(id);  // Throws NotFoundError if missing
    const user = await this.repo.update(id, data);
    return this.toResponse(user);
  }

  async delete(id: string): Promise<void> {
    await this.findById(id);
    await this.repo.delete(id);
  }

  private toResponse(user: { id: string; name: string; email: string; createdAt: Date }): UserResponse {
    return { id: user.id, name: user.name, email: user.email, createdAt: user.createdAt };
  }
}
```

### Service Best Practices

- Services contain **all business logic**
- Throw domain-specific errors (`NotFoundError`, `ConflictError`)
- Map Prisma models to response types (don't leak internals)
- Use repositories for data access, not Prisma directly
- Keep services testable with injectable dependencies

---

## Repository Patterns

```typescript
// repositories/user.repository.ts
import { prisma } from '../utils/prisma';
import type { CreateUserInput, UpdateUserInput } from '../schemas/user.schema';

export class UserRepository {
  async findAll() {
    return prisma.user.findMany({
      orderBy: { createdAt: 'desc' },
    });
  }

  async findById(id: string) {
    return prisma.user.findUnique({ where: { id } });
  }

  async findByEmail(email: string) {
    return prisma.user.findUnique({ where: { email } });
  }

  async create(data: CreateUserInput) {
    return prisma.user.create({ data });
  }

  async update(id: string, data: UpdateUserInput) {
    return prisma.user.update({ where: { id }, data });
  }

  async delete(id: string) {
    return prisma.user.delete({ where: { id } });
  }
}
```

### Repository Best Practices

- Repositories abstract **data access only** — no business logic
- Use `findUnique` for lookups by unique fields
- Use `select` to limit returned fields when performance matters
- Return Prisma types — mapping happens in the service layer

---

## Middleware Patterns

### Auth Middleware

```typescript
// middleware/auth.middleware.ts
import type { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { env } from '../config/env';
import { UnauthorizedError } from '../errors/app-error';

export const authMiddleware = (req: Request, _res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return next(new UnauthorizedError('Missing authentication token'));

  try {
    const payload = jwt.verify(token, env.JWT_SECRET);
    (req as any).user = payload;
    next();
  } catch {
    next(new UnauthorizedError('Invalid or expired token'));
  }
};
```

### Zod Validation Middleware

```typescript
// middleware/validate.middleware.ts
import type { Request, Response, NextFunction } from 'express';
import { AnyZodObject, ZodError } from 'zod';

export const validate = (schema: AnyZodObject) =>
  (req: Request, _res: Response, next: NextFunction) => {
    try {
      schema.parse({
        body: req.body,
        query: req.query,
        params: req.params,
      });
      next();
    } catch (error) {
      next(error);
    }
  };
```

### Error Handling Middleware

```typescript
// middleware/error.middleware.ts
import type { Request, Response, NextFunction } from 'express';
import { ZodError } from 'zod';
import { Prisma } from '@prisma/client';
import { AppError } from '../errors/app-error';
import { logger } from '../utils/logger';

export const errorMiddleware = (
  err: Error, _req: Request, res: Response, _next: NextFunction
) => {
  // Custom application errors
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: { code: err.constructor.name, message: err.message },
    });
  }

  // Zod validation errors
  if (err instanceof ZodError) {
    return res.status(400).json({
      error: {
        code: 'VALIDATION_ERROR',
        details: err.errors.map(e => ({
          path: e.path.join('.'),
          message: e.message,
        })),
      },
    });
  }

  // Prisma known errors
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2002') {
      return res.status(409).json({
        error: { code: 'CONFLICT', message: 'Resource already exists' },
      });
    }
    if (err.code === 'P2025') {
      return res.status(404).json({
        error: { code: 'NOT_FOUND', message: 'Resource not found' },
      });
    }
  }

  // Unexpected errors
  logger.error({ err }, 'Unexpected error');
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'An unexpected error occurred' },
  });
};
```

---

## Zod Schema Patterns

```typescript
// schemas/user.schema.ts
import { z } from 'zod';

export const createUserSchema = z.object({
  body: z.object({
    name: z.string().min(2).max(100),
    email: z.string().email(),
    age: z.number().int().min(18).optional(),
  }),
});

export const updateUserSchema = z.object({
  params: z.object({ id: z.string().cuid() }),
  body: z.object({
    name: z.string().min(2).max(100).optional(),
    email: z.string().email().optional(),
  }),
});

export type CreateUserInput = z.infer<typeof createUserSchema>['body'];
export type UpdateUserInput = z.infer<typeof updateUserSchema>['body'];

export interface UserResponse {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}
```

---

## Custom Error Classes

```typescript
// errors/app-error.ts
export class AppError extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public isOperational = true,
  ) {
    super(message);
    Object.setPrototypeOf(this, new.target.prototype);
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, `${resource} not found`);
  }
}

export class ConflictError extends AppError {
  constructor(message: string) {
    super(409, message);
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(401, message);
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(403, message);
  }
}

export class BadRequestError extends AppError {
  constructor(message: string) {
    super(400, message);
  }
}
```

---

## Configuration Pattern

```typescript
// config/env.ts
import { z } from 'zod';
import 'dotenv/config';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3001),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGIN: z.string().default('http://localhost:3000'),
});

export const env = envSchema.parse(process.env);
```

---

## Prisma Client Singleton

```typescript
// utils/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'warn', 'error'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma;
}
```

---

## Testing Patterns

### Route Test (Supertest)

```typescript
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from '../app';

describe('GET /api/v1/users', () => {
  it('returns a list of users', async () => {
    const res = await request(app).get('/api/v1/users').expect(200);
    expect(res.body.data).toBeInstanceOf(Array);
  });
});

describe('POST /api/v1/users', () => {
  it('creates a user with valid data', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ name: 'John', email: 'john@example.com' })
      .expect(201);

    expect(res.body.data.name).toBe('John');
  });

  it('returns 400 for invalid data', async () => {
    await request(app)
      .post('/api/v1/users')
      .send({ name: '' })
      .expect(400);
  });
});
```

### Service Test (Vitest)

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from '../services/user.service';

vi.mock('../repositories/user.repository');

describe('UserService', () => {
  let service: UserService;

  beforeEach(() => {
    service = new UserService();
    vi.clearAllMocks();
  });

  it('throws NotFoundError when user does not exist', async () => {
    await expect(service.findById('nonexistent'))
      .rejects.toThrow('User not found');
  });
});
```

---

## Quick Reference Card

| Layer | Responsibility | Key Pattern |
|-------|---------------|-------------|
| Route | URL mapping, middleware chain | Express Router |
| Controller | HTTP request/response handling | Thin, delegates to service |
| Service | Business logic, validation | Throws domain errors |
| Repository | Data access (Prisma) | Abstracts ORM calls |
| Middleware | Cross-cutting concerns | Auth, validation, errors |
| Schema | Input validation | Zod schemas with `z.infer` |
| Config | Environment variables | Zod-validated `env.ts` |
| Error | Error hierarchy | `AppError` base class |

---

## Related Skills

- `prisma-patterns` — Database access patterns
- `typescript-code-review` — Code review checklist
- `api-contract-review` — REST API design review
