# Frontend

SvelteKit chat app in `web/frontend`: strict TypeScript, Tailwind 4, Bun, Svelte 5
runes, `@sveltejs/adapter-cloudflare`. `src/routes/+layout.ts` sets `ssr = false`, so
the UI is client-rendered and can rely on browser storage and `AbortController`.

## Configuration

`PUBLIC_API_BASE_URL` (default `http://localhost:8080`) is read in
`src/lib/api/client.ts`. The base URL can also be injected at runtime as
`globalThis.__PETAL_API_BASE__`, which is useful for a deployed Worker. A trailing
slash is stripped in both cases. `frontend/.env.example` contains the variable.

The UI loads the model list from `GET /api/models` into `modelsStore`
(`src/lib/stores/models.svelte.ts`). Only entries with `available: true` can be
selected; the first available model becomes the default. If the list cannot be loaded,
the store keeps `status: 'error'` with an error code and message.

## API client and SSE parsing

`src/lib/api/client.ts`:

- `fetchModels(signal?)` validates the response shape (`id`, `name`, `parameters`,
  `contextTokens`, `available`) and maps network/HTTP failures to `ApiError`.
- `streamChat(request, handlers, signal?)` POSTs the chat request, treats an aborted
  fetch as the outcome `'aborted'`, and consumes the event stream.
- `start` triggers `onStart(requestId)`, each `delta` triggers `onDelta(text)`, `done`
  resolves to `'done'`, and `error` throws an `ApiError` carrying the server's code.
- Non-OK HTTP responses extract `error.code` from the JSON body.

`src/lib/api/sse.ts` implements the parser by hand: `SSEParser` buffers chunks, splits
blocks on `\n\n` or `\r\n\r\n`, understands `event:`/`data:` fields and comment lines,
and `consumeSSEStream` reads the `ReadableStream` with a `TextDecoder` in streaming
mode. `src/lib/api/types.ts` defines the request/response types, `ApiError` and
`friendlyMessage(code)` which maps codes such as `not_configured`, `rate_limited`,
`empty_response`, `network` or `stream_error` to user-facing text.

The current request payload is `{ model, messages, max_tokens: 512 }`; roles are
`user` and `assistant`. Temperature is left to the backend default.

## Local storage

`src/lib/storage/` abstracts the key-value store behind `KeyValueBackend`
(`get`/`set`/`remove`). `openStorage()` probes `localStorage`; if it is unavailable or
the probe throws, the app falls back to a non-persistent `MemoryBackend`, and the UI
flags that history will not be kept.

| Key | Content |
| --- | --- |
| `petal:conversations` | `{"version":1,"conversations":[...]}` |
| `petal:schema-version` | Schema version as a string (`1`) |

`StoredConversation` holds `id`, `title`, `createdAt`, `updatedAt`, `modelId` and
messages. `StoredMessage` holds `id`, `role`, `content`, `createdAt`, and optional
`status` (`complete`, `aborted`, `error`), `modelId` and `errorCode`.

`conversations.ts` handles loading, saving, clearing and migration: older shapes
(bare arrays or `{ conversations: [...] }`) and older schema versions are normalized,
invalid entries are dropped, missing IDs are regenerated, and legacy assistant
messages are marked `complete`. A JSON parse failure is surfaced as `corrupted: true`
rather than crashing the app. Writes can fail on quota; `conversationsStore.persistent`
then becomes `false`. The title is derived from the first user message (up to 48
characters, with a 80-character cap on renamed titles).

`src/lib/stores/conversations.svelte.ts` owns the in-memory list, the active
conversation, sorting by `updatedAt`, create/rename/delete, and message updates. The UI
is dark-only: the black, white and flower-yellow palette lives in `src/routes/layout.css`,
and `src/lib/components/GradientBlinds.svelte` renders the animated blind backdrop.
Markdown answers are rendered with `marked` + DOMPurify in
`src/lib/markdown/render.ts`.

## Generation lifecycle

`src/lib/chat/generation.svelte.ts` coordinates a single generation at a time (a
second send is ignored while a controller exists):

1. `sendMessage` appends the user message and picks an available model.
2. `historyFor` walks the conversation backwards, skipping assistant messages in
   `error` or `aborted` state and stopping once `contextTokens * 4` characters have
   been collected.
3. An empty assistant placeholder is appended and the chosen model is recorded on it
   and on the conversation (`setConversationModel`). Because the tokenizer and
   context size differ per model, the model cannot change mid-generation.
4. An `AbortController` drives cancellation; `stopGeneration()` aborts it, and each
   `delta` appends text to the placeholder as long as the signal is not aborted.
5. On completion the message is marked `complete`; an empty successful response is
   marked `error` with `empty_response`; aborts become `aborted`; `ApiError` codes and
   unexpected failures become `error` with a code. The active controller is cleared
   in `finally`.

`retryLastGeneration` drops trailing assistant messages and restarts the stream. The
UI components live in `src/lib/components/` (sidebar, conversation list, messages,
prompt bar) with shadcn-svelte/bits-ui primitives under `components/ui/`.

## Checks

```sh
bun install
bun run dev        # http://localhost:5173
bun run check      # svelte-kit sync + svelte-check
bun run lint       # prettier --check + eslint
bun run test       # vitest run
bun run build      # Cloudflare Workers build
bun run format     # prettier --write
```

`frontend/.npmrc` sets `engine-strict=true`: installation fails with an older Bun or
Node version.
