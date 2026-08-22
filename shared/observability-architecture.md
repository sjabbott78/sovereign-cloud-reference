# Observability Architecture: The Sovereign Watchtower

[Back to Main README](../README.md)

## The Problem

Standard Kubernetes monitoring runs inside the cluster — Prometheus as a Deployment, node exporters as DaemonSets. This creates a dependency loop: if the cluster goes down, the monitoring that would tell you the cluster is down goes down with it. You lose visibility exactly when you need it most.

The second concern is exposure. Standard in-cluster monitoring places scrape targets on the same network interfaces as application and API traffic. Any external probe that reaches a node can also reach its metrics endpoints. Sidecar-based approaches add process overhead per workload and introduce their own attack surface without meaningfully improving the security posture. The metrics collection problem and the security problem are not separable if monitoring shares the data plane.

The third concern is control plane visibility. etcd, the scheduler, and the controller manager expose metrics that reveal deep cluster state. Leaving those endpoints reachable from any process that can reach the node is not an acceptable posture for a production platform.

---

## The Architecture

The solution is physical isolation. Every platform node runs a dedicated second NIC connected exclusively to the OOB VLAN — a network segment that carries nothing but monitoring traffic. Control plane metrics endpoints are bound to localhost. A sandboxed Python proxy running on each node bridges those localhost endpoints to the OOB NIC, enforcing bearer token authentication and TLS on every connection. The result is defense in depth: metrics are unreachable from the main network, the proxy is the only path to them, and that path requires both a valid token and an encrypted channel.

A dedicated node — `monitor-01` — runs Prometheus and Grafana and scrapes all targets via a one-way path through the OOB VLAN. Nothing monitoring-related runs inside Kubernetes.

```mermaid
graph LR
    subgraph "Admin VLAN"
        Mon["monitor-01\nPrometheus + Grafana"]
    end

    subgraph "OPNsense HA"
        NAT["One-Way NAT\nAdmin → OOB"]
    end

    subgraph "OOB VLAN"
        Proxy["metrics-proxy\n(OOB NIC on each node)"]
    end

    Mon -->|scrape| NAT
    NAT -->|masquerade as gateway VIP| Proxy
    Proxy -->|blocked| Mon
```

**Why an external node instead of in-cluster monitoring:**
Telemetry must survive a total control plane failure. If the cluster is down, that is precisely when visibility matters most. An external node has no dependency on Kubernetes availability — it keeps scraping whatever is still reachable.

**Why monitor-01 has no OOB NIC:**
The OOB VLAN is a flat, high-privilege segment — nodes on it can reach each other's management interfaces directly. A permanent OOB interface on the monitoring server creates an unacceptable lateral movement path. monitor-01 reaches the OOB VLAN through OPNsense NAT only — a deliberate, permanent constraint.

**Why NAT masquerade:**
Scrape traffic exits OPNsense masqueraded as the OOB gateway VIP — not monitor-01's real Admin VLAN address. A compromised node on the OOB VLAN cannot identify or initiate connections to the monitoring server.

**What this enables:**
Prometheus scrapes continue uninterrupted through a total cluster failure, a full clean-slate rebuild, or a compromised node on the OOB VLAN — without any manual intervention on monitor-01. All three problems identified above are resolved by the same architectural decision: move monitoring outside the blast radius of the thing it monitors, then control every path to it.

---

## The Dead Drop Pattern

Because monitor-01 and the Kubernetes API server are on separate VLANs with no direct path between them, and because node addresses change during ephemeral cluster rebuilds, target discovery uses MinIO as an asynchronous broker.

```mermaid
graph LR
    Ansible["Ansible Pipeline"] -->|1. Generate + upload targets.json| MinIO["MinIO\nobservability bucket"]
    Sync["Sync Service\n(monitor-01)"] -->|2. Poll + download| MinIO
    Sync -->|3. SIGHUP| Prometheus["Prometheus\nfile_sd_configs"]
    Prometheus -->|4. Scrape via OPNsense NAT| OOB["Node OOB NICs"]
```

During infrastructure provisioning, Ansible generates a `targets.json` file mapping current node addresses to scrape jobs and uploads it to MinIO. A sync service on monitor-01 polls the bucket, downloads updated files, and signals Prometheus to hot-reload. Prometheus uses `file_sd_configs` — it picks up new targets without a service restart.

**Why MinIO as the broker:**
MinIO lives on the Admin VLAN — reachable by both the pipeline and monitor-01. Ansible knows the current node addresses at provisioning time. monitor-01 does not need to discover them independently, and no direct path between the monitoring server and the cluster is required.

**Why this survives clean-slate rebuilds:**
When a cluster is torn down and rebuilt, the pipeline generates a new `targets.json` with updated node addresses and pushes it to MinIO. Prometheus picks it up automatically. No manual intervention on monitor-01 is required.

---

## The Metrics Proxy

Control plane metrics endpoints are intentionally bound to localhost — a deliberate security hardening decision that prevents any process on the network from reaching them directly. A sandboxed Python proxy on each node bridges those localhost-bound endpoints to the OOB NIC, making them available exclusively to Prometheus over an authenticated, encrypted channel.

Two distinct proxy implementations handle different target classes. Platform VMs (ingress gateways, LLM inference nodes, the certificate service node) run one proxy that serves standard node exporter and service-specific metrics. Kubernetes control plane nodes run a second proxy that handles control plane component metrics — a more complex target class that requires its own auth model and output filtering.

**Why a proxy:**
Binding to localhost locks the endpoints down at the network layer. The proxy is the single controlled exception — running on the same host, able to reach localhost, enforcing authentication before proxying anything outward to the OOB NIC. Every scrape goes through one enforcement point rather than being distributed across each component.

**GET-only enforcement:**
Both proxies register routes with `methods=['GET']` — Flask rejects any other HTTP verb at the framework level before the handler runs. This is structural enforcement, not a conditional check inside the handler.

**Hard startup validation:**
Both proxies validate all required configuration at startup — management IP, bearer token, cert file paths, cert file non-empty — and call `sys.exit(1)` immediately on any failure. There is no degraded mode. If the cert has not been deployed yet, the process crashes. The crash-loop is the enforcement mechanism, not a configuration flag.

```python
for _path, _label in [(CERT_FULLCHAIN, 'CERT_FULLCHAIN'), (CERT_PRIVKEY, 'CERT_PRIVKEY')]:
    if not os.path.exists(_path) or os.path.getsize(_path) == 0:
        logging.critical(f"{_label} at {_path} is missing or empty — refusing to start.")
        sys.exit(1)
```

**Source IP enforcement:**
Both proxies enforce a single allowed source IP — the OPNsense OOB gateway VIP. This ties directly to the NAT masquerade in the architecture: because all scrape traffic exits OPNsense masqueraded as the gateway VIP, that VIP is the only address that ever legitimately appears as the source. Any connection arriving from a different address is rejected with 403 before the bearer token is even checked. A compromised node that somehow bypassed the NAT cannot satisfy this check.

**Bearer token authentication:**
The OOB VLAN is a dedicated monitoring segment, but trust within a segment is not unconditional. Bearer token authentication ensures that even if a node on the OOB VLAN is compromised, it cannot pull metrics by impersonating Prometheus.

**V2 addition — TLS:**
V1 used bearer token authentication only. V2 requires HTTPS on every scrape connection. The proxy uses the platform wildcard cert distributed by the cert-agents pipeline. The hard startup validation checks that the cert file exists and is non-empty at startup — a missing cert is not a warning, it is a crash.

**Dual-token pattern (Kubernetes proxy):**
The Kubernetes proxy maintains completely separate credentials for inbound and outbound authentication. Prometheus authenticates inbound to the proxy with its own bearer token. The proxy authenticates outbound to the Kubernetes API server with a dedicated ServiceAccount token. Neither side ever sees the other's credential — the proxy is the only entity that holds both, and it uses them independently in each direction.

```python
# Ingress: Prometheus must present its bearer token
auth_header = request.headers.get('Authorization', '')
if not auth_header.startswith('Bearer ') or auth_header.split()[1] != INGRESS_TOKEN:
    abort(403)

# Egress: proxy authenticates to the Kubernetes API with the ServiceAccount token
resp = requests.get(
    url,
    headers={'Authorization': f'Bearer {EGRESS_TOKEN}'},
    verify=False,
    stream=True,
    timeout=10
)
```

**API server tunneling for overlay-network targets:**
Kube-state-metrics and CoreDNS run as pods inside the cluster overlay network — they are not reachable directly from a node's localhost. The Kubernetes proxy tunnels to them through the API server's built-in proxy endpoint, using the ServiceAccount token for authentication. This avoids opening any additional network paths to reach those components.

**Metric sanitization (Kubernetes proxy):**
The Kubernetes proxy filters the metrics stream before forwarding it. Lines matching `kube_secret_*`, `kube_configmap_*`, or `*_annotations_*` are dropped from the response before Prometheus ever receives them. Filtering happens in the streaming generator — the data is never buffered, never fully loaded into memory, and the restricted lines never reach the time-series database, Grafana dashboards, or logs. Secret names and annotation values have no business in observability storage.

```python
RESTRICTED_METRICS = re.compile(r'kube_secret_.*|kube_configmap_.*|.*_annotations_.*')

def generate_safe_metrics():
    for line in resp.iter_lines(decode_unicode=True):
        if line:
            if RESTRICTED_METRICS.search(line):
                continue
            yield line + "\n"
```

---

## Scrape Jobs (V2)

All scrape targets are HTTPS. The `cluster` label distinguishes staging and production jobs in Grafana without requiring separate Prometheus instances.

**Platform infrastructure**

| Job | Targets | Metrics |
|---|---|---|
| `platform-nginx` | Ingress gateway nodes | Nginx request metrics |
| `platform-node` | Ingress gateway nodes, LLM inference VMs, certificate service node | Node exporter |
| `prometheus` | monitor-01 (self) | Prometheus internal metrics |

**Production Kubernetes cluster**

| Job | Targets | Metrics |
|---|---|---|
| `prod-k8s-controller-manager` | Control plane nodes | Controller manager |
| `prod-k8s-scheduler` | Control plane nodes | Scheduler |
| `prod-k8s-etcd` | Control plane nodes | etcd |
| `prod-k8s-coredns` | Control plane nodes | CoreDNS |
| `prod-k8s-ksm` | Control plane nodes | Kube-state-metrics |
| `prod-k8s-node` | All cluster nodes | Node exporter |

**Staging Kubernetes cluster**

| Job | Targets | Metrics |
|---|---|---|
| `staging-k8s-controller-manager` | Control plane nodes | Controller manager |
| `staging-k8s-scheduler` | Control plane nodes | Scheduler |
| `staging-k8s-etcd` | Control plane nodes | etcd |
| `staging-k8s-coredns` | Control plane nodes | CoreDNS |
| `staging-k8s-ksm` | Control plane nodes | Kube-state-metrics |
| `staging-k8s-node` | All cluster nodes | Node exporter |

---

## Monitor-01 Hardware

The split-storage layout is consistent across both versions — two drives with distinct roles:

| Drive | Role | Behavior |
|---|---|---|
| Primary | OS, monitoring configs, `targets.json` | Wiped and rebuilt on every pipeline run |
| Secondary | Prometheus TSDB | Survives complete platform teardowns |

**Why persistent TSDB storage:**
The platform uses clean-slate rebuilds — clusters are torn down and rebuilt from scratch. If the TSDB were on the same drive as the OS, historical metrics would be lost on every rebuild. Putting the TSDB on a separate drive that the pipeline never touches means metrics history accumulates across the platform lifecycle.

**V1:** monitor-01 was a standalone consumer device — physically separate from the Proxmox cluster, with one SSD and one HDD installed directly.

**V2:** monitor-01 is a VM inside the Proxmox cluster with two Ceph RBD volumes assigned — one for the OS and configs, one for the persistent TSDB. The split-storage behavior is identical; the underlying hardware changed from a physical device to a cluster-resident VM backed by Ceph.

---

## V2 Certificate Group Model

In V2, cert consumers are wired into the `cert-agent` and `ssl-cert` groups by cert-agents exclusively — never by the deploying pipeline. This separation is intentional: cert path management is cert-agents' responsibility, not each deploying pipeline's.

monitor-01 and each target node follow a two-pipeline bootstrap:

1. **monitor-agents** — installs and starts the metrics-proxy service. The service crash-loops immediately because it cannot read the cert (no group membership yet). The unit is installed and enabled but never accepts a connection.
2. **cert-agents** — deploys the real wildcard cert, wires the service into the correct groups, restarts the service. SSL binds successfully. HTTPS begins serving.

**Why crash-loop instead of HTTP fallback:**
A fallback to HTTP would silently degrade security when the cert is unavailable. A crash-loop makes the missing cert immediately visible and forces the correct bootstrap sequence to be completed before the service is considered operational.

---

## Related Documentation

- [Network Architecture](network-architecture.md) — VLAN scheme, OPNsense NAT rules, OOB VLAN topology
- [Platform Security Standards](platform-security-standards.md) — service user model, systemd sandboxing
