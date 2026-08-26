# Gemini Python Assistant

An independent FastAPI web assistant that sends chat messages to Google's Gemini API.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Python app: `cd gemini-python-app && pip install -r requirements.txt && uvicorn app.main:app --reload`
- Required secret for the Python app: `GEMINI_API_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `gemini-python-app/app/config.py` — environment-backed settings
- `gemini-python-app/app/gemini_client.py` — official Gemini SDK integration
- `gemini-python-app/app/main.py` — FastAPI routes and browser entry point
- `gemini-python-app/app/templates/` and `gemini-python-app/app/static/` — web interface
- `gemini-python-app/README.md` — setup and API usage

## Architecture decisions

- The Gemini API key is read only from `GEMINI_API_KEY`; it is never committed or returned by health checks.
- The Python app is standalone so its dependencies and runtime remain independent from the existing TypeScript workspace.
- The official `google-genai` SDK is isolated behind `GeminiClient`, keeping API details out of route handlers.

## Product

The app provides a browser chat interface, a health/configuration endpoint, conversation history support, and clear setup errors when the secret is missing.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

_Populate as you build — sharp edges, "always run X before Y" rules._

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
