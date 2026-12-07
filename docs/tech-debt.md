---
owner: Md. Rezaul Karim
status: active
last_reviewed: 2026-12-08
---

# Technical debt

Known shortcuts, unfinished wiring, and operational risks recorded at the `2026-12-08` freeze.

| ID | Debt | Risk | Priority | Added |
|---|---|---|---|---|
| TD-001 | No automated unit or integration tests in either repo (`server` `npm test` exits `1`) | Regressions in auth, RBAC, or Socket.io flows go undetected during revival | High | 2026-12-08 |
| TD-002 | No CI/CD workflows, Dockerfiles, or `.nvmrc`/`.node-version` files | New contributors may run mismatched Node versions or skip lint/build checks | Medium | 2026-12-08 |
| TD-003 | `@socket.io/redis-adapter` is in `chat-app-server/package.json` but not wired in `index.js` | Scaling Heroku beyond 1 web dyno splits Socket.io rooms across instances | High | 2026-12-08 |
| TD-004 | `chat-app-server/src/utility/db.js:6` calls `dns.setServers(["8.8.8.8", "8.8.4.4"])` globally | Breaks private/VPC DNS resolution if deployed in an environment blocking Google DNS | Medium | 2026-12-08 |
| TD-005 | `chat-app-server/index.js:80,86` mounts `/api/calls` twice and defaults `PORT` to `3000` (colliding with Next.js) | Duplicate router mount adds confusion; running server locally without `PORT=5000` fails if client is running | Low | 2026-12-08 |
| TD-006 | Client uses `NEXT_PUBLIC_IMGBB_API_KEY` & `NEXT_PUBLIC_KLIPY_API_KEY` in browser code; `.env` lists unused `NEXT_PUBLIC_LIVEKIT_URL` | Public keys can be extracted from client bundles; unused env var misleads setup | Low | 2026-12-08 |
| TD-007 | Unfinished UI `TODO` in `chat-app-client/src/app/app/feed/page.jsx:88` (`feedType` prop ignored by `FeedView`) | Feed tab filtering by `feedType` is incomplete | Medium | 2026-12-08 |
| TD-008 | Legacy `memberSchema.role` (`owner`/`admin`/`member`) coexists with custom `roleIds` (`Workspace.js:38-40`) | Permission checks must inspect both fields until a data migration completes | Medium | 2026-12-08 |
| TD-009 | Historical spec exists under nested `docs/docs/superpowers/specs/2026-03-25-app-shell-redesign-design.md` | Easy to miss alongside `docs/superpowers/` | Low | 2026-12-08 |
