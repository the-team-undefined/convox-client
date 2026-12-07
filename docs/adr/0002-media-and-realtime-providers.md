---
owner: Md. Rezaul Karim
status: draft
last_reviewed: 2026-12-08
---

# ADR-0002: Managed services for media, calls, email, and AI

Status: Accepted (backfilled from codebase)
Date: 2026-03-25 · Deciders: ConvoX team (`to confirm` alternatives considered)

## Context

ConvoX added audio/video calls, voice messages, large file attachments (up to 100 MB video), avatar uploads, OTP/reset email, and AI writing/game features during the End Game sprint without running self-hosted TURN, SMTP, or object storage servers.

## Options

A. **Purpose-built managed APIs:** MongoDB + Redis for state/queues, LiveKit for WebRTC calls, Cloudflare R2 (presigned S3) for chat attachments and voice audio, ImgBB for avatars/quick images, Brevo for transactional emails, and OpenRouter for LLM calls.
B. **All-in-one self-hosted media/TURN + S3** — higher ops overhead on a student/sprint timeline.
C. **Alternatives not recorded** in git history.

## Decision

We chose managed providers per workload, keeping `chat-app-server` responsible for issuing short-lived credentials (300s R2 presigned PUT URLs, LiveKit JWTs) and keeping `OPENROUTER_API_KEY` server-side (in Next.js `/api/ai-*` handlers and Express Word Spy controller).

## Consequences

- Easier: fast feature delivery without maintaining media servers or local file disks on ephemeral Heroku dynos.
- Harder: 10+ external accounts and environment variables must remain active and rotated ([Time capsule](../TIME-CAPSULE.md)).
- Tech debt note: `NEXT_PUBLIC_IMGBB_API_KEY` and `NEXT_PUBLIC_KLIPY_API_KEY` are exposed to the browser bundle (`TD-006`).
