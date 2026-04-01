# Authentication & Security

## JWT Authentication Middleware

```typescript
import jwt from 'jsonwebtoken';
import { env } from '../config/env';
import { UnauthorizedError } from '../errors/app-error';

export const authMiddleware = (req: Request, _res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return next(new UnauthorizedError('Missing token'));
  try {
    req.user = jwt.verify(token, env.JWT_SECRET) as { sub: string; role: string };
    next();
  } catch { next(new UnauthorizedError('Invalid token')); }
};
```

## JWT Token Generation

```typescript
import jwt from 'jsonwebtoken';

function generateTokens(user: { id: string; email: string; role: string }) {
  const accessToken = jwt.sign(
    { sub: user.id, email: user.email, role: user.role },
    env.JWT_SECRET,
    { expiresIn: '15m' }
  );
  const refreshToken = jwt.sign({ sub: user.id }, env.JWT_REFRESH_SECRET, { expiresIn: '7d' });
  return { accessToken, refreshToken };
}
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
router.get('/reports', authMiddleware, requireRole('admin', 'manager'), controller.reports);
```

## Auth.js (NextAuth v5)

```typescript
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';
import Credentials from 'next-auth/providers/credentials';

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Google({ clientId: process.env.GOOGLE_ID!, clientSecret: process.env.GOOGLE_SECRET! }),
    Credentials({
      async authorize(credentials) {
        const user = await prisma.user.findUnique({ where: { email: credentials.email as string } });
        if (!user || !await bcrypt.compare(credentials.password as string, user.password)) return null;
        return { id: user.id, email: user.email, role: user.role };
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) { if (user) token.role = user.role; return token; },
    session({ session, token }) { session.user.role = token.role as string; return session; },
  },
});
```

## CORS

```typescript
app.use(cors({
  origin: ['https://myapp.com', 'http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
}));
```

## Rate Limiting

```typescript
import rateLimit from 'express-rate-limit';

app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
router.post('/auth/login', rateLimit({ windowMs: 15 * 60 * 1000, max: 5 }), login);
```

## Helmet

```typescript
import helmet from 'helmet';
app.use(helmet());
```

## Password Hashing

```typescript
import bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 12);
const isValid = await bcrypt.compare(password, hash);
```

## Input Validation

```typescript
// Always validate at API boundary with Zod
export const validate = (schema: AnyZodObject) =>
  (req: Request, _res: Response, next: NextFunction) => {
    try { schema.parse({ body: req.body, query: req.query, params: req.params }); next(); }
    catch (err) { next(err); }
  };
```
