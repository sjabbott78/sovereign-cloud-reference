# Platform Security Standards

[Back to Main README](../README.md)

## The Problem

Default platform configurations create attack surface at every layer. A service running as root, a sudo rule scoped to a wildcard, a process that can write anywhere on the filesystem, a Kubernetes cluster storing secrets in base64 plaintext — each is an independent entry point that a narrow exploit can pivot through into a wider compromise.

Defense in depth requires hardening at each layer independently. A strong Kubernetes security posture does not compensate for a poorly isolated host service. A hardened host baseline does not compensate for plaintext secrets in etcd. Each layer must hold on its own, because the assumption that another layer will catch what this one misses is how breaches propagate.

Three independent hardening layers are enforced across the platform. Each is applied uniformly — not selectively based on perceived risk.

---

## Host OS Hardening Baseline

Every VM and LXC container deployed on the platform receives the same host hardening baseline before handling production traffic. Applied uniformly by Ansible on every provisioning run — no manual exceptions.

### Kernel Parameters

IPv6 is disabled system-wide. ICMP redirects are rejected in both directions to prevent routing table manipulation. Source routing is disabled. Martian packet logging is enabled. TCP SYN cookies are enforced against SYN flood attacks.

**Why disable IPv6 system-wide:**
OPNsense manages all network policy at the edge. IPv6 on individual hosts creates a parallel network stack that firewall rules written for IPv4 do not cover. A service that binds to an IPv6 address bypasses the IPv4 iptables rules entirely. Disabling it at the kernel level closes that gap across every host uniformly.

### SSH Access Control

Password authentication is disabled. Root login is prohibited except via key. X11 forwarding is disabled. The platform uses a jump host pattern — internal VMs accept SSH only from authorized management sources, not from arbitrary subnets.

### Atomic Firewall — Default DROP

All hosts run a local iptables firewall with a strict default DROP policy on all chains. Rules are applied atomically from a static file using `iptables-restore` — never applied piecemeal via scripts or individual commands.

The baseline allows only: established and related connections, loopback, and ICMP. Hosts participating in a Keepalived HA pair additionally allow VRRP and its multicast group. All service-specific ACCEPT rules are scoped to an exact source role and exact port — no broad subnet allows, no port ranges wider than the service requires.

**Why atomic application:**
Applying firewall rules incrementally creates windows where the policy is partially applied. A failed mid-script rule can leave the host in an open or locked-out state. Atomic restore means the transition is instantaneous — the previous ruleset is replaced in full, not modified in place.

---

## Service Isolation

Every custom daemon and platform service runs under a dedicated system user with the minimum permissions required to perform its function. Shared service accounts are never used.

### Dedicated Service Users

Each service user is a system account with no login shell and no interactive access. It owns only the paths it legitimately writes to. Services never run as root or as any interactive user account.

### File and Directory Permissions

Permissions are always set explicitly — never left to OS defaults.

| Path Type | Owner | Group | Mode |
|---|---|---|---|
| Service binary / script | service-user | service-user | `0700` |
| Service config directory | root | service-user | `0750` |
| Config files | service-user | service-user | `0400` |
| Log directory | service-user | service-user | `0755` |
| Staging / temp directory | service-user | service-user | `0700` |
| Sudoers file | root | root | `0440` |
| Systemd unit file | root | root | `0644` |

### Privilege Escalation Containment

When a service requires elevated privileges for a specific operation, sudo access is scoped to exactly that command — full binary path, explicit arguments, no wildcards. One sudoers file per service. All sudoers files are validated with `visudo -cf` during pipeline execution before deployment.

**Correct pattern:** the service can restart one specific unit, or copy one specific file from its staging directory to its destination. Nothing more.

**Never:** a sudo rule scoped to a full binary path with no argument constraints, or any form of `ALL`.

**Why exact-path scoping:**
A sudoers entry scoped to a binary without argument constraints grants the service the ability to invoke that binary with any arguments — far beyond what any individual service requires. Exact-path scoping means a compromised service account can execute only the specific operations it was granted. The blast radius of a compromise is bounded by the sudoers entry, not by what the binary can do in general.

### Python Agent Standards

Platform agents written in Python run inside a per-service virtual environment, isolated from the host Python installation.

Subprocess invocations use a pre-defined command dictionary of full absolute paths — no shell interpolation, no string splitting, no `shell=True`. Commands that are not in the dictionary cannot be called. This eliminates an entire class of command injection paths regardless of what input a compromised upstream service might send.

File writes use an atomic staging pattern: the agent writes to a `.tmp` file, calls fsync, then atomically replaces the target. No downstream consumer of those files can read a partial write. For privileged write targets, the agent writes to its own staging directory first, then promotes the file via an explicit sudo copy scoped to exact paths — the service user never acquires write access to the privileged path directly.

All agents handle SIGTERM and SIGINT with explicit signal handlers for clean shutdown rather than relying on default process termination behavior.

### Systemd Sandboxing

All custom daemons run in a systemd sandbox configured to contain the blast radius of a successful code execution exploit. Key directives:

- **`ProtectSystem=strict`** — the OS filesystem is read-only for the process; `ReadWritePaths` then enumerates the specific log and staging directories the service legitimately writes to, and nothing else
- **`NoNewPrivileges=true`** — the process cannot gain additional privileges through setuid, setgid, or filesystem capabilities after start
- **`PrivateTmp` / `PrivateDevices`** — isolated /tmp and no device access
- **`ProtectKernelTunables` / `ProtectKernelModules` / `ProtectControlGroups`** — process cannot modify kernel parameters, load modules, or alter cgroup configuration
- **`CapabilityBoundingSet=` (empty) / `AmbientCapabilities=` (empty)** — no Linux capabilities granted; process runs with zero elevated privileges
- **`SystemCallFilter=@system-service`** — only the system call groups appropriate for a daemon are permitted; all others return EPERM

**Why `ProtectSystem=strict` with explicit micro-holes rather than broad write access:**
A service that can write anywhere on the filesystem can modify its own binary, alter other services' configuration, or drop files into system paths. `ProtectSystem=strict` makes the entire OS filesystem read-only for the process, then `ReadWritePaths` punches only the exact paths the service needs. A compromised service cannot write outside those paths regardless of what code is executing.

---

## Kubernetes Encryption at Rest

By default, Kubernetes stores Secrets and ConfigMaps in etcd as base64-encoded plaintext. Base64 is encoding, not encryption — anyone with read access to the etcd datastore can retrieve every secret in the cluster in cleartext.

The platform enforces AES-CBC 256-bit encryption at rest for all Kubernetes Secrets and ConfigMaps. The encryption configuration is applied cluster-wide across all namespaces.

**Configuration is managed exclusively by Ansible** — the encryption provider config is templated and deployed during cluster bootstrap. Manual editing of this file is prohibited; it will be overwritten on the next pipeline run and could leave the cluster unable to decrypt its own state.

### Key Management — Honest Limitation

The platform runs on local bare-metal infrastructure without a cloud KMS or physical HSM. The encryption key is stored on the control plane node filesystem, locked to root-only permissions.

**Compromise boundary:** A root compromise of any control plane node results in key theft.

**Compensating controls:**
- Encryption config file is locked to root-only permissions
- No tenant workloads are permitted to schedule on control plane nodes
- Control plane nodes are on the Application VLAN with VPN-gated management access

This is an explicit, documented limitation — not an oversight. Without a hardware security module, the key must live somewhere on the filesystem. The compensating controls bound the blast radius: gaining the key requires root on a control plane node, which requires compromising VPN access and the node itself.

### Key Rotation

Key rotation follows an append-restart-rewrite-purge sequence to maintain availability throughout. The new key is introduced as the primary write key while the old key remains readable, all existing secrets are force-rewritten to encrypt them with the new key, and only then is the old key removed.

Rotation is performed quarterly and immediately following any suspected control plane compromise. The full rotation runbook is documented in the operational guides — it is tested, not theoretical.

---

## Related Documentation

- [Pod Security Standards](pod-security-standards.md) — Kubernetes admission control and workload-level isolation
- [Cluster Network Security](cluster-network-security.md) — WireGuard overlay encryption and default-deny NetworkPolicies
- [Network Architecture](network-architecture.md) — Physical network segmentation, VLAN topology, and BGP security controls
- [Observability Architecture](observability-architecture.md) — OOB VLAN isolation for the monitoring plane
