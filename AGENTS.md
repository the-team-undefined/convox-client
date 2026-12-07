# AGENTS.md

## Project (Frozen)

`chat-app-client` is the Next.js 16 + React 19 frontend for ConvoX. **Read [docs/TIME-CAPSULE.md](docs/TIME-CAPSULE.md) first, and run `docs-time-capsule` revive mode before editing code.**

## Commands

```bash
npm run dev      # http://localhost:3000 (expects server on NEXT_PUBLIC_API_URL)
npm run build    # production build (verified 2026-12-08)
npm run lint     # ESLint
```

## Rules

- Keep `OPENROUTER_API_KEY` strictly inside server-side route handlers (`src/app/api/ai-*/route.js`); never prefix it with `NEXT_PUBLIC_`.
- Update `.env.example` whenever adding or removing `process.env.*` variables.
- See `docs/tech-debt.md` (`TD-006`, `TD-007`) for known client issues before modifying feed filters or public API keys.
