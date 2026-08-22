# Kube-VIP BGP Architecture: Split-Horizon VIPs

[Back to Main README](../README.md)

## The Problem

Kubernetes requires a stable Virtual IP for two distinct purposes: a control plane VIP so that `kubectl`, the API server, and CI/CD pipelines remain reachable through node failures, and a service VIP so that `LoadBalancer`-type services receive a routable external address. Combining these into a single VIP creates a coupling problem — high application ingress load or an ingress failure can degrade API server reachability, taking down cluster operations at the exact moment they are most needed.

The second concern is cold-start. After a total power loss or a clean-slate rebuild, Kube-VIP needs the Kubernetes API server to perform leader election — but the API server's VIP doesn't exist yet when the cluster is first starting. A naive implementation creates a circular dependency that prevents the cluster from recovering autonomously.

---

## The Architecture

Kube-VIP implements a split-horizon model with separate VIPs for management traffic and application traffic. Each cluster advertises two `/32` routes to the edge router via BGP — one for the control plane, one for application ingress. They float independently, fail independently, and can be reached independently.

```mermaid
graph TD
    subgraph "Edge Router HA — BGP Hub"
        FW["ASN 65001\nBGP Route Reflector"]
    end

    subgraph "Staging Cluster — ASN 65002"
        SCP["Control Plane Nodes\n(Kube-VIP static pods)"]
        SVW["All Nodes\n(Kube-VIP cloud provider)"]
        SCP -->|"advertise control plane VIP /32"| FW
        SVW -->|"advertise service VIP /32"| FW
    end

    subgraph "Production Cluster — ASN 65003"
        PCP["Control Plane Nodes\n(Kube-VIP static pods)"]
        PVW["All Nodes\n(Kube-VIP cloud provider)"]
        PCP -->|"advertise control plane VIP /32"| FW
        PVW -->|"advertise service VIP /32"| FW
    end

    FW -->|"install route"| APP["Application VLAN\nrouting table"]
```

**Why split-horizon VIPs instead of a single VIP:**
A single VIP means application ingress traffic and control plane traffic compete for the same address. Under high ingress load, control plane response degrades. If nginx-ingress fails and takes the VIP with it, `kubectl` and CI/CD pipelines lose cluster access simultaneously. Separate VIPs mean an ingress failure has no effect on control plane reachability — operations continue while the application problem is being diagnosed.

**Why BGP instead of ARP-based VIP failover:**
ARP-based failover (keepalived, VRRP) relies on broadcast announcements within a Layer 2 domain and has no visibility into the cluster's routing topology. BGP withdrawal is deterministic — when a node fails, its BGP session drops and the edge router removes the route within seconds. The VIP migrates to the next advertiser without gratuitous ARP races or Layer 2 dependency.

**Why the edge router as the BGP hub:**
The edge router is the Layer 3 boundary for the Application VLAN. Advertising VIPs to it via BGP means the routes are installed directly in the firewall's routing table — the path from the DMZ gateway to the cluster VIP goes through a single routing decision. No additional route reflectors, no extra hops.

---

## Kube-VIP Operating Modes

Kube-VIP runs in two modes simultaneously on every control plane node, both deployed as static pods.

**Static Pod — Control Plane VIP:**
Performs leader election among control plane nodes using Kubernetes leases. The elected leader advertises the control plane VIP (`/32`) to the edge router. When the leader fails, lease ownership transfers to a surviving node, which withdraws the old advertisement and re-advertises from its own BGP session. Convergence is sub-second.

Kube-VIP owns TCP port 179 on control plane nodes. Calico BGP is disabled cluster-wide (`FELIX_BGPENABLED=false`) to prevent a documented race condition where Calico's bird process locks port 179 before Kube-VIP can bind — leaving the control plane VIP permanently unadvertised. The flag is applied to every node in the cluster, including workers, not just control plane nodes. Calico's pod networking and network policy enforcement are unaffected — only the BGP peering component is disabled.

Calico BGP and Kube-VIP BGP are not interchangeable. Calico BGP, when enabled, advertises pod CIDR routes to the network fabric — it does not provide virtual IPs or manage floating addresses. Kube-VIP is required regardless of Calico's networking mode: nothing else in the stack provides the stable, floating control plane endpoint. On this platform, Calico runs in VXLAN mode with WireGuard pod-to-pod encryption — pod routes are overlaid rather than advertised to the network — making Calico BGP unused on both counts.

**Cloud Provider Controller — Service VIPs:**
Watches for `LoadBalancer`-type services and assigns addresses from the configured range. Advertises the assigned VIP (`/32`) from all control plane nodes simultaneously via ECMP. nginx-ingress is the only `LoadBalancer` service on each cluster — there is no MetalLB or separate IP range controller.

---

## Dual-Homed Node Topology

Every Kubernetes node has two network interfaces with distinct roles.

| Interface | VLAN | Role |
|---|---|---|
| `eth0` | Application | BGP peering, pod traffic, VXLAN overlay, control plane |
| `eth1` | OOB | Prometheus scrape target only — no default gateway |

`eth1` is configured with a static IP and explicitly no default gateway. A competing default route on `eth1` would break BGP peering on `eth0` by sending BGP return traffic out the wrong interface. The OOB NIC is reachable from monitor-01 via one-way NAT through the edge router — nodes on the OOB VLAN cannot initiate connections back to the Admin VLAN.

See [Observability Architecture](observability-architecture.md) for the full OOB monitoring design.

---

## Cold-Start Safety

After a total power loss or a full cluster rebuild, Kube-VIP faces a circular dependency: it needs the Kubernetes API server to perform leader election, but the control plane VIP — which the API server is normally reached through — does not exist until Kube-VIP has already started.

The solution is a static entry on every control plane node:

```
127.0.0.1   kubernetes
```

Kube-VIP resolves the `kubernetes` hostname to localhost and talks directly to the local API server instance. The VIP is not required for Kube-VIP to start. Leader election proceeds, the VIP is advertised, and BGP sessions establish with the edge router — all without manual intervention. This was verified under total power loss during chaos engineering: all three nodes lost power simultaneously and the platform recovered autonomously on restore.

**Why `/etc/hosts` instead of DNS:**
DNS depends on CoreDNS, which runs inside the cluster. CoreDNS is not available until the cluster is up. A local `/etc/hosts` entry has no dependency on any cluster service — it resolves regardless of cluster state.

---

## BGP Security

**V1 — pfSense with MD5 session authentication:**
V1 used pfSense as the edge router. MD5 session authentication worked correctly under pfSense and was the primary BGP security control — sessions were authenticated at the TCP layer, preventing unauthorized peers from establishing BGP connections.

**V2 — OPNsense with compensating controls:**
V2 migrated to OPNsense for two reasons: Netgate moved pfSense away from open source, violating a hard platform constraint; and OPNsense's FRR BGP implementation is more mature and better supported the platform's routing requirements.

However, OPNsense FRR has a FreeBSD kernel SADB injection bug that silently drops BGP SYN packets when any password is set on a session — the peer never connects and no error is logged. MD5 authentication is effectively broken under OPNsense FRR. Rather than accept a non-functional authentication mechanism, compensating controls were implemented that collectively enforce equivalent session security:

| Control | What it enforces |
|---|---|
| `/32` neighbor ACLs | BGP (TCP 179) is permitted only from the exact node address of each control plane peer — any other source is blocked before reaching FRR |
| Strict prefix lists | Only the specific VIP `/32` prefixes assigned to each peer are accepted — a compromised node cannot inject arbitrary routes into the routing table |
| GTSM | Not implemented — OPNsense FRR has no UI field for TTL-security; dropped rather than attempted via unsupported config |

**Why `/32` ACLs over subnet-level allows:**
A subnet-level ACL permits BGP from any node on the Application VLAN — including nodes that should not be BGP peers. A `/32` ACL scoped to each exact control plane node address means only the specific peers that are supposed to advertise VIPs can establish BGP sessions. A worker node or a compromised VM on the same subnet cannot initiate a BGP session.

**Why strict prefix lists:**
Even with session-level ACLs, a compromised control plane node could advertise arbitrary prefixes if prefix filtering weren't enforced. Prefix lists constrain each peer to advertising only the specific VIP `/32` routes assigned to its cluster. Any other advertisement is silently dropped. Route injection from a compromised node is not possible.

---

## Related Documentation

- [Observability Architecture](observability-architecture.md) — dual-homed node OOB NIC design
- [High Availability Architecture](high-availability-architecture.md) — how VIP failover integrates with the cluster HA model
