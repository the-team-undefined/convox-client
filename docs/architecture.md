---
owner: Md. Rezaul Karim
status: active
last_reviewed: 2026-12-08
---

# Architecture

ConvoX splits into a Next.js 16 frontend (`chat-app-client`) deployed on Vercel and an Express 5 + Socket.io backend (`chat-app-server`) deployed on Heroku. MongoDB stores all persistent entities, Redis tracks presence, OTPs, and scheduled-message queues, and external providers handle media, real-time calls, email, OAuth, and AI.

```mermaid
flowchart LR
  user(["User Browser"]) -->|"HTTPS"| web["chat-app-client<br/>Next.js 16 (Vercel)"]
  web -->|"REST /api/* & /auth/*"| api["chat-app-server<br/>Express 5 (Heroku)"]
  web -->|"WebSocket JWT"| sock["Socket.io Server<br/>12 event modules"]
  web -->|"POST /api/ai-*"| or["OpenRouter API"]
  api --> db[("MongoDB<br/>12 Mongoose models")]
  api --> redis[("Redis<br/>OTPs, presence, sched:messages")]
  sock --> redis
  api -->|"S3 presign / audio"| r2["Cloudflare R2 & ImgBB"]
  api -->|"LiveKit JWT"| lk["LiveKit Cloud"]
  web -->|"WebRTC audio/video"| lk
  api -->|"OTP & reset email"| brevo["Brevo Email API"]
```
*Container view. Express (`index.js`) hosts REST routes, Socket.io handlers, and the 2-second scheduled-message poller in one Node process.*

## Parts

| Part | Tech | Owns | Code |
|---|---|---|---|
| Frontend web app | Next.js 16.2.1, React 19.2.4, Tailwind 4, DaisyUI 5, Zustand 5 | Public pages, auth views, chat UI, workspaces, social feed, Word Spy UI, LiveKit UI, `/api/ai-*` handlers | `chat-app-client/src/` |
| Backend API & WebSocket server | Express 5.2.1, Socket.io 4.8.3, Passport | Auth/OAuth, REST API (125 route handlers), real-time events, Redis scheduler, token/presign generation | `chat-app-server/src/` |
| Primary datastore | MongoDB (`mongoose 9.2.1`) | Users, conversations, messages, workspaces, modules, feed posts, comments, notifications, call logs, Word Spy games | `chat-app-server/src/models/` |
| Cache & job queue | Redis (`redis 5.11.0`) | Signup OTPs (10m TTL), active socket sets (`sockets:{uid}`), presence & lastSeen, `sched:messages` ZSET | `chat-app-server/src/config/redis.js` |
| Realtime media | LiveKit (`livekit-server-sdk` + `livekit-client`) | Audio/video DM, group, and workspace voice-channel rooms | `chat-app-server/src/routes/calls.routes.js` |
| Object & image storage | Cloudflare R2 (`@aws-sdk/client-s3`) & ImgBB | Presigned attachments (50 MB / 100 MB video), voice messages (`audio/webm|ogg`), user/group avatars | `chat-app-server/src/controllers/upload.controller.js` |
| AI provider | OpenRouter (`openai` SDK & `fetch`) | Post polish/rewrite/reply/tags on client; Word Spy word pairs and AI reveal commentary on server | `chat-app-client/src/app/api/ai-*` |

## Real-time and background flows

- **Socket.io authentication:** `chat-app-server/src/socket/handler.js` verifies `socket.handshake.auth.token` with `JWT_SECRET`, joins `user:{id}`, `feed:user:{id}`, and all user `conv:{id}` and `workspace:{id}` rooms on connect.
- **Scheduled message worker:** `chat-app-server/src/utility/scheduler.js` polls `sched:messages` in Redis every `2000 ms`, acquires a 15-second `lock:sched:{jobId}` key, writes a `Message` or `ModuleMessage`, and emits it over Socket.io.

## Data and decisions

- Schema details, indexes, and enum state machines: [Database schema and ERD](schema.md)
- Business terms, permissions, and rules: [Glossary and business rules](glossary-and-rules.md)
- Architectural decisions: [ADR index](adr/README.md)
