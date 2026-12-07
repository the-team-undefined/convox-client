---
owner: Md. Rezaul Karim
status: active
last_reviewed: 2026-12-08
---

# RUNBOOK-001: Startup, Redis, scheduler, and realtime triage

Recovery steps for someone restarting or reviving ConvoX when the server fails to boot, scheduled messages stop firing, or realtime calls and sockets disconnect.

## Symptoms

- `/health` returns HTTP `500` or times out.
- Startup logs show `MongoDB connection error` and the process exits with code `1`.
- Logs warn `⚠️ Redis not available - continuing without it.`, OTP registration fails with `500`, or scheduled messages stay stuck in `scheduled`.
- Users see CORS errors, OAuth `/login-error` redirects, or failed LiveKit audio/video joins.

## Check

1. **Health endpoint:** Run `curl -i http://localhost:5000/health` (or the Heroku URL). Fine if HTTP `200` and `"database": "Connected"`. Note: `"redis": "Disconnected"` still returns HTTP `200` (`index.js:93`).
2. **MongoDB SRV DNS:** If MongoDB Atlas fails with `querySrv ECONNREFUSED` or `ETIMEOUT`, check whether the host blocks outbound DNS to `8.8.8.8` / `8.8.4.4` forced by `chat-app-server/src/utility/db.js:6`.
3. **Redis & scheduler:** Check logs for `✅ Redis Connected successfully` and `Scheduler Started`. If Redis is down, `auth.controller.js` registration OTPs fail with HTTP `500` and `scheduler.js` skips every 2-second tick.
4. **Origin & OAuth mismatches:** Verify `SITE_URL` on the server matches the frontend origin (no trailing slash). `index.js:51` allows only `[process.env.SITE_URL, "http://localhost:3000"]`.
5. **LiveKit calls:** Check `POST /api/calls/token` response and confirm `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` match the active LiveKit project.

## Fix

- **Port collision locally:** Set `PORT=5000` in `chat-app-server/.env` (default in `index.js:28` is `3000`, which collides with Next.js).
- **Stuck active call (`409 Conflict`):** Wait 5 minutes (`STALE_CALL_MS` in `calls.routes.js:107`) or update the `CallLog` document `status` from `"active"` to `"ended"` in MongoDB.
- **Stuck `sending` scheduled message:** Never delete the Redis `sched:messages` key blindly if messages are queued; inspect `ScheduledMessage` rows with `status: "sending"` or `"failed"` (`lastError` field) and wait 15 seconds for `lock:sched:{jobId}` TTL to expire.
- **Socket.io rooms missing across instances:** Ensure Heroku runs only 1 web dyno until `@socket.io/redis-adapter` is configured ([TD-003](../tech-debt.md)).

## Confirm

1. `curl -fsS http://localhost:5000/health` returns `"status": "ok"`, `"database": "Connected"`, `"redis": "Connected"`.
2. Logging in redirects or returns a JWT, and browser DevTools shows an active Socket.io connection.

## Escalate

Contact Md. Rezaul Karim (owner of Vercel, Heroku, MongoDB, Redis, LiveKit, Cloudflare R2, Brevo, and OpenRouter accounts) if a managed credential is expired or suspended.
