# V1 Platform — Documentation Index

[Back to Main README](../README.md)

V1 was the initial build of ZTSRCP: a functioning private cloud on consumer-grade Intel hardware, external ZFS storage over iSCSI, pfSense HA routing, and a flat VLAN topology. It validated the core architectural model and exposed the constraints that made a full rebuild the correct call for V2.

Decisions and policies that carried into V2 unchanged are in [shared/](../shared/).

---

## Documents

| Document | Description |
|---|---|
| [Network Architecture](network-architecture.md) | VLAN topology, pfSense HA pair, single-switch constraints, and why those constraints shaped every other decision |
| [Storage Architecture](storage-architecture.md) | ZFS over iSCSI design, why Ceph was ruled out before V1 was built, and the operational limitations that external storage introduced |
| [Resource Capacity Planning](resource-capacity-planning.md) | 96GB consumer hardware capacity model — infrastructure overhead, staging trade-offs, and N-1 survival math |
| [Chaos Engineering](chaos-engineering.md) | Physical failure validation: N-1, quorum fencing, and rotational leader election tested under hard power loss on the live cluster |
| [Legacy Integration](legacy-migration.md) | Quarantine VLAN design and SNI-based hybrid ingress for a legacy web server that could not be managed through the IaC pipeline |
