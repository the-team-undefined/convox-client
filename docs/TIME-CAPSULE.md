---
owner: Md. Rezaul Karim
status: draft
last_reviewed: 2026-12-08
frozen_on: 2026-12-08
---

# Time capsule: ConvoX

ConvoX is a real-time developer communication and collaboration platform (direct/group chat, Slack/Discord-style workspaces and modules, a developer social feed, notifications, LiveKit audio/video calls, AI post helpers, and the Word Spy party game) built as a 6-person group project for Programming Hero's End Game program, where it placed in the top five. Development stopped in April 2026, and the project is frozen here for future handoff or revival.

## Read this first

1. This file (`docs/TIME-CAPSULE.md`).
2. [Client README](../README.md) and [Server repository](https://github.com/the-team-undefined/convox-server#readme) for local setup.
3. [Architecture overview](architecture.md) for how the two apps and external services connect.
4. [Database schema and ERD](schema.md) for the 11 MongoDB models and state fields.
5. [ADR index](adr/README.md) for why the stack and boundaries were chosen.

## How to run it today

| Thing | Version | Source |
|---|---|---|
| Runtime | Node.js `v22.23.1`, npm `10.9.8` | Local environment verified `2026-12-08` (no `.nvmrc` in either repo) |
| Frontend (`chat-app-client`) | `next 16.2.1`, `react 19.2.4`, `react-dom 19.2.4`, `socket.io-client 4.8.3`, `livekit-client 2.17.3`, `tailwindcss 4.2.1`, `zustand 5.0.12`, `openai 6.29.0`, `axios 1.13.5` | `chat-app-client/package-lock.json` (last committed `2026-03-25`) |
| Backend (`chat-app-server`) | `express 5.2.1`, `mongoose 9.2.1`, `mongodb 7.1.0`, `redis 5.11.0`, `socket.io 4.8.3`, `@socket.io/redis-adapter 8.3.0`, `livekit-server-sdk 2.15.0`, `passport 0.7.0`, `jsonwebtoken 9.0.3`, `@aws-sdk/client-s3 3.1010.0`, `@getbrevo/brevo 4.0.1` | `chat-app-server/package-lock.json` (last committed `2026-03-22`) |
| Databases | MongoDB (`MONGODB_URI`), Redis (`REDIS_URL`) | Server version `to confirm` (managed host) |

Commands and checks:

```bash
# Client (verified 2026-12-08: `npm --prefix chat-app-client run build` passed on main)
cd chat-app-client
cp .env.example .env
npm ci           # not verified in clean checkout; node_modules already present
npm run dev      # starts Next.js dev server on http://localhost:3000

# Server (`node --check chat-app-server/index.js` passed 2026-12-08; full runtime start not verified without live DB/Redis)
cd chat-app-server
cp .env.example .env
npm ci           # not verified in clean checkout; node_modules already present
npm run dev      # starts Express + Socket.io + Redis scheduler on PORT (default 3000; set 5000 for local dev)
```

No automated test suite exists in either repository (`chat-app-server/package.json` `test` script exits with `1`).

Database dump and restore:

```bash
mongodump --uri "$MONGODB_URI" --archive=convox-YYYY-MM-DD.archive
mongorestore --uri "$MONGODB_URI" --archive=convox-YYYY-MM-DD.archive
```

Latest dump: none taken yet (`to confirm` — take a fresh `mongodump` before closing or archiving database access; dumps contain user emails, password hashes, and messages, so restrict access to the owner).

## Last known good deploy

- **Client (`chat-app-client`):** commit `a35a12138de64a40fa09ecabe85be18314c6c94d` (`2026-04-19`) · Vercel (project name and production URL: `to confirm`)
- **Server (`chat-app-server`):** commit `3cf5a38513784bddd342f46b3302aede1ad40425` (`2026-04-19`) · Heroku (app name, region, and URL: `to confirm`)

## Where things live (names and locations only)

Never commit secret values. Production environment variables are stored in the Vercel and Heroku dashboards.

| What | Where | Account owner |
|---|---|---|
| Client source code | `https://github.com/the-team-undefined/convox-client.git` | Md. Rezaul Karim |
| Server source code | `https://github.com/the-team-undefined/convox-server.git` | Md. Rezaul Karim |
| Client hosting | Vercel | Md. Rezaul Karim |
| Server hosting | Heroku | Md. Rezaul Karim |
| MongoDB database | MongoDB host via `MONGODB_URI` (`to confirm` exact Atlas/host project) | Md. Rezaul Karim |
| Redis cache / queue | Redis host via `REDIS_URL` | Md. Rezaul Karim |
| Realtime audio/video | LiveKit Cloud/Server (`LIVEKIT_URL`) | Md. Rezaul Karim |
| Object & voice storage | Cloudflare R2 (`R2_BUCKET_NAME`, `R2_PUBLIC_URL`) | Md. Rezaul Karim |
| Image hosting | ImgBB (`IMGBB_API_KEY`, `NEXT_PUBLIC_IMGBB_API_KEY`) | Md. Rezaul Karim |
| GIF picker | Klipy (`NEXT_PUBLIC_KLIPY_API_KEY`) | Md. Rezaul Karim |
| Transactional email | Brevo (sender `rezaulrahaat@gmail.com`) | Md. Rezaul Karim |
| OAuth apps | Google OAuth & GitHub OAuth (`/auth/google`, `/auth/github`) | Md. Rezaul Karim |
| AI writing & Word Spy | OpenRouter (`OPENROUTER_API_KEY`, model `nvidia/nemotron-3-super-120b-a12b:free` in client) | Md. Rezaul Karim |
| Production secrets | Vercel env settings & Heroku Config Vars | Md. Rezaul Karim |

## Known limitations

- **No automated tests:** Neither `chat-app-client` nor `chat-app-server` has unit or integration tests.
- **Unfinished UI wiring (`TODO`):** `chat-app-client/src/app/app/feed/page.jsx:88` notes `feedType` is not wired into `FeedView` filter logic.
- **Single-process Socket.io adapter config:** `@socket.io/redis-adapter` is listed in `chat-app-server/package.json`, but `chat-app-server/index.js` does not attach it; multi-dyno scaling will split Socket.io rooms unless wired up.
- **Word Spy REST placeholder:** `chat-app-server/src/routes/WordSpy/wordspy.routes.js` is empty; all game state runs over Socket.io (`src/socket/wordspy.js`).
- **Missing `.nvmrc` / CI / migrations:** Node version is unpinned in files, there are no GitHub Actions workflows, and Mongoose schemas have no migration history.

## Open technical debt

See [Technical debt register](tech-debt.md) for the full list (`TD-001` through `TD-009`), including duplicate `/api/upload` mounting, Google DNS override in `src/utility/db.js`, and legacy vs custom workspace role overlap.

## Risks with dates

| Risk | Date | What happens | What to do |
|---|---|---|---|
| Node.js 22 Maintenance LTS end of life | 2027-04-30 | No security patches after April 2027 | Upgrade to Node 24 LTS before any production revival |
| MongoDB / Redis / Heroku / Vercel free-tier inactivity | `to confirm` | Hosted free-tier dynos, databases, or Redis instances may sleep or purge inactive data | Export a `mongodump` archive and check host retention emails |
| Domain & TLS certificate renewal | `to confirm` | Custom domain or TLS expires (`*.vercel.app` / `*.herokuapp.com` renew automatically) | Verify custom domain registrar if one was attached |
| OAuth & API key rotation (Google, GitHub, R2, Brevo, LiveKit, OpenRouter) | `to confirm` | Revoked tokens or retired free AI models (`:free` tag on OpenRouter) break auth, uploads, or AI routes | Rotate secrets and verify `DEFAULT_MODEL` in `chat-app-client/src/lib/openai.js` on revival |

## Revival log

| Date | Who | What broke | What was done |
|---|---|---|---|
| — | — | — | — |
