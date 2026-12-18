# 02: System Design and Distributed Systems (Lambda, Inc.)

Legend: ✅ reported by a candidate · ⚠️ editorial/prep-site prompt, not confirmed as asked at Lambda · 🔍 my own model answer.

**Summary of the public data.** Candidates confirm that a **system design round exists**: Blind 2024 and 2026, 1Point3Acres 2025. Almost nobody published the exact prompt. The two reported design topics (SD1, SD2) come from a **recruiter-screen** report (Sep 2025) that PracHub expanded into full prompts. **No candidate-reported prompt** was found for GPU cluster scheduling, API evolution, or idempotency specifically. Those appear only in editorial content (SD5–SD7).

| # | Prompt | Status | Role / round | Year | Sources (frequency) |
|---|---|---|---|---|---|
| SD0 | System design round, prompt undisclosed | ✅ | Senior SWE onsite; unknown role with a staff engineer; SDE onsite | 2024–2026 | Blind ×2, 1Point3Acres (3 reports) |
| SD1 | Cloud AI inference platform (multi-tenant, real-time + batch) | ✅ topic / ⚠️ PracHub's expansion | SWE, HR screen | 2025 | PracHub; 1Point3Acres summary "cloud, AI inference" (1–2) |
| SD2 | Infra as code for bare metal + K8s, reconciliation, workload management, firmware/fleet, routing | ✅ topics / ⚠️ PracHub's expansion | SWE, HR screen | 2025 | PracHub (1) |
| SD3 | Consistency-model trade-offs in distributed storage; self-healing systems | ⚠️ (source unclear) | SRE | 2026 | Dataford (paywalled) |
| SD4 | Persistent storage for AI training that minimizes I/O wait | ⚠️ (source unclear) | — | 2026 | Dataset quoted in search snippet (Dataford/aggregator) |
| SD5 | Multi-tenant GPU cluster scheduler (InfiniBand topology aware) | ⚠️ editorial | — | 2026 | techinterview.org |
| SD6 | Object store for ML datasets; K8s-on-GPU control plane (MIG/NCCL) | ⚠️ editorial | — | 2026 | techinterview.org |
| SD7 | API rate limiting; HA object storage; data tiering; multi-tenant partitioning | ⚠️ editorial | — | 2026 | PracHub guide |

---

## SD0. The system design round (✅ reported, prompts undisclosed)

- **Senior SWE (Blind, Nov, likely 2026):** "standard" rounds: system design, past experience, behavioral. The candidate prepared with **Hello Interview, DDIA (Designing Data-Intensive Applications), blogs, and AI agents for mock interviews**. [Blind](https://www.teamblind.com/post/lambda-senior-software-position-k3fxmqu5)
- **Unknown role (Blind, Oct 2024):** system design with a **staff engineer** went badly, mainly because the candidate struggled to follow the interviewer. Another commenter (Jul 2024) described "Lots of rounds of unstructured conversations and no transparency". [Blind](https://www.teamblind.com/post/lambda-labs-avoid-awcpuoql)
- **SDE onsite (1Point3Acres, Sep 2025):** site summary lists coding, Linux, **system design**, and team collaboration rounds. [1147336](https://www.1point3acres.com/interview/thread/1147336)

**Takeaway (🔍):** Expect an open-ended conversation, possibly unstructured. Drive it yourself: requirements → API → data model → architecture → bottlenecks → failure modes → operations. Given the domain, ground examples in GPU capacity, multi-tenancy, and operations.

---

## SD1. Design a cloud AI inference platform

| Field | Value |
|---|---|
| Status | ✅ **Theme** reported: the candidate said the screen was "roughly all AI inference + cloud stuff", and 1Point3Acres summarizes a Cluster Orchestration HR screen as covering "cloud, AI inference". ⚠️ The detailed requirement list is **PracHub's expansion**. |
| Role / round / year | Software Engineer · HR screen · Sep 2025 (PracHub posted Sep 6 2025) |
| Sources | [PracHub question](https://prachub.com/interview-questions/design-a-cloud-ai-inference-platform) · [PracHub experience](https://prachub.com/interview-experiences/lambda-software-engineer-interview-experience-recruiter-screen-grills-you-on-k8s-bare-metal-and-fleet-management) · [1Point3Acres 1141271](https://www.1point3acres.com/interview/thread/1141271) |

**Prompt (PracHub, paraphrased):** Design a multi-tenant cloud platform that serves ML models for **real-time and batch** workloads. Cover: model packaging and versioning; CPU vs GPU choice (quantization, compilation, GPU sharing); autoscaling including scale-to-zero; request routing by model, version, and tenant (consistent hashing, priorities, rate limits, token streaming); tenant isolation (compute, storage, network, quotas, GPU partitioning); SLOs for small classifiers, embeddings, and LLM generation, plus batch SLAs; cost controls; observability; canary and shadow rollouts with rollback criteria; failure handling; Kubernetes integration (GPU/MIG scheduling, operators/CRDs, HPA/KEDA); model registry and CI/CD.

### Key components (🔍)
| Layer | Components | Notes |
|---|---|---|
| Edge | API gateway: authN/Z, tenant identification, **per-tenant quotas and rate limits**, request size limits | OpenAI-compatible API is a common choice for LLMs |
| Routing | Model router keyed by `(model, version, tenant)`. **Prefix/KV-cache-aware** or consistent-hash routing for LLMs. Priority queues: interactive above batch. | Sticky routing raises KV-cache hit rate |
| Serving | Runtime per model class: an LLM engine with **continuous batching and paged KV cache** (e.g., vLLM, TensorRT-LLM), Triton-style server for small models | Small models can share a GPU via **MIG** (hard isolation) or MPS/time-slicing (soft) |
| Control plane | Model registry (artifact, signature, lineage) → deployment controller (K8s operator/CRD `InferenceService`) → placement onto GPU node pools | Reconciliation loop moves actual replicas toward desired replicas |
| Autoscaling | Scale on **queue depth, in-flight tokens, TTFT/TPOT SLO burn**, not CPU. KEDA/HPA with custom metrics. Cluster autoscaler or capacity broker underneath. | **Cold start** comes from loading weights: cache them on local NVMe, keep warm pools, use snapshotting. Scale-to-zero only for low-traffic tenants who accept the cold start. |
| Batch path | Durable job queue → workers on **preemptible/spare capacity** → results in object storage, with checkpoint/resume | Fills idle GPU time between interactive peaks |
| Data | Object store for weights; per-node NVMe cache; metadata DB for deployments, quotas, usage | |
| Observability | TTFT, TPOT (time per output token), tokens/s, queue wait, GPU utilization and HBM usage, Xid/ECC errors, per-tenant usage for billing | |
| Rollouts | Canary by traffic percentage with SLO and quality gates; shadow traffic for new model versions; automatic rollback | |

### Bottlenecks and trade-offs to discuss (🔍)
- **GPU memory and KV cache vs batch size.** Bigger batches raise throughput but hurt tail latency. Set separate SLO tiers.
- **Dedicated vs shared GPUs per tenant.** Isolation and predictability against utilization and cost. MIG gives hard partitions but fixed slice sizes; time-slicing gives no memory isolation.
- **Scale-to-zero vs cold start.** Large models take tens of seconds or more to load.
- **Multi-region.** Capacity is scarce and uneven. Route by capacity, not just latency. Failover needs warm capacity, which costs money.
- **Streaming failure semantics.** A token stream can't be retried transparently mid-way. Make non-streaming requests idempotent (request IDs) and use circuit breakers.
- **Hardware failure is routine.** Run GPU health checks (DCGM, Xid errors), cordon and drain bad nodes automatically, and reschedule replicas.

---

## SD2. Infra, Kubernetes, routing, and fleet (recruiter-screen topics)

| Field | Value |
|---|---|
| Status | ✅ The **topics** are candidate-reported (HR screen): IaC experience, **firmware and fleet management**, homelab, **bare metal**, **K8s reconciliation loop and workload management strategy**, **how routing tables work**. ⚠️ PracHub turned these into a five-part design prompt. |
| Role / round / year | Software Engineer · HR screen · Sep 2025 |
| Sources | [PracHub experience](https://prachub.com/interview-experiences/lambda-software-engineer-interview-experience-recruiter-screen-grills-you-on-k8s-bare-metal-and-fleet-management) · [PracHub question](https://prachub.com/interview-questions/design-and-explain-infra-k8s-routing-and-fleet) |

**PracHub's expanded prompt (paraphrased):**
1. Your IaC experience. A reference design for provisioning and updating **bare-metal servers and K8s clusters via CI/CD**: secrets, idempotency, drift detection.
2. Explain the **K8s reconciliation loop**, then outline workload management: affinity, taints and tolerations, topology spread, requests and limits, LimitRange, ResourceQuota, fair share, HPA/VPA, cluster autoscaler, multi-tenancy guardrails.
3. Design **firmware/fleet management**: signed OTA updates, A/B partitions, staged rollouts and canaries, automatic rollback and break-glass, device identity, health telemetry. PracHub framed this around edge devices; at Lambda the likely context is datacenter GPU servers (🔍 inference).
4. Explain **routing tables**, longest-prefix match, static vs dynamic routing, and how to troubleshoot blackholes and asymmetric routing.
5. Describe a **homelab** and what it demonstrates.

### Model answer outline (🔍)
**(1) Bare-metal and cluster provisioning pipeline**
- **Inventory and source of truth.** Every server has a record (serial, BMC address, rack/row, NIC MACs, GPU SKU, firmware versions) in a CMDB such as NetBox.
- **Provisioning.** BMC via Redfish/IPMI → PXE/iPXE boot → image-based OS install (golden image) → config management (Ansible, or cloud-init on bare metal) → join the cluster. Tools: Ironic/Metal3, MAAS, Tinkerbell. Terraform handles the cloud side.
- **CI/CD.** Changes go through PR, then `plan`, review, gated `apply`. Rollout is **idempotent**, so re-running converges. Detect **drift** with scheduled plans or config-management checks and alert on differences.
- **Secrets.** Vault or a cloud secret manager feeding the External Secrets Operator. Never put secrets in the repo. Use short-lived credentials and workload identity, not static keys.
- **Clusters.** Cluster API or kubeadm, kept declarative. Upgrades run as rolling node replacement.

**(2) Reconciliation loop.** Controllers **watch** the API server through informers and a local cache. Changed objects go into a work queue. `Reconcile()` compares desired state (`spec`) with observed state (`status` and the real world) and takes **idempotent** steps to converge, then requeues with backoff on error. It is **level-triggered, not edge-triggered**: the loop doesn't depend on seeing every event, so periodic resyncs repair missed ones. Owner references and finalizers handle cleanup.
**Workload management for GPUs:**
- Taint GPU nodes so only GPU workloads land there.
- `nvidia.com/gpu` extended resources via the device plugin or GPU Operator. MIG profiles for small jobs.
- PriorityClasses with preemption.
- **Gang scheduling** for distributed training (Kueue, Volcano), so you don't get partial placements.
- Topology-aware placement (same rack or InfiniBand rail).
- ResourceQuota per tenant namespace, and PodDisruptionBudgets.

**(3) Firmware and fleet management on GPU servers**
- Track the full firmware stack: BIOS/UEFI, BMC, GPU VBIOS, NVSwitch, NIC/HCA, drives.
- Rollout waves: **canary node → canary rack → percentage of the fleet**. Gate each wave on health checks (DCGM diagnostics, NCCL all-reduce bandwidth test, burn-in).
- **Cordon and drain** before flashing, and coordinate with customer reservations and maintenance windows.
- Rollback: some firmware can't be downgraded, so keep A/B images where they exist and a tested downgrade path. Halt automatically on error-budget burn.
- Verify image signatures and keep audit logs.

**(4) Routing tables.** See `03_systems_and_infra.md` §3.

**(5) Homelab.** Pick something that shows automation (IaC/GitOps), Kubernetes, networking (VLANs, BGP/MetalLB), observability (Prometheus/Grafana), and security (PKI, least privilege). Explain what broke and what you learned from it.

---

## SD3. Consistency models in distributed storage; self-healing systems (⚠️ Dataford, SRE)

| Field | Value |
|---|---|
| Prompt | "Explain the trade-offs between different consistency models in a distributed storage system." The guide also stresses showing you can build **self-healing systems** rather than relying on manual intervention. |
| Role / year | Site Reliability Engineer · 2026 guide |
| Sourcing | Dataford is paywalled and returned HTTP 429. It does not say whether this is candidate-reported. [Dataford SRE guide](https://dataford.io/interview-guides/lambda/site-reliability-engineer) |

**Model answer (🔍)**
- **Linearizable / strong consistency.** Every read sees the latest committed write. Requires consensus or primary-copy replication with synchronous acks. Higher latency, and the minority side of a partition becomes unavailable (CAP: CP).
- **Sequential, causal, read-your-writes, monotonic reads.** Progressively weaker guarantees that are cheaper and more available.
- **Eventual consistency.** Replicas converge eventually. Highest availability and lowest latency, but stale reads and conflicts need resolution (LWW, vector clocks, CRDTs).
- **Quorums:** with N replicas, R + W > N gives overlapping read and write sets. Tuning R and W trades read latency against write latency.
- **PACELC:** even without a partition, you trade latency for consistency.
- **Real systems:** Ceph RADOS uses primary-copy replication and acks writes only after the acting set persists them (strong). Lustre provides POSIX semantics through a distributed lock manager. S3 has offered strong read-after-write consistency since Dec 2020.
- **Domain angle:** checkpoints need strong durability and atomic visibility (write, fsync, rename or manifest commit). Dataset reads tolerate weaker consistency and benefit from caching.
- **Self-healing:**
  - Health checks feed automated remediation: restart, reschedule, cordon, re-image.
  - Replication repair and scrubbing.
  - Circuit breakers and backpressure.
  - Reconciliation controllers.
  - Runbooks automated into operators, with a human override.
  - Error budgets gating risky changes.

---

## SD4. Persistent storage for AI training that minimizes I/O wait (⚠️ source unclear)

A search snippet quoted a prep dataset (Dataford or an aggregator) with a sample prompt about **persistent storage for AI training workloads that minimizes I/O wait times**. It is not confirmed as candidate-reported.

**Model answer (🔍)**
- **Tiers:**
  - Durable object store (datasets, checkpoints)
  - High-throughput shared parallel filesystem (Lustre, WEKA, VAST, Ceph)
  - **Local NVMe cache** on every GPU node
  - Host RAM and page cache
- **Data path:** packed, sharded formats (WebDataset, TFRecord, Parquet) to avoid the small-file and metadata bottleneck. Large sequential reads. Prefetch and parallel data-loader workers. Shuffle at shard level and in a buffer. Optional GPUDirect Storage to cut CPU copies.
- **Checkpointing:** bursty, large writes. Use async or sharded checkpoints (each rank writes its own shard), write to local NVMe first and drain to durable storage, and commit atomically with a manifest.
- **Bottlenecks:** metadata servers (millions of small files), network bisection bandwidth, noisy neighbors on shared storage. Mitigate with per-tenant QoS and caching.
- **Metrics:** GPU utilization vs data-loader wait time, read throughput per GPU, checkpoint stall time.

---

## SD5–SD7. Editorial prompts from prep sites (⚠️ not reported)

These come from [techinterview.org](https://www.techinterview.org/companies/lambda-labs-interview-guide/) (SD5, SD6) and the [PracHub guide](https://prachub.com/interview-guide/lambda-software-engineer-interview-questions-guide-2026) (SD7). Neither cites candidates. They fit Lambda's product domain, so they are useful practice.

### SD5. Multi-tenant GPU cluster scheduler with InfiniBand topology awareness
Key points (🔍):
- **Gang scheduling:** all-or-nothing placement for distributed jobs.
- **Topology-aware placement:** keep a job within an NVLink domain or node first, then the same leaf switch / IB rail, then the same spine group, to minimize hops for all-reduce.
- **Fragmentation:** best-fit and bin packing, defragmentation via migration or preemption, reserved "whole-node" pools.
- **Fairness across tenants:** quotas, dominant-resource fairness, borrowing and lending idle quota, priority and preemption with checkpoint-aware eviction.
- **Reservations and capacity:** committed contracts vs on-demand.
- **Failure handling:** a bad GPU, cable, or downed rail triggers cordon and reschedule. Requeue jobs from their last checkpoint.
- **Existing systems to compare:** Slurm (topology plugin), Kubernetes with Kueue/Volcano.

### SD6a. High-throughput object store for ML datasets
- Sustained read bandwidth, cache tiers, checkpoint consistency, metadata service scaling. Draw on SD4 and SD3.

### SD6b. Kubernetes-on-GPU control plane with NCCL/MIG support
- Device plugin model and GPU Operator. Advertising MIG profiles. Node health (DCGM, Xid). Draining and evicting long training jobs safely: checkpoint signal, then grace period, then evict. Resuming from checkpoint.

### SD7. Generic cloud prompts (PracHub practice)
- "How do you approach rate limiting and traffic management for public-facing cloud APIs?" (see `01` P1)
- "How would you design a distributed object storage architecture that guarantees high availability and low latency?"
- "What strategies do you use for intelligent data tiering across hot, warm, and cold storage tiers?"
- "Walk through how you would handle data consistency and partitioning in a multi-tenant cloud environment."

---

## Topics you listed where public data is missing

| Topic | Finding |
|---|---|
| **GPU cluster scheduling** | Editorial only (SD5). No candidate-reported prompt. Domain relevance is high, so prepare anyway. |
| **Idempotency** | Only in the PracHub practice prompt (`01` P4) and the PracHub SD2 expansion ("idempotency" in IaC). |
| **API evolution / versioning** | **No Lambda-specific data found** on any platform. |
| **High availability** | Editorial only (SD3, SD7). |
| **Multi-tenant architecture** | Reported as a theme (SD1, an AI inference platform with tenant isolation). Details are PracHub's expansion. |

### Adjacent practice from other companies (⚠️ NOT Lambda; listed so you don't mistake them for Lambda questions)
- [Design a hybrid-cloud GPU allocation service](https://prachub.com/interview-questions/design-a-hybrid-cloud-gpu-allocation-service), attributed to **Mithril**, onsite, 2026. Mithril is another GPU cloud, and the Sep 2025 Lambda candidate compared the two companies.
- [Design a GPU-aware pod scheduler](https://prachub.com/interview-questions/design-a-gpu-aware-pod-scheduler), **Together AI**.
- [Design a fair GPU training job platform](https://prachub.com/interview-questions/design-a-fair-gpu-training-job-platform), **Fluidstack**.
- [Control plane for a compute cluster (host monitoring + job dispatch)](https://prachub.com/interview-questions/design-the-control-plane-for-a-compute-cluster-host-monitoring-plus-job-dispatch), **NVIDIA**.
