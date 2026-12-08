<p align="center">
  <img src="https://img.shields.io/badge/status-active-success.svg" alt="status">
  <img src="https://img.shields.io/badge/single--file-no%20build-blue.svg" alt="single-file">
  <img src="https://img.shields.io/badge/offline-ready%20works%20offline-green.svg" alt="offline">
  <img src="https://img.shields.io/badge/no%20CDN-100%25%20local-orange.svg" alt="no CDN">
</p>

<h1 align="center">⚡ AI Model Tester</h1>

<p align="center">
  A <strong>single-file, zero-dependency</strong> web tool to discover and health-check every model on
  <strong>any OpenAI-compatible API</strong> — fetch the model list, run a parallel "hi" test across all of them,
  and instantly see which are <strong>working</strong> and which are <strong>dead</strong> (with latency + error).
</p>

---

## ✨ Features

| Category | What it does |
|---|---|
| 🔌 **OpenAI-compatible** | Works with OpenAI, OpenRouter, Groq, Together, DeepSeek, Mistral, local Ollama/LM Studio, and any `/v1/models` + `/v1/chat/completions` endpoint |
| ⬇ **Auto-fetch models** | Pulls the full model list straight from the provider's `/models` endpoint |
| 📋 **Manual paste** | Paste model IDs by hand when the endpoint blocks `/models` or CORS |
| ⚡ **Parallel testing** | Concurrency up to 64 workers, each model tested with a configurable prompt |
| 📊 **Working vs Dead** | Real-time classification: **Working** ✅ / **Dead** ❌ / **Untested** ⏳ |
| ⏱️ **Latency** | Per-model response time in ms, color-coded fast → slow |
| 📈 **Live donut chart** | Visual ring of working / dead / untested results |
| 🔍 **Filter / Sort / Search** | Filter by status, sort by name, status or latency, live text search |
| 🛡️ **Flexible auth** | `Bearer`, `x-api-key`, `?api_key=` query, or none |
| 🧩 **CORS proxy** | Optional proxy (e.g. corsproxy.io) for providers that block browser calls |
| 🧾 **Summary export** | Copy a formatted summary or download a full JSON report |
| 🌗 **Light / Dark mode** | Theme toggle, persisted in the browser |
| 🔒 **Private by design** | 100% client-side — your API key never leaves your browser |

## 🚀 How it works

```
                      ┌────────────────────────────────────┐
                      │            Your Browser            │
                      │                                    │
  GET  /v1/models ───▶│  fetch model list from provider    │
                      │                                    │
  POST /v1/chat ─────▶│  parallel "hi" test (N workers)    │
  /completions        │                                    │
                      │  classify → working / dead         │
                      │  measure  → latency (ms)           │
                      └────────────────────────────────────┘
```

1. **Enter** the provider's OpenAI-compatible base URL (e.g. `https://api.openai.com/v1`).
2. **Paste** your API key (stored only in your browser's `localStorage`).
3. **Fetch** the model list from the endpoint, or **paste** IDs manually.
4. **Test** all (or selected) models in parallel with the prompt `"hi"`.
5. **Read** the summary — copy it or download the JSON report.

## 🖥️ Usage

Just open `model-tester.html` in any browser. No server, no build, no install.

> **Tip:** double-click the file, or serve it with
> `python -m http.server` / `npx serve` if you prefer a localhost URL.

### Common base URLs

| Provider | Base URL |
|---|---|
| OpenAI | `https://api.openai.com/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| Groq | `https://api.groq.com/openai/v1` |
| Together | `https://api.together.xyz/v1` |
| DeepSeek | `https://api.deepseek.com/v1` |
| Mistral | `https://api.mistral.ai/v1` |
| Local Ollama | `http://localhost:11434/v1` |
| LM Studio | `http://localhost:1234/v1` |

### Auth schemes (Advanced options)

- **Bearer** — `Authorization: Bearer <key>` _(default)_
- **x-api-key** — `x-api-key: <key>`
- **Query** — `?api_key=<key>`
- **None** — for local/unauthenticated endpoints

### Advanced options

| Option | Default | Description |
|---|---|---|
| Auth scheme | `bearer` | How the key is attached to requests |
| Test prompt | `hi` | Message sent to each model |
| Parallel workers | `8` | Number of concurrent test requests |
| Timeout sec/model | `30` | Aborts a model test after N seconds |
| Max tokens | `32` | Capped response length for the test call |
| CORS proxy | _(empty)_ | e.g. `https://corsproxy.io/?url={url}` |
| Extra headers | `{}` | JSON object merged into every request |

## 🗂️ File structure

```
ai-model-tester/
├── index.html          # the tool (root entry for GitHub Pages)
├── model-tester.html   # the same tool under its descriptive name
├── README.md           # this file
└── LICENSE             # MIT license
```

> `index.html` and `model-tester.html` are identical — `index.html` exists so the tool loads at the
> GitHub Pages root URL (https://ibrahim404-cyber.github.io/ai-model-tester/).

## 🔒 Privacy

- **No tracking, no analytics, no external requests** except to the endpoint you enter.
- The API key and config are stored in **your browser's `localStorage` only** — nothing is uploaded anywhere.
- Works fully **offline** (no CDN files are loaded).

## 📄 License

[MIT](LICENSE) — free to use, modify and share.

---

<p align="center">Built as a single-file tool. ⚡</p>