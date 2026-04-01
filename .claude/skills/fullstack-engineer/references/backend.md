# Backend — Express.js API Layer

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
app.use(cors({ origin: env.CORS_ORIGIN, credentials: true }));
app.use(express.json({ limit: '10kb' }));
app.use(pinoHttp({ logger }));
app.get('/health', (_req, res) => res.json({ status: 'ok', uptime: process.uptime() }));
app.use('/api/v1', routes);
app.use(errorMiddleware);
export default app;
```

## Middleware Chain Order

Order matters — each middleware wraps the next:

```
Request → helmet → cors → json parser → pino logger → auth → validate → controller → error handler → Response
```

## Controller Pattern (Thin)

```typescript
export class UserController {
  private service = new UserService();

  getAll = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const { page, limit } = req.query;
      const result = await this.service.findAll({ page: Number(page), limit: Number(limit) });
      res.json(result);
    } catch (err) { next(err); }
  };

  create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.service.create(req.body);
      res.status(201).json({ data: user });
    } catch (err) { next(err); }
  };
}
```

## Service Pattern (Business Logic)

```typescript
export class UserService {
  private repo = new UserRepository();

  async findAll(opts: { page?: number; limit?: number } = {}) {
    const { page = 1, limit = 20 } = opts;
    const [data, total] = await Promise.all([
      this.repo.findPaginated(page, limit),
      this.repo.count(),
    ]);
    return { data: data.map(this.toResponse), meta: { total, page, limit } };
  }

  async create(input: CreateUserInput) {
    const existing = await this.repo.findByEmail(input.email);
    if (existing) throw new ConflictError('Email already in use');
    const user = await this.repo.create(input);
    return this.toResponse(user);
  }

  private toResponse(user: User): UserResponse {
    return { id: user.id, name: user.name, email: user.email, createdAt: user.createdAt };
  }
}
```

## Repository Pattern (Data Access)

```typescript
export class UserRepository {
  async findPaginated(page: number, limit: number) {
    return prisma.user.findMany({
      skip: (page - 1) * limit,
      take: limit,
      orderBy: { createdAt: 'desc' },
    });
  }
  async count() { return prisma.user.count(); }
  async findByEmail(email: string) { return prisma.user.findUnique({ where: { email } }); }
  async create(data: CreateUserInput) { return prisma.user.create({ data }); }
}
```

## Extending Express Request

```typescript
// types/express.d.ts
declare namespace Express {
  interface Request {
    user?: { sub: string; email: string; role: string };
  }
}
```

## Graceful Shutdown

```typescript
const server = app.listen(env.PORT, () => logger.info({ port: env.PORT }, 'Started'));

async function shutdown() {
  logger.info('Shutting down gracefully...');
  server.close(() => {
    prisma.$disconnect().then(() => process.exit(0));
  });
  setTimeout(() => process.exit(1), 10000); // Force exit after 10s
}

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

## Background Jobs (BullMQ)

```typescript
import { Queue, Worker } from 'bullmq';
import { redis } from './utils/redis';

export const emailQueue = new Queue('emails', { connection: redis });

new Worker('emails', async (job) => {
  await sendEmail(job.data.to, job.data.subject, job.data.body);
}, { connection: redis });

// Enqueue from service
await emailQueue.add('welcome', { to: user.email, subject: 'Welcome!', body: '...' });
```

## Health Check

```typescript
app.get('/health', async (_req, res) => {
  try {
    await prisma.$queryRaw`SELECT 1`;
    res.json({ status: 'ok', db: 'connected', uptime: process.uptime() });
  } catch {
    res.status(503).json({ status: 'error', db: 'disconnected' });
  }
});
```
