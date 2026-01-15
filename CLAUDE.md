# School OS

AI-first School Management System (ERP) SaaS Platform.

## Project Overview

**What**: Multi-tenant school ERP with native AI capabilities using Claude Agent SDK.

**Why**: Provide schools with an intelligent, automated management platform that reduces administrative overhead through AI-first architecture.

**Target**: Schools can subscribe to modules they need (Academic, Communication, Finance, Operations).

## Tech Stack

| Layer    | Technology                                                   |
| -------- | ------------------------------------------------------------ |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| Backend  | Node.js, Fastify, TypeScript                                 |
| Database | MongoDB (schema-per-tenant), Redis (caching)                 |
| AI       | Claude Agent SDK (central service pattern)                   |
| Auth     | NextAuth.js + Custom RBAC                                    |
| Payments | Razorpay                                                     |
| Deploy   | Vercel (web), Railway (api)                                  |

## Repository Structure

```
apps/
  web/          # Next.js frontend (port 3000)
  api/          # Fastify backend (port 4000)
packages/
  ui/           # Shared components (shadcn-based)
  database/     # MongoDB models & utilities
  shared/       # Types, constants, utilities
  ai-sdk/       # Claude Agent SDK wrapper & agents
  config/       # Shared ESLint, TypeScript configs
```

## Commands

```bash
pnpm install          # Install all dependencies
pnpm dev              # Start all apps in development
pnpm build            # Build all apps
pnpm lint             # Lint all packages
pnpm test             # Run tests
pnpm db:seed          # Seed development database
```

## Multi-Tenancy

- Tenant identified from subdomain: `{school-slug}.schoolos.app`
- All database queries MUST include tenant context
- Never query across tenants without explicit super-admin check

## Before You Start

Read relevant docs from `agent_docs/` based on your task:

| Task                | Read                       |
| ------------------- | -------------------------- |
| Database/Models     | `agent_docs/database.md`   |
| API endpoints       | `agent_docs/api.md`        |
| Authentication/RBAC | `agent_docs/auth.md`       |
| AI features         | `agent_docs/ai-agents.md`  |
| Frontend components | `agent_docs/frontend.md`   |
| Testing             | `agent_docs/testing.md`    |
| Deployment          | `agent_docs/deployment.md` |

## Verification

Always verify changes:

1. `pnpm lint` - No lint errors
2. `pnpm typecheck` - No type errors
3. `pnpm test` - Tests pass
4. Manual test in browser if UI changes

## Key Conventions

- Use `pnpm` (not npm/yarn)
- Imports from packages use `@school-os/{package}` alias
- API responses follow `{ success, data, error }` format
- All dates in UTC, display in tenant timezone
