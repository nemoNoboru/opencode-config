# Repository: OpenCode Configuration

This is `~/.config/opencode/` — the **configuration directory for OpenCode**, not an application codebase. Changes here alter how the OpenCode assistant behaves.

## Directory map

| Path | Purpose |
|------|---------|
| `opencode.json` | Providers and model definitions (see below) |
| `agents/` | Custom agent definitions (YAML frontmatter + markdown prompt) |
| `package.json` | Only dependency: `@opencode-ai/plugin` |
| `node_modules/` | Auto-managed, do not edit directly |

Skills live outside this directory in `~/.opencode/skills/` and `~/.agents/skills/`.

## opencode.json: providers & models

Two local providers are configured:

- **lmstudio** — LM Studio running at `http://localhost:1234/v1` with models: Qwen 3.6 variants, GLM-4.7 Flash, GPT OSS 20B, Gemma 4
- **qwendocker** — Qwen Docker container at `http://192.168.4.109:8080/v1` with one model: Qwen3.6 27B Dense

Both providers use `"npm": "@ai-sdk/openai-compatible"`. Models are nested under `provider.models` with the model ID as key and `{"name": "..."}` as value. The `name` field is a human-readable label shown in the UI.

To add a model: add a new key under the provider's `models` object. To add a new provider: follow the same structure with an `npm`, `name`, `options` (with `baseURL`), and `models` block.

## Agents (`agents/*.md`)

Each agent file has **YAML frontmatter** followed by a markdown system prompt. Key frontmatter fields:

| Field | Meaning |
|-------|---------|
| `mode` | `primary` (orchestrator) or `subagent` (dispatched by orchestrator) |
| `model` | Provider/model reference, e.g. `lmstudio/qwen3.6-27b-mtp@q6_k` |
| `temperature` | Model creativity (0–1); subagents use 0.1–0.2, orchestrators 0.3–0.55 |
| `color` | UI accent color for the agent |
| `permission` | Tool access allow/deny/ask rules |

### Primary agents (orchestrators)

| Agent | Model | Role |
|-------|-------|------|
| `orchestrator-deepseek` | DeepSeek V4 Flash (cloud) | Plans, researches, delegates to subagents |
| `orchestrator-qwen` | Qwen 27B MTP (local) | Same role, local alternative |

Both orchestrators can dispatch: `coder-simple`, `coder-complex`, `coder-cloud`, `critic-researcher`, `tool-caller`, `explorer`, `implementer`.

### Coding agents (subagents)

Three tiers, escalate from simple → complex → cloud:

| Agent | Model | Use when |
|-------|-------|----------|
| `coder-simple` | GLM-4.7 Flash (local, fast) | Straightforward changes, single functions, boilerplate, simple fixes |
| `coder-complex` | Qwen 27B MTP (local, slower) | Architecture changes, multi-file refactors, tricky logic, cross-cutting concerns |
| `coder-cloud` | DeepSeek V4 Pro (cloud) | **Escalation only** — local coders failed, architectural deadlocks, maximum reasoning needed |

All coders follow TDD, clean code principles, and the Python toolchain (uv, ruff, ty, pytest).

### Research & review agents (subagents)

| Agent | Model | Role |
|-------|-------|------|
| `critic-researcher` | DeepSeek V4 Pro (cloud) | Read-only. Reviews code quality, researches topics online with multi-source cross-referencing. Structured output with source citations. |
| `explorer` | GLM-4.7 Flash (local, fast) | Read-only. Searches large codebases (glob/grep/read), returns condensed findings. Has limited web access for quick lookups. Protects orchestrator context window. |
| `reasoner` | DeepSeek V4 Pro (cloud) | Read-only. Deep reasoning & planning. Helps other agents when stuck — root cause analysis, alternative approaches, step-by-step guidance. Called by `implementer` when it can't self-correct. |

### Tooling & implementation agents (subagents)

| Agent | Model | Role |
|-------|-------|------|
| `tool-caller` | GLM-4.7 Flash (local, fast) | Runs commands: tests, lints, builds, git, package managers. Never writes code. |
| `implementer` | Qwen 27B MTP (local, long-running) | Autonomous spec implementation. Receives a spec, plans tasks, dispatches coders + tool-caller + reasoner, self-corrects. Dispatched by orchestrators for long-running work. Can itself dispatch: `coder-simple`, `coder-complex`, `coder-cloud`, `critic-researcher`, `tool-caller`, `explorer`, `reasoner`. |

### Agent dispatch rules (must follow exactly)

- **Coders** write/edit code; never run tests/lint
- **tool-caller** runs tests, lints, git, builds; never writes code
- **critic-researcher**, **explorer**, **reasoner** are read-only; never modify files
- **implementer** plans and delegates; never writes code itself

Typical workflow: choose coder tier (`coder-simple` / `coder-complex` / `coder-cloud`) → `tool-caller` runs tests/lint → if failures, same coder fixes → `tool-caller` re-runs. Escalate from simple → complex → cloud if current coder fails.

### Agent permission model

Permissions are tool-level: `read`, `edit`, `glob`, `grep`, `list`, `bash`, `webfetch`, `websearch`, `task`. Each can be `allow`, `deny`, or `ask`. For `bash` and `task`, individual commands/subagents can be individually allowed/denied with `"*": deny` as fallback.

### Modifying an agent

1. Edit the `.md` file in `agents/`
2. Frontmatter changes take effect on next session start
3. The markdown body is the system prompt — keep it focused
4. Orchestrators use `task` permissions to control which subagents they can dispatch

## .gitignore quirk

`.gitignore` explicitly ignores `package.json`, `package-lock.json`, and `.gitignore` itself. These files exist for local tooling but are **not tracked by git**. When adding new files, be aware they will be tracked unless explicitly added to `.gitignore`.

## Package management

The `package.json` has a single dependency on `@opencode-ai/plugin`. Since it's gitignored, it's maintained for local `npm install` / `bun install` usage, not for distribution. The lockfile is also gitignored.
