---
owner: Md. Rezaul Karim
status: draft
last_reviewed: 2026-12-08
---

# Glossary, permissions, and business rules

This page defines ConvoX domain terms, access control across groups and workspaces, and the numbered business rules enforced by `chat-app-server`. Rules inferred directly from code are marked `inferred — confirm with owner` and tracked in [docs/TIME-CAPSULE.md](TIME-CAPSULE.md).

## Glossary

| Term | Meaning in this project | In code |
|---|---|---|
| Direct Message (DM) | One-to-one private conversation between two users | `Conversation` (`type: "dm"`) |
| Group | Multi-user chat outside workspaces (3–50 participants) | `Conversation` (`type: "group"`) |
| Workspace | Team space containing categories, custom roles, members, and modules (max 500 members) | `Workspace` |
| Module | Channel inside a workspace; supports text, read-only announcements, or LiveKit voice | `Module` (`type: "text" | "announcement" | "voice"`) |
| Feed Post | Community post in `/app/feed` (`post`, `question`, `til`, `snippet`, `showcase`, `poll`, `resource`) | `Post` |
| Scheduled Message | Future-dated DM, group, or module message dispatched by the Redis poller | `ScheduledMessage` |
| Word Spy | Multiplayer social-deduction party game hosted inside a workspace module over Socket.io | `WordSpyGame` |

## Permission matrix

### Group conversations (`src/middleware/group.middleware.js`)

| Action | Non-member | Participant | Group admin | Group creator |
|---|---|---|---|---|
| View conversation details & pins | No | Yes | Yes | Yes |
| Send messages, react, vote in polls | No | Yes | Yes | Yes |
| Edit info, add/remove non-admin members, promote admin | No | No | Yes | Yes |
| Remove another admin, demote admin, delete group | No | No | No | Yes |

### Workspaces & modules (`src/middleware/workspace.middleware.js`, `src/models/Workspace.js`)

Workspaces check legacy `member.role` (`owner`, `admin`, `member`) alongside custom `roleIds` holding `PERMISSIONS` flags (`ADMINISTRATOR`, `MANAGE_WORKSPACE`, `MANAGE_ROLES`, `MANAGE_CHANNELS`, `KICK_MEMBERS`, `CREATE_INVITES`, `MANAGE_MESSAGES`, `SEND_MESSAGES`, `VIEW_CHANNEL`). `isWorkspaceRoleManager` also permits `MANAGE_ROLES` for role/custom-role endpoints, while `isWorkspaceMemberManager` checks `ADMINISTRATOR` or `MANAGE_WORKSPACE` for member, invite, category, and ban endpoints.

| Action | Non-member | Member | Admin / `ADMINISTRATOR` or `MANAGE_WORKSPACE` | Owner |
|---|---|---|---|---|
| Discover & join `public` workspace (unless banned) | Yes | — | — | — |
| Read workspace & non-private modules | No | Yes | Yes | Yes |
| Post in `text` module | No | Yes | Yes | Yes |
| Post in `announcement` module | No | No | Yes | Yes |
| Create/edit/delete/reorder modules, categories, roles, bans, invites | No | No | Yes | Yes |
| Delete workspace permanently | No | No | No | Yes |

## Business rules

| ID | Rule | Source | Approved by | Enforced in |
|---|---|---|---|---|
| BR-AUTH-01 | Local registration requires email OTP verification; OTPs expire after 600 seconds in Redis | inferred — confirm with owner | to confirm | `chat-app-server/src/controllers/auth.controller.js:100-114` |
| BR-AUTH-02 | Five failed local logins lock the account for 15 minutes (`LOCK_TIME`) | inferred — confirm with owner | to confirm | `chat-app-server/src/controllers/auth.controller.js:133-149` |
| BR-AUTH-03 | Password reset links expire after 10 minutes and store only the SHA-256 hash of the token | inferred — confirm with owner | to confirm | `chat-app-server/src/controllers/reset.controller.js:21-29` |
| BR-CHAT-01 | Group conversations require between 3 and 50 participants (`MAX_GROUP_SIZE`) | inferred — confirm with owner | to confirm | `chat-app-server/src/models/Conversation.js:3,146-153` |
| BR-WS-01 | A workspace cannot exceed 500 members (`MAX_WORKSPACE_MEMBERS`) | inferred — confirm with owner | to confirm | `chat-app-server/src/models/Workspace.js:3,131-133` |
| BR-WS-02 | Banned users are blocked from rejoining a workspace via invite or public join | inferred — confirm with owner | to confirm | `chat-app-server/src/controllers/workspace.controller.js` |
| BR-UPL-01 | Presigned R2 uploads allow at most 5 files per request: 100 MB max for `video/*`, 50 MB max otherwise, 300s link expiry | inferred — confirm with owner | to confirm | `chat-app-server/src/controllers/upload.controller.js:9-65` |
| BR-CALL-01 | Active calls older than 5 minutes (`STALE_CALL_MS`) auto-close as `ended` so a new call can start instead of returning HTTP 409 | inferred — confirm with owner | to confirm | `chat-app-server/src/routes/calls.routes.js:107-119` |
| BR-FEED-01 | Feed posts allow at most 5 tags; `poll` posts require 2–6 options; `snippet` requires >= 1 non-empty code block | inferred — confirm with owner | to confirm | `chat-app-server/src/models/Post.js:159-313` |
| BR-SPY-01 | Word Spy games require 3–8 connected players; submitted hints must be 4–20 words and players cannot vote for themselves | inferred — confirm with owner | to confirm | `chat-app-server/src/socket/wordspy.js:266,329,401,447` |
