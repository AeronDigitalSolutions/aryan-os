# Aeron Digital Monorepo

Turborepo monorepo with:

- `apps/dashboard`: Next.js 15 App Router frontend
- `apps/api`: NestJS API with Prisma + PostgreSQL
- `packages/shared`: shared TypeScript utilities and types
- `packages/ai-brain`: reusable AI orchestration helpers

## Getting started

1. Install dependencies:

```bash
pnpm install
```

2. Copy environment variables:

```bash
cp .env.example .env
cp apps/api/.env.example apps/api/.env
cp apps/dashboard/.env.example apps/dashboard/.env.local
```

3. Start PostgreSQL with Docker:

```bash
docker compose up -d postgres
```

4. Generate Prisma client and run the first migration:

```bash
pnpm db:generate
pnpm db:migrate
```

5. Run the apps:

```bash
pnpm dev
```

## Scripts

- `pnpm dev`: run all apps in watch mode
- `pnpm build`: build every workspace
- `pnpm lint`: lint every workspace
- `pnpm typecheck`: type-check every workspace
- `pnpm format:write`: format the repo with Prettier
- `pnpm db:generate`: generate Prisma client for the API
- `pnpm db:migrate`: run Prisma migrations
- `pnpm db:studio`: open Prisma Studio

## Docker

Run the full stack:

```bash
docker compose up --build
```
# aryan-os
