# aetherstate-final

A TypeScript web application with an Express bridge server, an MCP (Model Context Protocol) server, and a Postgres-backed data layer with CRDT-based state (Automerge).

## What's inside

- `src/bridge/` — the bridge server (`server.ts`) and database migration runner (`migrate.ts`).
- `src/mcp/` — the MCP server.
- `client/index.html` — the web client entry point.
- `sql/001_init.sql` — initial database schema.

## Tech

TypeScript, Express, Postgres (`pg`), Redis, WebSockets (`ws`), JSON Web Tokens, Zod validation, Automerge, OpenAI SDK. Tooling: `tsx`, `concurrently`.

## Run

```sh
npm install
npm run migrate   # apply the SQL schema
npm run dev       # runs the bridge and MCP servers together
```

`npm run bridge` and `npm run mcp` start the two servers individually.

## Status

Functional prototype. This is the "final" snapshot of the aetherstate experiments.
