# Antigravity Project Instructions — VisaVoyage AI

## Project architecture
- This repository is an npm-workspaces project with `frontend/` (React, Vite, TypeScript) and `backend/` (Express, TypeScript, ESM).
- Keep browser code and server code separated. Never move Gemini API keys, Supabase service-role credentials, or privileged operations into the frontend.
- The backend requires Node.js 20 or newer. Follow the existing workspace boundaries and conventions.

## Commands
- Install dependencies: `npm run install:all` (or `npm install` at the workspace root).
- Run both applications: `npm run dev`.
- Build both workspaces: `npm run build:all`.
- Build only the frontend: `npm run build:frontend`.
- Build only the backend: `npm run build:backend`.
- Run backend tests: `npm test` from the repository root.
- Do not run `db:push`, `db:reset`, or other database-changing commands without explicit user approval.

## Environment and security
- Use the relevant `.env.example` files as templates. Never read, print, copy into prompts, commit, or expose real `.env` values.
- Frontend variables prefixed with `VITE_` are public browser configuration; never put private keys or service-role credentials in them.
- Keep `GEMINI_API_KEY` and Supabase service-role credentials on the backend only.
- Do not weaken authentication, authorization, validation, rate limiting, security headers, or Supabase Row Level Security.
- Do not add secrets to CI, source files, logs, screenshots, or test fixtures.

## Change workflow
- Start with a read-only audit. Report findings and the exact proposed file allowlist before editing.
- Wait for explicit approval before implementation. Modify only approved files; preserve unrelated user changes.
- Do not deploy, change hosting configuration, run migrations, reset databases, or alter production data without separate explicit approval.
- After approved changes, report changed paths, commit/PR references, SHA-256 hashes where locally available, and tests/builds actually run. Never claim an unrun check passed.
- Prefer the smallest targeted change. Do not reformat or refactor unrelated code.
