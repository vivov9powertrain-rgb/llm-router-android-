# LLM Router Desk

**A local, OpenAI-compatible LLM router for Android.** One unified endpoint in front of all your LLM providers — with priority routing, strict provider locks, ordered fallback chains, rate-limit-aware queueing, and a live dashboard.

- **Package:** `com.llmrouter.desk`
- **Version:** 1.0.0 (versionCode 1)
- **Unified API:** `http://127.0.0.1:4310/v1`
- **Platform:** Android 8.0+ (minSdk 26, targetSdk 34)

---

## Contents of this archive

| File | Description |
|---|---|
| `llm-router-desk v1.apk` | Android application package (v1.0.0). Install by sideloading. |

---

## What it does

LLM Router Desk runs a small HTTP server on your device at `127.0.0.1:4310` and exposes a single **OpenAI-compatible API** (`/v1/chat/completions`, `/v1/models`). Point any OpenAI-compatible client at it, and it will:

1. Pick an upstream provider/model according to your routing mode.
2. Respect per-provider rate limits (RPM / RPD / TPM / TP10M / TPD) — instead of failing with `429`, requests **wait in a queue** and dispatch as capacity frees up, or spill over to the next provider.
3. Enforce safety rails: injected/clamped `max_tokens`, optional sliding-window input truncation, optional API key on the unified endpoint.
4. Show everything live in a dashboard: provider health, rate-window usage, queue depth, and a request log.

Pointing tools like **OpenCode** (or any client with a configurable base URL) at the unified endpoint lets you switch, mix, and fail over across providers — Gemini, OpenRouter, Groq, local servers, anything OpenAI-compatible — without touching the client config again.

---

## Installation

1. Copy `llm-router-desk v1.apk` to your Android device.
2. Open it with a file manager and allow installation from unknown sources when prompted (sideloaded APK).
3. Launch **LLM Router Desk** from the app drawer.

> The app requests notification permission (Android 13+) so it can keep the router alive as a foreground service.

---

## Quick start

1. **Start the server** — tap **Start** in the app. A persistent notification ("LLM Router Desk Active") appears while the router runs on `127.0.0.1:4310`.
2. **Add a provider** — in the *Add OpenAI-Compatible Provider* form, enter:
   - **Provider Name** (e.g. `Google Gemini`, `OpenRouter`, `Groq`)
   - **Base URL** (OpenAI-compatible, e.g. `https://openrouter.ai/api/v1`)
   - **API Key / Token**
   - **Models** — click **Discover Models** to pull them from the provider's `/models` endpoint (or type comma-separated model IDs)
   - Rate limits and a strict `max_tokens` value (see below)
3. **Pick a routing mode** — *Auto*, *One Provider Only*, or *Step-by-Step Chain* — then **Save Routing**.
4. **Connect your client** — copy the **Unified URL** (`http://127.0.0.1:4310/v1`) into any OpenAI-compatible tool, or use the **OpenCode Config** button to generate a ready-made `opencode.json` snippet.

---

## Routing modes

| Mode | Behavior |
|---|---|
| **Auto** | Routes each request to enabled providers ordered by **Category Priority** (1 = highest). When a provider hits a rate limit, the request spills to the next provider; if all are full, it queues. |
| **One Provider Only** | Strict lock to one provider + model. No spillover — on hitting a limit, requests queue until capacity frees up. |
| **Step-by-Step Chain** | An ordered list of exact `provider → model` steps (Step 1, then Step 2, …). Tries steps in sequence on failure/limit; the list can be reordered and edited in the dashboard. |

Related routing settings:

- **Global Strict max_tokens** — overrides every provider's strict value when set (0 = use per-provider values).
- **Max Queue Wait (sec)** — how long a request may sit in the queue before it is failed (default 300).
- **Unified Model ID** — the model name clients send to the router (default `unified-auto`).
- **Unified API Key** — optional; when set, all `/v1/*` requests must send `Authorization: Bearer <key>`. A **Generate Key** button creates one (`sk-router-…`).
- **Max Last Input Tokens (sliding window)** — when set (e.g. `10000`), the router keeps roughly the most recent N input tokens of a conversation and discards older ones before forwarding. `0` disables it.

---

## Rate limits & queueing

Each provider carries its own limit set — `0` means unlimited:

| Limit | Meaning |
|---|---|
| **RPM** | Requests per minute |
| **RPD** | Requests per day |
| **TPM** | Tokens per minute |
| **TP10M** | Tokens per 10 minutes |
| **TPD** | Tokens per day |

Usage is tracked in rolling windows from actual token counts. When a limit is reached the request is **queued, not rejected** (no `429` surfaced to your client), and dispatched when the window frees — or redirected per the routing mode. Providers can also enter a short **cooldown** after upstream errors; the dashboard shows the remaining cooldown per provider.

**Strict max_tokens:** each request's `max_tokens` is injected/clamped to the provider's strict value (default 4096), so no provider can be asked for runaway completions.

---

## Dashboard

The in-app WebView dashboard (also served from the local server) shows, auto-refreshing every 2 s:

- **Header** — current mode, queue depth, unified URL with one-click copy, OpenCode config generator.
- **Routing Mode & Strict Controls** — everything in the routing section above.
- **Provider form** — add/edit providers, model auto-discovery with clickable chips.
- **Configured Providers & Live Rate-Limit Windows** — per-provider RPM/RPD/TPM/TP10M/TPD usage pills, enable/disable, edit, re-fetch models, delete.
- **Recent Requests & Queue Activity** — time, provider, model, status, queue wait (ms), tokens, detail.

---

## Unified API reference

OpenAI-compatible subset:

| Endpoint | Description |
|---|---|
| `POST /v1/chat/completions` | Chat completion, routed per the active mode. Supports `stream: true` (SSE, `text/event-stream`) and `stream_options`. |
| `GET /v1/models` | Lists the unified model (and available routed models). |

Auth: send `Authorization: Bearer <unified-api-key>` when a unified key is configured (otherwise open — the server only listens on `127.0.0.1`).

### Local admin API (used by the dashboard)

| Endpoint | Description |
|---|---|
| `GET /api/status` | Providers, live rate stats, routing config, queue count, recent logs |
| `PUT /api/routing` | Save routing configuration |
| `POST /api/providers` / `PUT`/`DELETE /api/providers/{id}` | Manage providers |
| `POST /api/discover-models` | Discover model IDs from a provider's `/models` |

---

## Client integration

### OpenCode

Tap **OpenCode Config** in the app (or paste below), and save as `~/.config/opencode/opencode.json` or project `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "llm-router-desk": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LLM Router Desk",
      "options": {
        "baseURL": "http://127.0.0.1:4310/v1",
        "apiKey": "<your-unified-api-key>"
      },
      "models": {
        "unified-auto": { "name": "Unified Auto Router" }
      }
    }
  },
  "model": "llm-router-desk/unified-auto"
}
```

### Any OpenAI-compatible client

Set the base URL to `http://127.0.0.1:4310/v1` and the model to your **Unified Model ID** (default `unified-auto`), plus the unified API key if you set one.

---

## How it works (technical)

Native Android app (Java) — no third-party HTTP framework; the server is a purpose-built `ServerSocket` implementation.

| Component | Role |
|---|---|
| `MainActivity` | WebView dashboard (`assets/index.html`) with Start/Stop controls |
| `RouterService` | Foreground service (`dataSync` type) that keeps the router running |
| `RouterHttpServer` | HTTP server on `127.0.0.1:4310` — unified `/v1/*` + local `/api/*` endpoints, SSE streaming |
| `RouterEngine` | Routing modes, rate-limit windows, queueing, cooldowns, `max_tokens` clamping, sliding-window truncation |
| `RouterDb` | SQLite persistence |

**Stored locally (SQLite):**

- `providers` — name, base URL, API key, models, priority, enabled flag, rate limits, strict `max_tokens`
- `usage_events` — per-request token usage (drives rolling rate-limit windows)
- `settings` — routing configuration JSON

**Permissions:** `INTERNET` (calling providers), `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_DATA_SYNC` (keep-alive service), `POST_NOTIFICATIONS` (status notification). Cleartext traffic is enabled only so the device-local `http://127.0.0.1` endpoint works.

**Privacy:** the server binds to `127.0.0.1` only — nothing on your LAN can reach it. API keys stay on the device (stored in the local database, shown masked in the UI) and are sent only to the provider endpoints you configure.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Client gets connection refused | Tap **Start** in the app; the notification "LLM Router Desk Active" confirms the server runs. |
| `"No enabled providers/models configured for the active routing mode."` | Add at least one provider with models and make sure it's **Enabled** for the active mode. |
| `"Upstream error"` in the log | Check the provider base URL / API key; the provider may be in a cooldown — wait it out or re-check credentials. |
| Requests hang | They are likely **queued** waiting on a rate limit or another queued request — see *Queued:* in the header and raise **Max Queue Wait** if needed. |
| `401` from the router | Your client isn't sending the **Unified API Key** (or is sending the wrong one). |
| Model list empty after discovery | The provider's `/models` returned nothing usable — enter model IDs manually, comma-separated. |
