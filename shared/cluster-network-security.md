# Cluster Network Security: Encryption in Depth

[Back to Main README](../README.md)

## The Problem

The default Kubernetes networking model makes two implicit trust assumptions that are not acceptable for a production platform. First, pod-to-pod traffic in a VXLAN overlay is unencrypted — any node on the cluster network that can intercept overlay packets can read the payload. Second, traffic proxied from the edge gateway into the cluster commonly travels over HTTP internally, treating the internal network as a trusted zone. Neither assumption holds under a breach or a compromised node.

Treating internal network traffic as inherently trusted is not a zero-trust posture — it is a perimeter model. Once the perimeter is crossed, everything inside is readable.

---

## The Architecture

Two independent encryption layers address these concerns. Neither depends on the other — they protect different segments of the traffic path and both must hold for the full path to be encrypted.

```mermaid
graph LR
    Client([External Client]) -->|HTTPS| GW["DMZ Gateway\nnginx — TLS terminated"]
    GW -->|"HTTPS (re-encrypted)"| IC

    subgraph "WireGuard-encrypted cluster overlay"
        IC["nginx-ingress\nIngress Controller — TLS terminated"] -->|HTTP| App["Application Pod"]
    end
```

**Layer 1 — Calico WireGuard (pod-to-pod):**
Encrypts all pod-to-pod traffic at the overlay layer. Traffic between pods on different nodes passes through a WireGuard tunnel — the VXLAN payload is encrypted before it leaves the node's NIC. A compromised node on the cluster network cannot read traffic between pods on other nodes.

**Layer 2 — HTTPS from DMZ gateway to cluster ingress (application traffic):**
The nginx gateways in the DMZ terminate external TLS and re-encrypt before proxying to the Kubernetes ingress VIP. Traffic on the Application VLAN between the DMZ and the cluster is never in plaintext. This holds even when the cluster ingress is using a self-signed certificate — the encryption is the goal, not the certificate authority.

---

## Calico WireGuard

WireGuard encryption is enabled at the Calico FelixConfiguration level — it applies to the entire cluster, not individual namespaces or workloads. No workload configuration is required and no workload is aware of it. The Ansible k8s-addons playbook applies it as part of the cluster bootstrap:

```yaml
- name: Enable WireGuard and Active Reporting
  ansible.builtin.command: >
    kubectl patch felixconfiguration default
    --type='merge'
    -p '{"spec":{"wireguardEnabled":true, "wireguardListeningPort":51820, "endpointReportingEnabled":true}}'
```

WireGuard over VXLAN requires a reduced MTU. The platform sets 1420 — correct for WireGuard overhead on top of standard VXLAN on a 1500 byte Ethernet MTU. An incorrect MTU causes silent packet fragmentation that degrades throughput without obvious errors. This is set explicitly in the Calico ConfigMap rather than left to auto-detection:

```yaml
- name: Set Calico MTU for WireGuard (Prevent Fragmentation)
  # MTU 1420 is safe for VXLAN + WireGuard on standard ethernet
  definition:
    data:
      veth_mtu: "1420"
```

**Why WireGuard at the overlay layer rather than application-level mTLS:**
mTLS requires every workload to manage certificates, sidecar injection, or a service mesh. WireGuard encryption is transparent to workloads — it is enforced at the network layer by Calico regardless of what the application does. A workload that fails to configure mTLS correctly gets no encryption with mTLS; it gets full encryption regardless with WireGuard.

**Why this matters even on an internal VLAN:**
A compromised worker node has access to the physical network interface. Without WireGuard, it can read VXLAN frames from other nodes in promiscuous mode. With WireGuard, those frames are ciphertext — the compromised node cannot read traffic it was not a party to.

---

## HTTPS from DMZ to Cluster

The nginx gateways in the DMZ terminate external TLS from clients and proxy to the Kubernetes ingress VIP over HTTPS — not HTTP. The Application VLAN carries only encrypted traffic between the gateway tier and the cluster.

The nginx gateway template makes this explicit — the upstream proxy target is always HTTPS, regardless of environment:

```nginx
location / {
    proxy_pass https://modern_backend;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
}
```

**V1:** The cluster used a self-signed wildcard certificate for internal TLS. The DMZ gateway proxied over HTTPS and accepted the self-signed cert. Traffic was encrypted end-to-end; the self-signed cert meant the trust chain was internal rather than publicly verified.

**V2:** The cluster uses a platform wildcard cert issued via Let's Encrypt DNS-01 through the certificate lifecycle pipeline. The DMZ gateway proxies over HTTPS to the same ingress VIP. The encryption behavior is identical — the cert authority changed, not the security model.

The cluster-side nginx-ingress independently enforces the same posture — SSL redirect and HSTS are configured at the ingress level, not delegated to the upstream application:

```yaml
server-tokens: "false"
ssl-redirect: "true"
hsts: "true"
```

A misconfigured gateway that proxies over HTTP rather than HTTPS still hits an SSL redirect at the cluster ingress. Neither side depends on the other being correctly configured — the enforcement is independent at both layers.

**Why HTTPS internally even with a self-signed cert on V1:**
The alternative — terminating TLS at the edge and proxying HTTP internally — treats the App VLAN as a trusted zone. Traffic on the App VLAN is readable by any device on that segment. Using HTTPS internally, even with a self-signed cert, means traffic is encrypted on the App VLAN regardless of what else is on it. The decision was made on V1 before production certs existed because the principle doesn't depend on the certificate authority — it depends on whether the traffic is encrypted.

**Why not terminate TLS once at the edge:**
Single-termination is simpler but creates a plaintext segment between the DMZ and the cluster. If the nginx gateway is the only TLS boundary, a compromised device on the App VLAN can read all application traffic in cleartext. Re-encrypting at the gateway keeps the traffic encrypted all the way to the cluster ingress and eliminates that exposure window.

---

## Related Documentation

- [Kube-VIP BGP Architecture](kube-vip-bgp-architecture.md) — cluster network topology and VIP routing
- [Pod Security Standards](pod-security-standards.md) — default-deny NetworkPolicies that complement encryption with access control
- [Platform Security Standards](platform-security-standards.md) — host-level hardening baseline
