# Skills

Skills are reusable prompts that teach Claude specific patterns for Node.js + Next.js development.

## Structure Convention

Each skill folder contains:

| File | Purpose | Audience |
|------|---------|----------|
| `SKILL.md` | Instructions for Claude | AI (loaded with `view`) |
| `README.md` | Documentation, examples, tips | Humans (onboarding) |

## Available Skills

### Code Quality
| Skill | Description |
|-------|-------------|
| [typescript-code-review](typescript-code-review/) | Systematic TypeScript code review checklist |
| [api-contract-review](api-contract-review/) | REST API audit: HTTP semantics, versioning, compatibility |
| [clean-code](clean-code/) | DRY, KISS, YAGNI, naming, refactoring (TypeScript) |
| [design-patterns](design-patterns/) | Factory, Builder, Strategy, Observer, Decorator (TypeScript) |

### Architecture & Design
| Skill | Description |
|-------|-------------|
| [nodejs-architect](nodejs-architect/) | Node.js + Next.js architecture, Prisma, microservices |
| [nodejs-patterns](nodejs-patterns/) | Express.js routes, controllers, services, middleware |

### Framework & Data
| Skill | Description |
|-------|-------------|
| [fullstack-engineer](fullstack-engineer/) | Express.js backend + Next.js frontend patterns |
| [prisma-patterns](prisma-patterns/) | Prisma ORM patterns (N+1, transactions, migrations) |
| [logging-patterns](logging-patterns/) | Structured logging (JSON), Pino, request tracing |

## Adding a New Skill

### Before You Start

Validate your skill idea against existing skills:

- [ ] **No significant overlap** - Check the table above for similar skills
- [ ] **Clear level** - Micro (functions) / Meso (modules) / Macro (packages) / Framework / Cross-cutting
- [ ] **Clear type** - Audit (review existing code) or Template (show how to write)
- [ ] **Unique value** - What does it add that doesn't exist?
- [ ] **Focused scope** - Can be applied in one session (<15 checklist items)

### Implementation Steps

1. Create folder: `.claude/skills/<skill-name>/`
2. Create `SKILL.md` with instructions for Claude
3. Create `README.md` with human documentation (use existing READMEs as template)
4. Update this table
5. Update main README.md

## Usage

Skills are automatically loaded by Claude Code based on context. You can also invoke them directly:

```bash
# Automatic - Claude detects when to use skills
> "Commit these changes"             # Loads git-commit
> "Review this TypeScript code"      # Loads typescript-code-review
> "Create an Express route"          # Loads nodejs-patterns

# Manual - invoke with slash command
> /typescript-code-review
> /nodejs-patterns
```

## Learn More

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) - Official guide on creating and using skills
