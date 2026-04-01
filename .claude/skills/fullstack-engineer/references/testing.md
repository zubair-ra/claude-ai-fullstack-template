# Testing — Vitest, Supertest, Playwright, Testing Library

## Vitest Configuration (Backend)

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [tsconfigPaths()],
  test: {
    globals: true,
    environment: 'node',
    coverage: { provider: 'v8', reporter: ['text', 'html'], thresholds: { lines: 85 } },
    include: ['src/**/*.test.ts'],
  },
});
```

## Unit Testing Services

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { UserService } from '../services/user.service';
import { UserRepository } from '../repositories/user.repository';

vi.mock('../repositories/user.repository');

describe('UserService', () => {
  let service: UserService;
  const mockRepo = vi.mocked(new UserRepository());

  beforeEach(() => {
    service = new UserService();
    vi.clearAllMocks();
  });

  it('returns user when found', async () => {
    mockRepo.findById.mockResolvedValue({ id: '1', name: 'John', email: 'john@test.com' });
    const result = await service.findById('1');
    expect(result.name).toBe('John');
  });

  it('throws NotFoundError when user missing', async () => {
    mockRepo.findById.mockResolvedValue(null);
    await expect(service.findById('999')).rejects.toThrow('User not found');
  });
});
```

## API Testing with Supertest

```typescript
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import request from 'supertest';
import app from '../app';

describe('POST /api/v1/users', () => {
  it('creates user with valid data', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ name: 'Jane', email: 'jane@test.com' })
      .expect(201);

    expect(res.body.data).toMatchObject({ name: 'Jane', email: 'jane@test.com' });
  });

  it('returns 400 for invalid email', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ name: 'Jane', email: 'not-an-email' })
      .expect(400);

    expect(res.body.error.code).toBe('VALIDATION_ERROR');
  });

  it('returns 409 for duplicate email', async () => {
    await request(app).post('/api/v1/users').send({ name: 'A', email: 'dup@test.com' });
    await request(app).post('/api/v1/users').send({ name: 'B', email: 'dup@test.com' }).expect(409);
  });
});

describe('GET /api/v1/users (authenticated)', () => {
  it('returns 401 without token', async () => {
    await request(app).get('/api/v1/users/me').expect(401);
  });

  it('returns user with valid token', async () => {
    const token = generateTestToken({ sub: '1', role: 'user' });
    const res = await request(app)
      .get('/api/v1/users/me')
      .set('Authorization', `Bearer ${token}`)
      .expect(200);

    expect(res.body.data.id).toBe('1');
  });
});
```

## Testing Library (React Components)

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ProductForm } from '../components/product-form';

describe('ProductForm', () => {
  it('shows validation errors for empty form', async () => {
    const onSubmit = vi.fn();
    render(<ProductForm onSubmit={onSubmit} />);

    await userEvent.click(screen.getByRole('button', { name: /submit/i }));

    expect(screen.getByText('Name required')).toBeInTheDocument();
    expect(onSubmit).not.toHaveBeenCalled();
  });

  it('submits valid data', async () => {
    const onSubmit = vi.fn();
    render(<ProductForm onSubmit={onSubmit} />);

    await userEvent.type(screen.getByLabelText('Name'), 'Widget');
    await userEvent.type(screen.getByLabelText('Price'), '10');
    await userEvent.click(screen.getByRole('button', { name: /submit/i }));

    expect(onSubmit).toHaveBeenCalledWith({ name: 'Widget', price: 10 });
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
  use: { headless: true, screenshot: 'only-on-failure' },
  webServer: { command: 'pnpm dev', port: 3000, reuseExistingServer: true },
});
```

```typescript
// e2e/products.spec.ts
import { test, expect } from '@playwright/test';

test('can create a product', async ({ page }) => {
  await page.goto('/products/new');
  await page.fill('[name="name"]', 'Test Product');
  await page.fill('[name="price"]', '25');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/products');
  await expect(page.getByText('Test Product')).toBeVisible();
});
```

## Page Object Model

```typescript
// e2e/pages/login.page.ts
import { Page } from '@playwright/test';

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

## Test Fixtures / Factories

```typescript
// tests/factories.ts
export function createTestUser(overrides: Partial<User> = {}): User {
  return {
    id: 'test-user-1',
    name: 'Test User',
    email: 'test@example.com',
    role: 'user',
    createdAt: new Date(),
    ...overrides,
  };
}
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
      - run: pnpm lint
      - run: pnpm tsc --noEmit
      - run: pnpm test --coverage
        env: { DATABASE_URL: 'postgresql://test:test@localhost:5432/test' }
      - run: pnpm build
```
