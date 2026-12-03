# mlai-proxy

A lightweight local proxy that exposes an OpenAI-compatible API backed by the
ML AI Code platform. It manages short-lived access tokens automatically, so
clients such as 9Router, Cursor, or any OpenAI SDK can use a stable base URL
and API key without manual token rotation.

> **Disclaimer:** This is an unofficial, community-built tool. It is not
> affiliated with, endorsed by, or supported by ML AI. It uses credentials from
> your own account and is provided as-is, without warranty. You are responsible
> for complying with the platform's terms of service.

---

## Overview

The ML AI Code platform issues access tokens that expire after approximately
12 hours. Most OpenAI-compatible clients store API keys statically, which makes
direct integration impractical. This proxy solves that problem by acting as a
local gateway:

- Clients authenticate against the proxy using a **static API key** generated
  on first run.
- The proxy obtains, caches, and refreshes ML AI Code access tokens in the
  background.
- Requests and streaming responses are forwarded transparently to the upstream
  OpenAI-compatible endpoint.

```
Client (9Router, SDK, etc.)
        │  Authorization: Bearer mlp_...
        ▼
mlai-proxy (127.0.0.1:8899)
        │  Authorization: Bearer mlrun_...  (managed automatically)
        ▼
https://code.ml.ai/api/model/v1
```

---

## Features

- OpenAI-compatible `POST /v1/chat/completions` endpoint
- Streaming (SSE) and non-streaming responses
- Tool calling and reasoning content passthrough
- Automatic token refresh before expiry and on `401` responses
- Budget-aware refresh: a new run starts automatically near the token budget
- Live usage and remaining-budget reporting via `GET /v1/usage`
- Per-model token caching, persisted across restarts
- Static proxy API key with optional regeneration (applied immediately)
- Health check and readiness diagnostics
- Standard library only — no third-party dependencies

---

## Requirements

- Python 3.8 or newer
- A valid ML AI Code account
- A device token, obtained by running `mlai login` once on any machine (the
  `mlai` CLI itself is optional for running the proxy; see
  [Fresh VPS setup](#fresh-vps-setup))

---

## Installation

```bash
git clone <your-repository-url> mlai-proxy
cd mlai-proxy
install -m 0755 mlai-proxy "$HOME/.local/bin/mlai-proxy"
```

Ensure `$HOME/.local/bin` is on your `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Quick start

```bash
mlai-proxy doctor     # verify prerequisites
mlai-proxy            # start the proxy
```

On first start, the proxy creates a configuration file and prints the base URL
and API key:

```
[20:10:06] mlai CLI : /root/.mlai/bin/mlai
[20:10:06] Device token : ok (/root/.mlai/.device-token, exp 2027-03-03 03:27)
[20:10:06] mlai-proxy 1.0 listening on http://127.0.0.1:8899
[20:10:06] Base URL : http://127.0.0.1:8899/v1
[20:10:06] API key  : mlp_your_generated_key
[20:10:06] Model    : pixis-opus (default) | pixis, pixis-opus, pixis-sol, ml-ai-forge
[20:10:06] Folder   : /root
```

Configure your client with:

| Field    | Value                        |
|----------|------------------------------|
| Base URL | `http://127.0.0.1:8899/v1`   |
| API Key  | Output of `mlai-proxy key`   |
| Model    | `pixis-opus` (see [Models](#models)) |

### Running in the background

```bash
setsid nohup mlai-proxy > "$HOME/.mlai-proxy/proxy.log" 2>&1 < /dev/null &
```

---

## Configuration

Configuration is stored in `~/.mlai-proxy/config.json` and created
automatically on first run.

| Key             | Default        | Description                                     |
|-----------------|----------------|-------------------------------------------------|
| `host`          | `127.0.0.1`    | Listen address                                  |
| `port`          | `8899`         | Listen port                                     |
| `api_key`       | generated      | Static API key expected from clients            |
| `default_model` | `pixis-opus`   | Model used when the request omits `model`       |
| `folder`        | `~`            | Project folder used for upstream run binding    |

Values can be overridden at startup:

```bash
mlai-proxy --host 0.0.0.0 --port 9000 --model pixis --folder /path/to/project
```

### Environment variables

| Variable            | Description                                                        |
|---------------------|--------------------------------------------------------------------|
| `MLAI_HOME`         | Directory containing `.device-token` (default: `~/.mlai`)          |
| `MLAI_PROXY_HOME`   | Directory for proxy state files (default: `~/.mlai-proxy`)         |
| `MLAI_DEVICE_TOKEN` | Device token provided inline; takes precedence over the token file |
| `MLAI_BUDGET_REFRESH_RATIO` | Fraction of the run budget that triggers a new run (default: `0.9`) |

---

## Fresh VPS setup

The proxy requires a device token, not the `mlai` CLI binary. Two options are
available when deploying to a new machine.

### Option A: Log in on the new machine (recommended)

```bash
curl -fsSL https://code.ml.ai/cli/install.sh | sh
mlai login
mlai-proxy doctor
mlai-proxy
```

### Option B: Reuse an existing device token

```bash
scp old-host:~/.mlai/.device-token new-host:~/.mlai/.device-token
chmod 600 ~/.mlai/.device-token
mlai-proxy doctor
mlai-proxy
```

Alternatively, provide the token inline without creating a file:

```bash
export MLAI_DEVICE_TOKEN="mlaid_..."
mlai-proxy
```

The device token identifies a specific device (it embeds a device ID and
label). Reusing it on another host is generally accepted because the platform
treats it as a bearer credential; however, this behavior is not guaranteed and
may change. Use Option A if you need a distinct device identity.

### Diagnostics

`mlai-proxy doctor` reports the status of each prerequisite:

```
mlai-proxy doctor
------------------------------------------------------------
  [ok] Python 3.12.3
  [!]  mlai CLI not found (optional; required only for login/update).
  [ok] Device token: /root/.mlai/.device-token
       label=vultr device=991d9bfc… exp=2027-03-03 03:27 (89 days left)
  [ok] Server https://code.ml.ai — signed in as user@example.com
  [ok] Config proxy: /root/.mlai-proxy/config.json
  [ok] Token cache: 3 valid entries
  [ok] Port 8899 is already listening (proxy running?)
------------------------------------------------------------
READY.
```

The command exits with status `0` when the proxy is ready and `1` otherwise.

---

## Using with OpenAI-compatible clients

### 9Router

Add a provider of type **OpenAI Compatible** with the following settings:

| Setting  | Value                                              |
|----------|----------------------------------------------------|
| Base URL | `http://127.0.0.1:8899/v1`                         |
| API Key  | Output of `mlai-proxy key`                         |
| Model    | `pixis-opus`, `pixis`, `pixis-sol`, or `ml-ai-forge` |

If 9Router runs inside a container, `127.0.0.1` refers to the container itself.
Use `http://host.docker.internal:8899/v1` instead, or bind the proxy to
`0.0.0.0` with `mlai-proxy --host 0.0.0.0` and connect via the host IP.

### OpenAI Python SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8899/v1",
    api_key="mlp_...",  # output of `mlai-proxy key`
)

response = client.chat.completions.create(
    model="pixis-opus",
    messages=[{"role": "user", "content": "Hello"}],
)
print(response.choices[0].message.content)
```

### cURL

```bash
curl http://127.0.0.1:8899/v1/chat/completions \
  -H "Authorization: Bearer $(mlai-proxy key)" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "pixis-opus",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## API endpoints

| Method | Path                    | Authentication | Description                              |
|--------|-------------------------|----------------|------------------------------------------|
| GET    | `/health`               | No             | Service status, default model, models    |
| GET    | `/v1/models`            | Yes            | List available models                    |
| GET    | `/v1/usage?model=<id>`  | Yes            | Run budget, usage, and remaining tokens  |
| POST   | `/v1/chat/completions`  | Yes            | Chat completions (stream and non-stream) |

Authentication accepts either of the following headers:

```
Authorization: Bearer mlp_...
x-api-key: mlp_...
```

### Error responses

Errors follow the OpenAI error format:

```json
{
  "error": {
    "message": "Invalid API key",
    "type": "authentication_error",
    "code": "invalid_api_key"
  }
}
```

| Status | Code                        | Meaning                                      |
|--------|-----------------------------|----------------------------------------------|
| 400    | `unknown_model`             | Requested model is not available             |
| 401    | `invalid_api_key`           | Proxy API key is missing or incorrect        |
| 402    | `frontier_credits_required` | Model requires frontier credits              |
| 4xx/5xx| `upstream_error`            | Upstream returned an error (status forwarded)|
| 502    | `proxy_error`               | Internal proxy error                         |

---

## Models

The following models are available without frontier credits:

| ID            | Label         | Notes           |
|---------------|---------------|-----------------|
| `pixis-opus`  | Opus 5.5R     | Default         |
| `pixis`       | Pixis         |                 |
| `pixis-sol`   | GPT 6.1R Sol  |                 |
| `ml-ai-forge` | ML.ai Forge   | Text only       |

Frontier models require credits and are rejected with HTTP `402`:
`gpt-6-astra`, `grok-4.7`, `kimi-k3` (alias `mlai-coder`), `glm-5.3`,
`claude-sonnet-5.5`, `claude-fable-5.2`.

Model selection is bound to the upstream run. The proxy therefore requests a
separate token per model and caches it independently.

---

## How it works

1. The client sends a request authenticated with the static proxy API key.
2. The proxy selects the cached token associated with the requested model.
3. If no valid token exists, it starts an upstream run via
   `POST /api/laptop` (`action=start`) and stores the returned token.
4. Tokens are considered valid for 12 hours. A new token is requested
   automatically when fewer than 10 minutes remain.
5. Token usage is read from every response and accumulated in the cache. When
   usage reaches `MLAI_BUDGET_REFRESH_RATIO` (90% by default) of the run
   budget, the proxy verifies the counter via the upstream run status and
   starts a new run, which comes with a fresh budget.
6. If the upstream endpoint returns `401` (`run_token_invalid`) or `429`, the
   proxy obtains a fresh token and retries the request once.
7. Responses are forwarded unchanged, except that the `model` field is
   rewritten to match the model requested by the client.

### Token budget

Each run token carries a budget of 40,000,000 tokens (visible in the token
payload and in the upstream run status). A new run starts with a fresh budget.
The proxy exposes the live counter:

```bash
curl "http://127.0.0.1:8899/v1/usage?model=pixis-opus" \
  -H "Authorization: Bearer $(mlai-proxy key)"
```

```json
{
 "model": "pixis-opus",
 "runId": "ea48d36e-fa9c-4fc2-8d86-21bea0f2d95e",
 "budget": 40000000,
 "used": 833,
 "remaining": 39999167,
 "percent": 0.0021,
 "expires": 1796346710.99,
 "checkedAt": "2026-12-03T14:14:54Z"
}
```

Set `MLAI_BUDGET_REFRESH_RATIO` to adjust the refresh threshold, or to `1.0` to
disable proactive refreshes (the proxy will still refresh on expiry and `401`).

The proxy is threaded and serializes token creation with a lock, so concurrent
requests cannot create duplicate runs.

---

## State files

All state is stored under `~/.mlai-proxy` with restrictive permissions:

| File            | Mode | Purpose                                      |
|-----------------|------|----------------------------------------------|
| `config.json`   | 600  | Host, port, API key, default model, folder   |
| `tokens.json`   | 600  | Cached upstream tokens, keyed by model       |
| `projects.json` | 600  | Project identifiers, keyed by folder         |

---

## CLI reference

```
mlai-proxy [command] [options]

Commands:
  run        Start the proxy (default)
  doctor     Check prerequisites and connectivity
  config     Print a ready-to-use JSON configuration
  key        Print the proxy API key
  newkey     Generate and save a new proxy API key (applied immediately)
  models     List available and frontier models
  url        Print the proxy base URL

Options:
  --host <address>   Listen address (default: 127.0.0.1)
  --port <port>      Listen port (default: 8899)
  --model <id>       Default model (default: pixis-opus)
  --folder <path>    Project folder for run binding (default: ~)
```

---

## Troubleshooting

| Symptom                              | Resolution                                                        |
|--------------------------------------|-------------------------------------------------------------------|
| `Address already in use`             | Change the port: `mlai-proxy --port 9000`                         |
| `Device token not found`             | Run `mlai login`, copy the token file, or set `MLAI_DEVICE_TOKEN` |
| `401 invalid_api_key` from the proxy | Ensure the client uses `mlai-proxy key`                           |
| `402 frontier_credits_required`      | Select a model listed under [Models](#models) or purchase credits |
| `502 upstream_error`                 | Check connectivity to `code.ml.ai`; run `mlai-proxy doctor`       |
| Client in Docker cannot connect      | Use `host.docker.internal` or bind to `0.0.0.0`                   |

---

## Security notes

- The proxy binds to `127.0.0.1` by default and should not be exposed to
  untrusted networks.
- If binding to `0.0.0.0`, place the proxy behind a firewall or a reverse proxy
  with TLS and authentication.
- The proxy API key is independent of your ML AI credentials. Regenerate it
  with `mlai-proxy newkey` if it is compromised.
- Device tokens and cached tokens are written with mode `600`.

---

## Limitations

- Only the OpenAI Chat Completions API is implemented. Anthropic-style
  `/v1/messages`, embeddings, image generation, and the Responses API are not
  supported.
- Upstream availability, model routing, and account limits are controlled by
  ML AI and may change without notice.
- The proxy does not implement request retries beyond token refresh; clients
  should handle transient errors themselves.

---

## License

Released under the [MIT License](LICENSE).
