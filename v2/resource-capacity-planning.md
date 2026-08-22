# V2 Resource Capacity Planning

[Back to V2 README](README.md)

## The Problem

Choosing hardware and assuming it is sufficient is not capacity planning — it is optimism. Without explicit accounting, you do not know whether the platform you designed actually fits on the hardware you acquired, whether N-1 failover holds under real failure conditions, or whether adding a workload (an LLM inference tier, a Ceph storage layer, a full staging cluster) leaves the platform with enough headroom to absorb the next failure without cascading.

V2 was designed with specific requirements: uniform nodes, HCI storage, N-1 failover that survives Ceph degraded-state rebalancing, and GPU passthrough for LLM workloads — all on three physical machines. The capacity model is what validates that the hardware chosen actually supports the design. It turns "I think this is enough" into a documented accounting of what is committed, what is reserved, and what remains — before discovering the answer under pressure.

---

## Physical Capacity

V2 runs on three identical HP Z4 G4 workstations. Uniform hardware was a deliberate requirement — V1's mixed-CPU cluster created scheduling imbalance that uniform nodes eliminate entirely. All three nodes run the same Xeon W-2155 CPU, carry ECC RAM, and contribute identical OSD pairs to the Ceph cluster.

GPU passthrough hard-binds the LLM VMs to specific nodes. To prevent AI workloads from starving platform infrastructure, capacity is calculated using **Effective Platform RAM** — raw RAM minus the GPU VRAM and LLM VM reserves per node.

| Node | CPU | Threads | Raw RAM | GPU VRAM | LLM-VM Reserve | Effective Platform RAM |
|---|---|---|---|---|---|---|
| pve-node-01 | Xeon W-2155 | 20 | 104 GB ECC | 32 GB (2× P5000) | − 20 GB | **84 GB** |
| pve-node-02 | Xeon W-2155 | 20 | 104 GB ECC | 32 GB (2× P5000) | − 20 GB | **84 GB** |
| pve-node-03 | Xeon W-2155 | 20 | 96 GB ECC | 6 GB (GTX 1060) | − 12 GB | **84 GB** |
| **Total** | | **60** | **304 GB** | **70 GB** | **− 52 GB** | **252 GB** |

The effective platform RAM is uniform across all three nodes — 84GB each — despite the raw RAM difference on pve-node-03. This simplifies N-1 failover math: any single node loss leaves 168GB of effective platform RAM on the surviving pair.

---

## Infrastructure Allocation ("Landlord" Cost)

RAM is strictly reserved — no overcommit. CPU is oversubscribed safely. All VM disks are explicitly mapped to their storage backend.

| Component | Qty | vCPU | RAM (per VM) | Total RAM | Disk (per VM) | Backend |
|---|---|---|---|---|---|---|
| **Network & Security Core** | | | | | | |
| OPNsense HA | 2 | 4 | 6 GB | 12 GB | 16 GB | Ceph RBD |
| Nginx Gateway HA | 2 | 1 | 2 GB | 4 GB | 10 GB | Ceph RBD |
| Cert Service | 1 | 2 | 2 GB | 2 GB | 10 GB | Ceph RBD |
| **Production K8s** | | | | | | |
| Control Plane VMs | 3 | 4 | 8 GB | 24 GB | 32 GB | Ceph RBD |
| Worker Nodes | 3 | 8 | 32 GB | 96 GB | 50 GB | Ceph RBD |
| **Staging K8s** | | | | | | |
| Control Plane VMs | 3 | 2 | 4 GB | 12 GB | 20 GB | Ceph RBD |
| Worker Nodes | 3 | 4 | 6 GB | 18 GB | 30 GB | Ceph RBD |
| **Platform Services** | | | | | | |
| MinIO HA | 2 | 2 | 1 GB | 2 GB | 16 GB | local-lvm |
| Jenkins | 1 | 2 | 8 GB | 8 GB | 50 GB | Ceph RBD |
| Monitoring VM | 1 | 2 | 8 GB | 8 GB | 32–40 GB | Ceph RBD |
| **Hypervisor & Storage** | | | | | | |
| Ceph overhead | 3 nodes | — | 16 GB | 48 GB | — | Raw disk |
| Proxmox hypervisor | 3 nodes | — | 2 GB | 6 GB | — | Local boot |
| **Total Committed** | | **78** | | **240 GB** | | |

240GB committed against 252GB effective leaves **12GB of buffer** — 95% allocation. Staging nodes use memory ballooning; actual consumption during normal operations is closer to 70%.

**Why V2 staging is three nodes instead of one:**
V1 staging ran on a single node on pve-node-01. When pve-node-01 failed in the N-1 scenario, staging was lost entirely. V2 staging uses a full three-node cluster spread across all three physical nodes — a node failure loses one staging control plane and one staging worker, not the entire staging cluster. The hardware budget to support this exists because V2 nodes carry three times the RAM of V1 nodes.

---

## LLM VM Allocation (Local Storage, Hardware-Bound)

GPU passthrough prevents live migration — each LLM VM is permanently bound to its physical node. These VMs are excluded from Ceph and from the shared VM OS disk pool. Model weights require extreme sequential I/O that benefits from local NVMe rather than network-backed Ceph storage.

| VM | vCPU | RAM | Disk | Backend | GPU | Node |
|---|---|---|---|---|---|---|
| llm-vm-01 | 6 | 20 GB | 130 GB | local-lvm | 2× Quadro P5000 | pve-node-01 |
| llm-vm-02 | 6 | 20 GB | 130 GB | local-lvm | 2× Quadro P5000 | pve-node-02 |
| llm-vm-03 | 6 | 12 GB | 130 GB | local-lvm | GTX 1060 | pve-node-03 |
| **Total** | **18** | **52 GB** | **390 GB** | | | |

RAM per VM is sized to the model being loaded, not rounded up generously. The models running on llm-vm-01 and llm-vm-02 require approximately 19GB to load cleanly — 20GB provides a working margin without excess. llm-vm-03 runs lighter models matched to the GTX 1060's VRAM capacity; 12GB is sized by the same principle. Oversizing LLM VM RAM beyond what the model actually requires would reduce the effective platform RAM budget without any operational benefit.

---

## Production Worker Capacity Model

Each production worker node carries 32GB RAM. After kubelet and OS reservations, 30GB is allocatable to pods.

| Layer | RAM |
|---|---|
| Kubelet + OS reserve | 2 GB |
| **Allocatable to pods** | **30 GB** |
| Platform services (databases, ingress, policy engine) | ~8 GB |
| **Available for application workloads** | **~22 GB per node** |

**Priority classes:**
Two priority classes govern pod eviction order under resource pressure. Platform-critical covers stateful infrastructure and application workloads that must remain stable. A lower-priority class covers workloads that can be safely interrupted and requeued — these are evicted first under memory pressure, including during Ceph degraded-state rebalancing after a node failure.

---

## N-1 Failover Analysis

**Fail Static policy:** VMs on the failed node do not automatically migrate to surviving nodes. Automatic migration under node failure creates a thundering herd — surviving nodes receive the full resource load of the failed node simultaneously while also handling Ceph degraded-state rebalancing. The platform stays static: dead workloads stay dead, surviving nodes run only their original allocation.

**Scenario: pve-node-01 fails completely.**

- **LLM VMs:** llm-vm-01 goes offline. It does not migrate (GPU binding + Fail Static). llm-vm-02 assumes the full inference load.
- **K8s control plane:** One control plane VM lost. Two remaining nodes maintain etcd quorum.
- **K8s workers:** One production worker lost. The Kubernetes scheduler evicts pods from the dead worker and reschedules onto the two surviving workers.
- **Storage:** Ceph detects two OSDs offline. Continues serving reads and writes in degraded state. Begins rebalancing data across the remaining four OSDs on nodes 02 and 03.
- **Network:** OPNsense CARP VIPs shift to the standby instance. Traffic resumes within the CARP failover window.
- **Singleton VMs:** Jenkins, cert service, and monitoring are defined as Proxmox HA singletons — they migrate to surviving nodes.

**Survival math on pve-node-02 and pve-node-03 (168GB effective combined):**

| Allocation | RAM |
|---|---|
| Ceph + Proxmox overhead (2 nodes) | 16 GB |
| Surviving production workers (2 of 3) | 48 GB |
| Surviving production control planes (2 of 3) | 16 GB |
| HA firewalls and gateways | 8 GB |
| Migrated singletons (Jenkins, monitoring, certs) | 18 GB |
| **Total consumed** | **106 GB** |
| **Physical headroom** | **62 GB** |

**Result: Production survives with 62GB of unallocated physical RAM.** The headroom exists specifically to absorb the memory spikes from Ceph's degraded-state data recovery — rebalancing four OSDs across two nodes under sustained I/O is memory-intensive, and the 62GB buffer means this activity does not threaten any surviving workload.

---

## Storage Capacity Plan

Ceph provides 2.88TB raw across six OSDs. With 3× replication, usable capacity is 960GB. The safe operating threshold is 85% of usable — 816GB — beyond which Ceph begins refusing writes to prevent pool lock-up.

| Layer | Committed |
|---|---|
| VM OS and data disks (Ceph RBD) | 580 GB |
| Production K8s PVCs (PostgreSQL, OpenSearch, Redis, Ingress) | 165 GB |
| Staging K8s PVCs (reduced capacity) | 36 GB |
| **Grand total committed** | **781 GB** |
| **Safe ceiling (85%)** | 816 GB |
| **Permanent safety buffer** | **35 GB** |

The 781GB committed figure represents all hypervisor platforms, staging databases, and production databases operating at 100% capacity simultaneously. The 35GB buffer below the 85% threshold ensures Ceph never reaches the write-refusal state under normal operation.

See [V2 Storage Architecture](storage-architecture.md) for Ceph pool design, OSD configuration, and the public/cluster network split.

---

## Related Documentation

- [V1 Resource Capacity Planning](../v1/resource-capacity-planning.md) — the mixed-hardware, 96GB predecessor and its constraints
- [V2 Storage Architecture](storage-architecture.md) — Ceph HCI design, OSD layout, replication model
- [V2 Network Architecture](network-architecture.md) — physical network separation supporting Ceph and LLM VM traffic
- [High Availability Architecture](../shared/high-availability-architecture.md) — Fail Static policy, CARP/VRRP failover, Proxmox HA singletons
