---
owner: Md. Rezaul Karim
status: draft
last_reviewed: 2026-12-08
---

# ADR-0001: Separate Next.js client and Express/Socket.io server repos

Status: Accepted (backfilled from git history)
Date: 2026-02-15 · Deciders: ConvoX team (Md. Rezaul Karim, Mahir Daiyan, Razdee01, Md. Toufiqul Islam, Md. Lavib Uddin Ashik, Md Rakib Ali — `to confirm` individual sign-off)

## Context

ConvoX needed a responsive web UI deployed on Vercel alongside persistent WebSocket connections (Socket.io), a background interval worker for scheduled messages, and Passport OAuth callbacks. Serverless Next.js API routes cannot hold long-lived WebSocket connections or run a continuous 2-second scheduler loop.

## Options

A. **Split Next.js frontend (Vercel) and Express + Socket.io backend (Heroku)** — independent deploys, persistent WebSocket server, simple REST + JWT contract.
B. **Monolithic Next.js app with custom Node server** — single repo, but breaks Vercel serverless deployment and couples UI deploys to Socket.io restarts.
C. **Alternatives not recorded** in git history.

## Decision

We chose separate `chat-app-client` (Next.js 16 on Vercel) and `chat-app-server` (Express 5 + Socket.io 4 on Heroku) repositories communicating over HTTPS REST (`NEXT_PUBLIC_API_URL`) and JWT-authenticated WebSockets.

## Consequences

- Easier: independent Vercel frontend previews and persistent Socket.io + Redis scheduler execution on Heroku.
- Harder: CORS (`SITE_URL`), OAuth callback URLs, and documentation (`README.md`, `openapi.yaml`, `.env.example`) must stay aligned across two repositories.
- Follow-up on revival: keep Heroku at 1 web dyno or wire `@socket.io/redis-adapter` before horizontal scaling ([TD-003](../tech-debt.md)).
