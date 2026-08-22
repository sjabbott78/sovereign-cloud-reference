# V2 Chaos Engineering: Physical Failure Validation

[Back to V2 README](README.md)

## The Problem

The V2 platform replaced V1's external ZFS/iSCSI storage server with Ceph HCI running on the same three nodes as the compute workloads. This changes the failure model: V1 storage was either up (storage server reachable) or completely unavailable (server down or network disrupted). Ceph distributes data across all nodes — a node failure removes OSDs from the cluster and forces Ceph to serve from reduced replication while rebalancing, all without interrupting access.

The V2 architecture makes the same HA claims as V1 — N-1 node loss does not disrupt the platform, quorum fencing prevents split-brain — but the mechanism is different at the storage layer. Physically pulling power from live nodes validated that Ceph's degraded-state behavior holds under real hardware failure conditions, and that the rest of the platform stack — OPNsense CARP, BGP, Kube-VIP, Kyverno — responds identically to V1.

---

## Monitoring Approach

Tests were monitored in real time via SSH terminal and the Proxmox web UI. During tests where the node hosting the active OPNsense instance lost power, the OpenVPN session dropped — OPNsense CARP shifted the VIPs to the standby instance, but the existing VPN connection required re-establishment against the now-active standby router. Reconnection restored remote access within seconds. This was expected behavior and confirmed that OPNsense CARP failover was functioning correctly.

---

## Test 1 — Single Node Crash (N-1 Validation)

**Hypothesis:** Losing a single physical node should not disrupt the Kubernetes control plane, storage access, or platform services.

**Method:** All three nodes verified healthy. Power cable physically removed from pve-node-01 with workloads running.

**Observations:**

- **Proxmox:** Quorum status dropped to 2/3. Cluster remained operational. Fail Static behavior confirmed — VMs on pve-node-01 remained down. Singleton VMs (Jenkins, monitoring, cert service) initiated Proxmox HA migration to surviving nodes. LLM VM on pve-node-01 did not migrate — GPU passthrough binding prevents live migration by design.
- **Networking (BGP):** The BGP session on the OPNsense edge router dropped instantly on Layer 1 link loss. Traffic rerouted to surviving nodes with no TCP timeout delay. CARP VIPs on OPNsense remained on the standby instance, unaffected.
- **Kubernetes API:** Control plane remained responsive. Kube-VIP migrated the control plane VIP to a surviving node without interruption.
- **Ceph:** The two OSDs on pve-node-01 went offline. Ceph entered degraded state — data remained readable and writable from the four surviving OSDs on pve-node-02 and pve-node-03. Background rebalancing began immediately to restore full replication across the remaining nodes. Storage access was uninterrupted throughout.

**Result:** Passed — hard node failure with no service interruption on surviving nodes. Ceph degraded state was the expected and observed behavior: reduced replication with continued access, not unavailability.

---

## Test 2 — Breaking Quorum (Fencing Validation)

**Hypothesis:** Losing a second node — leaving 1/3 votes — must cause the cluster to stop accepting writes across all layers to prevent split-brain data corruption.

**Method:** pve-node-01 already powered down from Test 1. Power cable removed from pve-node-02. pve-node-03 is the sole surviving node (1/3 votes).

**Observations:**

- **Proxmox:** Quorum lost. `/etc/pve` became read-only. VM configuration changes blocked. pve-node-03 effectively fenced.
- **Kubernetes (etcd):** The surviving etcd member refused writes — it could not establish majority (requires 2 of 3 votes). API server entered read-only mode.
- **Database (PostgreSQL HA):** With the majority of pods gone, the surviving database instances could not maintain quorum and halted writes, preserving consistency over availability.
- **Ceph:** Four of six OSDs offline. Ceph monitor quorum was unable to maintain majority. The cluster refused writes — Ceph will not serve writes when it cannot guarantee the replication durability required by the pool configuration.

**Result:** Passed — quorum loss triggered a coordinated write halt across Proxmox, etcd, PostgreSQL, and Ceph simultaneously. No split-brain occurred at any layer.

---

## Test 3 — Leader Re-Election (Rotational Failure)

**Hypothesis:** The leader role is not pinned to a specific node. Any node must be capable of holding the VIPs and critical roles, and Ceph must recover from repeated OSD loss and return cycles without data loss.

**Method:** All three nodes restored and verified in a healthy green state. Power cycled sequentially — node-01 unplugged and restored, then node-02, then node-03 — observing behavior at each step.

**Observations:**

- **Kube-VIP:** The control plane VIP floated to any available node at each rotation. BGP advertisements updated correctly each time without manual intervention.
- **Kyverno:** Admission control maintained policy enforcement throughout all three rotations. No non-compliant pod admission was permitted at any point during leader transitions.
- **Ceph:** Each rotation caused Ceph to enter degraded state (two OSDs offline) and then recover as the node returned and OSDs rejoined. The cluster cycled through degraded and healthy states three times without data loss or corruption. Rebalancing completed correctly after each recovery.

**Result:** Passed — no hidden dependency on a specific leader node. Ceph tolerated repeated OSD loss and return cycles without data integrity issues.

---

## Architectural Conclusions

The three tests validated V2's HA design and confirmed parity with V1 outcomes under identical failure scenarios. The storage layer produced the most architecturally significant observations.

**Ceph degraded state is not storage failure:** Unlike V1's ZFS/iSCSI model — where storage was either fully available or completely inaccessible depending on the storage server's reachability — Ceph continued serving reads and writes with two OSDs offline. Degraded state means reduced replication and active rebalancing, not unavailability. This is a meaningful improvement in the failure model: a node failure degrades storage rather than severing it.

**BGP over ARP:** Identical to V1. Hard link loss caused instant BGP session termination and immediate rerouting. No keepalive timer expiry required.

**Fail Static:** Proxmox HA did not migrate workload VMs from failed nodes. Singleton VMs (Jenkins, monitoring, cert service) migrated as designed. GPU-bound LLM VMs did not migrate — this is the expected and correct behavior. Automatic migration of workload VMs under failure would have combined the resource cost of booting new VMs with Ceph's degraded-state rebalancing overhead, at exactly the moment when surviving node capacity is most constrained.

**Stacked etcd:** Running etcd on all three nodes meant the control plane survived each rotation without state loss. Quorum fencing in Test 2 confirmed etcd correctly refused writes rather than accepting data that could not be durably replicated.

---

## Related Documentation

- [V2 High Availability Architecture](../shared/high-availability-architecture.md) — the HA design these tests validated
- [V2 Resource Capacity Planning](resource-capacity-planning.md) — N-1 headroom sized specifically to absorb Ceph degraded-state rebalancing
- [V2 Storage Architecture](storage-architecture.md) — Ceph pool design and OSD configuration observed under failure
- [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) — BGP failover mechanism observed in Tests 1 and 3
