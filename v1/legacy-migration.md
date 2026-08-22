# V1 Legacy Integration — Quarantine and Hybrid Ingress

[Back to V1 README](README.md)

## The Problem

The platform was complete and ready for live traffic. The legacy Laravel web server was already serving live traffic — handling its own TLS certificates, running its own database, and operating independently of the new platform. The blocking constraint was the on-premises network: a single external IP with ISP port forwarding that could only point to one server at a time. Cutting over completely would have meant taking the legacy server offline before the application migration was validated. Running both simultaneously required a solution that allowed a single external endpoint to serve both systems at once.

The question was how to run both systems simultaneously without either compromising the other. The legacy server could not simply be placed somewhere convenient — its placement had network security consequences that required an explicit decision.

---

## The Risks

The legacy server was serving live traffic. Any configuration mistake during the integration — an incorrect firewall rule, a broken NAT entry, a misconfigured ingress path — would have caused an outage on a system that had no redundancy and no failover path. Integration work directly against the live server was not an option.

A test Apache VM was built to mirror the legacy server's setup exactly. All design decisions, firewall rules, hybrid ingress configuration, and PROXY protocol handling were developed and validated against that VM. HTTPS ingress behavior for both the legacy and platform paths was verified pre-migration using curl from the LAN side of the gateway to simulate external traffic — the platform was not yet internet-facing at this stage, so ingress path behavior was confirmed by mimicking external requests from inside the network. The live server continued serving traffic on its existing path throughout. The cutover to VLAN 50 happened only after every piece of the configuration was proven working against the test environment.

One check could not be completed pre-migration: Certbot renewal requires a publicly reachable domain to complete the ACME challenge — a test VM on an internal VLAN cannot satisfy it. Before the cutover, the existing certificate was renewed to provide 90 days of validity. Certbot renewal verification was planned as a deliberate post-migration step once the legacy server was live on the platform's ingress path.

---

## Placement Decision — Why Not DMZ, Why Not Application VLAN

Two obvious placement options were evaluated and rejected.

**DMZ (VLAN 30) — rejected.** The DMZ hosts the Nginx gateway tier. A compromised legacy server in the DMZ would be Layer 2 adjacent to the gateways — the same broadcast domain. An attacker with access to the legacy server could perform ARP spoofing or exploit management ports that the gateways expose locally but not from the WAN. Placing a legacy monolith next to the gateways would turn a legacy breach into a potential system-wide compromise.

**Application VLAN (VLAN 20) — rejected.** The Application VLAN hosts the Kubernetes worker nodes. Placing the legacy server there would make it network-adjacent to the kubelet API and the VXLAN overlay. A compromised legacy server inside the Application VLAN could scan for unpatched cluster services that are not exposed to the WAN but are reachable on the local subnet.

Both placements failed for the same underlying reason: they put an untrusted, pet-managed device adjacent to the critical infrastructure it would compromise if breached.

---

## VLAN 50 — Legacy Quarantine Network

A dedicated quarantine VLAN was created specifically for legacy hardware that cannot be fully managed through the platform's IaC pipeline. The legacy server would be assigned a static DHCP reservation on this network.

**Firewall policy (three rules, in order):**

1. Traffic from the Nginx gateways (VLAN 30) to the legacy server on port 80 and 443 — allowed. This is the only permitted ingress path.
2. Traffic from VLAN 50 to the public internet — allowed. The legacy server requires outbound access for package updates and Let's Encrypt certificate renewal.
3. Traffic from VLAN 50 to any internal RFC1918 address — blocked. If the legacy server is compromised, the attacker has internet access but no route to VLAN 10, 20, 30, or 40.

The quarantine VLAN is not a workaround. It is the correct network-layer implementation of the principle of least privilege applied to a device that cannot be trusted to the same standard as the platform infrastructure.

---

## Hybrid Ingress — SNI-Based Traffic Routing

The legacy server manages its own TLS certificates via Certbot and requires raw encrypted TCP to reach it — it cannot receive pre-terminated traffic. The V1 cluster, on the other hand, requires full Layer 7 termination at the gateway for WAF inspection, header enforcement, and proper client IP preservation.

A single Nginx gateway needed to serve both paths simultaneously.

The solution is a dual-mode Nginx configuration using the stream module. An outer Layer 4 block reads the SNI header from incoming connections without terminating TLS and routes based on the domain name:

- **the legacy domain** — routed as raw TCP passthrough to the legacy server in the quarantine VLAN. Nginx acts as a packet forwarder. The legacy server handles decryption, certificate management, and all security decisions for its own traffic.
- **All other domains** — looped back to an internal listener on the same Nginx instance. The inner Layer 7 block terminates TLS, enforces headers, and proxies to the Kubernetes ingress VIP.

The stream block sends a PROXY protocol header on both paths. For the legacy server path, Apache uses it to recover the real client IP on port 443 — this is why `RemoteIPProxyProtocol On` was configured in Apache. For the loopback path, the Nginx HTTP block uses it to recover and forward the real client IP to the Kubernetes ingress, so the cluster does not see all traffic as originating from localhost.

**Accepted tradeoff:** Traffic to the legacy server is opaque to the gateway WAF. Nginx cannot inspect, log, or block malicious HTTP destined for the legacy system — the legacy server's own security is the only layer available for that traffic. This was explicitly accepted in the architecture decision as the cost of preserving the legacy server's certificate autonomy.

---

## Engineering Challenges

### Pre-Migration — Caught on the Test VM

#### The Invisible Packet — NAT Ingress Failure

**Symptom:** External traffic on port 80 and 443 arrived at the WAN interface but never reached the Nginx gateway. A NAT port forward rule existed. `tcpdump` on the gateway interface showed zero incoming packets.

**Root cause:** The NAT rule destination was configured using the generic "WAN Address" interface alias. The environment runs in a double-NAT topology — an ISP router upstream of pfSense. In this configuration, the packet arriving at pfSense carries the ISP-assigned address as its destination. The generic interface alias failed to match that specific address, so the NAT engine never translated the packet. The firewall then saw traffic destined for an external IP arriving on the LAN side, matched the default deny rule, and dropped it.

**Fix:** Changed the NAT rule destination from the interface alias to an explicit host definition matching the actual address assigned by the ISP router. The NAT engine now matches precisely on what arrives.

**Validation:** `tcpdump` on the gateway interface immediately confirmed resolution — SYN packets from the external client, SYN from the gateway to the backend, ACK and 200 response returned. `tcpdump` is the authoritative check: if the packet is not in the capture, the firewall dropped it before it reached the interface. Firewall state tables confirmed a matching translation entry existed.

**Standard established:** In double-NAT environments, explicit IP definitions in NAT rules are required. Interface aliases are unreliable when the upstream router may not strip outer headers before forwarding. Pure NAT with automatic outbound NAT must be enabled for internal hairpin testing of external VIPs to work correctly.

---

### Post-Migration — Deliberate Validation

Certbot's ACME challenge requires a publicly reachable domain to complete. A test VM on an internal VLAN with no external DNS record cannot validate — Certbot renewal testing had to happen after the legacy server was live in VLAN 50 on the platform's ingress path. Before the cutover, the existing certificate was renewed to give 90 days of validity. Any fix discovered during the post-migration renewal test could be diagnosed and applied without cert expiry pressure.

#### The PROXY Protocol Mismatch — Apache vs. Nginx

**Symptom:** HTTP traffic stopped working after migration. Certbot failed to authenticate the domain with an "Invalid Response" error and Nginx served its maintenance page instead of forwarding the ACME challenge. Apache logs showed it was expecting a binary PROXY header but received a standard HTTP request. The HTTP path had not been tested pre-migration — the default habit is to curl HTTPS directly, reflecting a stance that HTTP should not carry application traffic and exists only as a redirect path. The Certbot ACME challenge was the first legitimate use of the HTTP path post-migration, which is what exposed the issue.

**Root cause:** The hybrid ingress configuration has two distinct behaviors by port:

- Port 443 — Nginx Layer 4 stream mode sends a binary PROXY protocol header to Apache so it can recover the real client IP.
- Port 80 — Nginx Layer 7 HTTP proxy mode sends standard `X-Forwarded-For` headers.

Apache had `RemoteIPProxyProtocol On` set globally. This forced Apache to expect the binary PROXY header on every connection, including port 80. When the Certbot ACME challenge arrived via the Layer 7 path on port 80, Apache received a standard HTTP request instead of the expected binary prefix, rejected it as malformed, and Nginx marked the upstream as down and served the maintenance page.

**Fix:** Moved `RemoteIPProxyProtocol On` from the global Apache configuration into the specific `VirtualHost` block for port 443 only. Port 80 now accepts standard HTTP without expecting a binary PROXY header.

**Validation:** After the fix, the ACME challenge reached Apache on port 80 successfully and Certbot completed domain validation.

---

## Outcomes

The live legacy server was moved into VLAN 50 after the NAT ingress issue was resolved against the test VM. The PROXY protocol scoping fix was applied post-migration following the deliberate cert renewal test. The fix required an Apache restart, but with 90 days of cert validity remaining it carried no urgency — the change could be bundled into any routine maintenance window. VLAN 50 isolation contained the legacy system without placing it adjacent to either the gateway tier or the Kubernetes nodes. The Nginx SNI routing correctly split traffic between the legacy and modern paths with no external visibility into the split — clients saw a single ingress point.

The incident work validated two operational standards: `tcpdump` at the interface level is the only reliable method to confirm packet arrival in a multi-NAT environment, and the dual-mode Nginx configuration (stream on port 443, HTTP proxy on port 80) requires careful scoping of any protocol-specific Apache directives to avoid cross-port conflicts.

---

## Related Documentation

- [V1 Network Architecture](network-architecture.md) — VLAN topology and pfSense routing
- [V1 Storage Architecture](storage-architecture.md) — the independent storage server that held the hub-side backup copies
