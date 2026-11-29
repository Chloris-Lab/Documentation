# Inference

The web app has no real generation yet. The Go API talks to a provider interface; two
implementations exist today, and neither calls a model.

## The provider seam

`backend/internal/inference/provider.go` defines:

```go
type Provider interface {
    Name() string
    Stream(ctx context.Context, req Request, emit func(text string) error) error
}
```

`Request` contains the model ID, the messages, `MaxTokens` and `Temperature`. The
provider emits text fragments through `emit`; the HTTP layer turns them into `delta`
SSE events. Returning `nil` produces `done`, `ErrNotConfigured` produces an `error`
event with code `not_configured`, and any other error produces `generation_failed`.
Cancellation flows through `ctx`: the provider should stop promptly when it is done.

`selectProvider` in `backend/main.go` chooses the implementation from
`INFERENCE_PROVIDER`:

| Value | Provider | Behaviour |
| --- | --- | --- |
| unset / empty | `Unconfigured` | Returns `ErrNotConfigured` immediately |
| `fake` | `Fake` | Emits a fixed sequence of text fragments with a 25 ms delay |
| `runpod` | `Unconfigured` | Reserved for the future adapter; not implemented |
| other | `Unconfigured` | Logs a warning and falls back |

`Fake` is only a development harness: it echoes a truncated last user message and
states that the real engine is not wired up. It respects context cancellation so the
whole streaming, progressive rendering and stop-button path can be tested without a
model.

## Connecting RunPod

The adapter belongs in `backend/internal/inference`, behind the same `Provider`
interface; the HTTP layer and the frontend should not need to change. `RUNPOD_API_KEY`
is already read into `backend/internal/config.Config` and must stay server-side: never
send it to the browser and never log it.

The information still missing before an adapter can be written:

- the RunPod worker/endpoint protocol: endpoint address, authentication and the exact
  request/response format;
- how the provider streams tokens back to the client (the current SSE path assumes
  fragments delivered through `emit`);
- engine parameters that should be accepted or fixed (token limit, temperature,
  stop conditions);
- provider-side cancellation semantics, so stopping a generation frees the worker;
- endpoint topology: single endpoint, load-balanced endpoints, or a pod with SSH/file
  transfer — the last two require `runpodctl` or the Runpod console, not the Go API.

Once those are known, add the implementation, extend `selectProvider`, and document
the new variable(s) in [Backend](backend.md#environment-variables). The model ID sent
to the provider is the one registered in `internal/models/models.go`.

## Known limitations

- No real generation: without `INFERENCE_PROVIDER=fake`, `/api/chat` ends with a single
  `error` event (`not_configured`) and the UI displays it cleanly.
- The rate limiter is in-memory and per process: it does not protect multiple backend
  instances.
- Conversations are local to the browser, can be cleared by the user, and are not
  encrypted. Sent text is stored client-side only; the backend keeps no conversations.
- Public abuse protection (Turnstile, quotas, durable rate limiting) must be addressed
  before exposing the app publicly.
- The model list marks `petal-1-150m` as available for local development even though
  no inference backend is connected.
