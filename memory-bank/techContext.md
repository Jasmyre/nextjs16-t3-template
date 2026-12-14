# Technical Context

This page describes the cloned foundation at `a1dd368`. See [project.md §7](../project.md#7-technical-architecture) for planned integrations.

## Stack

- Next.js 16.3, React 19, TypeScript
- NextAuth 5 beta with Credentials, GitHub, and Google providers
- tRPC 11 with TanStack Query and SuperJSON, plus versioned REST with OpenAPI and Scalar
- Prisma 7 with PostgreSQL and `pg`
- Tailwind CSS 4, Radix UI, shadcn-style components, next-themes
- Zod and React Hook Form for validation/forms
- `server-only` guard on service and data-access modules
- Ultracite and Biome for formatting/linting
- Upstash Redis for public rate-limited procedures, Serwist for assets-only PWA caching
- Vitest for unit and PostgreSQL integration tests, Playwright for browser tests

## Commands

- `npm run dev` — development server with Turbo
- `npm run build` / `npm start` — production build and server
- `npm run typecheck` — TypeScript check
- `npm run check` / `npm run fix` — Ultracite validation/fixes
- `npm run db:generate`, `db:migrate`, `db:push`, `db:studio` — Prisma workflows

The repository pins `npm@11.4.1` and uses `npm ci` for locked installs. Copy [.env.example](../.env.example) to `.env` and follow [src/env.js](../src/env.js) for the validated values. The inherited configuration requires the application URLs, PostgreSQL URL, Auth.js secret, Google and GitHub provider settings, Google site verification, Upstash Redis settings, and maintenance flag. Use `DATABASE_URL_TEST` for the separate integration database.
