# Functions, sandboxes and AI

## Function runners (`f/*`)

### Two tiers, one trigger contract

HTTP is the base layer. Every trigger (an HTTP request, a schedule, a queue message) reaches a function as an HTTP request, so triggers never depend on the runtime.

| Tier | What it is | Handler shape | Cold start |
|---|---|---|---|
| **Isolate** | Many functions inside one long-lived runtime process | Workers-style: `export default { fetch, scheduled, queue }` with platform resources passed in | Milliseconds |
| **Process** | An automatically built container with scale-to-zero | An HTTP server on `$PORT`. Schedule and queue triggers arrive as a POST in CloudEvents form; a small shim turns that into a handler call | Seconds |

Each runner implements `Deploy(bundle, manifest)`, `Invoke(request)` and `Capabilities()`: runtime versions, supported triggers, limits, concurrency model and isolation level. Kild validates a function against these before deploying.

### Components

| Component | Tier | Notes | Phase |
|---|---|---|---|
| `f/oci` | Process | Runs a function from an image on the chosen container backend | P3 |
| `f/source` | Process | A shim per language plus an automatic build, then run by `f/oci` | P3 |
| `f/workerd` | Isolate | Workers-compatible runtime. Both isolate runners ship together (D13) and share the adapter and the TypeScript bootstrap | P3 |
| `f/deno` | Isolate | Better Node and npm compatibility, permission flags per function | P3 |
| `f/wasm` | Isolate | WASI HTTP components in an embedded Wasmtime | P4 |
| `f/quickjs` | Isolate | Last, if ever: weak Node compatibility and recurring security fixes | Not scheduled |

The brief's other names are **presets of `f/source`**, each a shim and a base image:

| Preset | Phase |
|---|---|
| `f/node`, `f/bun`, `f/python` | P3 |
| `f/go`, `f/rust`, `f/php`, `f/ruby`, `f/jvm`, `f/dotnet` | P4 |

The brief said "start with Node.js, Python and OCI" but listed no Node runner; `f/node` is added as a preset. Adding a language is a shim and a base image, not a new component.

### Details

- **Dependencies**: inline imports with a pinned version, resolved to a lockfile at deploy time, with the resolved bundle stored so a deployment never depends on a package registry being up. Python uses inline script metadata.
- **Isolation**: isolates are not a security boundary. Each project gets its own runtime process, and the admin can require that process to run inside `c/gvisor` or `c/microvm`.
- **Resources**: buckets, queues and databases are bound to a function by name. They appear as bindings in the isolate tier and as environment variables in the process tier.
- **Limits**: timeout, memory and concurrency per function. An optional warm minimum of one instance.
- **Tracing**: the trace context is passed through every trigger.
- **Editor**: CodeMirror in the dashboard, save to deploy, version history with rollback. Multiple files are allowed.

### Triggers, cron and queues

Core services, not part of any runner.

- **Scheduler**: fires cron jobs and scheduled functions. One leader fires; a run is skipped if the previous one is still going; the missed-run policy is configurable. Cron jobs for ordinary services use the same scheduler.
- **Queue**: starts as a table-backed queue in the system database, behind an interface. Delivery is at least once, with visibility timeouts and a dead-letter queue. From P3b, queues that apps and functions use are `q/*` queue resources with their own storage (see [17-adopted-features.md](17-adopted-features.md)), and function queue triggers move onto them. The table-backed queue stays for Kild's own internal work.

## Sandboxes

A sandbox is a resource type that runs on any backend, not a backend itself. Backends declare what they can do: `fs_snapshot`, `mem_snapshot`, `pause`, `fork`.

### API

| Operation | Notes |
|---|---|
| `create` | From an image, a template or a snapshot; CPU, memory, idle timeout, network mode `isolated` or `private` |
| `exec` | Streaming output, stdin, a terminal, detached sessions, per-command timeout. Returns the exit code |
| `files` | Read, write, list, stat, mkdir, rename, remove, streamed transfer |
| `expose(port)` | Returns a URL |
| `snapshot`, `create from snapshot` | Filesystem first |
| `pause`, `resume` | With memory, where the backend supports it |
| `fork` | Later |
| `set_timeout`, `destroy`, `list` | |

Available over the HTTP API, the CLI, generated TypeScript and Python clients, and MCP tools.

This is Kild's own API (D21). Its operations and their semantics are kept close to the E2B SDK's, so an E2B-compatible endpoint can be added later as a thin translation layer without changing the sandbox model.

### Order of work

1. **P3**: sandboxes on `c/gvisor`, with filesystem snapshots and gVisor checkpoint and restore for pause and resume. This works on hosts without KVM.
2. **P4**: sandboxes on `c/microvm`, with snapshot restore of pre-booted templates and a per-node warm pool for fast starts.

The in-guest agent design follows the pattern used by open-source sandbox infrastructure: a process, terminal, filesystem and port API inside the workload.

## MCP server (P3)

A remote MCP server served by the same binary at `/mcp`.

- Tools are generated from the same operation registry as the REST API and filtered by the caller's permissions and token scopes.
- Sign-in uses OAuth. The server follows the stateless revision of the MCP specification and also accepts clients on the previous one.
- Query flags restrict a session: `?read_only`, `?project=`, and feature groups.
- Anything destructive returns a preview and needs `confirm: true`.
- Secrets are redacted from logs and variables returned to tools. Log and variable content is untrusted data and is marked as such.
- `kild mcp` is a local bridge that reuses the CLI's login. `kild setup agent` installs skills for common coding agents.
- The docs site publishes `llms.txt` and Markdown versions of every page.

## Model providers (`ai/*`)

A small component kind so the assistant is not tied to one vendor.

| Component | Notes |
|---|---|
| `ai/anthropic` | First adapter. Claude through the Messages API with tool use, using the official Go SDK. Default model `claude-opus-5-5`, configurable |
| `ai/openai-compat` | Any OpenAI-compatible endpoint, including local servers |

Contract: stream a turn given messages and tool definitions; report model capabilities and context size; count tokens.

An admin can configure an instance-wide key, and users can bring their own, stored sealed. Spend limits apply per workspace.

Implementation notes for `ai/anthropic`, to check against the SDK documentation when it is built:

- Stream every request, and use adaptive thinking.
- Keep the tool list and system prompt byte-stable so prompt caching works; put anything that varies after the cached prefix.
- Current models reject forced tool choice. Use automatic tool choice with strict tool schemas.
- Check the stop reason before reading content, handle refusals, and enable server-side fallbacks.

## Assistant (P3)

A chat panel in the dashboard that can read and change the platform through the same operations as the API.

- **The loop runs inside Kild.** Kild owns the tools (they are its own API operations) and needs a person to approve changes, so the tool loop is hand-written in the core. Anthropic's Managed Agents, where Anthropic hosts the loop, is a possible alternative adapter later; it is not the default for a self-hosted, provider-pluggable product.
- **Reads are direct.** The assistant can list resources, search logs, query metrics, read deployment details and search the docs, limited to what the signed-in user may see.
- **Writes become a changeset.** The assistant never applies anything. It stages changes, and the user reviews the diff and deploys, exactly as for their own edits. Destructive operations always ask.
- **Entry points**: the chat panel; "Explain this" on a failed deployment, a crash or an alert; "Fix it", which proposes a changeset or hands the problem to a cloud coding VM to open a pull request.
- **Safety**: log lines, variables and file contents are data, never instructions. Secrets are redacted before they reach the model. Every action is in the audit log with the conversation that caused it.

## Cloud coding VMs (P3 on gVisor, P4 on microVMs)

Built directly on sandboxes, as the owner pointed out.

A **coding workspace** is a sandbox created from a template image with coding-agent command-line tools installed (Claude Code, Codex, OpenCode; the user picks), plus:

- a persistent volume holding the repository checkout;
- git credentials issued as short-lived tokens by the source provider;
- Kild's MCP server pre-configured with a token scoped to that one project;
- the web terminal, the SSH gateway and remote-editor access;
- an egress allow-list limited by default to the model provider, the git host and package registries;
- the user's own model credentials, stored sealed and injected at run time;
- idle sleep through sandbox pause, and a spend limit.

**Tasks** run headless: `kild agent task run "<prompt>"` starts the agent in the workspace, which works on a branch and opens a pull request. The PR environment then previews the result.

**Triggers**: manual; from the assistant's "Fix it"; on an alert; on a schedule. Issue-label triggers can follow.

**Automations** (P4) combine a trigger, a prompt and a workspace template, for example "when a deployment fails, investigate and open a fix".
