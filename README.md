# OpenHands Agent Canvas kit for Docker Sandboxes

A [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) **`kind: sandbox`**
kit that boots straight into [OpenHands](https://github.com/OpenHands/OpenHands)
**Agent Canvas** — the browser UI + agent-server — on port 8000.

It's a self-contained agent: it owns its image, entrypoint, and credentials, so
there's no base-agent coupling and no credential collision. One spec supports
**two switchable agents** and **multiple model routes**:

- **OpenHands agent** (built-in) and an **opencode ACP agent** (opencode 2.4.5),
  selectable as agent profiles in the Canvas UI.
- Model routes: local **llama-server** (default for both agents), **OpenRouter**,
  plus Anthropic / OpenAI / Gemini. **opencode Go** runs through the opencode ACP
  agent via opencode's native provider.

Your API key stays **proxy-managed** — the sbx proxy injects the real key on the
wire (`Bearer` for opencode.ai / openrouter.ai, `x-api-key` for Anthropic,
`x-goog-api-key` for Gemini), so it never enters the sandbox. An egress
allow-list bounds outbound traffic.

## Architecture

![OpenHands sbx kit architecture](./assets/architecture.png)

The sandbox runs on `docker/sandbox-templates:shell-docker`. Agent Canvas is
pinned to **1.54.0** (which pins agent-server/SDK **1.69.0**) for reproducibility.
opencode **2.4.5** is installed, and the opencode ACP agent is launched via an
explicit `acp_command` (`/usr/local/bin/opencode acp`), overriding OpenHands'
default `npx opencode-ai@1.18.23` invocation — that npm shim is a *different*
opencode and doesn't work with the installed binary.

## Quickstart

```bash
# 1. Sign in to Docker Hub
sbx login

# 2. Store keys once (only for the routes you use) — never on the CLI
echo "$OPENCODE_API_KEY" | sbx secret set opencode
echo "$OPENROUTER_API_KEY" | sbx secret set openrouter
# optional: anthropic / openai / google

# 3. Launch from a local clone (--publish pins host 8000 → sandbox 8000)
git clone https://github.com/gordon-git/docker-sbx-kit
cd docker-sbx-kit
sbx run --publish 8000:8000 --kit ./ openhands
```

Open http://localhost:8000.

> **Port note:** `--publish 8000:8000` pins host port 8000 to sandbox port 8000 at
> create (the mapping reads `HOST:SANDBOX`), so http://localhost:8000 works right
> away and the mapping persists across stops/restarts of that sandbox. `--publish`
> is ignored when `sbx run` re-attaches to an existing sandbox — for that, pin it
> explicitly:
>
> ```bash
> sbx port publish <sandbox-name> 8000:8000
> ```
>
> (`sbx ports … --publish` is deprecated; use `sbx port publish`.) Recreating the
> sandbox (`sbx rm` + `sbx run`) makes a new one, so keep `--publish 8000:8000` in
> the run command.

## Agents & models

The launcher seeds agent profiles and LLM profiles at startup:

| Agent profile | What it runs | Default model |
|---|---|---|
| `openhands-local` | built-in OpenHands agent | `llama-local` LLM profile |
| `opencode-acp` | opencode ACP (`/usr/local/bin/opencode acp`) | `llama-local/qwen4-local` |

| LLM profile | Route | Key |
|---|---|---|
| `llama-local` (default, both agents) | `http://192.168.1.42:8080/v1` | placeholder (no key) |
| `openrouter` | `https://openrouter.ai/api/v1` | `sbx secret set openrouter` |
| Anthropic / OpenAI / Gemini | as before | `sbx secret set <anthropic\|openai\|google>` |

**opencode Go** is reached only through the **opencode ACP agent**, via opencode's
native `opencode-go` provider — it sends `x-opencode-session` and a coding-agent
user-agent itself and authenticates with `OPENCODE_API_KEY` (`sbx secret set
opencode`). Pick an `opencode-go/<model>` in the ACP agent's model menu; the
catalog (`GET https://opencode.ai/inference/go/v1/models`, listing needs no auth)
includes subq-savant-1.4-free, gpt-6-luna, deepseek-v4-pro, glm-5.4, qwen4-max,
kimi-k3.

llama-local is the default for both agents. Override routes on create with
`sbx run -e LLAMA_MODEL=…`, `OPENROUTER_MODEL=…`, `OPENHANDS_LLM_PROFILE=…`,
`ACP_MODEL=…`.

opencode reads a fixed provider config at `/usr/local/share/opencode.json`
(via `OPENCODE_CONFIG`) with the llama-local and OpenRouter providers
(placeholder keys); opencode-go comes from opencode's native provider.

## Automation

A headless runner is also installed (`openhands`) for non-interactive use:

```bash
openhands --headless --override-with-envs --exit-without-confirmation -t "…"
```