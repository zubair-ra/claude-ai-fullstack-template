# Project Setup — Node.js + TypeScript

## Project Structure

```
project-root/
├── src/
│   ├── routes/
│   │   ├── index.ts
│   │   ├── user.routes.ts
│   │   └── auth.routes.ts
│   ├── controllers/
│   │   ├── user.controller.ts
│   │   └── auth.controller.ts
│   ├── services/
│   │   ├── user.service.ts
│   │   └── auth.service.ts
│   ├── repos/
│   │   ├── user.repo.ts
│   │   └── base.repo.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── validate.middleware.ts
│   │   ├── error.middleware.ts
│   │   └── logger.middleware.ts
│   ├── schemas/
│   │   ├── user.schema.ts
│   │   ├── auth.schema.ts
│   │   └── common.schema.ts
│   ├── types/
│   │   ├── express.d.ts
│   │   └── index.ts
│   ├── config/
│   │   ├── env.ts
│   │   ├── database.ts
│   │   └── redis.ts
│   ├── utils/
│   │   ├── hash.ts
│   │   ├── token.ts
│   │   └── logger.ts
│   ├── errors/
│   │   ├── AppError.ts
│   │   └── index.ts
│   ├── app.ts
│   └── server.ts
├── prisma/
│   ├── schema.prisma
│   ├── seed.ts
│   └── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── setup.ts
├── .husky/
│   └── pre-commit
├── docker-compose.yml
├── .env.example
├── tsconfig.json
├── eslint.config.mjs
├── .prettierrc
├── vitest.config.ts
└── package.json
```

test
