# V1 Resource Capacity Planning

[Back to V1 README](README.md)

## The Problem

Running multiple workloads on fixed hardware without explicit capacity accounting is building blind — you assume things will fit and find out they don't at runtime. A VM fails to start because RAM is already committed. A database gets OOM-killed because a co-located workload grew into the headroom you thought existed. A node failure causes cascading pressure because the apparent slack was already spoken for by something else.

V1 ran a production Kubernetes cluster, a staging cluster, an HA network tier, and a growing PaaS layer on 96GB of consumer hardware with no budget for more. The only way to make deliberate tradeoffs — shrink staging to free RAM for production, size worker nodes to absorb database workloads without competing for memory — was to know exactly where every gigabyte was committed. Without that accounting, those tradeoffs happen by accident instead of by design.

---

## Physical Capacity

V1 ran on three consumer-grade workstations acquired as available hardware, not as a matched set. The result was a mixed-hardware cluster with meaningfully different CPU thread counts per node — a scheduling constraint that Proxmox had to work around rather than optimize for.

| Node | CPU | Threads | RAM | Role |
|---|---|---|---|---|
| pve-node-01 | Intel i7-8700K | 12 | 32 GB | Primary Leader |
| pve-node-02 | Intel i5-9500 | 6 | 32 GB | Compute |
| pve-node-03 | Intel i7-7700T | 8 | 32 GB | Compute |
| **Total** | | **26** | **96 GB** | |

Production VMs were distributed across all three nodes. The staging cluster ran as a single control plane and single worker, both on node-01, to free RAM for the production cluster and the PaaS layer.

Mixed CPU performance profiles meant workload scheduling was uneven across nodes — a workload pinned to pve-node-02 had half the thread capacity of the same workload on pve-node-01. This was a constraint of the available hardware, not a design preference.

---

## Infrastructure Allocation ("Landlord" Cost)

RAM is strictly reserved — overcommitting RAM causes swap, which on production workloads causes latency and eventual OOM kills. CPU can be oversubscribed safely because most processes are not simultaneously CPU-bound.

| Component | Qty | vCPU | RAM (per VM) | Total RAM | Notes |
|---|---|---|---|---|---|
| **Network Core** | | | | | |
| HA Routers (pfSense) | 2 | 2 | 6 GB | 12 GB | Active/Passive CARP |
| HA Gateways (Nginx) | 2 | 1 | 2 GB | 4 GB | Active/Passive VRRP |
| **Production Cluster** | | | | | |
| Control Plane VMs | 3 | 2 | 6 GB | 18 GB | Sized for etcd write pressure |
| Worker Nodes | 3 | 4 | 14 GB | 42 GB | Fat nodes — host database workloads |
| **Staging Cluster** | | | | | |
| Control Plane VM | 1 | 2 | 4 GB | 4 GB | Node-01 only — ballooning enabled |
| Worker Node | 1 | 2 | 6 GB | 6 GB | Node-01 only — ballooning enabled |
| **Hypervisor Overhead** | 3 | — | 2 GB | 6 GB | ZFS ARC + Proxmox per node |
| **Total Committed** | | **20** | | **92 GB** | **95% of raw capacity** |

Staging VMs used memory ballooning — allocated RAM is reclaimed by the hypervisor when idle, reducing actual physical consumption during periods of low activity. Ballooning was enabled on staging only. Production VMs ran with fixed RAM allocation — ballooning on database workloads causes latency spikes when the hypervisor reclaims and then re-grants memory under load, which is not acceptable for production databases. Staging could tolerate those spikes; production could not.

The 6GB staging worker imposed a further constraint on platform services: the staging cluster could run one database engine (either PostgreSQL or MariaDB, not both) plus Redis. Running both database engines simultaneously would have exhausted worker memory even with ballooning. Staging deployments had to choose which database their workload required.

**Why fat worker nodes:**
Platform database services (PostgreSQL HA, MariaDB Galera, Redis Sentinel) run on the worker pool. These require predictable memory — a database OOM kill corrupts in-flight transactions. 14GB per worker provided enough headroom to run multiple co-located database replicas without competing for memory.

---

## Multi-Tenant Capacity Model

The three production worker nodes contributed 42GB total. After platform service overhead, the usable application budget was **36GB**.

ResourceQuotas enforced per-namespace limits to ensure no single tenant could exhaust the shared worker pool. NetworkPolicies blocked cross-namespace traffic regardless of resource availability.

A typical tenant stack — web tier, HA database, and Redis Sentinel — consumed approximately 4–5GB. Based on RAM allocation alone, the worker pool could theoretically support seven or eight concurrent tenants before approaching saturation. In practice, real user traffic — CPU contention under concurrent requests, database query pressure, and I/O patterns — would reduce that number meaningfully. The RAM math defines the ceiling; actual workload characteristics determine the real limit.

---

## N-1 Failover Analysis

The N-1 constraint requires the platform to survive the complete loss of any single node. pve-node-01 was the worst-case failure — highest thread count, and the node hosting both staging VMs.

**Scenario: pve-node-01 fails completely.**

- **Staging cluster:** Lost entirely and unrecoverable. Both the staging control plane and the staging worker ran on node-01. A single-node Kubernetes cluster has no etcd quorum to maintain — when node-01 goes, 0 of 1 control planes remain. There is no migration attempt and no rescheduling; the staging cluster is simply gone. This was an accepted consequence of concentrating staging on one node to preserve RAM for production.
- **Network:** pfSense CARP and Nginx VRRP shift to passive instances on pve-node-02/03. Traffic continues within the CARP/VRRP failover window.
- **Production control plane:** One control plane VM lost. Two remaining nodes maintain etcd quorum (2 of 3).
- **Production workers:** One worker lost. Two remaining workers absorb rescheduled workloads.

**Survival math on pve-node-02 and pve-node-03 (64GB combined):**

| Allocation | RAM |
|---|---|
| Infrastructure (routers, gateways) | 16 GB |
| Production control plane (2 of 3) | 12 GB |
| Hypervisor overhead (2 nodes) | 4 GB |
| **Infrastructure subtotal** | **32 GB** |
| Available for workers | 32 GB |
| Actual worker load (2 of 3 workers) | 28 GB |
| **Physical headroom** | **4 GB** |

**Result: Production survives with 4GB of physical headroom and no swapping.** The platform remains fully operational under N-1 failure at the cost of reduced capacity and complete loss of staging.

---

## Known Limitations

- **Mixed hardware** — uneven thread counts across nodes created scheduling imbalance. Workloads on pve-node-02 had access to half the CPU threads of pve-node-01.
- **95% RAM utilization** — no room for unplanned growth. A new tenant or an oversized workload would require evicting something else first.
- **Staging is a casualty of N-1** — the staging cluster ran on a single node by design (resource constraint). Node failure destroys staging entirely.
- **No storage node redundancy** — the external ZFS/iSCSI storage server was a separate single point of failure outside this N-1 analysis. See [V1 Storage Architecture](storage-architecture.md).

These were accepted constraints of the available hardware budget, not oversights. They became the requirements specification for V2.

---

## Related Documentation

- [V1 Storage Architecture](storage-architecture.md) — external ZFS/iSCSI storage server and its independent failure domain
- [V1 Network Architecture](network-architecture.md) — single-switch physical topology and VLAN segmentation
- [V2 Resource Capacity Planning](../v2/resource-capacity-planning.md) — how uniform hardware and HCI addressed these constraints
