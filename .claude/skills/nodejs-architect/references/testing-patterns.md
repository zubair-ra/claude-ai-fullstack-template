# Testing Patterns — Vitest, Supertest, Playwright

## Vitest Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    globals: true,
    environment: 'node',
    include: ['src/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      thresholds: { lines: 85, branches: 80, functions: 85 },
    },
    setupFiles: ['./src/tests/setup.ts'],
  },
});
```

## Unit Testing Services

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

  it('creates user successfully', async () => {
    const result = await service.create({ name: 'John', email: 'john@test.com' });
    expect(result).toMatchObject({ name: 'John', email: 'john@test.com' });
  });

  it('throws ConflictError for duplicate email', async () => {
    // First create succeeds, second throws
    await service.create({ name: 'A', email: 'dup@test.com' });
    await expect(service.create({ name: 'B', email: 'dup@test.com' }))
      .rejects.toThrow('Email already exists');
  });

  it('throws NotFoundError for missing user', async () => {
    await expect(service.findById('nonexistent')).rejects.toThrow('User not found');
  });
});
```

## API Testing with Supertest

```typescript
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import app from '../app';

describe('Users API', () => {
  describe('POST /api/v1/users', () => {
    it('creates user with valid data', async () => {
      const res = await request(app)
        .post('/api/v1/users')
        .send({ name: 'Jane', email: 'jane@test.com' })
        .expect(201);
      expect(res.body.data.name).toBe('Jane');
    });

    it('returns 400 for invalid data', async () => {
      await request(app)
        .post('/api/v1/users')
        .send({ name: '', email: 'invalid' })
        .expect(400);
    });
  });

  describe('GET /api/v1/users (auth required)', () => {
    it('returns 401 without token', async () => {
      await request(app).get('/api/v1/users/me').expect(401);
    });

    it('returns user with valid token', async () => {
      const token = jwt.sign({ sub: '1', role: 'user' }, env.JWT_SECRET);
      await request(app)
        .get('/api/v1/users/me')
        .set('Authorization', `Bearer ${token}`)
        .expect(200);
    });
  });
});
```

## Testing Middleware

```typescript
import { describe, it, expect, vi } from 'vitest';
import { authMiddleware } from '../middleware/auth.middleware';

describe('authMiddleware', () => {
  const mockNext = vi.fn();
  const mockRes = {} as Response;

  it('calls next with UnauthorizedError when no token', () => {
    const mockReq = { headers: {} } as Request;
    authMiddleware(mockReq, mockRes, mockNext);
    expect(mockNext).toHaveBeenCalledWith(expect.objectContaining({ statusCode: 401 }));
  });
});
```

## Playwright E2E

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  baseURL: 'http://localhost:3000',
  use: { headless: true },
  webServer: { command: 'pnpm dev', port: 3000, reuseExistingServer: true },
});
```

```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) => {
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/dashboard');
});
```

## Page Object Model

```typescript
export class LoginPage {
  constructor(private page: Page) {}
  async goto() { await this.page.goto('/login'); }
  async login(email: string, password: string) {
    await this.page.fill('[name="email"]', email);
    await this.page.fill('[name="password"]', password);
    await this.page.click('button[type="submit"]');
  }
}
```

## Test Factories

```typescript
export const createTestUser = (overrides: Partial<User> = {}): User => ({
  id: 'test-1', name: 'Test', email: 'test@test.com', role: 'user',
  createdAt: new Date(), ...overrides,
});
```

## GitHub Actions CI

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_DB: test, POSTGRES_USER: test, POSTGRES_PASSWORD: test }
        ports: ['5432:5432']
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm prisma migrate deploy
        env: { DATABASE_URL: 'postgresql://test:test@localhost:5432/test' }
      - run: pnpm lint && pnpm tsc --noEmit
      - run: pnpm test --coverage
        env: { DATABASE_URL: 'postgresql://test:test@localhost:5432/test' }
      - run: pnpm build
```
