# OpenHands Agent Canvas kit for Docker Sandboxes

A [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) **`kind: sandbox`** kit
that boots into [OpenHands](https://github.com/OpenHands/OpenHands) **Agent Canvas**
(browser UI + agent-server) on port 8000. Self-contained agent with two switchable
agents (built-in OpenHands + opencode ACP) and multiple model routes.

| Route | Default model | Key |
|---|---|---|
| `llama-local` (default, both agents) | `openai/qwen4-local` @ `http://192.168.1.42:8080/v1` | placeholder (no key) |
| `opencode-go` (ACP agent only, native provider) | Go catalog (subq-savant-1.4-free, …) | `sbx secret set opencode` |
| `openrouter` | `openrouter/anthropic/claude-sonnet-4-5` | `sbx secret set openrouter` |
| Anthropic / OpenAI / Gemini | as before | `sbx secret set <anthropic\|openai\|google>` |

## Quick start

```bash
sbx login
echo "$OPENCODE_API_KEY" | sbx secret set opencode
sbx run --publish 8000:8000 --kit ./ openhands
# open http://localhost:8000
# --publish pins host 8000 -> sandbox 8000 at create; when re-attaching to an
# existing sandbox, pin it instead (name from `sbx ls`):
#   sbx port publish <sandbox-name> 8000:8000
```

No key enters the sandbox: it stays proxy-managed and the sbx proxy injects it on
the wire. Switch agents/models in the Canvas UI, or override the `*_MODEL` /
`*_PROFILE` env vars on create. Agent Canvas is pinned to 1.54.0 (agent-server/SDK
1.69.0); opencode 2.4.5 runs as an ACP agent via an explicit `acp_command`.

Source: https://github.com/gordon-git/docker-sbx-kit