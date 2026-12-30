# Backend

Go standard library HTTP API (`github.com/GautierP/web/backend`). It exposes three
routes, validates chat requests, and streams generation over SSE through an
[`inference.Provider`](inference.md#the-provider-seam).

## Routes

| Route | Method | Response |
| --- | --- | --- |
| `/api/health` | GET | `{"status":"ok"}` |
| `/api/models` | GET | `{"models":[{ "id", "name", "parameters", "contextTokens", "available" }]}` |
| `/api/chat` | POST | `text/event-stream` generation stream |

The registry in `backend/internal/models/models.go` currently contains one entry:
`petal-1-150m`, displayed as `Petal 1 150M`, 150M parameters. Petal 1 has a native
2048-token context; the registry entry still advertises 512 context tokens and should
be updated to 2048 to match the model. `available` is reported as `true` for local
development; it does not imply a real inference backend is connected.

## POST /api/chat

Request body (unknown fields are rejected by `DisallowUnknownFields`):

```json
{
  "model": "petal-1-150m",
  "messages": [{ "role": "user", "content": "..." }],
  "max_tokens": 512,
  "temperature": 0.7
}
```

- `messages` uses only the roles `user` and `assistant`; every other role is rejected.
- `max_tokens` is optional, clamped to `1..MAX_TOKENS`, and defaults to `MAX_TOKENS`.
- `temperature` is optional, clamped to `0..2`, and defaults to `1`.
- The body is limited to `MAX_BODY_BYTES`; exceeding it is `invalid_request` with HTTP 413.
- Messages cannot be empty or more than `MAX_MESSAGES`; each message must be non-empty
  and at most `MAX_MESSAGE_CHARS` characters (counted in runes). The total history is
  limited to `contextTokens * 4` characters (2048 with the current registry value of
  512, 8192 once it advertises the model's 2048-token context).

Validation errors are JSON with HTTP 400 (429 for rate limiting):

```json
{ "error": { "code": "invalid_messages", "message": "message too long" } }
```

Codes: `invalid_request`, `invalid_messages`, `unknown_model`, `rate_limited`.

### SSE stream

Headers: `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache`,
`X-Accel-Buffering: no`. Every event is JSON and flushed immediately.

```text
event: start
data: {"requestId":"a1b2..."}

event: delta
data: {"text":"fragment"}

event: done
data: {"finishReason":"stop"}
```

or, on failure:

```text
event: error
data: {"code":"not_configured","message":"No inference backend is configured for this model."}
```

`start` carries an 8-random-byte hex request ID used in logs. `delta` events are
produced as the provider emits text. A normal finish emits `done`; a provider returning
`ErrNotConfigured` emits `error` with code `not_configured`; any other failure emits
`generation_failed`. Client cancellation or the `REQUEST_TIMEOUT_SECONDS` deadline
stops the stream without an error event and is logged. The whole generation runs under
a `context.WithTimeout` derived from the request context.

## Middleware

`httpapi.Server.Handler()` wraps the routes with panic recovery and then CORS.

- **CORS** (`internal/middleware/cors.go`): exact-origin match against
  `CORS_ALLOWED_ORIGINS` (comma-separated, trailing slashes trimmed), allows
  `GET, POST, OPTIONS` with `Content-Type`, sets `Vary: Origin`, answers preflight
  with 204.
- **Rate limiter** (`internal/middleware/ratelimit.go`): in-memory token bucket keyed
  by client IP, with capacity `RATE_LIMIT_BURST` and refill `RATE_LIMIT_PER_SECOND`.
  Buckets idle for more than an hour are pruned once more than 10 000 exist. It is
  per-process and does not protect multiple instances.
- **Recovery** (`internal/middleware/recover.go`): logs panics instead of crashing the
  server.

## Environment variables

Read in `backend/internal/config/config.go`; `backend/.env.example` provides a starting
point (note that it sets `MAX_BODY_BYTES=262144`, while the code default is 1 MiB).

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8080` | Listening port |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Allowed origins, comma-separated |
| `INFERENCE_PROVIDER` | empty | `fake` for the test provider; other values fall back to unconfigured |
| `RUNPOD_API_KEY` | empty | Secret, never exposed to the client or in logs |
| `MAX_BODY_BYTES` | 1 MiB | Maximum JSON body size |
| `MAX_MESSAGES` | 64 | Maximum messages per request |
| `MAX_MESSAGE_CHARS` | 8000 | Maximum characters per message |
| `MAX_TOKENS` | 512 | Upper bound for `max_tokens` |
| `REQUEST_TIMEOUT_SECONDS` | 120 | Maximum duration of a generation |
| `RATE_LIMIT_BURST` | 20 | Initial bucket size per client IP |
| `RATE_LIMIT_PER_SECOND` | 0.5 | Token refill rate per client IP |

`selectProvider` in `backend/main.go` maps `fake` to `inference.Fake` (25 ms per
fragment) and everything else to `inference.Unconfigured`. The value `runpod` is
reserved for the future adapter; today it also resolves to `Unconfigured`.
