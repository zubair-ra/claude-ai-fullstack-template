# API Patterns — Express.js

## Router Organization

```typescript
// routes/index.ts — aggregator
import { Router } from 'express';
import userRoutes from './user.routes';
import orderRoutes from './order.routes';
import authRoutes from './auth.routes';

const router = Router();
router.use('/auth', authRoutes);
router.use('/users', userRoutes);
router.use('/orders', orderRoutes);
export default router;

// app.ts — versioned
app.use('/api/v1', routes);
```

## Controller Pattern

```typescript
export class OrderController {
  private service = new OrderService();

  getAll = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const { cursor, take } = req.query;
      const result = await this.service.findAll({ cursor: cursor as string, take: Number(take) || 20 });
      res.json(result);
    } catch (err) { next(err); }
  };

  create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const order = await this.service.create(req.body, req.user!.sub);
      res.status(201).json({ data: order });
    } catch (err) { next(err); }
  };
}
```

## Service Pattern

```typescript
export class OrderService {
  private repo = new OrderRepository();

  async create(input: CreateOrderInput, userId: string) {
    return prisma.$transaction(async (tx) => {
      const order = await this.repo.create(tx, { ...input, userId });
      await this.repo.createItems(tx, order.id, input.items);
      return this.toResponse(order);
    });
  }
}
```

## Middleware Chain

```typescript
// Order matters!
app.use(helmet());                    // 1. Security headers
app.use(cors({ origin: '...' }));     // 2. CORS
app.use(express.json({ limit: '10kb' })); // 3. Body parsing
app.use(pinoHttp({ logger }));        // 4. Request logging
app.use('/api/v1', routes);           // 5. Routes (with auth + validate per-route)
app.use(errorMiddleware);             // 6. Error handler (MUST be last)
```

## Zod Validation Middleware

```typescript
import { AnyZodObject, ZodError } from 'zod';

export const validate = (schema: AnyZodObject) =>
  (req: Request, _res: Response, next: NextFunction) => {
    try {
      schema.parse({ body: req.body, query: req.query, params: req.params });
      next();
    } catch (err) { next(err); }
  };
```

## Error Middleware

```typescript
export const errorMiddleware = (err: Error, _req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof AppError) return res.status(err.statusCode).json({ error: { code: err.constructor.name, message: err.message } });
  if (err instanceof ZodError) return res.status(400).json({ error: { code: 'VALIDATION_ERROR', details: err.errors } });
  if (err instanceof Prisma.PrismaClientKnownRequestError && err.code === 'P2002')
    return res.status(409).json({ error: { code: 'CONFLICT', message: 'Already exists' } });

  logger.error({ err }, 'Unexpected error');
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Unexpected error' } });
};
```

## Cursor Pagination

```typescript
async function paginate<T>(model: any, cursor?: string, take = 20) {
  const items = await model.findMany({
    take,
    ...(cursor ? { skip: 1, cursor: { id: cursor } } : {}),
    orderBy: { createdAt: 'desc' },
  });
  return {
    data: items,
    meta: { nextCursor: items.length === take ? items[items.length - 1].id : null },
  };
}
```

## Health Check

```typescript
app.get('/health', async (_req, res) => {
  try { await prisma.$queryRaw`SELECT 1`; res.json({ status: 'ok' }); }
  catch { res.status(503).json({ status: 'error' }); }
});
```

## OpenAPI (swagger-jsdoc)

```typescript
import swaggerJsdoc from 'swagger-jsdoc';
import swaggerUi from 'swagger-ui-express';

const spec = swaggerJsdoc({
  definition: { openapi: '3.0.0', info: { title: 'API', version: '1.0.0' } },
  apis: ['./src/routes/*.ts'],
});

app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec));
```
