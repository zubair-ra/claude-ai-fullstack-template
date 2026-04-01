# Security — Auth.js, JWT, CORS, CSRF

## Auth.js (NextAuth v5) Setup

```typescript
// auth.ts
import NextAuth from 'next-auth';
import Credentials from 'next-auth/providers/credentials';
import Google from 'next-auth/providers/google';
import { prisma } from '@/utils/prisma';
import bcrypt from 'bcrypt';

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    Google({ clientId: process.env.GOOGLE_ID!, clientSecret: process.env.GOOGLE_SECRET! }),
    Credentials({
      async authorize(credentials) {
        const user = await prisma.user.findUnique({ where: { email: credentials.email as string } });
        if (!user) return null;
        const valid = await bcrypt.compare(credentials.password as string, user.password);
        return valid ? { id: user.id, email: user.email, role: user.role } : null;
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) { token.role = user.role; }
      return token;
    },
    session({ session, token }) {
      session.user.role = token.role as string;
      return session;
    },
  },
});
```

## Express Auth Middleware (JWT)

```typescript
import jwt from 'jsonwebtoken';
import { env } from '../config/env';
import { UnauthorizedError } from '../errors/app-error';

export const authMiddleware = (req: Request, _res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return next(new UnauthorizedError('Missing token'));
  try {
    req.user = jwt.verify(token, env.JWT_SECRET) as { sub: string; email: string; role: string };
    next();
  } catch {
    next(new UnauthorizedError('Invalid or expired token'));
  }
};
```

## RBAC Middleware

```typescript
export const requireRole = (...roles: string[]) =>
  (req: Request, _res: Response, next: NextFunction) => {
    if (!req.user) return next(new UnauthorizedError());
    if (!roles.includes(req.user.role)) return next(new ForbiddenError());
    next();
  };

// Usage
router.delete('/users/:id', authMiddleware, requireRole('admin'), controller.delete);
```

## Protecting Next.js Pages

```typescript
// middleware.ts
import { auth } from './auth';

export default auth((req) => {
  if (!req.auth && req.nextUrl.pathname.startsWith('/dashboard')) {
    return Response.redirect(new URL('/login', req.nextUrl));
  }
});

export const config = { matcher: ['/dashboard/:path*'] };
```

## Server-Side Session Check

```tsx
import { auth } from '@/auth';
import { redirect } from 'next/navigation';

export default async function DashboardPage() {
  const session = await auth();
  if (!session) redirect('/login');
  return <h1>Welcome, {session.user.name}</h1>;
}
```

## CORS Configuration

```typescript
import cors from 'cors';

app.use(cors({
  origin: ['https://myapp.com', 'http://localhost:3000'],  // Never use '*' with credentials
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));
```

## Rate Limiting

```typescript
import rateLimit from 'express-rate-limit';

const globalLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 100 });
const authLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 5, message: 'Too many attempts' });

app.use(globalLimiter);
router.post('/auth/login', authLimiter, authController.login);
```

## Helmet (HTTP Security Headers)

```typescript
import helmet from 'helmet';
app.use(helmet());
// Sets: X-Content-Type-Options, X-Frame-Options, Strict-Transport-Security, CSP, etc.
```

## Password Hashing

```typescript
import bcrypt from 'bcrypt';
const SALT_ROUNDS = 12;

async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, SALT_ROUNDS);
}

async function verifyPassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash);
}
```

## Environment Variable Security

```typescript
// ✅ Server-only (not exposed to browser)
JWT_SECRET=super-secret-key
DATABASE_URL=postgresql://...

// ⚠️ NEXT_PUBLIC_ is exposed to the browser — never put secrets here
NEXT_PUBLIC_API_URL=https://api.myapp.com  // OK — public URL
// NEXT_PUBLIC_SECRET_KEY=abc123  // ❌ NEVER — exposed in client bundle
```
