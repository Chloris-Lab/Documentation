# Architecture

The web project is a thin browser client in front of a Go API. The API owns no state and
delegates generation to a pluggable provider.

```
┌────────────────────────── browser ───────────────────────────┐
│  frontend/ — SvelteKit, ssr = false                           │
│  stores ($state) + localStorage (conversations, theme)        │
│  lib/api/client.ts → fetch + lib/api/sse.ts → events           │
└──────────────────┬────────────────────────┬───────────────────┘
                   │ GET /api/models        │ POST /api/chat (SSE)
                   ▼                        ▼
┌──────────────────────────────────────────────────────────────┐
│  backend/ — net/http (stdlib)                                 │
│  middleware: recovery → CORS                                  │
│  httpapi: validate request → Provider.Stream → SSE events     │
└──────────────────────────┬───────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  inference.Provider                                           │
│  Unconfigured  |  Fake (dev)  |  RunPod adapter (not yet)     │
└──────────────────────────────────────────────────────────────┘
```

## Responsibilities

| Layer | Owns | Does not own |
| --- | --- | --- |
| `frontend/` | Conversation UI, client-side history, model selection, SSE parsing, cancellation | Inference, weight loading, secrets |
| `backend/httpapi` | HTTP routes, request validation, SSE framing, error codes | Prompt formatting, model execution, persistence |
| `backend/inference` | The `Stream(ctx, req, emit)` contract | HTTP details |
| Future provider | Calling the real engine and emitting text fragments | Browser or API concerns |

The frontend never talks to an inference service directly: it only knows the Go API.
The Go API never reimplements model inference — it calls a `Provider` selected at
startup in `backend/main.go` (`selectProvider`). See [Inference](inference.md).

## Deployment

- The frontend is built with `@sveltejs/adapter-cloudflare` and targets Cloudflare
  Workers. `src/routes/+layout.ts` sets `ssr = false`: the app is client-rendered,
  which is what makes browser `localStorage` and the `AbortController` lifecycle
  straightforward.
- The API is configured with `PUBLIC_API_BASE_URL` on the client side. In local
  development it defaults to `http://localhost:8080`, and the dev server runs on
  `http://localhost:5173`, which is the default allowed CORS origin.
- The backend is a plain Go binary (`PORT`, default `8080`) with JSON logs to stdout,
  graceful shutdown on SIGINT/SIGTERM, and a 10 s header read timeout.

## Data ownership

There is no database, no account and no server-side conversation store. The browser
keeps conversations and the chosen theme under `petal:*` keys; the backend receives the
whole message history in each `/api/chat` request and discards it afterwards. This is
documented in detail in [Frontend](frontend.md#local-storage) and
[Backend](backend.md#post-apichat).

Because the tokenizer and context size belong to the model, the model is chosen from
`GET /api/models` and fixed when a generation starts. Switching models mid-generation
is not supported; the chosen model is recorded on the assistant message and on its
conversation. See [Frontend](frontend.md#generation-lifecycle).

## Secrets and trust boundary

`RUNPOD_API_KEY` is read only by the backend configuration
(`backend/internal/config/config.go`) and must never be exposed to the client or
written to logs. The browser receives only model metadata and generated text.
The in-memory rate limiter applies per client IP; it is not shared between instances
and is not a public abuse protection. See [Backend](backend.md#middleware) and
[Inference](inference.md#known-limitations).

## Relationship to the lab

`web/` is a separate git repository (`GautierPicon/web`) and is not part of the
workspace's sibling-repo path assumptions: it does not import Mini-LLM or Petal-CLI.
The model it advertises (`petal-1-150m`) is the Petal 1 release trained by
[Mini-LLM](../Mini-LLM/README.md); connecting real generation will mean adding a
provider that reaches an inference deployment of that model. Until then the web app
is a UI and streaming harness only.
