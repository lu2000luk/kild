# Vision and scope

## What Kild is

A self-hosted platform that gives one server (later several) the Railway experience: paste a repo, an image or a Compose file, get a running service with a domain, logs, metrics, variables, databases and previews. It is low-code by default and scriptable all the way down.

What makes it different from Coolify, Dokploy, CapRover and the rest is that nothing is hard-wired. The runtime, network, ingress, egress, builder, build cache, function runner, storage, volume driver, source provider and telemetry store are all components. An admin mounts as many of each as they like; a user picks one per project or per resource.

## Design principles

1. **Modular by contract.** Every component kind has one versioned contract. The core never knows which implementation it is talking to. Components declare capabilities, and the UI disables what a component cannot do, with the reason shown.
2. **One golden path that just works.** A fresh install has a sensible default for every kind and deploys an app with zero configuration. Modularity is something you opt into.
3. **Nothing changes without a preview.** Every edit is staged, diffed and then applied, in the UI, the CLI, the API and the assistant alike.
4. **Typed calls, never shell strings.** The core talks to components over RPC with typed messages. No component and no core code builds a shell command from user input.
5. **Workloads outlive the control plane.** Restarting or upgrading Kild, or a component, never stops a running service.
6. **A single node is a cluster of one.** The server and the node agent speak the same protocol on one machine as they will across many.
7. **Desired state is a document.** Each environment is a versioned document. Diff, undo, rollback, staged changes, import, export and infrastructure-as-code all read and write that one thing.
8. **Small footprint first.** The default install must run comfortably on a small VPS. Heavier options are components the admin chooses to add.
9. **Quality of life is a feature.** Auto-detection that shows its work, one-click fixes, deep links to everything, a keyboard-first UI.

## Who it is for

The owner's stated trust model is **friends and a small team**. That means:

- Users are semi-trusted. They are not anonymous strangers, but they must not be able to read each other's secrets or take over the host by accident or carelessness.
- The default runtime is a hardened container with user namespaces. gVisor and microVMs are available for anything that should be isolated harder.
- Builds share a build daemon with per-workspace cache scopes. Isolating each build in a microVM is planned but is not a launch requirement.

If the audience later becomes paying strangers, the plan already has the levers (a per-project trust level that forces `c/gvisor` or `c/microvm`, isolated builders). See [13-security.md](13-security.md).

## Where Kild can lead

The research found gaps that no existing self-hosted platform fills well:

| Gap | Kild's answer |
|---|---|
| Choosing the isolation level per resource | `c/container`, `c/gvisor`, `c/microvm` behind one UI |
| Outbound control and a stable outbound IP | `e/*` components; no competitor has this |
| Backups beyond "dump the database to S3" | Volume, database and whole-instance backups with restore tests |
| Functions | `f/*` runners; no self-hosted platform has Railway-style functions |
| Cloudflare Tunnel and Tailscale as first-class ingress | `n/cf`, `n/ts` |
| Real multi-node with internal load balancing | Mesh network and agents designed in from the start |
| Per-project roles and scoped tokens | In the data model from P0 |
| Things Railway itself lacks | Signed webhooks, token expiry, OIDC deploys from CI, no 502 on cold start, log drains, cross-environment restore |

## Non-goals

- A hosted SaaS. Kild is installed by its operator.
- Replacing Kubernetes for people who already run it well. Kubernetes is one backend among several, added late.
- libSQL as an engine for Kild's own database. The four supported engines are in D3 in [01-decisions.md](01-decisions.md).
- Running GitHub Actions workflows locally. `b/gh` consumes what a workflow built; it does not run the workflow.
- A custom language for infrastructure-as-code. The file is YAML validated by JSON Schema.

## Glossary

| Term | Meaning |
|---|---|
| Component | A plugin implementing one kind's contract |
| Component instance | One configured copy of a component, for example "R2 bucket adapter for the media account" |
| Binding | The choice of component instance for one aspect of a resource (its backend, builder, ingress and so on) |
| Resource | Something a user creates on the canvas: service, function, database, bucket, volume, sandbox, cron job |
| Environment | A complete, isolated copy of a project's resources (production, staging, a PR preview) |
| Revision | One immutable version of an environment's desired-state document |
| Changeset | Staged edits that have not been applied yet |
| Deployment | An immutable snapshot of one resource's resolved spec plus the image it runs |
| Agent | The privileged process on each node that runs workloads and networking. Not to be confused with AI agents, which this plan calls "assistant" and "cloud coding VMs" |
