### 1. Plan Mode Default
- Enter plan mode for ANY not-trivial task (3+ steps or architectural decisions)
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until the mistake rate drops
- Review lessons at session start for a project

### 3. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 4. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes. Don't overengineer
- Challenge your own work before presenting it

### 5. Skills usage
- Use skills for any task that requires a capability
- Load skills from `.claude/skills/`
- Invoke skills with natural language
- Each skill is one independent capability

### 6. Subagents usage
- Use subagents liberally to keep the main context window clean
- Load subagents from `.claude/agents/`
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution on a given tech stack

## Core Principles
- **Simplicity First**: Make every change as simple as possible. Impact minimal code
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards

## Project General Instructions

- Always use the latest LTS version of Node.js and latest stable versions of dependencies.
- Always write TypeScript (strict mode) for both backend (Node.js/Express) and frontend (Next.js).
- Always use pnpm for package management.
- Always create test cases (Vitest for unit/integration, Playwright for e2e) — both positive and negative.
- Always generate the GitHub Actions CI pipeline in `.github/workflows/` to verify the code.
- Minimize the amount of code generated.
- The `package.json` name must match the parent directory name.
- Use semantic versioning. Each time you generate a new version, bump the PATCH section of the version number.
- Use `@app/` as the TypeScript path alias prefix.
- Do not use the `any` type — use `unknown` with type guards when the type is uncertain.
- Generate the Docker Compose file to run all components (PostgreSQL, Redis, etc.).
- Update README.md each time you generate a new version.
- Use Prisma as the ORM for database access.
- Use Zod for runtime validation of inputs and environment variables.
- Follow the routes → controllers → services → repositories → middleware layered architecture.
