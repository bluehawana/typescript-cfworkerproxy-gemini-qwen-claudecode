# Claude-format model gateway on Cloudflare Workers

A Cloudflare Worker that accepts requests in the Anthropic Messages API format (`/v1/messages`) and translates them to other model providers: Google Gemini, OpenAI-compatible APIs and Qwen. Tools that speak the Messages API, such as Claude Code, can then be pointed at these models through one gateway URL.

Based on [glidea/claude-worker-proxy](https://github.com/glidea/claude-worker-proxy) (MIT). This repository adds a Qwen provider, an Anthropic-compatible pass-through route and local helper scripts for switching Claude Code between backends.

## Features

- Request and response translation between the Messages API and Gemini, OpenAI-compatible and Qwen APIs
- Streaming (SSE) and non-streaming responses
- Tool calls
- Pass-through route for other Anthropic-compatible endpoints
- Deploys to Cloudflare Workers with one command; no server to run
- The provider API key is passed per request in `x-api-key`; the Worker stores no keys

## Tech stack

TypeScript, Cloudflare Workers, Wrangler, Bash helper scripts.

## How it works

```
Client (Messages API)
   POST {worker_url}/{type}/{provider_base_url}/v1/messages
   x-api-key: <provider key>
        |
        v
Cloudflare Worker (src/index.ts)
   type = gemini | openai | qwen  -> convert request, call provider, convert response back
   type = anyrouter               -> forward as-is with a Bearer token
```

| File | Role |
|---|---|
| `src/index.ts` | Parses the path, selects the provider, handles errors |
| `src/gemini.ts`, `src/openai.ts`, `src/qwen.ts` | Request and response conversion per provider, including streaming and tool calls |
| `src/provider.ts`, `src/types.ts`, `src/utils.ts` | Shared interface, Messages API types, helpers |

## Deploy

```bash
git clone https://github.com/bluehawana/typescript-cfworkerproxy-gemini-qwen-claudecode.git
cd typescript-cfworkerproxy-gemini-qwen-claudecode
pnpm install
npx wrangler login
pnpm run deploycf          # wrangler deploy
# local development: pnpm run dev (port 8080)
```

## Usage

```bash
curl -X POST https://<your-worker>.workers.dev/gemini/https://generativelanguage.googleapis.com/v1beta/v1/messages \
  -H "x-api-key: $GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-2.5-flash", "max_tokens": 256, "messages": [{"role": "user", "content": "Hello"}]}'
```

- Path format: `{worker_url}/{type}/{provider_base_url_with_version}/v1/messages`
- `type`: `gemini`, `openai`, `qwen` or `anyrouter`
- `x-api-key`: the target provider's API key

### With Claude Code

Set the gateway as the base URL in `~/.claude/settings.json`, using your own key for the target provider (the provider must support function calling):

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://<your-worker>.workers.dev/gemini/https://generativelanguage.googleapis.com/v1beta",
    "ANTHROPIC_API_KEY": "<your Gemini API key>",
    "ANTHROPIC_MODEL": "gemini-2.5-pro",
    "ANTHROPIC_SMALL_FAST_MODEL": "gemini-2.5-flash",
    "API_TIMEOUT_MS": "600000"
  }
}
```

The `claude-use-*.sh` scripts in the repository root write this `env` block for a given provider (they overwrite `~/.claude/settings.json`, so back it up first). They read keys from a local `.env.local` (see `.env.example`), which must not be committed. See [CLAUDE_CODE_SETUP.md](CLAUDE_CODE_SETUP.md) and [ENVIRONMENT_SETUP.md](ENVIRONMENT_SETUP.md).

## Status

A personal experiment. There are no automated tests; `test-worker.sh` and `test-all-scripts.sh` are manual smoke tests against a deployed Worker.

## License

MIT. Original work copyright (c) 2025 wangyusong; see [LICENSE](LICENSE).
