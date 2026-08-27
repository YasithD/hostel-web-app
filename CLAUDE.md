# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Hostel Management System for SUSL: students submit accommodation requests, admins review them
and allocate students to hostels. Next.js 15 App Router app deployed to **Cloudflare Workers**
via OpenNext, backed by **Cloudflare D1** (SQLite) and authenticated with **Clerk**.

## Commands

```bash
npm run dev              # next dev (turbopack); initOpenNextCloudflareForDev() wires CF bindings into dev
npm run build            # next build
npm run lint             # eslint (next/core-web-vitals + next/typescript)
npm run preview          # opennextjs-cloudflare build + run on local workerd — closest to prod
npm run deploy           # opennextjs-cloudflare build + deploy to Cloudflare

npm run db:generate      # drizzle-kit: generate SQL migration from src/db/schema.ts into drizzle/
npm run db:migrate:local # apply drizzle/ migrations to local D1 (.wrangler/*.sqlite)
npm run db:migrate:prod  # apply drizzle/ migrations to remote D1
npm run db:studio        # drizzle studio

npm run cf-typegen       # regenerate cloudflare-env.d.ts after changing wrangler.jsonc bindings
npm run email:dev        # React Email preview server for src/components/emails/
```

There is **no test framework** configured.

Schema change workflow: edit `src/db/schema.ts` → `npm run db:generate` → `npm run db:migrate:local`.

## Environment

- `.env` — Clerk keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`), `RESEND_API_KEY`, `NEXT_PUBLIC_APP_URL`.
- `.dev.vars` — Cloudflare creds for `drizzle.config.ts` (`CLOUDFLARE_ACCOUNT_ID` / `_API_KEY` / `_DATABASE_ID`).
- `drizzle.config.ts` targets remote D1 when `NODE_ENV=production`, otherwise auto-discovers the local
  `.sqlite` file under `.wrangler/`.
- D1 binding is `DB` (see `wrangler.jsonc`); static assets binding is `ASSETS`.

## Architecture

**Request flow.** Page/route → `src/app/api/v1/**` handler → `src/utils/db.ts` (data access layer) →
Drizzle `db` → D1. Client components call the API through `src/utils/axios.ts` (`axiosInstance`).

**Database (`src/db/`).**

- `schema.ts` is the single source of truth: `requests` (base) + `internal_requests` / `external_requests`
  detail tables (1:1, cascade delete), `hostels`, `hostel_allocations`, `users`. Drizzle `relations`
  and inferred types (`Request`, `Hostel`, `User`, …) are exported here.
- `index.ts` exports `db` using **top-level `await getCloudflareContext({ async: true })`**. Importing
  `db` resolves the Cloudflare request context — only valid in server/request scope.
- `src/utils/db.ts` centralizes every query. Add new DB access here, not inline in routes.
  Note the two-arg update helpers (`updateRequest`, `updateUser`) that branch on an `action` constant
  from `src/types/db.ts`; approving a request writes allocations and decrements hostel capacity in one
  `db.batch([...])`.

**Auth (Clerk).**

- `src/middleware.ts` guards **page** routes: unauthenticated → `/login`; role mismatch redirects
  between `/dashboard` (role `user`) and `/admin/dashboard` (role `admin`). Role lives at
  `sessionClaims.metadata.role` (`"admin" | "user"`, typed in `src/types/global.d.ts`).
- **API** routes guard themselves — each handler starts with `await isLoggedInUser()` or
  `await isAdminUser()` from `src/utils/auth.ts` and returns a manual `Response` 401. Middleware does
  not enforce auth for `/api`.
- Responses in `api/v1` are hand-built `new Response(JSON.stringify(...), { status })`, not `NextResponse.json`.

**Users & email.** Admin adds a user row → `src/utils/email.tsx` creates the Clerk user (with
`publicMetadata.role`) and sends an activation email via Resend + a React Email template from
`src/components/emails/`. `from`/`to` are currently hardcoded pending domain setup.

**UI.** shadcn/ui (new-york) primitives in `src/components/ui/`; feature components in
`src/components/{Hostel,request,emails}/`. Tailwind CSS v3 (`tailwind.config.ts`), Radix, lucide-react,
Merriweather font. Forms use react-hook-form + `yup` via `@hookform/resolvers/yup`.

**Path aliases.** `@/*` → `src/*`, `@/public/*` → `public/*`.

## Conventions & gotchas

- The shared `FormData` type is defined in — and imported from — `src/app/dashboard/request-accommodation/page.tsx`
  (a page module), including by server-side `src/utils/db.ts`. Keep it in sync when changing the request form.
- `createId` (`src/utils/uuid.ts`) is a factory: call it as `createId()()`. Schema `$defaultFn` uses `createId()`.
- `db.batch(...)` results are checked as `response[0].success` — preserve that shape when adding batched writes.
- `POST /api/v1/users` has no auth guard (unlike the `GET`); be deliberate about this if touching that route.
- After editing `wrangler.jsonc` bindings, run `npm run cf-typegen` so `cloudflare-env.d.ts` stays correct.
