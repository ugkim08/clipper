# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Clipper is a booking app for an at-home dog grooming service in Seoul. Customers pick a package, neighborhood, and time; the server assigns an available groomer.

It runs on **vinext** (Next.js App Router API implemented on Vite) deployed to **Cloudflare Workers**, with **Cloudflare D1** (SQLite) accessed through **Drizzle ORM**. Code is written against Next.js conventions (`app/` routes, `next/link`, `next/navigation`, `route.ts` handlers), but the build/runtime is Vite + `@cloudflare/vite-plugin` (see `vite.config.ts` and `wrangler.jsonc`). `next` is not installed and `next.config.ts` is effectively unused.

## Commands

First-time setup (local D1 is a sqlite file under `.wrangler/state/`, gitignored; no Cloudflare account or env vars needed):

```sh
npm install
npm run db:migrate:local   # wrangler d1 migrations apply DB --local (reads drizzle/)
npm run db:seed:local      # runs scripts/seed.sql — DELETEs all rows, then reseeds
npm run dev                # http://localhost:3000
```

Other scripts:

- `npm run lint` — ESLint (flat config in `eslint.config.mjs`)
- `npm run build` — build Worker output into `dist/`
- `npm run start` — run the built Worker with `wrangler dev --config dist/server/wrangler.json` (needs `npm run build` first)
- `npm run preview` — build + start
- `npm run deploy` — deploy to Cloudflare (also reads `dist/server/wrangler.json`)
- `npm run cf-typegen` — regenerate `worker-configuration.d.ts` after changing bindings in `wrangler.jsonc`. Never edit that file by hand.

Type-check with `npx tsc --noEmit` (no script for it). There is no formatter.

Schema changes: edit `db/schema.ts`, then `npx drizzle-kit generate` (config in `drizzle.config.ts`, output to `drizzle/`), then `npm run db:migrate:local`. There is no npm script for generation.

## Architecture

- **DB access**: `lib/clipper/db.ts` `getDatabase()` builds a Drizzle client from the `DB` binding via `import { env } from "cloudflare:workers"`. This only works inside the Worker runtime (server components, route handlers) — never import it from client components. `app/api/booking-options/route.ts` duplicates this setup inline instead of using `getDatabase()`.
- **Data layer**: `lib/clipper/data.ts` holds the queries. Appointment queries join groomers (left join — groomer may be null) and packages, and convert timestamps to ISO strings into the `AppointmentDetails` shape (`lib/clipper/types.ts`) so they can cross the server/client boundary.
- **Groomer assignment** (`findAvailableGroomer`): candidates = active groomers serving the neighborhood (`groomer_service_areas`) with an available `groomer_schedules` row for the weekday whose `start_time`/`end_time` ("HH:MM" strings) cover the request; then excludes groomers with overlapping non-cancelled appointments. Weekday and time-of-day are computed in **UTC**, not Seoul time.
- **Booking API**: `POST /api/bookings` validates fields, looks up the package to compute `endsAt` and price server-side (client-sent `endsAt`/`priceCents`/`durationMinutes` are ignored), assigns a groomer (409 if none), and returns a generated `CLP-XXXXXX` reference. Appointment pages are at `/appointments/[reference]`.
- **Booking UI**: `components/clipper/booking-flow.tsx` (client component, rendered from `home-variants.tsx` on `/`) fetches `/api/booking-options` and merges it into hardcoded `fallbackOptions`. The API returns packages and neighborhoods only — **time slots come solely from the hardcoded fallback list** in that file; no slot-availability endpoint exists yet.
- **Pages**: `app/appointments/*` are server components with `export const dynamic = "force-dynamic"` that read D1 directly.
- **UI kit**: `components/ui/` is shadcn/ui (new-york style, Radix, Tailwind v4 via `@tailwindcss/postcss`, `cn()` in `lib/utils.ts`), re-exported from `components/ui/index.ts`. Page styling mostly uses inline Tailwind with hardcoded hex colors rather than theme tokens.
- **Money**: stored as integer `*_cents` columns but values are whole KRW (e.g. `95000` = ₩95,000); format with `` `₩${cents.toLocaleString("ko-KR")}` ``.
- Path alias `@/*` maps to the repo root.
- **Conventions**: Migrations are generated, never hand-edited: change `db/schema.ts`, then `npx drizzle-kit generate`. No test runner exists. Don't invent one; use `npx tsc --noEmit`.
