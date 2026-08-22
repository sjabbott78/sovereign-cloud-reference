# Decoupled Staging Environments

[Back to Main README](../README.md)

## The Problem

As the platform evolves into a multi-tenant PaaS, "staging" is not a single concept. Infrastructure engineers need to perform destructive operations — Terraform teardowns, CNI upgrades, chaos testing — without blocking application developers. Application developers need a persistent environment to test workloads that does not go down every time the platform team rebuilds a cluster. A unified staging cluster fails both: infrastructure testing disrupts application developers, and the need for application persistence constrains infrastructure testing.

The solution is to separate the staging lifecycle into two distinct targets with different persistence characteristics, routed transparently by the pipeline.

---

## Two Staging Targets

### Platform Staging — Ephemeral Cluster

Infrastructure code deployed from the `staging` branch provisions an ephemeral Kubernetes cluster. This cluster exists to validate the IaC pipeline — Terraform, Ansible, Kyverno deployment, cert lifecycle, ingress, storage provisioning — from a clean state.

The cluster is designed to be destroyed. Teardown-and-rebuild is a routine operation during development cycles, not a recovery procedure. Platform engineers can perform scorched-earth testing, CNI upgrades, or chaos scenarios without affecting any tenant workload. A runbook that has never been executed against a real blank-slate cluster is not a verified runbook — routine rebuilds keep the recovery path current.

When the platform staging cluster is being torn down, application developers are unaffected. Their staging environment is not on this cluster.

### Application Staging — Persistent Namespace on the Production Cluster

This target is for application developers testing their own code — not for platform verification. Platform verification happens on the ephemeral cluster via `ztsrcp-app`; this namespace exists so developers can validate application behavior without being disrupted by infrastructure rebuilds.

Tenant application code deployed from the `staging` branch is routed to an isolated namespace on the **production cluster**, not to the ephemeral platform staging cluster. This namespace is persistent — it is never disrupted by infrastructure teardowns.

This means application staging runs under identical conditions to production: same Kyverno admission control, same PSS enforcement, same NetworkPolicy model, same node pool, same ingress governance. Parity is not engineered through policy synchronization — it is structural, because staging and production share the same cluster and the same enforcement layer.

This pattern is operational — real tenant workloads deploy through this path on the production cluster.

---

## Transparent Routing

Developers do not choose which cluster or namespace receives their deployment. The Jenkins shared library (`provisionApp`) derives the target from the branch name and routes automatically:

```
staging branch → application staging namespace (production cluster)
main branch    → production namespace (production cluster)
```

The same library routes platform infrastructure code to a different target:

```
staging branch → ephemeral platform staging cluster
main branch    → production cluster
```

A developer pushing to their `staging` branch does not need to know that their workload lands on the production cluster in a staging namespace. A platform engineer pushing infrastructure changes to `staging` does not need to know the application staging namespaces are on a different target. The routing is a library concern, not an operator concern.

**Why derive the target from the branch, not a parameter:**
A pipeline that accepts an environment as a parameter can be invoked with the wrong value — staging credentials against production, or a production deployment pointed at the wrong cluster. Deriving the target from the branch name removes that class of mistake by construction.

---

## What Each Target Validates

**Platform staging (ephemeral cluster):** Validates that the IaC pipeline works correctly from zero. Every infrastructure component — cluster formation, CNI, Kyverno, cert lifecycle, ingress, storage — must successfully provision before the cluster is usable. A pipeline that cannot build a cluster from scratch is not a recovery option; it is a theory. Routine rebuilds on the ephemeral cluster confirm the recovery path before it is ever needed in production.

Infrastructure health alone does not validate the PaaS layer. Platform services being up and reachable tells you nothing about whether `provisionApp` can correctly wire a new tenant into them. Without a real application deployed through the full provisioning chain, every step between "service is running" and "tenant can connect" is untested — JIT credential generation, per-service database and user creation, least-privilege scoping (Redis ACL key namespace restrictions, OpenSearch index pattern roles, PostgreSQL Pgpool replica sync), framework-aware env var mapping, and K8s secret injection could all have problems that only surface when a real tenant tries to use them in production.

The [`ztsrcp-app`](https://github.com/sjabbott78/ztsrcp-app) repository closes this gap: a minimal Go service deployed to the platform staging cluster via `provisionApp` that exercises the full provisioning chain across all four platform database services (PostgreSQL, MariaDB, Redis, OpenSearch) and exposes a `/healthz` endpoint making real authenticated connections to each, returning connection status and latency. If any layer of the chain fails — provisioning logic, credential scoping, secret injection, or NetworkPolicy-gated reachability — the health endpoint surfaces it on the ephemeral cluster before a real tenant encounters it in production.

The repository carries both a `staging` and `main` branch. Because `platformStaging: true` always targets the platform staging cluster while the namespace suffix still derives from the branch name, both branches deploy to the ephemeral cluster — `staging` produces a staging-suffixed namespace and `main` produces a production-suffixed namespace. This exercises both the staging and production namespace provisioning paths on the ephemeral cluster before either path runs against the real production cluster.

**Application staging (production cluster namespace):** Validates application behavior under real production conditions. Because staging runs on the production cluster with the same enforcement, a workload that passes staging admission will pass production admission. There is no "it worked in staging because staging doesn't have Kyverno" failure mode.

---

## Related Documentation

- [Jenkins Pipeline Standard](jenkins-pipeline-standard.md) — shared library design, branch-as-environment model, credential isolation
- [Pod Security Standards & Kyverno Governance](pod-security-standards.md) — the admission control that applies identically to staging and production namespaces
- [Tenant Isolation and Routing](tenant-isolation-and-routing.md) — how application staging namespaces are isolated from production namespaces on the shared cluster
- [Disaster Recovery](disaster-recovery.md) — how routine platform staging rebuilds keep the recovery path verified
