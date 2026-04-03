# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run start        # Start production server
npm run lint         # ESLint
npm run test         # Run all Vitest tests
npm run setup        # First-time setup: install + Prisma generate + migrations
npm run db:reset     # Force-reset and re-migrate the database
```

Run a single test file: `npx vitest run src/__tests__/path/to/test.ts`

Environment: copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`. Without it, the app falls back to a mock component generator.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in chat; Claude generates them via streaming tool calls into a **virtual file system** (no disk writes). The generated files are compiled client-side (Babel) and rendered in a sandboxed iframe.

### Request Flow

1. User sends chat message → `ChatContext` (`lib/contexts/chat-context.tsx`) calls `/api/chat`
2. `/api/chat/route.ts` streams Claude responses using Vercel AI SDK `streamText()` with up to 40 tool call steps
3. Claude calls `str_replace_editor` (create/edit files) and `file_manager` (rename/delete) tools
4. Tool calls are dispatched in `FileSystemContext` (`lib/contexts/file-system-context.tsx`), which mutates the in-memory `VirtualFileSystem` (`lib/file-system.ts`)
5. `PreviewFrame` (`components/preview/PreviewFrame.tsx`) detects file system changes, transforms JSX with Babel + import maps, and reloads the iframe

### Key Abstractions

- **VirtualFileSystem** (`lib/file-system.ts`): In-memory tree of files/dirs; serialized to JSON for DB persistence. All AI file operations target this, never the real disk.
- **FileSystemContext** (`lib/contexts/file-system-context.tsx`): React Context that owns VFS state and executes AI tool calls.
- **ChatContext** (`lib/contexts/chat-context.tsx`): Wraps Vercel AI SDK `useChat`; passes the serialized file system with each message; persists anonymous work in localStorage.
- **JSX Transformer** (`lib/transform/jsx-transformer.ts`): Client-side Babel transform + ESM import map for running generated code in the browser without a bundler.
- **AI Provider** (`lib/provider.ts`): Returns either the real Anthropic client or a `MockLanguageModel` when `ANTHROPIC_API_KEY` is absent.

### AI Tool System

Two tools are registered in `/api/chat/route.ts`:
- `str_replace_editor` — `create`, `str_replace`, `insert`, `view` operations on files
- `file_manager` — `rename`, `delete` operations

The system prompt (`lib/prompts/generation.tsx`) instructs Claude to use `/App.jsx` as the entry point, use Tailwind CSS, and use `@/` import aliases. Prompt caching (Anthropic ephemeral) is applied to the system prompt.

### Auth & Persistence

- JWT-based sessions via `jose` + `bcrypt` (server actions in `src/actions/`)
- Prisma + SQLite (`prisma/dev.db`): `User` and `Project` models; `Project.data` stores the serialized VFS, `Project.messages` stores chat history
- Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`

### Path Aliases

`@/*` maps to `src/*` (configured in `tsconfig.json` and `components.json`).

### UI Layout

`src/app/main-content.tsx` renders a resizable three-panel layout:
- Left: `ChatInterface` (message list + input)
- Right top: `PreviewFrame` (iframe sandbox)
- Right bottom: `CodeEditor` (Monaco) + `FileTree`

Shadcn/ui components live in `src/components/ui/`. Tailwind CSS v4 is used throughout.

## Code Style

Use comments sparingly — only for complex or non-obvious logic.
