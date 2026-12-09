# Runtime backends and volumes

## Workload spec

Kild converts every input (a Docker image, a Compose file, a `docker run` command, a builder's output) into one platform-level spec. Backends receive only this.

| Field | Notes |
|---|---|
| `image` | Reference plus digest |
| `architecture` | `amd64`, `arm64` or `riscv64`. See "Architectures" below |
| `process` | `command`, `entrypoint`, `user`, `workdir`, `tty` |
| `env`, `secrets` | Resolved values; secrets by reference until the last hop |
| `files` | Single files mounted at a path: content, mode, owner. See "File mounts" in [17-adopted-features.md](17-adopted-features.md) |
| `resources` | CPU, memory, pids, IO, optional GPU |
| `mounts` | Volume references only. Users can never name a host path |
| `ports` | Name, port, protocol |
| `health` | Command or HTTP probe, intervals, deploy-time or continuous |
| `stop` | Signal and grace period |
| `runtimeHints` | Backend-specific knobs under a namespaced key |
| `labels` | Deployment id, resource id, environment id |

It is deliberately not the OCI runtime spec, which is shaped around Linux namespaces on one host and cannot be honoured by a VM or Kubernetes. Each backend generates whatever its runtime needs internally.

The spec is an **allowlist**. Anything not in it cannot be expressed: privileged mode, added capabilities, devices, host networking or PID namespace, bind mounts, `volumes_from`, `security_opt` and the Docker socket are simply absent for non-admins. See [13-security.md](13-security.md).

### Compose import

Compose is an input format only. `compose-go` parses it fully (interpolation, profiles, `extends`, includes), then a one-way conversion maps services to resources, `depends_on` conditions to deploy ordering, `build` to a builder binding named volumes to platform volumes, and `configs`, `secrets` and single-file bind mounts to file mounts. The import screen shows a per-field report of what mapped, what was dropped and why.

## Backend contract (`kild.container.v1`)

The contract is declarative at the top and streaming underneath:

| Call | Purpose |
|---|---|
| `GetInfo`, `Fingerprint` | Capabilities, available runtimes, node resources, kernel and architecture |
| `Validate(spec)` | Errors, warnings, ignored fields. Runs before deploy |
| `Apply(spec) → handle` | Make this workload exist and run |
| `Watch() → stream` | State changes: started, exited with code, out of memory, unhealthy |
| `Stop`, `Signal`, `Delete` | |
| `Update(handle, resources)` | Live limit changes where supported |
| `Recover`, `List` | Reattach after a restart |
| `Exec`, `Attach` | Bidirectional stream with resize, for terminals |
| `Logs`, `Stats` | Streams |
| `Files` | List, stat, read, write, make directory, rename and remove inside the workload or a volume, streamed. Used by the file browser, SFTP and the sandbox file API |
| `PortForward` | A byte stream into the workload's network; used for TCP ports, the database explorer and SSH forwarding |
| `NetworkAttach` | Join a platform network (see [06-networking.md](06-networking.md)) |
| `VolumeAttach`, `VolumeDetach` | |
| `Checkpoint`, `Restore` | Optional; filesystem or memory |

Declarative `Apply` and `Watch` are what let Kubernetes and Incus fit. Imperative runtimes implement them with a helper in the Go SDK that turns `Apply` into create and start calls and keeps a small reconcile loop.

Restart policy is enforced by the agent from `Watch` events, so it is identical on every backend.

## Host image service

The agent owns one image and layer store per node, built on containerd's content store. Every backend on the node gets images from it:

- container and gVisor backends unpack to an overlay snapshot;
- microVM and VM backends convert layers into a block image (ext4 or erofs) once and cache it by digest.

Images always come from a registry (the embedded one or an external one), never from a builder's private store. That is what lets any backend on any node run any build.

## Backends

### `c/container` (P1, default)

containerd 2 with crun as the runtime binary, runc as a fallback. crun is executed as a separate program, never linked, which keeps its GPL licence at arm's length.

Defaults: a user namespace per workload, all capabilities dropped and a minimal set added back, no-new-privileges, default seccomp profile, cgroup v2 limits for CPU, memory, pids and IO. cgroup v2 is a hard requirement.

It accepts other OCI runtime handlers generically (any runtime containerd can launch), on a best-effort basis. Tuned support for gVisor lives in `c/gvisor`.

containerd does not keep logs for us. A small logging binary attached to each shim writes rotated files and forwards to the telemetry pipeline.

### `c/gvisor` (P3)

A separate component (D11) that shares a runtime library with `c/container` and adds what is specific to gVisor:

- **Platform selection**: systrap by default, the KVM platform on bare metal.
- **Checkpoint and restore** by driving `runsc` directly, since the containerd shim does not expose it. This gives sandboxes pause, resume and snapshots on hosts without KVM.
- **Compatibility preflight**: `Validate` warns about features gVisor does not support (io_uring, some syscalls, KVM inside the sandbox).
- **Tuning**: root filesystem overlay mode, direct filesystem access, network stack mode, GPU proxy.
- **Its own pinned `runsc` release and patch set**, independent of `c/container`'s release cadence.

It is the recommended backend for anything marked untrusted on hosts without `/dev/kvm`.

### `c/microvm` (P4)

Upstream Firecracker, with the virtual machine monitor swappable (Cloud Hypervisor as the second option).

- **Root filesystem**: a read-only block image built from the OCI image, plus a sparse writable disk, joined inside the guest with overlayfs.
- **Guest init and agent** (`kild-init`, Rust): PID 1 in the guest. It talks to the host over vsock and provides exec, logs, stats, health probes and file access. The same agent serves sandboxes.
- **Network**: one tap device per VM, placed in the namespace the platform prepared.
- **Jailer** for every VM.
- **Snapshots**: used for sandbox pause, resume and fast starts. A memory snapshot only restores on the same CPU model and host kernel, and guests are reseeded on restore so they do not share random state.
- **Guest kernel**: Kild ships and updates one. This is a standing maintenance cost.
- The component detects a missing `/dev/kvm` and disables itself with a clear message.

**PVM** (running without hardware virtualisation) is an experimental option: `vmm: cloud-hypervisor` with `accel: pvm`, documented as "you supply a patched host kernel and a patched guest kernel". It is not a separate backend and is not promoted in the UI.

### `c/kvm` (P4)

Regular virtual machines, implemented by wrapping Incus. A VM is its own resource kind sharing the common workload base (image source, env, ports, network, limits, health) and adding VM-only fields: a persistent root disk, a cloud image with cloud-init, a serial or graphical console in the browser, snapshots.

"Run an OCI image inside a VM for isolation" is `c/microvm`, not this.

### `c/kubernetes` (P4)

A whole cluster is one target. Mapping:

| Kild | Kubernetes |
|---|---|
| Project environment | Namespace with ownership labels |
| Service | Deployment, or StatefulSet when it has a single-writer volume |
| Ports | ClusterIP Service |
| Health | Liveness, readiness and startup probes |
| Volumes | PersistentVolumeClaim from an admin-chosen StorageClass |
| Private network | Default-deny NetworkPolicy allowing same-namespace traffic |

Objects are written with server-side apply under one field manager, so edits made with kubectl show up as drift. Status comes back through informers. Restart policies other than "always" are reported as unsupported through capabilities. Networking uses the `foreign` attachment (see [06-networking.md](06-networking.md)).

### `c/docker` (optional, P3)

For hosts where the admin wants workloads on an existing Docker daemon. Not required by anything.

## Architectures (D12)

Workloads can be `amd64`, `arm64` or `riscv64`.

- Each backend reports, per node, which architectures it runs natively and which it can emulate.
- Two admin switches per backend instance: "projects may choose an architecture" and "allow emulation", the second with the list of architectures to emulate. Both are off by default, so a fresh install runs everything on the host's own architecture.
- `architecture` is a binding like the others: the instance default is the host's architecture, and a project, environment or resource can override it. The picker offers only what a bound backend can actually run.
- **Placement**: a node with that CPU first. If there is none, emulation, but only on a backend where the admin allowed it. If neither is possible, the change is rejected before deploy with a message naming the missing node or switch.
- Emulated workloads carry an "emulated, slow" label on the canvas and the deployment page, and their health-check timeouts are multiplied.

| Backend | Native | Emulation |
|---|---|---|
| `c/container` | The node's architecture | User-mode emulation, any of the three |
| `c/kvm` | The node's architecture | Full-system emulation, any of the three. Slowest, most compatible |
| `c/gvisor` | amd64 and arm64 nodes | None |
| `c/microvm` | amd64 and arm64 nodes | None |
| `c/kubernetes` | Whatever the cluster's nodes offer, selected by node label | None |
| `c/docker` | The node's architecture | Whatever the daemon has registered |

What follows from the choice:

- **Images**: the image service pulls the manifest for the workload's architecture and refuses an image that does not have one.
- **Builds** target the service's architecture: natively on a build node of that architecture when one exists, otherwise by cross-compiling or under emulation. See [07-build-and-source.md](07-build-and-source.md).
- **Functions**: isolate runners run on the node's own architecture only. Process-tier functions follow the rules above.
- **GPUs** are only offered on native placements.

Phases: the field, native placement and arm64 hosts in P1; emulation on `c/container` and in builds in P3; choosing between nodes of different architectures arrives with multi-node in P4; `c/kvm` emulation and riscv64 in P4b.

## Volumes (`v/*`)

Volumes are their own kind. Each backend declares which volume kinds it accepts (a directory, a block device, a claim).

| Driver | Backing | Snapshots | Phase |
|---|---|---|---|
| `v/dir` | Host directory | No | P1 |
| `v/btrfs`, `v/zfs` | Subvolume or dataset | Yes, cheap clones and quotas | P2 |
| `v/image` | Raw image or LVM thin volume, for microVMs and VMs | Depends on backing | P4 |
| `v/nfs` | Shared mount | No | P3 |
| `v/csi` | For `c/kubernetes` | Driver-dependent | P4 |
| `v/bucket` | A volume stored in a bucket | Experimental | Not scheduled |

Contract: create, resize (grow only), attach, detach, snapshot, clone, restore, usage.

Rules:

- **Single writer.** A volume attaches to one workload at a time, enforced with a lease and a generation number. A resource with a volume cannot have more than one replica; replicas that need shared data use a bucket or `v/nfs`.
- **Mounted at start only**, never during build or pre-deploy, matching Railway.
- **Moving a volume between nodes** is snapshot, transfer, restore, with downtime. The UI shows this plainly.
- **Restore is staged.** Restoring a backup creates a new volume and stages the swap; the old volume is kept unmounted until the user removes it.
