# client-ollama — developer guide

Status: draft. Generated for org-wide developer automation; review before converting the PR.

## Purpose

Typed Ollama client (Embed/Generate/ProbeReady) over the official SDK, built on the instrumented `client-http.Client`. The package has no config of its own — Label/BaseURL live on the injected `client-http.Client`.

## Core types

| Entity | Role |
| --- | --- |
| `Client` | typed Ollama wrapper; holds `*clienthttp.Client` and `*ollamaapi.Client`; created via `NewResource`, zero value useless without Inject/StandBy |
| `NewResource` | `ResourceFactory` implementation; returns empty `&Client{}` |
| `Deps` / `Inject` | `Deps() []any{(*clienthttp.Client)(nil)}` — single dependency marker; `Inject` stores the pointer, no computation; order of Inject = order of registration |
| `StandBy` | parses BaseURL → `ollamaapi.NewClient(base, HTTPClient())`; always returns nil-cleanup |
| `Embed` | `Embed(ctx, model, text string) ([]float32, error)` — POST /api/embed, returns Embeddings[0] |
| `Generate` | `Generate(ctx, model, prompt string, schema json.RawMessage) (string, error)` — non-streaming; schema semantics: nil = text, `"json"` = arbitrary valid JSON, JSON Schema = strict structure |
| `ProbeReady` | `ProbeReady(ctx) error` — api.Heartbeat (HEAD /); duck-typing for ops/probe |

## Usage

Catalog declaration:

```go
type catalog struct {
    OllamaHTTP *clienthttp.Client   `ecfg:"OLLAMA"` // Configurable
    Ollama     *clientollama.Client // ResourceFactory, no tag
}
```

Environment variables (PREFIX = Pipeline.EnvPrefix, default "APP"):

```
<PREFIX>_OLLAMA_LABEL=<label>
<PREFIX>_OLLAMA_BASE_URL=<url>
```

Operations:

```go
vec, err := catalog.Ollama.Embed(ctx, "nomic-embed-text", "text to embed")
text, err := catalog.Ollama.Generate(ctx, "llama2", "prompt", nil)           // text mode
jsonOut, err := catalog.Ollama.Generate(ctx, "llama2", "prompt", []byte(`"json"`)) // JSON mode
```

## Rules

1. Catalog has two entries: `client-http` as Configurable (with `ecfg` tag) and `client-ollama` as ResourceFactory (no tag).
2. Pick the schema per Generate call: nil for text, `"json"` for unstructured valid JSON, a JSON Schema object for strict output.
3. Non-streaming `Generate` has guards: expects exactly one NDJSON line; errors on empty response; errors on `done_reason == "length"` (truncated response is unparseable fragment for structured-JSON).
4. Call business methods after `StandBy`; before that they return error "not started", never panic.
5. Metrics/tracing inherit from `client-http`: otel spans, `http_client_request_duration_seconds` histogram.
6. Use `ProbeReady` for ops readiness checks; it is API-specific, `client-http` does not know what "up" means for this API.

## Integration

- Implements `app.ResourceFactory` and `runner.StandBy` (compile-time assertions present).
- `StandBy` always returns nil-cleanup function.
- `sdi.Resolve` calls `Inject` in registration order (not by Deps graph); `StandBy` runs after full Resolve, before concurrent Start.
- Dependencies (non-test code): `ollama/ollama` v0.33.1 (SDK), `omcrgnt/app` v0.24.1, `omcrgnt/client-http` v0.1.0, `omcrgnt/runner` v0.24.0.
