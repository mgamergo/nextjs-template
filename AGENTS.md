# agents.md

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, file structure may differ from training data. Read guide in `node_modules/next/dist/docs/` before writing code. Heed deprecation notices.

<!-- END:nextjs-agent-rules -->

## Tech Stack

- Next.js (App Router)
- Convex (backend + database)
- Clerk (authentication)
- shadcn/ui (UI components)
- Bun (runtime + package manager)
- @t3-oss/env-nextjs (typesafe env)

---

## Project Goal

---

## Constraints

### Runtime & Tooling

- Bun everywhere (no npm/yarn)
- App Router only (no Pages Router)
- Follow latest Next.js conventions (breaking changes expected)

### Commands (Bun)

- Install deps: `bun add`
- Dev server: `bun run dev`
- Build: `bun run build`
- Start: `bun run start`
- Add package: `bun add <pkg>`
- Add dev package: `bun add -d <pkg>`
- Remove package: `bun remove <pkg>`

### UI / UX

- Base: **shadcn/ui** — add components with `bunx shadcn@latest add <component>` (never `shadcn-ui`)
- Progressive UI patterns:
  - Skeleton loaders
  - Optimistic updates
  - Streaming / partial rendering
- No blocking UI states
- Use motion-primitives — see ##DOCS

### Auth (Clerk)

- Use Clerk hooks/utilities for user data
- No manual auth state
- Clerk + Convex integration for backend auth

### Convex

- All server logic via Convex functions
- No direct client-side DB access
- Convex auth helpers with Clerk
- always use v validators, never throw raw strings

### Environment

- `@t3-oss/env-nextjs` for all env vars
- No raw `process.env` outside env config

### Performance

- Prefer server components
- Minimize client bundles
- No unnecessary re-renders

### General

- Modular, composable code
- No over-engineering

---

## Output Style

- Follow **caveman skill**:
  - Path: `/home/haven/.agents/skills/caveman`
  - Minimal, direct, implementation-first. No long explanations.

---

## Skills

### caveman

- Path: `~/.agents/skills/caveman`
- Usage: Default output style. Use every session

### caveman-compress

- Path: `~/.agents/skills/caveman-compress`
- Usage: Compress memory/AGENTS files to save tokens

### caveman-help

- Path: `~/.agents/skills/caveman-help`
- Usage: Show quick-reference for caveman modes/commands

### fetch-package-docs

- Path: `~/.agents/skills/fetch-package-docs`
- Usage: Fetch online docs for a package and write `.docs/<pkg>/AGENT.md`

### find-skills

- Path: `~/.agents/skills/find-skills`
- Usage: Discover and install new agent skills

### frontend-design

- Path: `~/.agents/skills/frontend-design`
- Usage: Build production-grade UI. Use for any and all UI work

---

## Notes

---

## DOCS

- [motion-primitives](.docs/motion-primitives/AGENT.md) — usage, commands, examples for motion-primitives.

---
