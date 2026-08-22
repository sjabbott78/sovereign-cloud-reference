# V1 Chaos Engineering: Physical Failure Validation

[Back to V1 README](README.md)

## The Problem

An architecture that claims to survive node failures is only as credible as the evidence behind it. Soft reboots — shutting a node down cleanly through the CLI — are not failure scenarios. A clean shutdown allows processes to flush state, quorums to be handed off gracefully, and leaders to transfer without interruption. Real hardware failures do none of that. A power cable pulled mid-write is the actual failure mode the HA architecture must handle.

The V1 platform makes specific claims: N-1 node loss does not disrupt the control plane or storage, quorum fencing prevents split-brain when a second node fails, and BGP converges faster than ARP-based failover under hard link loss. These claims were validated by physically removing power from live nodes under active workloads — not by simulating failure in software.

---

## Monitoring Approach

Tests were monitored in real time via SSH terminal and the Proxmox web UI. During tests where the node hosting the active pfSense instance lost power, the OpenVPN session dropped — pfSense CARP shifted the VIPs to the standby instance, but the existing VPN connection required re-establishment against the now-active standby router. Reconnection restored remote access within seconds. This was expected behavior and confirmed that pfSense CARP failover was functioning correctly.

---

## Test 1 — Single Node Crash (N-1 Validation)

**Hypothesis:** Losing a single physical node should not disrupt the Kubernetes control plane or storage access.

**Method:** All three nodes verified healthy. Power cable physically removed from pve-node-01 (the current Proxmox leader) with workloads running.

**Observations:**

- **Proxmox:** Quorum status dropped to 2/3. Cluster remained operational. No VM migration occurred — VMs on the failed node remained down to avoid resource contention on surviving nodes. This is the Fail Static behavior confirmed active.
- **Networking (BGP):** The BGP session on the pfSense edge router dropped instantly on Layer 1 link loss. Traffic rerouted to pve-node-02 and pve-node-03 with no TCP timeout delay. The session loss was detected at Layer 1, not by keepalive timer expiry.
- **Kubernetes API:** Control plane remained responsive. Kube-VIP migrated the control plane VIP to a surviving node without interruption.

**Result:** Passed — hard node failure with no service interruption on surviving nodes.

---

## Test 2 — Breaking Quorum (Fencing Validation)

**Hypothesis:** Losing a second node — leaving 1/3 votes — must cause the cluster to stop accepting writes to prevent split-brain data corruption.

**Method:** pve-node-01 already powered down from Test 1. Power cable removed from pve-node-02. pve-node-03 is the sole surviving node (1/3 votes).

**Observations:**

- **Proxmox:** Quorum lost. `/etc/pve` became read-only. VM configuration changes blocked. pve-node-03 effectively fenced — it can observe but not modify cluster state.
- **Kubernetes (etcd):** The surviving etcd member refused writes — it could not establish majority (requires 2 of 3 votes). API server entered read-only mode.
- **Database (MariaDB Galera):** Cluster halted. Galera identified itself as a minority partition and refused new writes, prioritizing consistency over availability.
- **Storage (ZFS/iSCSI):** The surviving node did not attempt to forcefully seize iSCSI locks. The session terminated cleanly from the storage server's perspective, with no risk of competing writes to the ZFS backing store.

**Result:** Passed — quorum loss caused a clean write halt across all layers with no split-brain.

---

## Test 3 — Leader Re-Election (Rotational Failure)

**Hypothesis:** The leader role is not pinned to a specific node. Any node must be capable of holding the VIPs and critical roles.

**Method:** All three nodes restored and verified in a healthy green state. Power cycled sequentially — node-01 unplugged and restored, then node-02, then node-03 — observing behavior at each step.

**Observations:**

- **Kube-VIP:** The control plane VIP floated to any available node at each rotation. BGP advertisements updated correctly each time without manual intervention.
- **Kyverno:** Admission control maintained policy enforcement throughout all three rotations. No non-compliant pod admission was permitted at any point during leader transitions.

**Result:** Passed — no hidden dependency on a specific leader node exists.

---

## Architectural Conclusions

The three tests validated the specific design decisions the V1 HA architecture depends on:

**BGP over ARP:** Hard link loss caused instant BGP session termination and immediate traffic rerouting. An ARP-based failover would have waited for keepalive timer expiry — typically seconds — before detecting the failure. BGP made the failover detection as fast as the physical event itself.

**Stacked etcd:** Running etcd on all three nodes meant the control plane survived the loss of the physical leader without any state transfer required. A single-node etcd would have been unrecoverable.

**Storage isolation:** ZFS/iSCSI kept storage on a physically separate machine. Compute node failure caused iSCSI session termination, not storage corruption — the storage server had no shared state with the failed node and no reason to attempt recovery writes.

**Fail Static:** Proxmox HA did not migrate VMs from the failed node. Automatic migration under failure would have consumed the surviving nodes' resources simultaneously with the burst from rescheduled Kubernetes workloads — a thundering herd at exactly the moment the cluster has the least capacity. Keeping dead VMs dead protected the surviving workloads.

---

## Related Documentation

- [V1 High Availability Architecture](../shared/high-availability-architecture.md) — the HA design these tests validated
- [V1 Resource Capacity Planning](resource-capacity-planning.md) — N-1 survival math this test confirmed empirically
- [V1 Storage Architecture](storage-architecture.md) — ZFS/iSCSI isolation behavior observed in Test 2
- [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) — BGP failover mechanism observed in Tests 1 and 3
