# Pod Security Standards & Kyverno Governance

[Back to Main README](../README.md)

## The Problem

Kubernetes RBAC controls who can deploy workloads — it says nothing about what those workloads are allowed to do once deployed. Without admission control, any authorized user can deploy a container running as root, with host network access, or with privilege escalation enabled. The cluster perimeter controls access; admission control governs behavior inside it.

The second concern is consistency at scale. Pod Security Admission labels must be applied to every namespace — including namespaces created dynamically by pipelines, operators, or other controllers during cluster operation. A label applied manually is a label that gets missed. Enforcement is only as strong as the process that maintains it.

The third concern is network isolation. Kubernetes networking is flat by default — a pod in one namespace can reach any pod in any other namespace unless explicitly restricted. Without a default-deny posture, a compromised workload has unrestricted lateral movement across the cluster.

The fourth concern is resource fairness. Without quotas, a single runaway workload can exhaust node memory or CPU, starving all other workloads on the cluster simultaneously.

---

## The Architecture

Kyverno serves as the admission controller enforcing security and operational standards across every namespace on every cluster. A single `ClusterPolicy` handles four concerns at namespace creation time: PSS labeling, resource quotas, default-deny network isolation, and label-gated database access. A backfill job on every Helm upgrade applies these same rules retroactively to pre-existing namespaces.

```mermaid
graph TD
    NS["Namespace Created"] --> KY["Kyverno ClusterPolicy"]
    KY --> PSS["PSS Labels\n(baseline or privileged)"]
    KY --> DN["NetworkPolicy: default-deny-all\n(every namespace)"]
    KY --> RQ["ResourceQuota + LimitRange\n(tenant namespaces only)"]

    KY -->|authorization label present| GATE["Label-Gated Rules"]
    GATE --> TA["NetworkPolicy: tenant-access\n(database ports opened)"]
    GATE --> IG["Ingress\n(auto-generated, TLS enforced)"]

    HU["Helm Upgrade"] --> BF["Backfill Job\n(post-upgrade hook)"]
    BF --> PSS2["Re-labels all existing namespaces"]
    BF --> RQ2["Re-applies quotas to tenants\nRemoves quotas from platform-*"]
```

**Why Kyverno over managing PSA labels manually:**
Kyverno `ClusterPolicy` with a mutate rule fires at namespace admission — any namespace created anywhere on the cluster, by any actor, receives the correct PSS labels automatically. There is no manual step, no pipeline responsibility, and no enforcement gap when a namespace is created outside the normal provisioning path.

**Why two Helm charts (engine + policies):**
The Kyverno engine and the ClusterPolicies it enforces have different change cadences. Policy updates — adding a rule, adjusting a quota, modifying network access — should not require restarting the Kyverno admission controller. Separating the engine chart from the policies chart means policies can be updated independently without disrupting admission control.

**V1 → V2 continuity:**
The entire Kyverno governance model — ClusterPolicies, default-deny NetworkPolicies, ResourceQuota generation, Ingress lockdown — was built in V1 and carried to V2 architecturally unchanged. The only difference between versions is the Ingress hostname domain: V1 used a self-signed certificate domain; V2 uses the production domain once the certificate lifecycle pipeline was in place and real certs were available. The governance logic itself required no changes.

**Why Baseline and not Restricted:**
The Restricted PSS profile blocks capabilities that several platform components require — Calico CNI, Kube-VIP, and the Proxmox CSI driver all need host-level access or specific capabilities. Enforcing Restricted cluster-wide would break the platform's own infrastructure. Baseline covers the real threat surface: no root containers, no privilege escalation, no host namespace access.

---

## PSS Profile

`kube-system` runs as `privileged` — the CNI, VIP controller, and storage driver live here and require deep kernel integration. Every other namespace is labeled `baseline` with enforce, audit, and warn all set.

```yaml
# kube-system receives privileged
pod-security.kubernetes.io/enforce: privileged

# All other namespaces receive baseline
pod-security.kubernetes.io/enforce: baseline
pod-security.kubernetes.io/audit: baseline
pod-security.kubernetes.io/warn: baseline
```

**What Baseline enforces:**
- No containers running as UID 0 (root)
- No privilege escalation (`allowPrivilegeEscalation: false`)
- No host network, host PID, or host IPC namespace access
- No unrestricted Linux capabilities (`NET_ADMIN`, `SYS_ADMIN`, etc.)

**What Baseline does not enforce:**
Read-only root filesystems and `hostPath` volume restrictions are not part of the Baseline profile. Where required, these are handled by supplementary Kyverno policies.

---

## Network Isolation

Every namespace — including `kube-system` — receives a `default-deny-all` NetworkPolicy at creation. No ingress or egress rules are defined, which in Kubernetes means all traffic is denied. A namespace is completely isolated by default.

```yaml
- name: generate-default-deny
  match:
    any:
      - resources:
          kinds: ["Namespace"]
  generate:
    synchronize: true
    kind: NetworkPolicy
    name: default-deny-all
    data:
      spec:
        podSelector: {}          # selects all pods
        policyTypes: ["Ingress", "Egress"]
        # no rules defined = deny all
```

**Why default-deny on every namespace:**
Kubernetes networking is flat — without explicit restriction, any pod can reach any other pod across any namespace. A compromised workload in a tenant namespace could reach the platform database tier, other tenants' workloads, or internal cluster services. Default-deny makes isolation the baseline and requires explicit policy to open any path.

**Why synchronize: true:**
Kyverno's `synchronize` flag keeps generated resources in sync with their source policy. If the NetworkPolicy is manually deleted or modified, Kyverno recreates or corrects it on the next reconciliation cycle. The policy cannot be bypassed by removing the generated resource.

A namespace without the authorization label is a complete network black hole. The default-deny policy is the only NetworkPolicy it receives — no ingress, no egress, no DNS, no internet, no cluster-internal traffic of any kind. A workload deployed into an unlabeled namespace cannot communicate with anything. This is not restricted access — it is zero access by construction.

The authorization label is the only escape hatch. When the pipeline applies it, Kyverno generates a second NetworkPolicy that punches specific holes in the default-deny: intra-namespace traffic, DNS resolution, internet egress (excluding internal overlay ranges), and database port access to the platform namespace. Nothing is open until the label exists.

---

## Ingress Governance

The same authorization label that opens database access also triggers Ingress generation — a single pipeline label gates both simultaneously. When a tenant namespace is provisioned with that label, Kyverno generates the namespace's Ingress resource automatically. Developers do not create Ingress resources — and cannot. A second policy blocks manual Ingress creation at the admission layer for every actor except Kyverno itself.

The generated Ingress uses the platform nginx-ingress class, enforces TLS redirect, and derives the hostname from a namespace label if one is provided, falling back to a default convention based on the namespace name. TLS terminates using the per-namespace cert secret.

**Why auto-generate the Ingress:**
A manually created Ingress is a configuration surface with no platform enforcement. Developers could configure it with a non-standard hostname, disable TLS redirect, or route to an internal service outside their own namespace. Auto-generation means every tenant application routes through the platform gateway on standardized terms — TLS enforced, hostname convention followed, nginx-ingress class always set.

**Why block manual Ingress creation:**
The generate rule creates the Ingress correctly. The validate rule makes sure no other Ingress can exist. Without the block, a developer could create a second Ingress alongside the generated one — bypassing SSL, routing to an arbitrary backend, or conflicting with the platform gateway. The block is enforced at admission; it cannot be bypassed by forgetting to check a runbook.

```yaml
- name: block-manual-ingress-creation
  match:
    any:
      - resources:
          kinds: ["Ingress"]
  exclude:
    any:
      - subjects:
        - kind: ServiceAccount
          name: kyverno
          namespace: kyverno
  validate:
    message: "Manual Ingress creation is forbidden. All gateways must be managed via Platform Policy."
    pattern:
      metadata:
        labels:
          app.kubernetes.io/managed-by: kyverno
```

Only the Kyverno ServiceAccount is excluded from this rule. Every other actor — including the pipeline, developers, and `kubectl apply` — is blocked from creating an Ingress directly.

---

## Resource Governance

Tenant namespaces (`*-production`, `*-staging`) receive a `ResourceQuota` and `LimitRange` at creation. Platform namespaces (`platform-production`, `platform-staging`) are explicitly exempt.

| Constraint | Value |
|---|---|
| Memory requests (namespace) | 8Gi |
| Memory limits (namespace) | 16Gi |
| CPU requests (namespace) | 4 cores |
| CPU limits (namespace) | 10 cores |
| Default pod memory limit | 2Gi |
| Default pod CPU limit | 1 core |
| Default pod memory request | 512Mi |
| Default pod CPU request | 250m |

**Why enforce resource quotas at the namespace level:**
Without quotas, a single runaway pod can consume all available memory on a node, triggering OOM kills for every other workload sharing that node. The namespace-level quota caps the total resource consumption of all pods in a tenant namespace combined.

**Why LimitRange for default pod limits:**
A tenant pod that declares no resource block at all inherits the LimitRange defaults. This prevents unbounded containers — a container with no limit set can consume unlimited memory until the node dies. The LimitRange closes that gap without requiring every pod spec to declare explicit limits.

**Why platform namespaces are exempt:**
Platform services — databases, ingress controllers, certificate management — have burst requirements during startup, replication, and failover that tenant-level quotas would cap. The backfill job explicitly removes quotas from `platform-*` namespaces on every run, making the exemption self-healing rather than dependent on creation-time ordering.

---

## Retroactive Enforcement

Admission-only enforcement misses namespaces that existed before Kyverno was installed, namespaces created while Kyverno was temporarily unavailable, and any namespace that was created before a new policy was applied. The backfill job runs as a Helm post-upgrade hook on every chart deployment, closing the gap.

```yaml
annotations:
  helm.sh/hook: post-install,post-upgrade
  helm.sh/hook-weight: "10"
```

The job runs two loops across every namespace on the cluster: the first re-applies PSS labels, the second re-applies governance resources. Platform namespace exemption is self-healing — the job deletes quotas from `platform-*` namespaces if they exist, regardless of how they got there.

**Why a Helm hook instead of a Kyverno background scan:**
Kyverno's background controller can scan and mutate existing resources, but its reconciliation is asynchronous and the timing is not guaranteed. The backfill job runs synchronously as part of the Helm upgrade and completes before the upgrade is considered successful. Enforcement state is deterministic at the end of every pipeline run.

---

## Kyverno Deployment

Kyverno is deployed in high-availability configuration across the worker node pool. A failed admission webhook blocks the Kubernetes API server — webhook timeouts cause API calls to hang. Three replicas per controller ensure no single node failure can take the admission path offline.

| Controller | Replicas | CPU Request | Memory Request | CPU Limit | Memory Limit |
|---|---|---|---|---|---|
| Admission | 3 | 300m | 384Mi | 3000m | 768Mi |
| Background | 3 | 300m | 192Mi | 3000m | 384Mi |
| Cleanup | 3 | 300m | 384Mi | 3000m | 768Mi |
| Reports | 3 | 300m | 384Mi | 3000m | 768Mi |
| **Total** | **12** | **1200m** | **1344Mi** | **12000m** | **3072Mi** |

Resource limits are set to prevent Kyverno from starving tenant workloads during high admission load, while requests are sized conservatively to allow the scheduler to pack pods efficiently across the worker pool.

---

## Related Documentation

- [Platform Security Standards](platform-security-standards.md) — host-level security baseline that complements cluster-level admission control
- [Jenkins Pipeline Standard](jenkins-pipeline-standard.md) — how the pipeline applies authorization labels at namespace creation
