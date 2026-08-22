# V1 Network Architecture

[Back to V1 README](README.md)

## The Problem

A flat network with a single perimeter is a perimeter model — once past the edge, all traffic is treated as trusted. The goal for V1 was to introduce strict VLAN segmentation enforced by a dedicated HA router pair, so that no segment implicitly trusts any other and a compromise in one segment cannot reach traffic in another without passing through an explicit firewall rule.

V1 achieved this goal at the logical layer. The physical layer remained a single shared switch.

---

## Physical Topology

V1 ran all traffic over a single VLAN-aware smart switch. Management, application, DMZ, Proxmox cluster heartbeat, and pfSense HA sync traffic all shared the same physical infrastructure. VLANs were defined in pfSense as VLAN sub-interfaces and enforced at the switch layer via 802.1Q tagging — L3 routing and firewall enforcement happened in pfSense, with the switch carrying tagged traffic between it and the Proxmox cluster.

On the Proxmox side, each node ran a single VLAN-aware bridge on one physical NIC. The bridge accepted all VLAN tags, and VLAN sub-interfaces were defined per segment — each with a static IP and the pfSense CARP VIP for that VLAN as its gateway. VMs attached to the bridge with their VLAN tag and received their segment's network through it.

This was a practical constraint of the hardware available at the time, not a design preference. VLAN isolation at the logical layer provides meaningful segmentation — a misconfigured or compromised host cannot cross VLAN boundaries without passing through the router. However, all traffic sharing one physical switch means there is no physical boundary preventing traffic observation at the wire level, and all traffic classes compete for the same switch backplane. This was a known limitation accepted given the available hardware.

---

## VLAN Segmentation

All VLANs are L3-routed through the pfSense HA pair. There is no L2 adjacency between VLANs — traffic between segments must pass through the firewall and be explicitly permitted by a rule.

| VLAN | Name | Role |
|---|---|---|
| 10 | Admin | Platform infrastructure — Proxmox nodes, Jenkins, storage server, smart switch management, monitoring |
| 20 | Application | Kubernetes cluster nodes, application traffic |
| 30 | DMZ | Nginx gateway VMs, public-facing ingress |
| 40 | OOB | Out-of-band management interfaces for all VMs (scrape targets only, no gateway) |
| 50 | Quarantine | Brownfield isolation — legacy workloads quarantined from the rest of the platform |
| 99 | HA Sync | pfSense pfsync connection state sync between the HA pair |

In V1, Proxmox cluster heartbeat (Corosync) ran over the Admin VLAN — no dedicated heartbeat segment existed. Because each Proxmox host's Admin VLAN sub-interface used the pfSense CARP VIP as its gateway, Corosync was tied to pfSense's CARP health on that segment. In practice this risk was bounded: a single pfSense node failure leaves the CARP VIP intact on the surviving node, so Corosync is unaffected. Both pfSense nodes failing simultaneously would drop the CARP VIP, but at that point there is no surviving Proxmox cluster to sync with — Corosync is irrelevant. The HA Sync VLAN carries pfsync and config sync traffic between the two pfSense nodes on dedicated infrastructure separate from tenant traffic.

---

## Router HA — pfSense CARP

Two pfSense instances provide router HA via CARP (Common Address Redundancy Protocol). Each VLAN has a CARP VIP that floats between the two physical nodes. All platform clients use the VIP as their gateway.

Configuration sync is one-directional — the primary node pushes to the secondary. Connection state is synchronized via pfsync on the dedicated HA Sync VLAN. A failover is invisible to established connections.

**BGP on V1:** pfSense ran MD5 session authentication for kube-vip BGP peering. MD5 worked correctly under pfSense — sessions were authenticated at the TCP layer, preventing unauthorized peers from establishing BGP connections. This was the primary BGP security control in V1.

---

## DNS

DNS is not centralized to a single resolver. Each VLAN uses its own CARP gateway VIP as its DNS server.

The reason is structural: strict cross-VLAN firewall rules are the primary network security control. Centralizing DNS on the Admin VLAN would require every other VLAN to have a firewall rule permitting DNS queries into Admin — widening the Admin VLAN attack surface for a non-management purpose. Per-VLAN resolvers mean DNS stays within the originating VLAN and requires no cross-VLAN exceptions.

Internally, Unbound on pfSense serves the internal domain. External DNS uses Cloudflare.

---

## VPN

OpenVPN provides remote access. VPN clients receive routed access to the Admin VLAN only and resolve internal hostnames through the Admin VLAN resolver.

---

## North-South Traffic Path

External traffic reaches the cluster through a two-hop path crossing two VLAN boundaries.

**Hop 1 — WAN to cluster edge:**
External client → nginx gateway Keepalived VIP (DMZ VLAN 30) → nginx-ingress LoadBalancer VIP (Application VLAN 20). pfSense routes between DMZ and Application VLANs based on explicit firewall rules permitting only HTTPS to the cluster ingress VIP. All other DMZ-to-Application traffic is denied.

**Hop 2 — Cluster edge to pod:**
nginx-ingress (worker node) → destination pod via Calico VXLAN overlay. The worker node receives the packet on its Application VLAN interface and Calico encapsulates it for delivery to the destination pod.

The nginx gateways terminate external TLS and re-encrypt before proxying to the cluster. The Application VLAN carries only encrypted application traffic between the gateway tier and the cluster.

---

## Related Documentation

- [V2 Network Architecture](../v2/network-architecture.md) — how the physical topology evolved
- [Kube-VIP BGP Architecture](../shared/kube-vip-bgp-architecture.md) — VIP split-horizon model and BGP security controls
- [Cluster Network Security](../shared/cluster-network-security.md) — WireGuard overlay encryption and HTTPS re-encryption
- [High Availability Architecture](../shared/high-availability-architecture.md) — how router HA integrates with platform HA
