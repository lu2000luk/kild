# Component system

This is the heart of Kild. Everything else is built on it, so it is designed and tested first (P0).

## Component kinds

| Prefix | Kind | Chosen per | First-party components |
|---|---|---|---|
| `c` | Container backend | Resource | `container`, `gvisor`, `microvm`, `kvm`, `kubernetes`, `docker` (optional) |
| `net` | Network | Node (one active) | `bridge` |
| `n` | Ingress, with a role of router or exposure | Project or resource | Routers: built-in Caddy, `nginx`, `traefik`, `envoy`. Exposures: `regular`, `cf`, `ts` |
| `e` | Egress | Project or resource | `direct`, `gateway`, `ts`, `cf` |
| `b` | Builder | Resource | `dockerfile`, `railpack`, `gh`, `nixpacks` (legacy) |
| `bc` | Build cache | Project or resource | `local`, `registry`, `s3`, `none` |
| `f` | Function runner | Resource | `source`, `oci`, `workerd`, `deno`, `wasm` and presets |
| `s` | Bucket storage | Bucket | `local`, `s3`, `r2`, `hf` |
| `v` | Volume driver | Volume | `dir`, `btrfs`, `zfs`, `image`, `nfs`, `csi` |
| `g` | Source provider | Resource | `github`, `gitlab`, `gitea`, `git`, `upload` |
| `o` | Telemetry store | Instance (one active, many exporters) | `victoria` |
| `ai` | Model provider | Instance or user | `anthropic`, `openai-compat` |
| `dns` | DNS provider (P3b) | Domain or project | `cloudflare`, `route53`, `hetzner`, `digitalocean`, `rfc2136` |
| `chat` | Chat platform for commands, approvals and notifications (P3b) | Workspace or project | `discord`, `slack` |
| `q` | Queue store for queue resources (P3b) | Queue resource | `builtin`, `nats`, `redis` |
| `kv` | Key-value store for KV resources (P3b) | KV resource | `builtin`, `redis` |

The last four come from [17-adopted-features.md](17-adopted-features.md), which describes their contracts.

The system database is not a component (see D3). Registry, backups, the internal job runner, email and webhook notifications, the vulnerability scanner and the secret store start inside the core behind internal interfaces and can be promoted to kinds later without changing their callers.

## One contract, several ways to run

Each kind has one Protobuf package, for example `kild.container.v1`. All run modes speak that same contract over ConnectRPC, which serves gRPC and plain JSON over HTTP from one handler.

| Mode | How it runs | Use |
|---|---|---|
| **Process** | The host spawns the binary and talks over a unix socket. A handshake line on stdout carries the protocol version and socket address. | The reference mode. All first-party components. |
| **Drop-in package** | A `.kpkg` file (a tar holding the manifest and per-platform binaries) placed in `components/drop-in/`. The host verifies it, unpacks it and runs it in process mode. | "Put a file in a folder and it loads." |
| **Native library** | A `.so` exporting a small C ABI (a versioned function table exchanging Protobuf buffers). A separate **shim host** process loads it and exposes the normal contract. | Authors who want to ship a library, in any language with a C ABI. Admin-only. |
| **External** | A remote HTTPS endpoint, or several, speaking the same contract with mutual TLS or a bearer token. The host load-balances and health-checks them. | Shared or hosted components. |
| **WASM** (P4) | A `.wasm` component run in a sandbox. | Untrusted third-party components that are pure logic. |

A native library is never loaded into `kild server` or `kild agent`. It lives in the shim host, so a crash is a component crash, not a platform crash.

## Shared `component.v1` service

Every component implements:

| Call | Purpose |
|---|---|
| `GetInfo` | Id, version, contract versions supported, capabilities, both config schemas |
| `ValidateConfig` | Authoritative validation; errors returned by JSON-pointer path |
| `Configure` | Receives the instance config, with secrets resolved |
| `TestConfig` | "Test connection" button |
| `ResolveOptions` | Dynamic dropdown contents, for example a region list that depends on a token |
| `MigrateConfig` | Upgrades a stored config from an older `configVersion` |
| `Reconcile` | Called after every start; the database is the source of truth |
| Health | Standard health service |

## Manifest

```yaml
id: n/cf
kind: ingress
role: exposure
version: 1.4.0
contracts: { ingress: ">=1.2 <2", component: "1" }
run:
  mode: process              # process | native | external | wasm
  binaries: { linux/amd64: bin/n-cf_linux_amd64, linux/arm64: bin/n-cf_linux_arm64 }
  multiplex: false           # one process per instance unless true
  configReload: live         # live | restart
requires: [{ kind: network, capabilities: [netns] }]
provides: { capabilities: [wildcard-subdomains, tls.auto] }
privileges: { network: host, devices: [], caps: [] }
scope: [instance, project]   # where instances may be created
schemas: { instance: schema/instance.json, binding: schema/binding.json }
sidecars:
  - name: cloudflared
    image: cloudflare/cloudflared:<pinned>
    data: [{ path: /etc/cloudflared, backup: true }]
    ports: []
signature: { cosign: bundle.sigstore.json }
```

## Two config schemas per component

- **Instance schema**: filled in by an admin when creating a component instance. Credentials, endpoints, global behaviour.
- **Binding schema**: filled in by a user when a resource uses that instance. Domain, region, runtime version.

This split is what makes the Admin and User roles work: admins set up instances, users only see the binding form.

Both are JSON Schema 2020-12, restricted to a subset that renders well, plus these hints:

| Hint | Effect |
|---|---|
| `x-ui.widget`, `x-ui.group`, `x-ui.order` | Layout |
| `x-ui.advanced` | Hidden behind "Advanced" |
| `x-secret` (with `writeOnly`) | Stored encrypted; never sent back to the browser |
| `x-options: { rpc, dependsOn }` | Dropdown filled by `ResolveOptions` |
| `x-action: test` | Shows a test button wired to `TestConfig` |
| `x-flow` | Multi-step setup such as an OAuth sign-in |

A linter in the SDK rejects schema constructs the form renderer cannot display (deep `oneOf`, `if/then` chains).

Components contribute configuration UI by declaring it. They do not ship UI code in v1. Sandboxed iframe panels for richer views can come later.

## Capabilities and validation

Every contract has a typed capabilities message. Examples for a container backend: `isolation: process | sandbox | vm`, `exec.tty`, `checkpoint: none | fs | memory`, `live_update`, `volume_kinds`, `network: netns | tap | foreign`, `host_ports`, `gpu`.

Each contract also has a `Validate` call that takes the thing about to be applied and returns errors, warnings and the fields the component will ignore. The UI shows these before the user deploys. Manifests declare `requires` and `provides` between kinds, so an incompatible pairing (an ingress that needs a network feature the active network lacks) is refused when the binding is chosen.

## Lifecycle

```
discovered → verified (signature, digest) → installed → instance created → spawned
→ handshake → GetInfo (pick highest shared contract version) → Configure → Healthy
→ Serving ⇄ Reconfiguring → Draining → Stopped
any failure → Backoff → Degraded
```

- **Supervision:** health checks, restart with exponential backoff, `Degraded` after a crash loop, an event and a notification.
- **Upgrade:** start the new version, negotiate, pass health, switch calls over, drain the old one.
- **Backends must reattach.** A restarted or upgraded container backend finds its running workloads through `Recover` and `List`. Killing workloads on restart is a conformance failure.
- **Compatibility promise:** the core supports the current and previous major of each contract. Remote nodes may lag one minor version.

## Attached containers (sidecars)

A component may declare containers it needs, for example `cloudflared` or a database. They run as system-scope workloads on the instance's default container backend, not on Docker. Declared data paths automatically get a volume under the data directory and are included in backups. Host ports and extra privileges are listed in the manifest and shown to the admin for approval at install.

## Distribution and trust

| Aspect | Design |
|---|---|
| Packaging | OCI artifacts, one per platform; `.kpkg` for drop-in |
| Index | A git-hosted JSON index (P4) |
| Signing | cosign bundles; minisign for air-gapped installs |
| Pinning | A lockfile records each digest; the host re-checks it at every start |
| Trust tiers | Official, verified publisher, unsigned. Unsigned needs an explicit admin setting |
| Privileges | Declared in the manifest and shown at install |
| Isolation | Each process component runs as its own user with systemd sandboxing, and gets a per-component token for its socket |

Helper binaries a component needs (crun, BuildKit, a proxy, a guest kernel) are downloaded when an admin enables the component, pinned by digest in a manifest signed with each release.

## SDKs and conformance

- **SDKs** handle the handshake, health, typed config decoding, structured logs and the schema linter. Go first (P0), TypeScript (P3), Rust and Python later.
- **`kild conformance --kind <kind> <component>`** runs golden scenarios against a component. Every first-party component must pass in CI, and third parties get the same tool. For backends the suite includes "survive a restart with workloads running".
- **Fake components** (`c/fake`, `net/fake`, `b/fake` and so on) implement each contract in memory. They power dev mode, UI work on Windows and the core's own tests.
- **Support tiers** are published per component and per combination: tested in CI, expected to work, or experimental.
