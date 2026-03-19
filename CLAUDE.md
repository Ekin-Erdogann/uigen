# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run test         # Run all tests (Vitest)
npm run lint         # Run ESLint
npm run db:reset     # Reset database (destructive)
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

Environment: copy `.env.example` to `.env.local`. `ANTHROPIC_API_KEY` is optional — without it, the app falls back to a `MockLanguageModel` that returns static responses.

## Architecture

**UIGen** is a Next.js 15 App Router app where users describe React components in a chat interface and Claude generates them with live preview.

### Core Data Flow

1. User sends a message in `ChatInterface`
2. `ChatContext` calls `/api/chat` (streaming route)
3. The API uses Vercel AI SDK (`streamText`) with Claude and two tools: `str_replace_editor` and `file_manager`
4. Claude calls these tools to create/modify files in the **Virtual File System** (VFS)
5. VFS changes propagate via `FileSystemContext` to the preview iframe and Monaco editor
6. The preview iframe transforms JSX to JS using **Babel Standalone** and an import map pointing to CDN URLs

### Virtual File System

`src/lib/file-system.ts` — The `VirtualFileSystem` class is the core abstraction. It's an in-memory `Map<string, string>` (path → content) with no disk I/O. It serializes to/from JSON for database persistence. All paths are normalized with a leading `/`.

### AI Tools (`src/lib/tools.ts`)

Two tools Claude uses during generation:
- **`str_replace_editor`** — View/create/str_replace/undo operations on VFS files
- **`file_manager`** — Move/copy/delete files; list directory contents

### State Management

Two React contexts wrap the app:
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`) — Owns the VFS instance, exposes file CRUD, tracks the currently selected file
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`) — Owns the message history, streams AI responses, bridges tool call results back to the VFS context

### Preview (`src/components/preview/`)

The preview renders an iframe using `srcdoc`. The iframe HTML includes:
- An import map that maps bare specifiers (React, ReactDOM, etc.) to CDN URLs
- A custom JSX transformer (Babel Standalone) that compiles JSX at runtime
- The entry point (`App.jsx`) is executed inside the sandboxed iframe

### Authentication

JWT-based, cookie-stored sessions (7-day TTL). `src/middleware.ts` verifies the JWT on protected routes. Passwords are bcrypt-hashed. Anonymous users can generate components but cannot persist projects.

### Database

Prisma + SQLite. Two models: `User` and `Project`. `Project.messages` and `Project.data` are JSON strings storing the chat history and serialized VFS respectively. Database lives at `prisma/dev.db`.

### Key Files

| Path | Purpose |
|------|---------|
| `src/app/api/chat/route.ts` | Streaming AI endpoint |
| `src/lib/file-system.ts` | Virtual file system implementation |
| `src/lib/tools.ts` | AI tool definitions |
| `src/lib/prompts.ts` | System prompt for Claude |
| `src/lib/provider.ts` | Anthropic client + mock fallback |
| `src/lib/contexts/` | React state (VFS + chat) |
| `src/components/preview/` | Iframe-based live preview |
| `src/components/editor/` | Monaco editor + file tree |
| `prisma/schema.prisma` | Database schema |

## Code Style

- Use comments sparingly — only comment complex or non-obvious code.

## Tech Stack

- **Framework**: Next.js 15, React 19, TypeScript (strict)
- **AI**: Vercel AI SDK 4, `@ai-sdk/anthropic` (Claude, with prompt caching)
- **Styling**: Tailwind CSS v4, Radix UI, Shadcn/ui (New York style, `neutral` base)
- **Database**: Prisma 6 + SQLite
- **Code editor**: Monaco Editor
- **Tests**: Vitest + React Testing Library (JSDOM)
- **Path alias**: `@/*` → `src/*`
