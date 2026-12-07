---
owner: Md. Rezaul Karim
status: active
last_reviewed: 2026-12-08
---

# Database schema and ERD

ConvoX stores data in MongoDB across 12 Mongoose models in `chat-app-server/src/models/`. There are no migration files; Mongoose schemas and pre-validate hooks define structure and constraints (startup runs an idempotent `migrateReputation()` helper in `src/utility/migrateReputation.js`).

```mermaid
erDiagram
  User ||--o{ Conversation : "participants"
  User ||--o{ Message : "sender / receiver"
  Conversation ||--o{ Message : "contains"
  Conversation ||--o{ ScheduledMessage : "schedules"
  User ||--o{ Workspace : "createdBy / members"
  Workspace ||--o{ Module : "contains"
  Module ||--o{ ModuleMessage : "contains"
  Module ||--o{ ScheduledMessage : "schedules"
  Module ||--o| WordSpyGame : "hosts"
  User ||--o{ Post : "authors"
  User ||--o{ Notification : "receives"
  Post ||--o{ Comment : "has"
  Conversation ||--o{ CallLog : "tracks"
```
*Core entity relationships across the 12 Mongoose collections. `Workspace` embeds `members`, `bannedUsers`, `categories`, and `roles` as subdocuments.*

## Models overview

| Model | File | Key fields & constraints |
|---|---|---|
| `User` | `src/models/User.js` | `email` (unique, lowercase), `provider` (`local`, `google`, `github`), `isVerified`, `failedLoginAttempts`, `lockUntil`, `banner`/`bannerColor`, `socialConnections`, `reputation`, `notificationPrefs`, `following`/`followers`, `followedTags` |
| `Conversation` | `src/models/Conversation.js` | `type` (`dm`, `group`), `participants` (groups require >= 3 and <= 50), `admins`, `createdBy`, `customisation` (`color`, `emoji`, `nicknames`), `pinnedBy`, `archivedBy`, `mutedBy`, `pinnedMessages`, `unreadCount` Map |
| `Message` | `src/models/Message.js` | `conversationId`, `sender`, `receiverId` (DM only), `status` (`sent`, `delivered`, `read`), `isSystem`/`systemAction`, `mentions`, `deliveredTo`, `readBy`, `replyTo`, `attachments`, `reactions` Map, `poll`, `callLog`, `scheduledFromId` (unique sparse) |
| `Notification` | `src/models/Notification.js` | `recipient`, `type` (`chat_message`, `chat_mention`, `call_missed`, `feed_reaction`, `feed_comment`, `feed_follow`, `feed_answer_accepted`, `workspace_mention`), `read`, `actors`, `actorCount`, `data` |
| `ScheduledMessage` | `src/models/ScheduledMessage.js` | `conversationId` or `moduleId`, `senderId`, `content`, `sendAt`, `status` (`scheduled`, `sending`, `sent`, `failed`, `cancelled`), `attempts`, `idempotencyKey` (unique) |
| `Workspace` | `src/models/Workspace.js` | `name`, `visibility` (`public`, `private`), `members` (max 500; legacy `role` + `roleIds`), `bannedUsers`, `categories`, `roles` (`PERMISSIONS`), `inviteCode` (unique when string), `inviteCodeExpiresAt` |
| `Module` | `src/models/Module.js` | `workspaceId`, `type` (`text`, `announcement`, `voice`), `category` (name string), `position`, `isPrivate`, `permissionOverrides` (`member`/`role` allow/deny), `activeParticipants`, `unreadCount` Map |
| `ModuleMessage` | `src/models/ModuleMessage.js` | `moduleId`, `workspaceId`, `sender`, `text`, `gifUrl`, `replyTo`, `attachments`, `mentions`, `isPinned`, `readBy`, `reactions` Map, `deletedFor` |
| `Post` | `src/models/Post.js` | `author`, `type` (`post`, `question`, `til`, `snippet`, `showcase`, `poll`, `resource`), `tags` (max 5), `status` (`open`, `resolved`), `codeBlocks`, `linkPreview`, `poll`, `acceptedComment` |
| `Comment` | `src/models/Comment.js` | `post`, `author`, `parentComment` (nullable for nested replies), `content` (1–5000 chars), `reactions` Map, `isAccepted` |
| `CallLog` | `src/models/CallLog.js` | `type` (`dm`, `group`, `workspace`), `callType` (`audio`, `video`), `livekitRoomName` (unique), `status` (`active`, `ended`, `missed`), `participants` (`joined`, `declined`, `missed`, `no_answer`), `duration` |
| `WordSpyGame` | `src/models/WordSpyGame.js` | `workspaceId`, `moduleId`, `phase` (`lobby`, `word_assign`, `word_reveal`, `hint`, `vote`, `reveal`, `results`), `difficulty` (`easy`, `medium`, `hard`), `players`, `impostorId`, `round`, `maxRounds` |

## Key state machines

### Scheduled message lifecycle (`ScheduledMessage.status`)

```mermaid
stateDiagram-v2
  [*] --> scheduled: POST /api/messages/schedule
  scheduled --> cancelled: DELETE /api/messages/scheduled/:id
  scheduled --> sending: scheduler.js ZRANGEBYSCORE + Redis lock
  sending --> sent: Message or ModuleMessage created
  sending --> failed: Target missing or write error
```
*State transitions enforced by `src/controllers/schedule.controller.js` and `src/utility/scheduler.js`.*

### Word Spy round lifecycle (`WordSpyGame.phase`)

```mermaid
stateDiagram-v2
  [*] --> lobby: wordspy:join
  lobby --> word_assign: wordspy:start (>= 3 players)
  word_assign --> word_reveal: AI/fallback words assigned
  word_reveal --> hint: timer expires
  hint --> vote: all hints submitted or timer
  vote --> reveal: all votes submitted or timer
  reveal --> word_assign: wordspy:next:round (round < maxRounds)
  reveal --> results: wordspy:next:round (round == maxRounds) or wordspy:end:game
  results --> lobby: reset / new game
```
*Game phases managed in `chat-app-server/src/socket/wordspy.js`. Host can disband from `lobby` via `wordspy:disband`.*

## Meanings the schema cannot express

- **Units:** `CallLog.duration` is in **seconds**; `User.lockUntil` and `resetTokenExpiry` store millisecond timestamps/Dates (`LOCK_TIME = 15 * 60 * 1000` ms, reset expiry `10 * 60 * 1000` ms).
- **Private vs public modules:** `Module.isPrivate` uses `permissionOverrides` (`allow` / `deny` arrays per `role` or `member` ID), not a separate `allowedMembers` list (see `Module.js:55-76`).
- **Stale call auto-closure:** `POST /api/calls/initiate` treats any `CallLog` with `status: "active"` older than 5 minutes (`STALE_CALL_MS`) as stale and closes it to `"ended"` before creating a new call.
