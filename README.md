# ConvoX Client

Frontend web application for ConvoX (real-time chat, workspaces, social feed, notifications, LiveKit audio/video calls, AI post helpers, and Word Spy), built with Next.js 16 and React 19. This project was created for Programming Hero's End Game program and is currently **frozen** for handoff; read [docs/TIME-CAPSULE.md](docs/TIME-CAPSULE.md) before starting new work.

## Run locally

Prerequisites: Node.js `v22.23.1` (Node 22 LTS), npm `10.9.8`, and `chat-app-server` running on port `5000`.

```bash
cd chat-app-client
cp .env.example .env
npm ci
npm run dev
```

Open `http://localhost:3000`. You should see the ConvoX landing page, and `/login` or `/register` should reach the backend at `NEXT_PUBLIC_API_URL`.

## Scripts

| Script | Command | What it does |
|---|---|---|
| `npm run dev` | `next dev` | Starts local Next.js dev server on port 3000 |
| `npm run build` | `next build` | Builds production bundle (verified `2026-12-08`, 24 routes) |
| `npm start` | `next start` | Runs the production build |
| `npm run lint` | `eslint` | Runs ESLint |

No automated test script is configured in `package.json`.

## Key routes and folders

| Path | Purpose |
|---|---|
| `src/app/(site)/` | Public landing, `/about`, `/contact`, `/login`, `/register`, `/verify`, OAuth callbacks, `/profile` |
| `src/app/app/` | Main authenticated shell (`/app`, `/app/discover`, `/app/feed`, `/app/profile`, `/app/workspace`, `/app/workspace/[id]/[moduleId]`) |
| `src/app/chat/` | Direct and group messaging view |
| `src/app/invite/[code]/` | Workspace invite preview and join flow |
| `src/app/api/ai-*/` | Server-side Next.js handlers calling OpenRouter (`ai-polish`, `ai-reply`, `ai-rewrite`, `ai-tags`) |
| `src/components/app-shell/` | `AppShellContext`, `AppSidebar`, `AppTopBar`, `MobileWorkspaceSidebar` |
| `src/components/` | Feature UIs (`ChatDashboard/`, `workspace/`, `Feed/`, `calls/`, `wordspy/`, `profile/`, `shared/`, `auth/`, `Landing/`) |
| `src/context/`, `src/stores/`, `src/hooks/` | `Auth`, `Socket`, `Workspace`, `Module`, `Feed`, `Notification`, `Theme`, and `Call` providers, Zustand `sidebarStore`, and hooks |
| `src/lib/` & `src/utils/` | OpenRouter client, LiveKit room helper, Axios instance (`src/app/api/Axios.js`), ImgBB upload, schedule API |

## Where things are

- [Time capsule](docs/TIME-CAPSULE.md): freeze record, exact lockfile versions, hosted accounts, and dated risks
- [Architecture overview](docs/architecture.md): container diagram and service boundaries
- [Server repository](https://github.com/the-team-undefined/convox-server): Express API, Socket.io handlers, OpenAPI spec, and Redis scheduler
- [AGENTS.md](AGENTS.md): instructions for AI coding agents

## Owner

Md. Rezaul Karim — repo owner (`https://github.com/the-team-undefined/convox-client`).
