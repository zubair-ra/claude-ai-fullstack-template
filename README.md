# Claude Code Template for Node.js + Next.js Applications

This template provides a structured starting point for fullstack TypeScript applications (Node.js/Express backend + Next.js frontend), optimized for Claude AI's code generation capabilities. It includes agents, skills, and best practices to streamline development.

Clone this repository and use it to generate the app you want with Claude Code.

## Stack

- **Backend:** Node.js 22 LTS, Express.js 5, TypeScript (strict)
- **Frontend:** Next.js 15 (App Router), React, Redux Toolkit / RTK Query
- **Database:** Prisma ORM, PostgreSQL
- **Auth:** Auth.js (NextAuth.js)
- **Validation:** Zod
- **Testing:** Vitest, Supertest, Playwright
- **Logging:** Pino (structured JSON)
- **Package Manager:** pnpm

## Architecture

```
routes → controllers → services → repositories → middleware
```

## Structure

```
.
├── .claude
│   ├── agents
│   │   ├── code-reviewer.md
│   │   ├── devops-engineer.md
│   │   ├── docker-expert.md
│   │   ├── fullstack-engineer.md
│   │   ├── kubernetes-specialist.md
│   │   ├── nodejs-architect.md
│   │   ├── security-engineer.md
│   │   └── test-automator.md
│   ├── settings.local.json
│   └── skills
│       ├── README.md
│       ├── api-contract-review
│       │   └── SKILL.md
│       ├── clean-code
│       │   └── SKILL.md
│       ├── design-patterns
│       │   └── SKILL.md
│       ├── fullstack-engineer
│       │   ├── SKILL.md
│       │   └── references
│       │       ├── backend.md
│       │       ├── data.md
│       │       ├── frontend.md
│       │       ├── security.md
│       │       └── testing.md
│       ├── logging-patterns
│       │   └── SKILL.md
│       ├── nodejs-architect
│       │   ├── SKILL.md
│       │   └── references
│       │       ├── api-patterns.md
│       │       ├── auth-security.md
│       │       ├── database-patterns.md
│       │       ├── project-setup.md
│       │       └── testing-patterns.md
│       ├── nodejs-patterns
│       │   └── SKILL.md
│       ├── prisma-patterns
│       │   └── SKILL.md
│       └── typescript-code-review
│           └── SKILL.md
├── CLAUDE.md
└── README.md
```
