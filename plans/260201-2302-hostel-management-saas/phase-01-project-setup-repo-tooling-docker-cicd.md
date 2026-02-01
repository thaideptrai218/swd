---
phase: 1
title: "Project Setup - Repository, Tooling, Docker, CI/CD"
status: pending
priority: P1
effort: 16h
dependencies: []
blocks: [2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
---

# Phase 01: Project Setup - Repository, Tooling, Docker, CI/CD

## Context Links

- [Approved Tech Stack](../../docs/tech-stack.md) - CI/CD pipeline, dev tools, code quality
- [Tech Stack Research](../reports/researcher-260201-1632-tech-stack-saas-hostel-platform.md) - Development tools section

## Overview

**Priority:** P1 - Critical Path
**Status:** Pending
**Description:** Initialize monorepo with NestJS backend + Next.js frontend, configure TypeScript strict mode, Docker compose for local dev (PostgreSQL + Redis), CI/CD via GitHub Actions, code quality tooling (ESLint, Prettier, Husky, commitlint).

## Key Insights

- Modular monolith approach: single NestJS app with domain modules, not microservices
- Turborepo or Nx for monorepo management; shared TypeScript types between frontend/backend
- Docker Compose critical for local dev parity (PostgreSQL 16 + PostGIS + Redis 7)
- Pre-commit hooks catch 70%+ of style/type issues before PR review

## Requirements

### Functional
- Monorepo with `apps/web` (Next.js), `apps/api` (NestJS), `packages/shared` (types/utils)
- Docker Compose: PostgreSQL 16 + PostGIS, Redis 7, API, Web
- GitHub Actions: lint -> type-check -> test -> build -> deploy pipeline
- Environment variable management (.env.example, validation via Zod)

### Non-Functional
- TypeScript strict mode across all packages
- Build time < 3 minutes for full CI pipeline
- Hot reload in dev for both frontend and backend
- Docker images < 500MB (multi-stage builds)

## Architecture

```
swd/
├── apps/
│   ├── web/                    # Next.js 15 (App Router)
│   │   ├── src/
│   │   │   ├── app/            # App Router pages
│   │   │   ├── components/     # UI components
│   │   │   ├── lib/            # Client utilities
│   │   │   └── styles/         # Global styles
│   │   ├── public/
│   │   ├── next.config.ts
│   │   ├── tailwind.config.ts
│   │   └── tsconfig.json
│   └── api/                    # NestJS
│       ├── src/
│       │   ├── modules/        # Domain modules (tenant, auth, booking, etc.)
│       │   ├── common/         # Shared guards, interceptors, filters
│       │   ├── config/         # Configuration module
│       │   ├── database/       # Prisma service, migrations
│       │   └── main.ts
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── migrations/
│       ├── test/
│       └── tsconfig.json
├── packages/
│   └── shared/                 # Shared types, DTOs, constants
│       ├── src/
│       │   ├── types/
│       │   ├── constants/
│       │   └── utils/
│       └── tsconfig.json
├── docker/
│   ├── api.Dockerfile
│   ├── web.Dockerfile
│   └── docker-compose.yml
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── .husky/
│   ├── pre-commit
│   └── commit-msg
├── turbo.json
├── package.json
├── tsconfig.base.json
├── .eslintrc.js
├── .prettierrc
├── commitlint.config.js
└── .env.example
```

## Related Code Files

### Create
- `turbo.json` - Turborepo configuration
- `package.json` - Root workspace config
- `tsconfig.base.json` - Shared TypeScript config
- `apps/api/` - Full NestJS scaffold
- `apps/web/` - Full Next.js scaffold
- `packages/shared/` - Shared types package
- `docker/docker-compose.yml` - Local dev services
- `docker/api.Dockerfile` - API multi-stage build
- `docker/web.Dockerfile` - Web multi-stage build
- `.github/workflows/ci.yml` - CI pipeline
- `.husky/pre-commit` - Lint + type-check hook
- `.env.example` - Environment template

## Implementation Steps

1. **Initialize Turborepo monorepo**
   ```bash
   npx create-turbo@latest swd --example basic
   ```
   Configure workspaces in root `package.json`

2. **Scaffold NestJS API app**
   ```bash
   cd apps && nest new api --strict --skip-git --package-manager npm
   ```
   Install: `@nestjs/config`, `@nestjs/swagger`, `@prisma/client`, `prisma`

3. **Scaffold Next.js Web app**
   ```bash
   cd apps && npx create-next-app@latest web --typescript --tailwind --app --src-dir
   ```
   Install: `shadcn/ui`, `react-hook-form`, `zod`, `zustand`

4. **Create shared types package**
   - Export tenant types, user roles enum, API response types, shared constants
   - Configure TypeScript path aliases in both apps

5. **Configure Docker Compose**
   ```yaml
   services:
     postgres:
       image: postgis/postgis:16-3.4
       ports: ["5432:5432"]
       environment:
         POSTGRES_DB: swd
         POSTGRES_USER: swd
         POSTGRES_PASSWORD: swd_dev
       volumes: [postgres_data:/var/lib/postgresql/data]
     redis:
       image: redis:7-alpine
       ports: ["6379:6379"]
     api:
       build: { context: ., dockerfile: docker/api.Dockerfile }
       depends_on: [postgres, redis]
     web:
       build: { context: ., dockerfile: docker/web.Dockerfile }
       depends_on: [api]
   ```

6. **Configure code quality tooling**
   - ESLint: `@typescript-eslint/parser`, `@typescript-eslint/eslint-plugin`, `eslint-config-next`
   - Prettier: `prettier`, `eslint-config-prettier`
   - Husky + lint-staged: pre-commit runs `eslint --fix` + `prettier --write` on staged files
   - commitlint: `@commitlint/config-conventional`

7. **Setup Prisma**
   ```bash
   cd apps/api && npx prisma init
   ```
   Configure PostgreSQL connection string via env var; create initial empty migration

8. **Configure GitHub Actions CI**
   ```yaml
   # .github/workflows/ci.yml
   on: [push, pull_request]
   jobs:
     ci:
       runs-on: ubuntu-latest
       services:
         postgres: { image: postgis/postgis:16-3.4 }
         redis: { image: redis:7-alpine }
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
         - run: npm ci
         - run: npx turbo lint
         - run: npx turbo type-check
         - run: npx turbo test
         - run: npx turbo build
   ```

9. **Create .env.example with validation**
   ```
   DATABASE_URL=postgresql://swd:swd_dev@localhost:5432/swd
   REDIS_URL=redis://localhost:6379
   NEXTAUTH_SECRET=change-me
   NEXTAUTH_URL=http://localhost:3000
   STRIPE_SECRET_KEY=sk_test_xxx
   STRIPE_PUBLISHABLE_KEY=pk_test_xxx
   ```
   Validate with Zod schema in `apps/api/src/config/`

10. **Configure Turborepo pipelines**
    ```json
    {
      "pipeline": {
        "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
        "lint": {},
        "type-check": {},
        "test": { "dependsOn": ["^build"] },
        "dev": { "cache": false, "persistent": true }
      }
    }
    ```

## Todo List

- [ ] Initialize Turborepo monorepo with workspaces
- [ ] Scaffold NestJS API with core modules (config, database, common)
- [ ] Scaffold Next.js web app with Tailwind + shadcn/ui
- [ ] Create shared types package
- [ ] Write Docker Compose (PostgreSQL 16 + PostGIS + Redis 7)
- [ ] Write multi-stage Dockerfiles for API and Web
- [ ] Configure ESLint + Prettier + TypeScript strict
- [ ] Setup Husky + lint-staged + commitlint
- [ ] Initialize Prisma with PostgreSQL connection
- [ ] Create GitHub Actions CI workflow
- [ ] Create .env.example with Zod validation schema
- [ ] Configure Turborepo pipelines
- [ ] Verify `docker compose up` runs all services
- [ ] Verify `npm run dev` starts both apps with hot reload

## Success Criteria

- `docker compose up` starts PostgreSQL, Redis, API, Web without errors
- `npm run dev` starts both apps with hot reload working
- `npx turbo lint && npx turbo type-check` passes with zero errors
- GitHub Actions CI pipeline runs green on push
- Pre-commit hook blocks commits with lint/type errors
- Both apps can import from `@swd/shared` package

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Turborepo version conflicts | Medium | Medium | Pin versions in package.json |
| Docker build slow on CI | Medium | Low | Multi-stage builds + layer caching |
| PostGIS image compatibility | Low | High | Test specific image tag locally first |
| TypeScript path aliases break | Medium | Medium | Configure tsconfig paths + jest moduleNameMapper |

## Security Considerations

- `.env` files in `.gitignore`; never commit secrets
- Docker Compose passwords are dev-only; production uses AWS Secrets Manager
- GitHub Actions secrets for deployment credentials
- Snyk/npm audit in CI for dependency vulnerabilities

## Next Steps

- Phase 02: Database Schema (depends on Prisma setup from this phase)
- Phase 03: Auth (depends on NestJS scaffold + shared types)
