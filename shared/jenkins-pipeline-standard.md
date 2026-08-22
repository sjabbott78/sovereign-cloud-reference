# Jenkins CI/CD: The Step-Library Pattern

[Back to Main README](../README.md)

## The Problem

The naive approach to CI/CD is to write pipeline logic directly in each repository's Jenkinsfile. As the number of pipelines grows, this creates compounding problems: error handling gets duplicated and then diverges, credential injection patterns differ between repos, and staging pipelines gradually drift from production pipelines. When a production incident traces back to a pipeline behavior that staging never tested — because the Jenkinsfiles weren't in sync — the root cause is the pattern itself, not a one-off mistake.

The second concern is credential exposure. A Jenkinsfile that injects credentials at the pipeline level holds those values for the full duration of the build, visible to every stage. Static deploy keys committed to repo configuration turn short-lived access needs into permanent attack surface.

---

## The Architecture

All pipeline logic lives in a single shared library (`hl-jenkins-pipelines`). Individual repository Jenkinsfiles are configuration entry points — they contain only environment routing logic (deriving target environment, credential IDs, and directories from the branch name) and step invocations. Pipeline orchestration, error handling, credential management, and state management live exclusively in the library.

```mermaid
graph LR
    subgraph "Repository"
        JF["Jenkinsfile\n(config only)"]
    end

    subgraph "Shared Library — hl-jenkins-pipelines"
        Step["vars/ — Global Steps\nprovisionProxmoxVMs\nconfigureProxmoxVMs\ndeployPlatform\nprovisionApp\n..."]
    end

    subgraph "Target Infrastructure"
        Staging["Staging Cluster"]
        Production["Production Cluster"]
    end

    JF -->|passes config map| Step
    Step -->|branch == staging| Staging
    Step -->|branch == main| Production
```

The branch name is the environment. There is no manual environment selection, no dropdown, no parameter to misclick. `staging` branch targets the staging cluster; `main` branch targets production. Everything downstream — which credentials to load, which Terraform directory to use, which Kubernetes cluster to authenticate to — is derived from the branch name at runtime.

**Why a shared library instead of inline Jenkinsfile logic:**
A change to error handling, credential injection, or deployment strategy propagates to every pipeline at once. There is no per-repo drift, no inconsistency between how staging and production pipelines behave structurally, and no version of "it worked in the Jenkinsfile I tested but not the one in production."

**Why scripted pipelines over declarative:**
Dynamic library branch resolution — `library "hl-jenkins-pipelines@${libBranch}"` — requires scripted syntax. Declarative pipelines evaluate library directives before branch context is available, making it impossible to load the library branch that matches the repo branch at runtime.

**Why the library branch matches the repo branch:**
If the Jenkinsfile always loaded the `main` library branch, staging pipelines would run against production logic. Loading `staging` library for staging branches and `main` library for the main branch means the logic running in each environment is environment-appropriate by construction, not by convention.

```groovy
stage('Initialize Library') {
    def libBranch = (env.BRANCH_NAME == 'main') ? 'main' : 'staging'
    library "hl-jenkins-pipelines@${libBranch}"
}
```

---

## Four-Layer IaC Architecture

Platform delivery is split across four distinct layers, each handled by the tool built for that concern. The layers are independently re-runnable — a configuration change doesn't require re-provisioning VMs, and a Helm chart update doesn't require re-running Ansible.

| Layer | Tool | Responsibility |
|---|---|---|
| 1 — VM Provisioning | Terraform | Proxmox VMs, resource allocation, network attachment, disk layout |
| 2 — Configuration | Ansible | OS hardening, service users, firewall rules, agent installs, cert wiring |
| 3 — PaaS | Helm | Databases (MariaDB, PostgreSQL, Redis), OpenSearch, Kyverno, PSS, nginx-ingress |
| 4 — App Deployment | `provisionApp` | App image, Kubernetes secrets, database provisioning, vault state management |

**Why four layers instead of one tool:**
Each tool has a distinct scope of competence. Terraform models infrastructure state — it understands resource lifecycle, dependency graphs, and what exists vs. what should exist. Ansible is idempotent configuration — it enforces a declared state on a running host regardless of how that host was provisioned. Helm manages Kubernetes application packaging and upgrade lifecycles. App deployment has concerns none of the above handle: seeding per-app vault state, provisioning databases scoped to an application, and mapping environment-specific config. Collapsing these into one tool would mean either abusing Terraform for config management or abusing Ansible for Kubernetes application delivery — both of which produce pipelines that are harder to reason about and harder to re-run independently.

**Why independent re-runnability matters:**
When a configuration value changes on a running cluster, only the Ansible pipeline needs to run. When a Helm chart is updated, only the Helm pipeline runs. Re-provisioning VMs is reserved for when the infrastructure state itself needs to change. This separation keeps pipeline run times short and blast radius small — a failed Helm deploy does not roll back VM provisioning.

---

## Branch-as-Environment

The branch name drives every runtime decision: target cluster, credential IDs, Terraform directories, Ansible inventories, and the auto-apply flag.

```groovy
String targetEnv  = (env.BRANCH_NAME == 'main') ? 'production' : 'staging'
String bgpCredId  = (env.BRANCH_NAME == 'main') ? 'BGP_PEER_PASS_PROD' : 'BGP_PEER_PASS_STAGING'
String targetDir  = (env.BRANCH_NAME == 'main') ? 'k8s-cluster/production' : 'k8s-cluster/staging'
```

**Why derive credentials from the branch name:**
Credential IDs are not parameters. A pipeline that accepts a credential ID as input can be invoked with the wrong credential — staging credentials against production, or vice versa. Deriving the credential ID from the branch name removes that class of mistake entirely.

**Why auto-apply is branch-gated:**
Staging pipelines apply changes automatically. Production pipelines require explicit confirmation for destructive operations. This is not a workflow preference — it is a structural gate. The `FORCE_REBUILD` parameter on cluster pipelines requires a deliberate checkbox before a clean-slate rebuild can run.

```groovy
provisionProxmoxVMs(
    directory: targetDir,
    autoApply: true  // staging only — production gates destructive actions
)
```

---

## Credential Model

Credentials are fetched at stage scope — pulled from the Jenkins Credential Manager only during the stage that requires them. They are never stored in the workspace, never passed between stages, and never held for the duration of the pipeline.

```groovy
withCredentials([
    usernamePassword(credentialsId: 'minio-sa-k8s-config-read', usernameVariable: 'MC_USER', passwordVariable: 'MC_PASS'),
    string(credentialsId: "MARIADB_${environment.toUpperCase()}_PASS", variable: 'MARIA_PASS'),
    string(credentialsId: "POSTGRESQL_${environment.toUpperCase()}_PASS", variable: 'POSTGRES_PASS'),
    string(credentialsId: "REDIS_${environment.toUpperCase()}_PASS", variable: 'REDIS_PASS')
]) {
    // credentials available only within this block
}
```

**Why stage-scoped credentials:**
A credential held at the pipeline level is visible to every stage, every shell step, and every error log for the full build duration. Stage-scoped credentials are available only while they are being used. A compromised build step in an earlier stage cannot read credentials that have not been fetched yet.

**Why GitHub App authentication:**
Static deploy keys are permanent. A leaked deploy key requires manual rotation across every service that holds it. GitHub App tokens are short-lived and scoped to the installation — they expire, and rotation is centralized. Legacy static deploy keys are prohibited on the platform.

---

## Kubeconfig Lifecycle

No long-lived kubeconfig files exist on the Jenkins node. Each pipeline that needs cluster access fetches the kubeconfig from MinIO at deploy time, uses it within a scoped environment block, and the workspace is cleaned before and after the build.

```groovy
sh """
    mc alias set myminio ${MINIO_ENDPOINT} $MC_USER $MC_PASS --api S3v4
    mc cp myminio/${minioObject} ${kubeconfigPath}
    chmod 600 ${kubeconfigPath}
"""

withEnv(["KUBECONFIG=${kubeconfigPath}"]) {
    // kubectl and helm commands run here
}
```

**Why MinIO as the kubeconfig store:**
The kubeconfig grants full cluster access. Storing it on the Jenkins node between builds means any process that can read the node's filesystem can access the cluster. MinIO is on the Admin VLAN — reachable by the pipeline, not by arbitrary processes. Fetching at deploy time and discarding after means the credential is never at rest on the build node.

**Why workspace isolation:**
`cleanWs()` runs before and after every build. A dirty workspace from a previous build — leftover credentials, stale Terraform state, cached secrets — cannot poison the next run. Workspace isolation is not optional; it is enforced by the shared library, not left to individual Jenkinsfiles.

---

## Clean-Slate Rebuild Support

Every infrastructure pipeline supports a full teardown and rebuild from zero. This is not a recovery procedure — it is a tested, routine capability. The staging cluster is routinely rebuilt from scratch during development. The production cluster has been rebuilt from zero as a verified chaos test.

Destructive operations require explicit opt-in. The `FORCE_REBUILD` parameter defaults to false — a pipeline triggered without it will never tear down a running cluster. An operator must consciously check the box.

```groovy
properties([
    parameters([
        booleanParam(
            name: 'FORCE_REBUILD',
            defaultValue: false,
            description: 'Wipe and rebuild the cluster from scratch. DESTRUCTIVE.'
        )
    ])
])
```

**Why clean-slate rebuild is a first-class capability:**
If a full rebuild is only theoretically possible but never tested, it is not a recovery option — it is a hope. Exercising it on staging keeps the runbook current and the pipeline correct. Validating it on production confirms the recovery path works when it actually matters.

---

## Related Documentation

- [Observability Architecture](observability-architecture.md) — how pipeline provisioning integrates with the dead drop scrape target pattern
- [High Availability Architecture](high-availability-architecture.md) — the cluster topology pipelines deploy against
