# V2 Network Architecture

[Back to V2 README](README.md)

## The Problem

V1 achieved strict VLAN segmentation at the logical layer but ran all traffic over a single shared switch. Physical separation of traffic classes was not possible — management, application, DMZ, storage, and HA sync traffic competed for the same backplane and shared the same physical infrastructure.

V2 addresses this with three physically separate networks, an upgraded router platform, and the same VLAN segmentation model — now backed by physical isolation rather than just logical tagging.

---

## Physical Topology

V2 separates traffic classes onto physically distinct switches with a dedicated NIC per network on every node. Each network is isolated at both the NIC and the switch level — not just logically separated on a shared trunk.

| Network | NIC | Role |
|---|---|---|
| VLAN smart switch | Onboard NIC | Management, application, DMZ, OOB, cert service, and OPNsense HA sync — all routed through OPNsense |
| Ceph public / PBS storage switch | Second onboard NIC | Ceph `public_network` traffic between OSDs and clients; PBS backup traffic |
| 10G SFP+ DAC mesh | Intel X520-DA2 (installed) | Ceph `cluster_network` — OSD-to-OSD replication only; OpenFabric, unnumbered interfaces, no default gateway |

**Why physical separation for Ceph traffic:**
Ceph replication is high-throughput and continuous. Running it over the same switch as application traffic creates contention that degrades both. More importantly, physical separation is a security boundary: a compromised application-layer workload on the VLAN switch has no physical path to the Ceph replication fabric. Logical VLAN separation can be bypassed by a misconfiguration or a VLAN-hopping vulnerability; physical separation cannot.

**Why a dedicated replication mesh:**
The Ceph cluster network carries OSD-to-OSD replication traffic — the highest-volume, most latency-sensitive traffic in the storage layer. A dedicated 10G fiber mesh means replication never competes with Ceph public network traffic (which serves cluster clients) or with application traffic. The Intel X520-DA2 NICs were installed specifically for this purpose.

---

## VLAN Segmentation

All VLANs are L3-routed through the OPNsense HA pair. There is no L2 adjacency between VLANs — traffic between segments must pass through the firewall and be explicitly permitted by a rule. No implicit trust exists between any two VLANs.

| VLAN | Name | Role |
|---|---|---|
| 10 | Admin | Platform infrastructure — Proxmox, Jenkins, MinIO, monitoring |
| 20 | Application | Kubernetes cluster nodes, application traffic |
| 30 | DMZ | Nginx gateway VMs, public-facing ingress |
| 40 | OOB | Out-of-band management interfaces for all VMs (scrape targets only, no gateway) |
| 50 | Corosync | Proxmox cluster heartbeat — direct L2 between nodes, not routed through OPNsense |
| 99 | HA Sync | OPNsense pfsync connection state sync between the HA pair |
| 100 | Certs | Platform cert service and ACME agents |

In V2, workloads connect to logical Proxmox SDN VNet interfaces (`vnet10`, `vnet20`, etc.) rather than directly to VLAN sub-interfaces. The hypervisor handles all VLAN tagging at the bridge layer — VMs receive untagged traffic on their VNet interface with no awareness of the underlying VLAN ID.

VLAN 50 (Corosync) is the single exception — it is intentionally excluded from SDN and defined directly in the host network configuration as a standard VLAN sub-interface. Proxmox SDN VNet interfaces depend on cluster services to load; Corosync must be available before any cluster services start. An SDN-managed Corosync interface would create a boot deadlock — Corosync waiting for an interface that requires Corosync quorum to load.

**Why Proxmox SDN VNets instead of traditional VLAN sub-interfaces:**
Traditional VLAN sub-interfaces (`vmbr0.XX`) tightly couple workload network identity to the hypervisor's physical uplinks — the VLAN tag is baked into the interface name and the host configuration. Proxmox SDN decouples the two: workloads connect to a logical VNet, and the SDN layer handles tagging transparently. The practical consequence is geographic expansion by design. The SDN zone type — currently VLAN — can be changed to VXLAN to extend the overlay across multiple physical sites without touching a single VM, application, or workload configuration. Multi-site expansion was a deliberate design intent from the start, not a future consideration to be retrofitted.

**Why a dedicated Corosync VLAN not routed through OPNsense:**
Proxmox cluster availability must not depend on OPNsense availability. If OPNsense is mid-failover, the Proxmox cluster heartbeat must continue uninterrupted to prevent a split-brain condition. VLAN 50 is direct L2 between nodes — OPNsense state is invisible to it.

**Why a dedicated HA Sync VLAN:**
pfsync and XMLRPC config sync between the OPNsense pair must not share infrastructure with tenant traffic. A dedicated VLAN means HA sync never contends with application or management traffic, and a disruption on any other VLAN cannot affect the sync path between the two routers.

**Why a dedicated Certs VLAN:**
The certificate service requires outbound access to ACME endpoints and inbound access from services receiving certificates. Isolating it on its own VLAN means its firewall rules are self-contained — it is not on the Admin VLAN sharing broader management privileges, and not on the Application VLAN alongside workloads.

---

## Router HA — OPNsense CARP

Two OPNsense instances provide router HA via CARP (Common Address Redundancy Protocol). Each VLAN has a CARP VIP that floats between the two physical nodes. All platform clients use the VIP as their gateway — individual node addresses are used only for direct management access to a specific router instance.

The primary node pushes configuration to the secondary via XMLRPC config sync. Connection state is synchronized via pfsync on the dedicated HA Sync VLAN. A failover is invisible to established connections — sessions are preserved across the state sync.

**Why OPNsense over pfSense:** Netgate moved pfSense away from open source, violating a hard platform constraint (open source only, no exceptions). OPNsense's FRR BGP implementation is also more mature and better supported for the kube-vip peering the platform requires.

**BGP on V2:** OPNsense FRR has a FreeBSD kernel SADB injection bug that silently drops BGP SYN packets when any session password is set — MD5 authentication is effectively broken. Rather than accept a non-functional authentication mechanism, V2 implements compensating controls: /32 ACLs scoped to exact control plane node addresses and strict prefix lists that accept only the expected VIP /32 routes. See [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) for the full security control design.

---

## DNS

DNS is not centralized to a single resolver. Each VLAN uses its own CARP gateway VIP as its DNS server.

The reason is structural: strict cross-VLAN firewall rules are the primary network security control. Centralizing DNS on the Admin VLAN would require every other VLAN to have a firewall rule permitting DNS queries into Admin — widening the Admin attack surface for a non-management purpose. Per-VLAN resolvers mean DNS stays within the originating VLAN and requires no cross-VLAN exceptions.

Internally, Unbound on OPNsense serves the internal domain. DHCP uses MAC-based reservations so hostnames resolve by name across the platform without manual DNS entries. External DNS is managed by Cloudflare. DNS-01 ACME challenges for Let's Encrypt use a scoped Cloudflare API token — the cert service has access only to the DNS zone it needs.

---

## VPN

OpenVPN is the active VPN service. Remote access grants clients routed access to the Admin and Application VLANs, with internal hostname resolution through the Admin VLAN resolver.

WireGuard is staged and available on OPNsense but currently disabled. OPNsense supports running both simultaneously — WireGuard can be enabled alongside OpenVPN when operational requirements call for it.

---

## North-South Traffic Path

External traffic reaches the cluster through a two-hop path crossing two VLAN boundaries.

**Hop 1 — WAN to cluster edge:**
External client → nginx gateway Keepalived VIP (DMZ VLAN 30) → nginx-ingress LoadBalancer VIP (Application VLAN 20). OPNsense routes between DMZ and Application VLANs. The Keepalived VIP floats between two nginx gateway VMs for gateway-tier HA.

**Hop 2 — Cluster edge to pod:**
nginx-ingress (worker node) → destination pod via Calico VXLAN overlay. The worker node receives the packet on its Application VLAN interface and Calico encapsulates it for delivery to the destination pod.

Both hops carry encrypted traffic. The nginx gateways terminate external TLS and re-encrypt before proxying to the cluster — the Application VLAN never carries plaintext application traffic. Calico WireGuard encrypts the VXLAN overlay so node-to-node pod traffic is encrypted at the network layer regardless of what the application does.

See [Cluster Network Security](../shared/cluster-network-security.md) for the full encryption-in-depth design.

---

## Related Documentation

- [V1 Network Architecture](../v1/network-architecture.md) — the single-switch predecessor and its constraints
- [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) — split-horizon VIPs, BGP peering model, and security controls
- [Cluster Network Security](../shared/cluster-network-security.md) — WireGuard overlay encryption and HTTPS re-encryption
- [High Availability Architecture](../shared/high-availability-architecture.md) — how router HA integrates with the platform HA model
- [Observability Architecture](../shared/observability-architecture.md) — OOB VLAN isolation for the monitoring plane
- [Platform Security Standards](../shared/platform-security-standards.md) — host-level firewall and network isolation standards
