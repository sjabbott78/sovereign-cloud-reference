# V1 Storage Architecture

[Back to V1 README](README.md)

## The Problem

Kubernetes requires persistent storage for stateful workloads — databases, message queues, application state. The default node-local storage model does not survive pod rescheduling. A storage architecture that provides dynamic PersistentVolume provisioning was required from the start.

The available hardware shaped every decision in this layer.

---

## Hardware Constraints and Why Ceph Was Ruled Out

Ceph was evaluated as the storage solution and ruled out before V1 was built. The hardware available at the time made it unworkable:

- **Single 1G NIC per node** — Ceph requires a dedicated cluster network for OSD-to-OSD replication, separate from the public network serving clients. A single NIC cannot carry both without contention that degrades Ceph's replication guarantees.
- **Consumer storage drives** — Ceph is designed around drives with predictable, sustained write performance. Consumer SSDs have small write buffers (SLC NAND space) that exhaust quickly under the continuous replication pressure Ceph generates. Once the buffer is full, writes fall to direct TLC/QLC speeds — a dramatic drop that shows up as an OSD latency spike. Ceph's slow OSD detection triggers on exactly that kind of spike, causing unnecessary rebalancing and degraded cluster health.
- **Mixed consumer hardware** — Ceph performs best on uniform hardware. Mixed hardware creates uneven OSD performance that Ceph's rebalancing algorithm cannot fully compensate for.
- **Single switch** — No physical separation of cluster and public network traffic was possible. Ceph replication and client traffic sharing one switch would have made the contention problem worse.

With all four blockers present simultaneously, Ceph would not have been stable. ZFS over iSCSI was chosen as the alternative.

---

## The ZFS and RAID 0 Decision

The storage server ran ZFS. The RAID level was RAID 0 — no redundancy, maximum usable capacity from the available drives.

RAID 1 or higher was not viable: the drives available were not large enough to sacrifice half or more of capacity to redundancy and still have workable storage for the platform. The choice was RAID 0 with known tradeoffs or insufficient storage to run the workloads. RAID 0 was the correct call given the constraint.

The accepted risk — drive failure means data loss — was compensated by the 3-2-1 backup strategy rather than local redundancy. See the V1 disaster recovery documentation for how that backup model was structured.

**Why ZFS specifically:**
ZFS provides thin-provisioned volumes (Zvols), instantaneous snapshots, and data integrity checksumming at the filesystem layer. Thin provisioning meant volumes consumed space only as data was written — important when storage capacity was already tight. Snapshots provided a backup integration point without requiring application-level quiescing.

---

## Storage Architecture

The storage server ran two tiers:

**Hot tier — ZFS NVMe pool (ha-vm-pool):**
Three NVMe drives of mixed capacity striped in RAID 0, providing ~1.1TB of block storage. ZFS Zvols were provisioned on demand and exposed as iSCSI LUNs via the Linux LIO target. iSCSI access was restricted to Proxmox node initiators — Kubernetes pods had no direct access to the iSCSI layer. The Proxmox CSI driver handled provisioning on behalf of Kubernetes PersistentVolumeClaims; from Kubernetes' perspective, it received a block device-backed PersistentVolume with no visibility into the iSCSI or ZFS layers beneath it.

**Cold tier — NFS HDD:**
A 1TB HDD provided an NFS share used for Proxmox VZDump backups, ISOs, and cloud-init templates. Not used for Kubernetes PersistentVolumes — HDD performance was insufficient for database and etcd workloads.

**Why block storage over NFS for Kubernetes:**
NFS is file-based. Multiple pods accessing the same NFS share compete at the file locking layer under concurrent write workloads. iSCSI presents each PersistentVolume as a dedicated block device — pods have exclusive access to their volume with no shared locking contention. The NFS tier confirmed this: its performance characteristics made it unsuitable for stateful Kubernetes workloads even though it existed on the same server.

**The 1GbE constraint:**
The single 1G NIC capped all storage traffic at approximately 110MB/s regardless of NVMe performance. The high IOPS of the NVMe stripe were most useful for internal ZFS operations — snapshots, scrubbing, random seeks — not for bulk throughput across the network. The 1G NIC was the binding constraint on storage performance for workloads running on Kubernetes nodes.

---

## Known Limitations

- **RAID 0** — a single drive failure loses all data on that pool. Compensated by backup strategy, not local redundancy.
- **Storage server dependency** — Proxmox nodes depended on the storage server being reachable via iSCSI. A storage server failure or network disruption caused block devices to disappear from the node OS, which surfaced as PersistentVolume unavailability to Kubernetes.
- **Single storage server** — no storage HA. The storage server was a single point of failure for all stateful workloads.
- **LUN orphaning** — failed Proxmox PVC deletions could leave ZFS datasets locked by the iSCSI layer in a "dataset is busy" state. Recovery required clearing the LUN mapping and backstore through targetcli before ZFS would release the dataset. Resolving these correctly required understanding the interaction between LIO, the iSCSI initiator, and ZFS across three separate subsystems.
- **1GbE NIC** — the single 1G NIC capped all storage traffic at ~110MB/s regardless of NVMe capacity. The NVMe IOPS benefit was primarily internal to ZFS; network-bound workloads were constrained by the NIC.
- **Admin VLAN** — iSCSI traffic ran over the Admin VLAN alongside management traffic, competing for bandwidth on the shared switch backplane.

These limitations were accepted constraints of the available hardware, not oversights. They established the requirements that drove the V2 storage design.

---

## Related Documentation

- [V1 Network Architecture](network-architecture.md) — Admin VLAN and single-switch constraints
- [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) — how storage server availability interacted with cluster networking
