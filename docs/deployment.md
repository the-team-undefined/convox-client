---
owner: Md. Rezaul Karim
status: draft
last_reviewed: 2026-12-08
---

# Deploying ConvoX

ConvoX runs as two independent deployments: `chat-app-client` on Vercel and `chat-app-server` on Heroku. Neither repository contains CI workflows, Dockerfiles, or migration scripts, so deployments use platform Git integration or CLI pushes.

## Before you start

- **Accounts needed:** GitHub (`rezaulrht/*`), Vercel (client), Heroku (server), plus external service accounts (MongoDB, Redis, LiveKit, Cloudflare R2, Brevo, Google/GitHub OAuth, ImgBB, Klipy, OpenRouter) — all held by Md. Rezaul Karim.
- **Environment variables:** Copy variable names from [client .env.example](../.env.example) and [server .env.example](https://github.com/the-team-undefined/convox-server/blob/main/.env.example). Production values live in the Vercel dashboard and Heroku Config Vars; never store real values in the repository.
- **Live host URLs & app names:** `to confirm` (update when reviving or verifying Heroku/Vercel dashboards).

## Deploy the backend (`chat-app-server` on Heroku)

1. Take a MongoDB backup before deploying schema-sensitive changes:
   ```bash
   mongodump --uri "$MONGODB_URI" --archive=convox-YYYY-MM-DD.archive
   ```
   Check: archive file created with non-zero size (`mongorestore --uri "$MONGODB_URI" --archive=convox-YYYY-MM-DD.archive` restores it).
2. Verify all required Heroku Config Vars are set (`MONGODB_URI`, `REDIS_URL`, `JWT_SECRET`, `SITE_URL`, `BREVO_API_KEY`, `R2_*`, `LIVEKIT_*`, OAuth credentials).
   Check: `SITE_URL` matches the exact Vercel frontend origin with no trailing slash so CORS (`index.js:51`) and OAuth/reset redirects work.
3. Deploy the server branch to Heroku (`npm start` runs `node index.js`).
   Check: `curl -fsS https://<heroku-app-url>/health` returns HTTP `200` with `"database": "Connected"`.
4. Confirm Redis and scheduler health in logs (`Redis Connected successfully`, `Scheduler Started`).
   Note: Keep Heroku scaled to **1 web dyno** unless `@socket.io/redis-adapter` is wired into `index.js` (see [TD-003](tech-debt.md)).

## Deploy the frontend (`chat-app-client` on Vercel)

1. Verify Vercel environment variables (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_IMGBB_API_KEY`, `NEXT_PUBLIC_KLIPY_API_KEY`, `OPENROUTER_API_KEY`).
   Check: `NEXT_PUBLIC_API_URL` points to the HTTPS Heroku server URL.
2. Build and deploy (`npm run build` / Vercel auto-deploy on push).
   Check: Build completes with 24 routes and zero errors; `/login` connects to the backend and Socket.io establishes a connection.

## Database changes

Mongoose defines collections without committed migrations. Follow Expand → Migrate → Contract when modifying existing fields:

1. **Expand:** Add new optional fields or defaults in `chat-app-server/src/models/` so existing documents still read cleanly.
2. **Migrate:** Deploy code and run any backfill script against MongoDB.
3. **Contract:** Remove legacy fields (for example `memberSchema.role` once `roleIds` is universal) only after verifying all records are updated.

## Rollback

- **When:** `/health` returns `500`, auth/OAuth fails after deploy, or Socket.io connections drop across clients.
- **Who decides:** Md. Rezaul Karim (owner).
- **Commands:** Roll back the Vercel deployment from the Vercel Deployments tab, and roll back Heroku with `heroku rollback -a <app-name>` (`<app-name>`: `to confirm`).
- **Data:** MongoDB documents written during the bad release remain; restore from the pre-deploy `mongodump` archive only if data corruption occurred.
