<!-- NOT-GSIX-ONLINE:START -->
# STOP: THIS IS NOT THE GSIX.ONLINE REPO

**gsix.online (the arcade, login, welcome page, admin) lives in `mistachatty-cmyk/Gsixhub`. It is NOT in this repo.**

This repo is "G6 Games Hub", a separate, older games-hub app. Do not edit it for gsix.online work, intro or login work, or anything Eric says about "G6 online". If a request is about the website, stop and switch to Gsixhub. Only work here when Eric says "G6 Games Hub" by that exact name.

Spelling: the domain is gsix.online (G-S-I-X). Never write "g6.online" for the website. "G6" only appears in this repo's own name.
<!-- NOT-GSIX-ONLINE:END -->

# [Project name]

_Replace the heading above with the project's name, and this line with one sentence describing what this app does for users._

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required for the private feedback inbox: `GSIX_OWNER_EMAILS` (comma-separated signed-in owner emails) or `GSIX_OWNER_IDS`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

_Populate as you build — short repo map plus pointers to the source-of-truth file for DB schema, API contracts, theme files, etc._

## Architecture decisions

_Populate as you build — non-obvious choices a reader couldn't infer from the code (3-5 bullets)._

## Product

_Describe the high-level user-facing capabilities of this app once they exist._

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

_Populate as you build — sharp edges, "always run X before Y" rules._

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
