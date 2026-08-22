# High Availability Architecture

[Back to Main README](../README.md)

## The Problem

Having multiple nodes does not guarantee availability. A three-node cluster that automatically migrates workloads when a node fails can cascade into a complete outage if the surviving nodes lack the capacity to absorb the load — the failover mechanism becomes the cause of the wider failure.

Three distinct failure modes exist at three distinct layers, and each requires a different mechanism:

At the network layer, a single edge router or ingress gateway is a hard single point of failure. Losing it takes down all inbound traffic regardless of cluster health.

At the compute layer, automated VM and pod migration during a node failure introduces a thundering herd problem. Surviving nodes simultaneously absorb Ceph rebalancing I/O, pod rescheduling, and the CPU and RAM spike of booting migrated VMs — all at once, under degraded capacity. Automated recovery becomes the cause of the cascading failure.

At the storage layer, centralized storage creates a dependency boundary outside the cluster. If storage is unavailable, compute cannot recover regardless of node health.

A single HA strategy does not address all three. Each layer needs an independent mechanism suited to its own failure modes.

---

## Compounding Constraints

Several factors compound the problem and rule out naive recovery approaches — particularly automated migration during node failure.

**The thundering herd problem — observed in V1:**
When a node failed under V1, automated VM migration triggered simultaneous boots on surviving nodes. The ZFS/iSCSI storage layer was hammered by concurrent I/O from all migrating VMs at once, causing cascading OOM failures on the nodes that were supposed to be absorbing the workload. The recovery mechanism caused the wider outage. This was not theoretical — it was observed directly.

**N-1 capacity is headroom for stability, not for migration:**
Surviving nodes carry N-1 capacity reserves to absorb storage rebalancing I/O and remain stable — not to absorb migrated VMs on top of that. Allowing migration would consume the reserved headroom during exactly the moment it is most needed, eliminating the safety margin the capacity plan exists to guarantee.

**Hard anti-affinity extends the same principle to pods:**
Pods are intentionally prevented from rescheduling onto surviving nodes by hard anti-affinity rules. Surviving nodes are already under stress from storage rebalancing — adding rescheduled pod load compounds it. Workloads are designed to tolerate a reduced replica count during the degraded period.

**The 3-node quorum ceiling:**
A second node failure breaks everything simultaneously — etcd quorum, Ceph quorum, and Corosync all require a 2/3 majority. No HA mechanism survives a two-node failure on a three-node cluster. Designing for expensive, risky migration on a single-node failure provides no protection against the failure mode that actually kills the cluster. Graceful single-node degradation is the correct target — it is survivable, stable, and recoverable. Two-node failure is not, and no amount of automation changes that.

---

## The Architecture

Three independent redundancy layers address these concerns. Each fails and recovers independently — a failure at one layer does not depend on another layer being healthy to recover.

```mermaid
graph TD
    subgraph "Network Layer — Active/Passive"
        CARP["Edge Router CARP\nVirtual IPs across all VLANs\nSub-second failover"]
        VRRP["nginx-gateway Keepalived\nFloating DMZ ingress VIP\n< 3s failover"]
        MINIO["MinIO Keepalived\nFloating Admin VIP\nSite replication active/active"]
    end

    subgraph "Compute Layer — Fail Static"
        K8S["K8s nodes — Proxmox HA disabled\nVMs and pods stay down on node failure\nNo migration at either layer"]
        SING["Singleton VMs — Proxmox HA enabled\nJenkins, monitor-01, cert service\nNo app-level redundancy"]
    end

    subgraph "Storage Layer — V2 Only"
        CEPH["Ceph RBD\nReplication factor 3\nSurvives 1 node/OSD failure"]
    end
```

---

## Network Layer HA

### Edge Routing — CARP

Both edge router VMs run CARP (Common Address Redundancy Protocol). One holds the Virtual IPs for all VLANs; the other stays in standby, receiving real-time firewall state table updates via pfsync over a dedicated HA sync VLAN. When the active router fails, the standby claims all VIPs. Failover is sub-second — existing connections survive without client reconnection because the state table is already synchronized.

**V1 → V2:** The edge router platform migrated from pfSense to OPNsense. CARP and pfsync behavior is identical between versions.

**Why CARP over a single router:**
A single edge router is a flat single point of failure for all network traffic on the platform. One VM failure or one Proxmox host failure takes down every VLAN simultaneously. CARP eliminates that exposure with no dependency on external load balancers or DNS failover.

**Why pfsync state table replication:**
Stateful firewall rules track active connections. Without state synchronization, a router failover drops all in-flight connections — the new active router has no record of them. pfsync transfers the full connection state to the standby in real time so established sessions survive the failover transparently.

### Internal Load Balancing — HAProxy

HAProxy runs on the edge router and floats with the CARP VIP — it is inherently HA because it lives on the router. It provides stable floating endpoints for three internal services: the Proxmox cluster API (load balanced across all compute nodes), and two LLM inference tiers routing to the GPU VMs. The ACME challenge backend is also managed here for certificate lifecycle automation.

**Why HAProxy on the edge router:**
The router already holds the floating CARP VIPs and terminates internal routing decisions. Co-locating HAProxy here means the load-balanced endpoints float with the router VIP automatically — no separate HA mechanism is required for HAProxy itself.

### DMZ Ingress — nginx + Keepalived VRRP

Both nginx gateway VMs run Keepalived. One holds the DMZ floating VIP; the other monitors the active node's health. If the nginx process dies or the VM becomes unreachable, Keepalived promotes the standby and claims the VIP. No DNS change, no client reconnection required.

**Why VRRP at the ingress tier:**
Without a floating VIP, the nginx gateway is a single point of failure at the application entry point. A dead nginx VM means zero inbound traffic even if the edge router, the cluster, and every application pod are fully healthy. VRRP decouples the ingress IP from any single VM.

### Object Storage — MinIO + Keepalived VRRP

Two MinIO LXC containers run on separate Proxmox nodes with Keepalived managing a floating VIP. MinIO site replication keeps both nodes in sync at the application layer — writes go to whichever node holds the VIP, and replication propagates them to the peer automatically. If the active node fails, the VIP floats to the surviving node and MinIO continues serving from its own local copy of the data. Proxmox HA is not used — the application-layer replication and VIP are sufficient.

**Why active-active replication instead of a shared volume:**
A shared volume would make storage a single point of failure for MinIO. Active-active replication means each node holds a full independent copy — there is no single disk or storage path whose failure takes MinIO offline.

---

## Compute Layer HA — Fail Static

### The Fail Static Policy

Proxmox HA is selectively applied based on whether a VM has application-level redundancy:

**Kubernetes nodes (control plane and workers) — Proxmox HA disabled:**
When a physical node fails, K8s VMs stay down and pods stay down. Neither migrates. Hard anti-affinity rules prevent pods from rescheduling onto surviving nodes — this is intentional.

**V1:** Automated VM migration during a node failure caused a thundering herd against the ZFS/iSCSI storage layer — simultaneous VM boots hammered the iSCSI target, causing cascading failures on the surviving nodes. This was observed directly.

**V2:** The same Fail Static policy applies. Surviving nodes also absorb Ceph rebalancing I/O as data is redistributed away from the failed node's OSDs — rescheduling pods onto already-stressed nodes would compound that load. Workloads are designed to tolerate a reduced replica count during the degraded period.

**Singleton VMs (Jenkins, monitor-01, cert service) — Proxmox HA enabled:**
These VMs have no application-level redundancy mechanism. Proxmox HA is the only path to recovery after a host failure — without it they would stay down until an operator manually intervened.

**Why Proxmox HA is disabled for Kubernetes nodes:**
Automated VM migration during a node failure creates a thundering herd on the surviving nodes. They simultaneously absorb storage rebalancing I/O and the CPU and RAM spike of booting the migrated VMs — on a three-node cluster under N-1 capacity reserves, this reliably causes OOM on the surviving nodes, turning a single node failure into a full cluster outage. VM migration is the part that causes the cascade.

This policy was established in V1 and re-evaluated explicitly for V2 with more capable hardware. The conclusion was the same: the storage rebalancing I/O load during degraded state makes the thundering herd risk real regardless of node specs.

**Why singleton VMs use Proxmox HA:**
A singleton with no peer has no other recovery path. Without Proxmox HA, a host failure leaves Jenkins, monitor-01, and the cert service down until manual intervention. Proxmox HA provides automated recovery for exactly this case.

### N-1 Capacity Planning

The cluster is capacity-planned so that the two surviving nodes can absorb the full production workload after losing one. This is a mathematical constraint, not a best-effort goal. Total cluster capacity is intentionally capped at roughly two-thirds of physical resources to ensure the reserve always exists.

**Why mathematical reservation instead of best-effort:**
Best-effort capacity planning is indistinguishable from no capacity planning until a node actually fails. N-1 reservation makes the survival guarantee deterministic — the math is verified before any failure occurs, not discovered during one.

### Control Plane Resilience

Three control plane nodes run stacked etcd. Quorum requires a 2/3 majority — the cluster survives the loss of one control plane node with no manual intervention. Kube-VIP BGP ensures the API server VIP always routes to a healthy leader, so `kubectl`, CI/CD pipelines, and Kubernetes internal communication continue uninterrupted through a control plane node failure.

---

## Storage Layer HA — V2 Only

**V1** had no storage HA. ZFS with iSCSI was served from a single dedicated storage node — a hard single point of failure. A storage node failure or iSCSI connectivity issue took down cluster storage independently of compute health, with no automated recovery path.

**V2** integrates storage into the compute nodes via Ceph HCI, eliminating the external dependency entirely. Ceph RBD provides distributed block storage with a replication factor of 3 — one replica per node. Data survives the loss of one full node. During degraded state, Ceph continues serving reads and writes while rebalancing replicas to the surviving nodes — no manual intervention required.

**Why replication factor 3 on a three-node cluster:**
With six OSDs across three nodes, factor 3 places one replica on each node. Losing one node leaves two complete replicas on the surviving nodes — Ceph can satisfy write quorum and continues serving in degraded mode while rebalancing. Factor 3 maximizes redundancy for this topology: every node holds a full copy, and no single node failure results in data loss.

---

## Failure Scenarios

| Failure | Automated Response | Impact |
|---|---|---|
| Edge router VM fails | CARP promotes standby; all VLAN VIPs and HAProxy transfer | < 1s packet loss |
| nginx gateway VM fails | VRRP promotes standby; DMZ VIP transfers | < 3s HTTP timeout |
| MinIO node fails | VRRP promotes standby; surviving node serves from local copy | Transparent |
| K8s worker node fails | BGP withdraws routes; VMs and pods stay down | Reduced replica count until node recovers |
| K8s control plane node fails | etcd maintains quorum (2/3); Kube-VIP reroutes API VIP | Zero |
| Singleton VM host fails | Proxmox HA migrates VM to surviving node | Brief downtime during migration |
| Ceph OSD fails (V2) | Ceph serves degraded (2 of 3 replicas remain); rebalances automatically | Degraded performance, no data loss |
| Full physical node failure (V2) | Ceph degrades and rebalances; K8s VMs and pods stay down; singleton VMs migrate | Reduced capacity, no data loss |

---

## Related Documentation

- [Kube-VIP BGP Architecture](kube-vip-bgp-architecture.md) — how control plane and service VIPs are advertised and failed over via BGP
- [Observability Architecture](observability-architecture.md) — monitoring survives cluster failures via external node and OOB VLAN isolation
- [Jenkins Pipeline Standard](jenkins-pipeline-standard.md) — clean-slate rebuild as a first-class tested capability
