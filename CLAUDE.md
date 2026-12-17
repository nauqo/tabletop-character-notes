# Project
A notes app for tabletop RPGs (e.g. Dungeons & Dragons). Users record characters,
places and items, and the relationships between them.
Stack: Next.js (App Router), TypeScript (strict), Tailwind, MongoDB via Mongoose.

## Domain model
- Campaign: top-level container; every entity belongs to exactly one campaign.
- Entities: Character, Place, Item (shared fields: name, description, tags, campaignId).
- Relationship: separate document { fromId, toId, type, note }. Never store links as free text.
  - Types are a fixed list for now: ally, enemy, family, owns, located_in, member_of.
  - Show relationships on both entities' pages.

## MVP scope
- In: create, edit and delete entities and relationships; view one entity with all its connections; search by name.
- Out (for now): auth/multi-user, graph visualization, image uploads, sharing.

## Commands (after scaffolding)
- Dev: `pnpm dev`
- Typecheck: `pnpm typecheck`
- Lint: `pnpm lint`
- Unit tests: `pnpm test:unit`
- Before calling a task finished: typecheck, lint and unit tests must all pass.

## Architecture & Boundaries
- `src/app/`: routes and layouts; use Server Actions for writes, not new API routes.
- `src/db/`: connection and Mongoose models. All DB access goes through here, never directly from components.
- `src/lib/validation/`: Zod schemas; check every Server Action input.

## Conventions
- No `any`. Shared domain types live in `src/types/`.
- Keep components small; server components by default, `"use client"` only when needed.

## Gotchas
- Read config (e.g. `MONGODB_URI`) from env vars; never commit secrets or `.env` files. Keep `.env.example` up to date.
