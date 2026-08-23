# V2 Platform — Documentation Index

[Back to Main README](../README.md)

V2 is the production platform: hyperconverged Ceph storage, OPNsense HA routing, HP Z4 G4 workstations with ECC RDIMM throughout, physical network isolation for Ceph replication, and a BGP security posture built from the operational experience V1 produced. Each V1 constraint violation has a direct V2 design response.

Decisions and policies that carried from V1 unchanged are in [shared/](../shared/).

---

## Documents

| Document | Description |
|---|---|
| [Network Architecture](network-architecture.md) | Three physically distinct networks, OPNsense HA with FRR BGP, split-horizon VIP advertisement, and BGP hardening with /32 ACLs and strict prefix lists |
| [Storage Architecture](storage-architecture.md) | Ceph HCI design: public/cluster network split, enterprise SSD rationale, OSD configuration, and why hyperconverged storage eliminates the failure modes ZFS/iSCSI introduced |
| [Resource Capacity Planning](resource-capacity-planning.md) | 252GB effective platform RAM across uniform nodes — infrastructure overhead, LLM VM isolation, and 62GB N-1 headroom sized specifically for Ceph degraded-state rebalancing |
| [Chaos Engineering](chaos-engineering.md) | Physical failure validation on the production cluster: N-1, quorum fencing, and rotational election — with Ceph degraded-state behavior as the key addition over V1 |
| [LLM Infrastructure](llm-infrastructure.md) | Dual P5000 GPU passthrough per node, ECC VRAM, IOMMU/VFIO configuration, Ollama VM setup, and the sovereignty rationale for on-premises inference |
