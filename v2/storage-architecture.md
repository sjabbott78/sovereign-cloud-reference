# V2 Storage Architecture

[Back to V2 README](README.md)

## The Problem

V1's storage architecture had three fundamental limitations: a single external storage server that was a platform-wide single point of failure, an iSCSI dependency that caused PersistentVolumes to go unavailable if the storage server or its network path failed, and consumer-grade hardware that ruled out Ceph entirely. The storage tier was the weakest layer in V1.

V2 eliminates the external storage server. Storage moves inside the cluster.

---

## Why Ceph Is Viable in V2

Every blocker that ruled out Ceph in V1 is resolved in V2:

- **Two dedicated NICs per node for Ceph** — Ceph separates client I/O from OSD replication onto distinct physical networks. The public network (monitor communication and client-to-OSD I/O) runs on a dedicated 1G switch shared with PBS backup traffic. The cluster network (OSD-to-OSD replication) runs on the 10G OpenFabric mesh via Intel X520-DA2 NICs — the high-bandwidth path that replication requires is physically isolated from all other traffic.
- **Uniform enterprise-grade SSDs** — All six OSDs use identical Solidigm D3-S4520 480GB SATA SSDs across all three nodes. Enterprise drives have write buffers (SLC NAND space) sized to absorb sustained write bursts without dropping to slow direct-NAND speeds. Consumer drives exhaust their small write buffers quickly under the continuous replication pressure Ceph generates — the resulting latency spike is what causes Ceph to mark OSDs slow and trigger unnecessary rebalancing. Uniform hardware also eliminates performance variance across nodes that Ceph's balancing algorithm cannot fully compensate for.
- **Uniform nodes** — Three identical HP Z4 G4 workstations. Ceph's rebalancing algorithm works correctly across symmetric hardware.
- **Dedicated replication network** — The 10G fiber mesh provides a physically isolated path for OSD-to-OSD replication, separate from all other traffic classes.

---

## HCI Design

Ceph runs as Hyperconverged Infrastructure — storage and compute share the same physical nodes. Each compute node contributes two OSD drives to the Ceph cluster. There is no separate storage server.

**Replication factor: 3.** Every block is written synchronously to all three nodes before the write is acknowledged. The cluster tolerates the complete loss of any single node — hardware failure, power loss, maintenance — without data loss or service interruption. This is the storage HA that V1 lacked entirely.

**Raw capacity:** ~2.88TB across 6 OSDs  
**Usable capacity (3× replication):** ~961GB  
**Safe operational threshold (85%):** ~816GB

Thin provisioning is enabled — RBD volumes consume pool space only as data is written. Logical disk sizes can exceed physical capacity as long as actual written data stays under the 85% threshold.

---

## Storage Pools

Two pools serve distinct purposes:

**shared-disks — RBD block storage:**
VM disks. The Proxmox CSI driver provisions RBD volumes on demand for Kubernetes PersistentVolumeClaims. From Kubernetes' perspective, it receives a block device-backed PersistentVolume — the Ceph layer beneath is not visible to workloads. PG autoscaling is enabled to prevent placement group count mismatches as the pool grows.

**shared-files — CephFS:**
ISOs, cloud-init templates, and shared file assets. CephFS provides a distributed filesystem backed by Ceph with one active MDS and two hot standbys. Not used for Kubernetes PersistentVolumes — RBD block storage is the correct choice for database and stateful workloads.

---

## Exception: AI VMs on Local Storage

LLM virtual machines are stored on node-local storage, not the shared-disks RBD pool. GPU passthrough hard-binds each VM to the specific physical node that owns the GPU — live migration to another node is impossible regardless of storage location. Placing these VMs on Ceph would consume replication bandwidth writing three copies of data for VMs that can never leave their host node. Local storage is the correct choice for workloads with a hard node affinity.

---

## Ceph Is Not a Backup

Ceph replication is high-availability, not disaster recovery. Every write is replicated synchronously to all three nodes — which means every deletion and every corruption also replicates in near real-time. A mistaken `rm` inside a container reaches all three OSDs within milliseconds. A ransomware encryption event propagates the same way.

Backup is handled by Proxmox Backup Server running on a dedicated bare-metal node outside the Ceph cluster entirely. PBS pulls backups over the dedicated storage network — it is physically separate from the cluster and holds point-in-time snapshots that Ceph replication cannot affect. See the V2 disaster recovery documentation for the full backup model.

---

## Related Documentation

- [V1 Storage Architecture](../v1/storage-architecture.md) — the external ZFS/iSCSI predecessor and its constraints
- [V2 Network Architecture](network-architecture.md) — physical network separation for Ceph and PBS traffic
- [Disaster Recovery](../shared/disaster-recovery.md) — PBS backup model, retention, and recovery objectives
