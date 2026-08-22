# Shared Documentation — Documentation Index

[Back to Main README](../README.md)

These documents cover decisions, patterns, and policies that were established in V1 and carried into V2 with minor evolution. They are not duplicated in the version folders — absence from a version folder does not mean absence from that version.

---

## Documents

| Document | Description |
|---|---|
| [High Availability Architecture](high-availability-architecture.md) | Fail Static policy, Proxmox HA singleton pattern, CARP/VRRP failover, and the thundering herd rationale for not auto-migrating VMs under node failure |
| [Kube-VIP BGP Architecture](kube-vip-bgp-architecture.md) | Split-horizon VIP advertisement, bootstrap deadlock resolution, and the Calico port 179 race condition that only surfaces under hard power-cycle failure |
| [Pod Security Standards & Kyverno Governance](pod-security-standards.md) | Kyverno ClusterPolicy enforcement of PSS labels, resource quotas, default-deny NetworkPolicy generation, and Ingress governance |
| [Tenant Isolation and Routing](tenant-isolation-and-routing.md) | Three independent isolation layers — VLAN segmentation, namespace boundaries, and NetworkPolicy default-deny — and the two-hop encrypted traffic path from internet to pod |
| [Decoupled Staging Environments](decoupled-staging-environments.md) | Platform staging on an ephemeral cluster vs. application staging as a namespace on the production cluster — transparent routing via the Jenkins shared library |
| [Jenkins Pipeline Standard](jenkins-pipeline-standard.md) | Shared library architecture, branch-as-environment routing, credential isolation, and the step-library pattern that keeps logic out of individual Jenkinsfiles |
| [Cluster Network Security](cluster-network-security.md) | WireGuard overlay encryption for pod-to-pod traffic and the HTTPS re-encryption pattern in the two-hop ingress path |
| [Observability Architecture](observability-architecture.md) | Prometheus and Grafana on an isolated monitoring host, one-way pull via OPNsense NAT, and the dead-drop MinIO pattern for dynamic scrape target discovery |
| [Platform Security Standards](platform-security-standards.md) | Systemd sandboxing, dedicated service accounts, scoped sudo, iptables default-drop, SSH hardening — applied uniformly by Ansible on every provisioning run |
| [Disaster Recovery](disaster-recovery.md) | RPO/RTO targets, Proxmox Backup Server design, backup independence from the compute cluster, and recovery validation procedures |
