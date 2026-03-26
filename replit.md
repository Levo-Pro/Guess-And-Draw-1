# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **WebSocket**: ws (real-time drawing sync)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server (+ WebSocket)
│   └── draw-and-guess/     # React + Vite frontend game
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (single workspace package)
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## Application: Draw & Guess

A real-time multiplayer draw-and-guess game where:

1. Players create or join a room (with a 6-char room code)
2. Each player types a secret theme/word
3. Players draw the theme their partner submitted
4. Real-time drawing sync via WebSocket at `/ws`
5. The other player watches live and guesses the word
6. Points for correct guesses

### Game Flow (Status Machine)
- `waiting` → `theme_submission` → `drawing` → (guessing is frontend-only) → `finished`

### Key Routes
- `POST /api/rooms` — create a room
- `GET /api/rooms/:code` — get room state
- `POST /api/rooms/:code/join` — join a room
- `POST /api/rooms/:code/start` — start game (host only)
- `POST /api/rooms/:code/theme` — submit a drawing theme
- `POST /api/rooms/:code/guess` — submit a guess
- `WS /ws?roomCode=&playerId=` — real-time drawing and game state

### Database Schema
- `rooms` table: stores game room state including players as JSONB

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages that define it
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server with WebSocket support. Routes live in `src/routes/` and use `@workspace/api-zod` for request and response validation and `@workspace/db` for persistence.

- Entry: `src/index.ts` — reads `PORT`, creates HTTP server, initializes WebSocket
- App setup: `src/app.ts` — mounts CORS, JSON/urlencoded parsing, routes at `/api`
- WebSocket: `src/lib/websocket.ts` — handles `/ws` connections for drawing sync
- Game logic: `src/lib/gameLogic.ts` — room/player management helpers
- Routes: `src/routes/rooms.ts` — all game endpoints

### `artifacts/draw-and-guess` (`@workspace/draw-and-guess`)

React + Vite frontend. Pages: Home, Lobby, Theme (submit word), Draw (canvas), Guess, Results.

- WebSocket integration via `src/hooks/use-game-ws.ts`
- Player identity persisted in localStorage
- Drawing canvas in `src/components/canvas-board.tsx`

### `lib/db` (`@workspace/db`)

Database layer using Drizzle ORM with PostgreSQL.

- `src/schema/rooms.ts` — rooms table with JSONB players column

Production migrations are handled by Replit when publishing. In development, we just use `pnpm --filter @workspace/db run push`.

### `lib/api-spec` (`@workspace/api-spec`)

OpenAPI 3.1 spec. Run codegen: `pnpm --filter @workspace/api-spec run codegen`
