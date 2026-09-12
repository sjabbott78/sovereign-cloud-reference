# Sovereign Cloud Reference: ZTSRCP

Zero-Trust Sovereign Regional Cloud Platform — a fully on-premises private cloud built without managed services, cloud providers, or vendor lock-in. Open source tooling throughout, no exceptions. This repository documents two complete iterations of that platform.

---

## What This Repository Is

This is an engineering reference, not a tutorial. It documents the architecture, design decisions, and operational experience from building ZTSRCP across two distinct versions. The decisions captured here — including the ones that didn't survive contact with production — reflect the judgment required to design and operate infrastructure at this layer.

**V1** was the initial build: a functioning private cloud on consumer-grade Intel hardware with external ZFS storage, pfSense HA routing, and a flat VLAN topology. It ran. It also exposed the constraints that made a full rebuild the correct call.

**V2** is the production platform. Hyperconverged Ceph storage inside the cluster, OPNsense HA routing, HP Z4 G4 workstations with ECC RDIMM, a dedicated 10G SFP+ storage mesh, and a BGP security posture built from operational experience. A fundamentally different machine than V1.

The repository preserves both. The V1→V2 evolution is part of the engineering record: the decision to rebuild rather than patch is a judgment call, and the reasons behind it are documented here.

**Why implementation code isn't included:** This platform hosts production workloads for a live, operating business. Publishing the actual Terraform, Ansible, and Helm that implement it would mean publishing real hostnames, internal IP ranges, secrets-handling patterns, and the exact network topology of a system currently running in production — the same sovereignty principle applied elsewhere in this portfolio to training data (see ai-forge-reference) applies here to the infrastructure-as-code itself. What's documented is the architecture and the reasoning behind every decision — enough to evaluate the engineering without exposing the operational specifics of a system that's actually live.

---

## Compliance Baseline

HIPAA requirements were the direct design driver for this platform — not a compliance layer added after the architecture was defined. Every version of this platform was built with the assumption that the systems running on it would store or process PII. That assumption shaped every decision: how the network is segmented, how traffic is encrypted, how access is controlled, how secrets are managed, and how the platform recovers from failure. This comes from direct operational experience building HIPAA-regulated healthcare platforms, not from reading a compliance checklist.

PCI-DSS shares many foundational controls with HIPAA — network segmentation, encryption in transit and at rest, access control, audit logging — and the architecture satisfies much of that overlap naturally. However, PCI-DSS has distinct requirements and a different enforcement model, and claiming it as an equivalent direct design driver would not be accurate.

This is not a claim of compliance. HIPAA has no certification — it is a regulatory standard enforced by HHS through breach investigation and civil penalties, not an auditor-issued credential. What this platform demonstrates is that the architectural decisions most likely to appear over-engineered — OOB network isolation, default-deny networking with no exceptions, end-to-end encryption on every traffic path, etcd encryption at rest, strict service account isolation, out-of-band backup infrastructure — are not over-engineering. They are the baseline required to responsibly build infrastructure for systems that handle PII.

The effect on the architecture is visible throughout this repository:

- **Network isolation:** Out-of-band management traffic is physically separate from application traffic. The monitoring stack has its own network path that remains available when the application VLAN is down. Compromised application traffic cannot reach the management plane.
- **Default-deny networking:** All pod-to-pod and namespace-to-namespace traffic is denied unless explicitly permitted. Kubernetes NetworkPolicies are not advisory — they are enforced at the Calico layer and supplemented by WireGuard encryption at the overlay. A misconfigured workload that opens a port does not automatically receive traffic.
- **Encryption in depth:** End-to-end encryption across every segment of the traffic path, from external client to application pod. Calico WireGuard encrypts pod-to-pod traffic at the overlay layer regardless of application behavior. HTTPS is required on every segment — the internal App VLAN is not treated as a trusted zone.
- **Secrets isolation:** No secrets in version-controlled files. No secrets in environment variables embedded at build time. Vault provides short-lived dynamic credentials delivered at runtime. Kubernetes secrets are encrypted at rest in etcd.
- **Disaster recovery:** HIPAA requires documented, tested recovery procedures with defined RPO/RTO targets. DR is not an afterthought — it was designed as a first-class concern in both V1 and V2, with different approaches suited to each version's storage architecture.

Treating HIPAA as the responsible engineering baseline rather than a compliance checkbox is the correct mental model for any system that stores user data. The gap between "technically works" and "appropriate for production" is exactly the gap that standard describes.

---

## Platform Versions

### V1 — Initial Build

| Component | Implementation |
|---|---|
| **Compute** | Consumer Intel hardware |
| **Hypervisor** | Proxmox VE |
| **Storage** | ZFS over iSCSI — external storage nodes, iSCSI fabric to Proxmox |
| **Networking** | pfSense HA pair, 802.1Q VLAN-tagged smart switch |
| **IaC** | Terraform (Telmate/proxmox provider), Ansible, Jenkins |
| **K8s** | Two-cluster model: platform staging + production, kube-vip BGP for control plane VIP + service IPs |

V1 validated the architecture model: Proxmox as the hypervisor layer, Jenkins for pipeline orchestration, a two-cluster K8s approach, and the decoupled staging model that separates platform staging from application staging. These carried forward.

What V1 exposed: ZFS over iSCSI introduced external dependency and operational complexity that added no resilience benefit over a fully integrated approach. pfSense was open source at the time of selection — Netgate's subsequent move away from open source violated the platform constraint and forced the router decision regardless of technical merit. pfSense's BGP plugin also had maturity gaps, making OPNsense the correct call on both counts. Consumer hardware without ECC memory is not appropriate for a storage-bearing production cluster.

### V2 — Production Platform

| Component | Implementation |
|---|---|
| **Compute** | HP Z4 G4 workstations — Xeon W-2155, 96–104GB ECC RDIMM per node — workstation-class hardware with server-grade components (ECC memory, Xeon W processors) that represents the actual hardware tier found across engineering departments, research facilities, medical offices, and other on-premises environments that do not operate traditional server rooms |
| **Hypervisor** | Proxmox VE (same — carries from V1) |
| **Storage** | Ceph HCI — native Proxmox integration, 2.88TB raw / 960GB usable (3× replication) |
| **Networking** | OPNsense HA pair, three physical networks (VLAN smart switch, Ceph public, 10G mesh) |
| **IaC** | Terraform (bpg/proxmox provider — migrated from Telmate), Ansible, Jenkins |
| **K8s** | Two-cluster model (unchanged) — see shared/ for kube-vip and Calico notes |
| **GPU** | Dual Quadro P5000 (pve-node-01/02), GTX 1060 (pve-node-03) for LLM inference |

**Three physical networks in V2:**
1. **Smart switch** — 802.1Q VLAN-tagged traffic (management, application, DMZ, OOB, cert service, and HA sync)
2. **Dumb switch** — Ceph `public_network` (monitor comms and client I/O) + PBS backup connections
3. **10G SFP+ DAC mesh** — Ceph `cluster_network` (OSD-to-OSD replication only, unnumbered Intel X520-DA2 interfaces)

The separation of Ceph public traffic from cluster replication traffic onto physically distinct networks eliminates the contention that would degrade both in a single-NIC design.

Every tool in V2 — Proxmox, Ceph, OPNsense, Calico, kube-vip, Terraform, Ansible, Jenkins — is open source. This is a hard constraint, not a preference.

**Why Ceph over ZFS/iSCSI:** Storage moves inside the cluster. No external dependency, no iSCSI fabric to maintain, no single storage node whose failure removes the storage substrate. N-1 HA at the storage layer requires N≥3 nodes with native replication — Ceph provides this without a separate storage tier.

**Why OPNsense over pfSense:** Two reasons. First, pfSense is no longer open source — Netgate restricted source access, which violated a hard constraint applied across all projects in this platform. Open source only, no exceptions. Second, OPNsense's FRR (Free Range Routing) plugin is more mature and actively maintained, making it the better fit for the BGP peering required by kube-vip regardless of the licensing issue.

**BGP security posture:** No MD5 auth (OPNsense FRR bug — acknowledged upstream). Compensated with /32 ACLs on all BGP peers and strict prefix lists. GTSM was evaluated and dropped — OPNsense FRR has no UI field for TTL-security configuration.

---

## What Carried Across Both Versions

The `shared/` directory contains documentation for decisions, policies, and patterns that were present in V1 and remain in V2 with minor evolution. These are not repeated in both version folders to avoid implying absence.

- **Pod Security Standards** — PSS Baseline/Restricted policy enforcement was implemented in V1 and carried into V2. The policy boundaries are the same; the enforcement infrastructure (Kyverno) is the same.
- **K8s staging model** — Decoupled staging (ADR-0033): platform staging uses a separate ephemeral K8s cluster; application staging is a namespace on the production cluster. This model was designed in V1 and unchanged in V2.
- **Jenkins shared library** — Pipeline orchestration architecture is the same concept across both versions. Library structure, credential patterns, and shared stage conventions are version-agnostic.
- **kube-vip** — Present in both versions. Handles control plane HA (stable API server VIP) and LoadBalancer service IP advertisement via BGP peering with the edge router (pfSense in V1, OPNsense FRR in V2). Two non-obvious operational constraints carried across both versions:
  - **Bootstrap deadlock:** kube-vip requires the API server for leader election, but the API server isn't reachable until kube-vip advertises the VIP — a circular dependency. Resolved by injecting a static loopback entry (`127.0.0.1 kubernetes <api-server-vip>`) via Ansible on every control plane node at bootstrap, allowing kube-vip to reach the local API server process before the VIP exists on the network.
  - **Calico port 179 race condition:** Calico's `bird` process attempts to bind TCP port 179 (BGP) on startup even when configured for VXLAN mode. Standard Helm values do not correctly propagate the BGP-disable flags to the underlying DaemonSet environment variables. During node failover, if Calico starts milliseconds before kube-vip, it locks port 179 and prevents kube-vip from re-establishing the BGP session — causing the control plane VIP to become unreachable indefinitely. This failure mode does not appear in drain-and-reboot tests; it only surfaces under hard power-cycle chaos testing. Fixed via Kustomize patch to explicitly force `CALICO_IPV4POOL_IPIP: "Never"` on the Calico DaemonSet, bypassing the Helm values gap and reserving port 179 exclusively for kube-vip.

---

## Repository Structure

```
sovereign-cloud-reference/
├── README.md                          ← this file
├── operational-retrospective.md       ← what building two versions taught
├── shared/                            ← decisions and policies carried across both versions
│   ├── README.md
│   ├── cluster-network-security.md
│   ├── decoupled-staging-environments.md
│   ├── disaster-recovery.md
│   ├── high-availability-architecture.md
│   ├── jenkins-pipeline-standard.md
│   ├── kube-vip-bgp-architecture.md
│   ├── observability-architecture.md
│   ├── platform-security-standards.md
│   ├── pod-security-standards.md
│   └── tenant-isolation-and-routing.md
├── v1/                                ← V1 platform — initial build
│   ├── README.md
│   ├── chaos-engineering.md
│   ├── legacy-migration.md
│   ├── network-architecture.md
│   ├── resource-capacity-planning.md
│   └── storage-architecture.md
└── v2/                                ← V2 platform — production
    ├── README.md
    ├── chaos-engineering.md
    ├── network-architecture.md
    ├── resource-capacity-planning.md
    └── storage-architecture.md
```

---

## AI Attribution

The implementation code throughout this project was developed using AI as an active part of the engineering workflow. I will not claim otherwise. What I contributed: the architecture, the constraints definition, the engineering decisions, the "why" behind every design choice, the validation that the implementation was correct for this specific context, the corrections when it wasn't, and the operational knowledge that comes from running these systems in production. What AI contributed: accelerated implementation of those decisions — generating code that I directed, reviewed, tested, and corrected.

I do not view AI-assisted development as a weakness or a shortcut. I view it as the future of engineering. AI is the encyclopedia of software — but you still have to know what problem you are solving, why a particular approach fits your constraints, whether the output is correct, and how to integrate it into a system that actually works. That judgment is what these reference repositories are designed to demonstrate.

This was also a deliberate practice: each of these three projects was chosen to push the complexity of AI-assisted engineering further, building toward the workflow now used in production across all active projects.
