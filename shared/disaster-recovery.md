# Disaster Recovery

[Back to Main README](../README.md)

## The Problem

High availability and disaster recovery solve different failure classes. HA keeps the platform running through predictable degraded states — a node failure, a router failover, a Ceph OSD going offline. DR addresses the failure cases HA cannot: a full cluster loss, ransomware or data corruption, human error that destroys data that was never corrupted but is now gone, or a hardware failure that exceeds the N-1 ceiling.

The distinction matters because designing only for HA leaves unrecoverable failure classes unaddressed. A three-node cluster with Ceph replication survives one node failure. It does not survive three simultaneous node failures, a storage-layer ransomware event, or an accidental `kubectl delete namespace production`. HA guarantees availability under degraded conditions; DR guarantees recoverability when degraded conditions become unrecoverable ones.

HIPAA requires documented, tested recovery procedures with defined recovery objectives. DR is a compliance requirement on this platform, not an optional operational concern. Every version of this platform was built with explicit, tested recovery paths — not contingency plans written after the fact.

---

## V1 — 3-2-1 Under a Known SPOF

V1 made an explicit architectural trade at the storage layer: a three-disk NVMe stripe for maximum storage IOPS, accepting that the storage node was a single point of failure for live data. A storage node failure caused a full cluster halt — this was documented and acknowledged, not papered over.

The 3-2-1 backup topology was the compensating design:

| Tier | Medium | Role |
|---|---|---|
| **Hot** | NVMe stripe | Live data — maximum IOPS, zero redundancy |
| **Warm** | Local HDD via NFS | On-site backup — recoverable without hardware repair |
| **Cold** | Air-gapped SSD | Physically disconnected — survives ransomware, site events |

**Why accept the storage SPOF in V1:**
At V1's hardware tier, ZFS over iSCSI was the practical path to shared cluster storage. Building a truly redundant storage tier from consumer hardware would have required a second storage node — adding operational complexity and cost without providing the N-1 guarantee that native replication provides. V1 acknowledged the tradeoff explicitly and compensated for it through the backup topology rather than accepting it silently.

**Why three tiers instead of one:**
Each tier protects against a different failure class. The warm tier recovers from storage node hardware failure without waiting for physical repair. The cold tier recovers from events that destroy both the live data and the local backup simultaneously — ransomware that propagates across the network, catastrophic hardware failure affecting multiple systems, or human error. A single backup tier has a single failure mode. Three independent tiers have independent failure modes.

**Why air-gap the cold tier:**
A physically disconnected backup cannot be reached by ransomware, cannot be accidentally overwritten by a misconfigured backup job, and cannot be affected by a network or power event that takes down the rest of the infrastructure. The only way to guarantee those properties is physical disconnection. Network-attached cold storage is not cold storage.

**Recovery model:**
V1 validated a full platform rebuild as a first-class tested capability, not a contingency. The platform could be destroyed and reconstructed from IaC and backup data without manual intervention beyond initiating the pipeline. Recovery point is defined by the last successful backup cycle; recovery time is defined by the rebuild pipeline duration.

---

## V2 — PBS on Independent Bare Metal

V1 established that compensation for a known SPOF is viable. V2 eliminates the storage SPOF at the platform layer through Ceph HCI — storage is inside the cluster with a replication factor of 3, surviving the loss of any single node or OSD. The HA characteristics of the storage layer are documented in [High Availability Architecture](high-availability-architecture.md).

With storage HA solved at the platform layer, the DR layer in V2 focuses on the failure classes Ceph does not cover: full cluster loss, data corruption that replicates across all three copies before detection, and ransomware or human error at the application layer.

Proxmox Backup Server runs on a dedicated bare-metal node that is not a member of the compute cluster. All platform VMs are backed up to PBS on a defined schedule. PBS backups are immutable within the retention window — they cannot be overwritten or deleted by a process that corrupts the live data.

**Two-tier storage:**

| Tier | Medium | Schedule | Retention |
|---|---|---|---|
| **Fast ingest** | SSD | Daily | 3 recent snapshots + 7 daily |
| **Deep retention** | HDD | Weekly archival | 14 daily + 8 weekly + 3 monthly |

The fast-ingest tier provides quick restore access for recent failures. The deep-retention tier satisfies longer archival requirements — relevant to HIPAA audit trail and record retention obligations — without consuming SSD capacity for older snapshots. Each tier runs independent prune and garbage collection schedules so retention enforcement is automated, not manual.

Backup traffic travels exclusively over the dedicated storage network and never crosses the management VLAN. PBS and the compute cluster share no network path for backup operations — a management VLAN failure does not affect backup availability.

**Why PBS must be outside the cluster:**
A disaster scenario that takes down the compute cluster — whether power loss, network isolation, or ransomware — must not simultaneously take down the backups. PBS on a cluster member fails this requirement: if the cluster is the failure domain, and PBS lives inside that domain, a full cluster failure destroys both the platform and the recovery path. Physical separation of the backup node from the compute cluster is the only way to guarantee independence.

**Why not cloud backup:**
The platform operates under a sovereignty constraint — data leaves the platform only under explicit, justified design decisions. PBS on dedicated bare metal satisfies the independence requirement without violating that constraint. Cloud backup would satisfy the physical separation requirement but would introduce an external dependency and data egress path that conflicts with the platform's design baseline.

---

## Recovery Model — Two-Phase Rebuild

Full cluster recovery follows a two-phase model. The phases are sequential and the boundary between them is explicit.

**Phase 0 — Bootstrap (Manual):**
Thirty numbered runbooks take the platform from raw hardware to the point where the IaC pipeline can take over. These runbooks are designed for three scenarios: greenfield installation, disaster recovery from catastrophic failure, and deliberate clean-slate validation of the recovery procedure itself. They are executed strictly in order — circular dependencies between components (network before storage, storage before cluster formation, cluster before management plane) make ordering non-negotiable.

The bootstrap phase ends the moment the CI/CD controller and the object storage backend are both secured and communicating over TLS. That is the handoff point. Manual SSH and GUI configuration are permitted — and expected — only during Phase 0. After the handoff, everything is pipeline-driven.

**Phase 0 → Phase 1 handoff requires resolving a circular dependency:**
The IaC pipeline needs a remote state backend to provision VMs. The object storage backend needs a TLS certificate. The certificate service runs on a VM provisioned by IaC. This is a bootstrapping problem, not a design flaw — the solution is a defined five-step pipeline execution sequence that phases through the dependency chain in order, starting with object storage in plain HTTP mode and progressively hardening it until TLS is established and the full state loop can be verified. After that verification, the circular dependency is broken and the remainder of the platform is pipeline-driven.

**Phase 1 — IaC Recovery (Pipeline-Driven):**
With the management plane operational, the IaC pipelines rebuild the platform: DMZ gateway, Kubernetes clusters, monitoring stack. PBS restores VM data after the compute infrastructure is reconstructed. No manual configuration is required after the Phase 0 handoff.

**Why the two-phase split matters for DR:**
The bootstrap runbooks are not installation documentation — they are the documented recovery procedure for the failure class that takes down everything simultaneously. A platform with only IaC and no bootstrap documentation can rebuild itself from a normal state but cannot recover from a state where the management plane itself is gone. The bootstrap runbooks are the DR artifact for that failure class.

---

## Encryption and Key Escrow

Backup encryption is applied by Proxmox on the source side before data leaves the cluster — the backup server never holds plaintext. This means a compromised PBS node does not expose VM data, and backup traffic on the storage network is ciphertext in transit and at rest.

The consequence is a hard dependency for any restore: if the cluster is gone and the encryption keys are gone with it, the PBS backups are inaccessible regardless of PBS health. The RTO and RPO claims are only valid if the encryption keys survive the disaster.

The encryption keys are stored on a dedicated air-gapped SSD used exclusively for platform recovery secrets — separate from the cold-tier backup media and separate from the cluster. A full cluster loss that destroys all cluster state does not destroy the keys, because the keys are not on the cluster and not co-located with the backup data.

---

## Recovery Objectives

- **RPO:** Up to 24 hours — defined by the daily fast-ingest backup cycle. The maximum data loss window is the time between the last successful backup and the failure event.
- **RTO:** Approximately 5 hours — ~4 hours manual Phase 0 bootstrap + ~1 hour IaC pipeline execution and PBS restore.

Both are measured from full clean-slate rebuilds, not estimated. The bootstrap guides are the primary factor in RTO: every command is explicit and sequentially ordered, which is what makes a 4-hour bare metal rebuild achievable solo.

Bare metal RTO is longer than cloud DR by design. Cloud DR is fast because the infrastructure layer is managed externally — redeployment runs on top of already-running hardware. Bare metal DR includes physical hardware verification, BIOS configuration, OS installation, and network bring-up before IaC can take over. These are not equivalent scenarios. The sovereignty constraint — no managed infrastructure, no cloud dependency — is a hard platform requirement, and that constraint carries a cost at the DR layer. The tradeoff is explicit and accepted.

---

## What DR Does Not Cover

DR is not a substitute for HA. The 3-2-1 backup in V1 did not make the storage SPOF acceptable for availability — it made it acceptable for recoverability. A storage node failure in V1 still caused a cluster halt; the backup topology guaranteed that the cluster could be recovered, not that it would stay up. Those are different guarantees for different failure classes, and conflating them produces false confidence in both.

Similarly, Ceph replication in V2 is an HA mechanism, not a DR mechanism. Ceph replicates live data across three nodes in real time — deletions and corruption replicate in near real-time along with everything else. Ceph does not protect against data corruption that replicates across all copies before detection, ransomware that encrypts data before detection, or application-layer deletion. PBS handles those cases — backups are immutable within the retention window and cannot be overwritten by a process that corrupts the live data. Both layers are required; neither replaces the other.

---

## Related Documentation

- [High Availability Architecture](high-availability-architecture.md) — HA mechanisms at the network, compute, and storage layers
- [Observability Architecture](observability-architecture.md) — monitoring survives cluster failures via OOB VLAN isolation
- [Jenkins Pipeline Standard](jenkins-pipeline-standard.md) — clean-slate rebuild as a first-class tested and validated capability
