# Web

Web interface for chatting with Petal 1 (`petal-1-150M`). Two independent projects in a
single git repository:

- `frontend/` — SvelteKit app (TypeScript, Tailwind 4, Bun), targeting Cloudflare Workers;
- `backend/` — Go standard library HTTP API, SSE chat, routed to an inference provider.

Conversations stay in the browser's `localStorage`: no database or accounts in v1. Real
inference is not wired up yet — without `INFERENCE_PROVIDER=fake`, `/api/chat` emits a
single `error` SSE event (`not_configured`). See [Inference](inference.md).

Source repository: [github.com/GautierPicon/web](https://github.com/GautierPicon/web).
It is independent of the lab repositories: no editable path dependency on
[Mini-LLM](../Mini-LLM/README.md) and no shared tooling with
[Petal-CLI](../Petal-CLI/README.md).

## Pages

| Page                              | Content                                                                  |
| --------------------------------- | ------------------------------------------------------------------------ |
| [Architecture](architecture.md)   | Request flow, responsibilities, deployment, data ownership, secrets       |
| [Backend](backend.md)             | Routes, SSE contract, validation, environment variables, middleware       |
| [Frontend](frontend.md)           | API client, SSE parsing, stores, local storage, generation lifecycle      |
| [Inference](inference.md)         | Provider seam, current fake/unconfigured state, RunPod work, limitations  |

## Quickstart

Prerequisites: [Bun](https://bun.sh) 1.4+ and Go 1.27 (module
`github.com/GautierP/web/backend`).

Backend (from `web/backend`, port 8080 by default):

```sh
INFERENCE_PROVIDER=fake go run .   # test mode: simulated token-by-token stream
```

Frontend (from `web/frontend`):

```sh
bun install
bun run dev        # http://localhost:5173
```

The backend's CORS allows `http://localhost:5173` by default. The frontend reaches the
API at `PUBLIC_API_BASE_URL` (`http://localhost:8080` by default). The full list of
variables is in [Backend](backend.md#environment-variables) and
[Frontend](frontend.md#configuration).

## Checks

```sh
cd backend && go test ./... && go vet ./... && go build ./...
cd frontend && bun run check && bun run lint && bun run test && bun run build
```

## Project layout

```
web/
├── README.md              short quickstart (the details live here)
├── backend/
│   ├── main.go            server setup, provider selection, graceful shutdown
│   └── internal/
│       ├── config/        environment variables → Config
│       ├── httpapi/       /api/health, /api/models, /api/chat, SSE writing
│       ├── inference/     Provider interface, Unconfigured, Fake
│       ├── models/        model registry (petal-1-150m)
│       └── middleware/    CORS, in-memory rate limiter, panic recovery
└── frontend/
    ├── src/
    │   ├── routes/        +layout (ssr = false), +page, layout.css
    │   └── lib/
    │       ├── api/       HTTP client, SSE parser, types and error messages
    │       ├── chat/      send, cancel, retry, assistant placeholder
    │       ├── components/ sidebar, messages, prompt bar + UI primitives
    │       ├── markdown/  answer rendering
    │       ├── storage/   localStorage backend, conversations, types
    │       └── stores/    conversations, models, settings ($state)
    └── vite.config.ts     SvelteKit + Tailwind + adapter-cloudflare
```
