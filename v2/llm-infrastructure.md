# V2 LLM Infrastructure

[Back to V2 README](README.md)

## The Problem

The platform hosts a tenant EASM application that requires LLM reasoning to function. After scanners complete against a target's attack surface, the findings — exposed services, software versions, CVE matches, configuration weaknesses — are passed to a reasoning model that classifies severity, identifies compound risk relationships, and generates a structured security report. That reasoning step is not optional and cannot be replaced by rules-based logic: the classification task requires contextual judgment across heterogeneous finding types that do not map cleanly to a static rule table.

The data involved is sensitive by nature. EASM findings describe real infrastructure — the actual software versions and services exposed by a customer's attack surface. That data cannot leave the platform. Sending it to an external AI API means transmitting it to a third party's infrastructure, subject to that party's data retention policies, model training pipelines, and security posture. For a security product, that exposure is not an acceptable tradeoff regardless of the API provider's privacy claims.

The requirement was therefore specific: local LLM inference, on-premises, on platform hardware, with no data leaving the sovereign boundary at any point during generation.

The solution was dedicated LLM VMs with GPU passthrough — virtual machines running directly on the platform's Proxmox nodes with exclusive access to professional-class GPUs capable of running a 32B reasoning model at production throughput. Two costs come with that decision. First, inference is slower than a cloud API call — local hardware does not match the token throughput of a frontier model API under ideal conditions. Second, the effective context window is constrained: the model's stated ceiling is 32,768 tokens, but ECC overhead reduces the nominal 32GB VRAM to approximately 30GB effective, and after the model weights are loaded, the remaining VRAM headroom for the KV cache limits the real usable context to approximately 22,500 tokens. Beyond that point, KV cache spills into system RAM and inference time degrades significantly. Both costs are accepted. Running on open-weights models locally also makes the full reasoning trace available for capture and audit — a capability external APIs do not expose.

---

## Hardware — Quadro P5000

Each Proxmox HP Z4 G4 node hosts a single LLM VM. Full physical node specifications are in [Resource Capacity Planning](resource-capacity-planning.md). The GPU configuration for production LLM inference:

| Component | Spec |
|---|---|
| GPU | 2× Quadro P5000 — 16GB GDDR5X VRAM each |
| Combined VRAM per node | 32GB |

**Why Quadro over consumer GeForce:** The Quadro P5000 is a professional inference-class GPU. The relevant distinction is ECC VRAM. Consumer GeForce cards do not support ECC on video memory. Professional Quadro cards do. For AI inference on a security platform, ECC VRAM is not optional — a flipped bit in a model weight produces subtly wrong output that passes all surface-level validation checks. On a consumer card, that corruption is silent. On a P5000, it is detected and corrected.

**Why two GPUs per node:** A 32B parameter model at practical inference quantization requires approximately 19–20GB of VRAM. A single P5000 at 16GB cannot load it fully. Two P5000s provide 32GB nominal — approximately 30GB effective with ECC enabled — sufficient to load the model with remaining headroom for the KV cache. The dual-GPU configuration was validated against the target model class before the hardware decision was finalized — single-GPU alternatives were eliminated during benchmarking as insufficient for the model quality tier required for the security reasoning workload.

**ECC at both layers:** The platform uses ECC RDIMM throughout for system RAM. The P5000 adds ECC at the VRAM layer. Both layers carry model data during inference — weights in VRAM, KV cache and context in system RAM on layers that exceed VRAM capacity. ECC at both layers means the full inference memory path is protected. This is not redundant — the two ECC domains protect different data at different points in the inference pass.

---

## GPU Passthrough — IOMMU and VFIO

Both P5000 GPUs are passed through to the LLM VM directly via VFIO-PCI. The hypervisor (Proxmox) has no visibility into the GPU after passthrough — the VM owns the device exclusively for the duration of its operation.

**IOMMU configuration:** Intel VT-d IOMMU is enabled at boot with passthrough mode (`iommu=pt`). Passthrough mode improves DMA performance by allowing direct device-to-memory transfers without IOMMU translation overhead on every operation — critical for GPU workloads where DMA bandwidth between GPU VRAM and system RAM is a performance bottleneck.

**Why full passthrough instead of virtual GPU (vGPU):** vGPU splits a physical GPU into multiple virtual devices through a software layer. That layer adds latency and reduces memory bandwidth. For inference, both are directly harmful — the model cannot be loaded faster than memory bandwidth allows, and inference latency is a product constraint. Full passthrough eliminates the virtual layer entirely. The VM gets the physical device at native performance.

**IOMMU group isolation:** The two P5000s must occupy the same IOMMU group as each other and no other devices. A mixed IOMMU group — where the GPU shares a group with a NIC or storage controller — requires passing through all devices in the group together, which would pull critical platform devices into the VM. The Z4 G4's PCIe topology isolates the P5000 slots into their own IOMMU group, satisfying this constraint without PCIe ACS patch workarounds.

---

## LLM VM Configuration

With the GPUs passed through, the remaining VM configuration is sized around a single requirement: loading and running the model. The VM RAM allocation is sized to load the model. The design intent is that the model fits entirely in VRAM — any spillover from VRAM into system RAM during inference causes a substantial increase in inference time, because RAM bandwidth is orders of magnitude lower than VRAM bandwidth for the operations involved. The 32GB combined VRAM capacity was sized specifically to avoid that condition. 4 vCPUs are allocated to the VM — CPU usage is elevated during model loading and drops to near-idle once the model is resident in VRAM. Inference is GPU-bound.

**Ollama:** Handles model serving, VRAM allocation across the two GPUs, and the API endpoint used by the EASM pipeline and development tooling. The model directory at `/opt/models` is on a dedicated virtual disk to separate model storage from OS storage — model files are large and grow as additional models are pulled; keeping them on a separate disk simplifies capacity management and avoids filling the OS partition.

---

## Node Topology

The LLM cluster spans three nodes with different GPU configurations matched to their roles.

| Node | GPU Configuration | Role |
|---|---|---|
| llm-vm-01 | 2× P5000 (32GB VRAM) | Primary inference — production EASM pipeline |
| llm-vm-02 | 2× P5000 (32GB VRAM) | Primary inference — production EASM pipeline |
| llm-vm-03 | GTX 1060 (6GB VRAM, no ECC) | Development and staging — smaller model class |

llm-vm-01 and llm-vm-02 run identical configurations. The EASM pipeline load-balances across both nodes in active/active configuration. Two concurrent inference sessions — one per node — provide the throughput baseline without requiring a third production-grade node.

llm-vm-03 uses a GTX 1060 and is purpose-matched to development workloads and smaller model classes that fit within 6GB VRAM. It is not in the production inference path.

---

## Related Documentation

- [Resource Capacity Planning](resource-capacity-planning.md) — how LLM VM RAM allocation fits within the overall platform capacity model
- [Network Architecture](network-architecture.md) — VLAN placement and OOB monitoring for the LLM VMs
- [V2 README](README.md) — full V2 platform overview
