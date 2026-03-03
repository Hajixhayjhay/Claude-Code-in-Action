# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates code using tool calls that modify a virtual in-memory filesystem, which is immediately reflected in a live preview.

## Commands

```bash
npm run setup        # Initial setup: install deps + prisma generate + migrate
npm run dev          # Start dev server (Turbopack) at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm test             # Run tests with Vitest
npm run db:reset     # Reset database migrations
```

Run a single test file:
```bash
npx vitest run src/path/to/file.test.ts
```

## Architecture

### Request Flow

1. User message → `ChatInterface` → `POST /api/chat`
2. `/api/chat/route.ts` builds context (system prompt + current virtual FS state) and calls Claude via `@ai-sdk/anthropic`
3. Claude responds with tool calls (`str_replace_editor`, `file_manager`) that create/modify files
4. Tool results update `VirtualFileSystem` in `FileSystemContext`
5. `PreviewFrame` re-renders the live preview using Babel (JSX transform in-browser)
6. If authenticated, messages and filesystem state are persisted to SQLite via Prisma

### Virtual File System (`src/lib/file-system.ts`)

Central data structure — an in-memory tree with no disk I/O. Serialized to JSON for database storage (`Project.data`). Claude's tool calls operate on this FS to produce/modify component files. Re-deserialized on project load.

### AI Tools (`src/lib/tools/`)

- `str_replace_editor` — creates or patches file content at a path
- `file_manager` — handles renames, deletes, directory operations

Both tools are defined in the chat route and passed to `streamText`. They directly mutate the virtual filesystem state returned to the client.

### Provider (`src/lib/provider.ts`)

Wraps `@ai-sdk/anthropic`. When `ANTHROPIC_API_KEY` is absent, falls back to `MockLanguageModel` which returns static samples — this allows full development without an API key.

### State Management

Two React contexts power the UI:
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — chat messages, streaming state
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — virtual FS, active file, view mode

### Authentication

JWT sessions via `jose`, passwords via `bcrypt`. Sessions stored in httpOnly cookies. `src/middleware.ts` protects routes. Anonymous users are tracked via localStorage and can optionally sign up to persist work.

### Database

SQLite via Prisma. Two models:
- `User` — email/password auth
- `Project` — stores serialized chat messages (`messages: String`) and virtual filesystem (`data: String`) as JSON strings

### UI Layout

Resizable panels (left: chat 35%, right: preview/code 65%). Code view splits into file tree (30%) and Monaco editor (70%). Components use shadcn/ui (New York style, Tailwind v4, `@radix-ui` primitives).

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.

## Environment

`ANTHROPIC_API_KEY` in `.env` is optional — the app runs fully without it using the mock provider. Database is SQLite at `prisma/dev.db`.

## Tech Stack

- Next.js 15 (App Router), React 19, TypeScript
- Vercel AI SDK (`ai`, `@ai-sdk/anthropic`, `@ai-sdk/react`)
- Prisma 6 + SQLite
- Tailwind CSS v4, shadcn/ui, Radix UI
- Monaco Editor, Babel Standalone (in-browser JSX transform)
- Vitest + jsdom for tests
