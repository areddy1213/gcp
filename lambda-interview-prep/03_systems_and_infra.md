# 03: Linux, Networking, and Infrastructure (Lambda, Inc.)

Legend: ✅ reported by a candidate · ⚠️ editorial/prep-site topic, not confirmed as asked · 🔍 my own model answer or inference.

**Summary of the public data.** Hands-on **Linux** is the most consistently reported technical theme at Lambda (Glassdoor 2025, 1Point3Acres 2025). Few **specific questions** are public, though. The candidate-reported ones are RDMA, the K8s reconciliation loop, routing tables, bare metal, IaC, fleet/firmware management, and homelabs, plus a security-engineer round on tools and troubleshooting. Everything else in this file is labelled preparation material.

| # | Question / format | Status | Role | Year | Sources (frequency) |
|---|---|---|---|---|---|
| L0 | **Live Linux round**: SSH into a cloud VM (EC2), interviewer asks ad-hoc questions | ✅ | SWE (backend) | 2025 | Glassdoor (1–2 reviews); 1Point3Acres onsite lists a "Linux" round (2 platforms) |
| L1 | "What is the benefit of RDMA?" | ✅ | HPC Support Engineer | 2025 | Glassdoor (1) |
| L2 | What is a Kubernetes reconciliation loop? Workload management strategy? | ✅ | SWE (recruiter screen) | 2025 | PracHub (1) |
| L3 | How do routing tables work? | ✅ | SWE (recruiter screen) | 2025 | PracHub (1) |
| L4 | Experience with bare metal / IaC / firmware and fleet management / homelab | ✅ | SWE (recruiter screen) | 2025 | PracHub (1); 1Point3Acres "Cluster Orchestration" HR screen probably the same |
| L5 | Security Engineer technical: cybersecurity concepts, security tools, troubleshooting, hands-on experience | ✅ (no specific questions) | Security Engineer | ~2025–26 | Glassdoor (1) |
| L6 | Linux kernel process scheduling and memory management under high utilization; filesystems and storage I/O (block devices, mount points, IOPS, inodes) | ⚠️ | SWE / SRE guides | 2026 | Dataford (paywalled, sourcing unclear) |
| L7 | How file descriptors and inode limits affect a high-throughput app | ⚠️ | SWE practice | 2026 | PracHub guide |
| L8 | InfiniBand / NVLink / NCCL / GPU topology, MIG vs MPS, Slurm, bad cable or downed rail | ⚠️ | — | 2026 | techinterview.org, Dataford SRE guide (RDMA, InfiniBand, Ceph, Lustre) |

---

## L0. The live Linux round ✅ (format reported, questions not)

- **Report (Glassdoor, SWE backend, Apr 2025):** "Linux technical interview -- this one was weird." The candidate **SSHed into an EC2 instance** and the interviewer asked questions as they came to mind. Described as "thorough and difficult" and "a fair, but thorough test in Linux and object oriented programming".
- **Report (1Point3Acres, SDE onsite, Sep 2025):** the site summary lists a **Linux** round alongside coding, system design, and team collaboration.
- **Job postings** ask for "strong hands-on Linux experience in both bare metal and cloud environments" and an understanding of infrastructure "from kernel to application layer" (Security Engineer posting).

### How to prepare (🔍). These are likely areas, not reported questions.

**A "first 60 seconds" triage routine** (based on Brendan Gregg's well-known checklist). Be able to run it and **explain each column**:
```bash
uptime                 # load averages (1/5/15 min)
dmesg -T | tail        # OOM kills, hardware/driver errors (on GPU hosts: NVIDIA Xid messages)
vmstat 1               # r (run queue), b (blocked), si/so (swap), us/sy/id/wa/st
mpstat -P ALL 1        # per-CPU imbalance, one hot core
pidstat 1              # per-process CPU
iostat -xz 1           # r/s, w/s, await, aqu-sz, %util per device
free -m                # "available" vs used; page cache is reclaimable
sar -n DEV 1           # NIC throughput
sar -n TCP,ETCP 1      # connection rate, retransmits
top / htop             # overall picture
```

**Questions you should be able to answer on a live box (🔍 model answers)**

| Topic | Concise model answer |
|---|---|
| **What does load average mean?** | The exponentially damped average number of tasks that are **runnable (R) or in uninterruptible sleep (D)** over 1, 5, and 15 minutes. On Linux it includes D-state tasks, so heavy disk or NFS waits raise load even with idle CPUs. Compare it to the CPU count (`nproc`). |
| **Process states** | R running/runnable, S interruptible sleep, D uninterruptible (usually I/O; can't be killed), T stopped, Z zombie (exited, parent hasn't `wait()`ed; fix the parent, not the zombie). |
| **Box is slow. Where do you start?** | Use the **USE method**: for every resource (CPU, memory, disk, network), check Utilization, Saturation, and Errors. Then narrow to a process (`pidstat`, `top`), then to syscalls (`strace -c -p`), then to profiles (`perf top`/`perf record`). |
| **"Memory is full"** | `free -m`: "buff/cache" is reclaimable, so look at **available**. Real pressure shows as swapping (`vmstat` si/so), PSI (`/proc/pressure/memory`), OOM kills in `dmesg`. Per-process view: RSS vs PSS (`smem`), `/proc/<pid>/status`. |
| **OOM killer** | Triggers when the kernel can't reclaim enough memory, globally or inside a cgroup at its `memory.max`. Kills the task with the highest `oom_score`, which depends on memory footprint and is adjusted by `oom_score_adj`. Find it with `dmesg | grep -i -E 'oom|killed process'` and `journalctl -k`. |
| **Disk full but `du` disagrees** | Something holds a **deleted file open**. Find it with `lsof +L1` (or `ls -l /proc/*/fd | grep deleted`), then restart or truncate via `/proc/<pid>/fd/N`. Other causes: files hidden under a mount point, reserved blocks (ext4 reserves 5% by default). |
| **"No space left on device" with free space** | **Inode exhaustion**: `df -i`. Usually millions of tiny files (caches, sessions). ext4 fixes the inode count at `mkfs` time; XFS allocates inodes dynamically. |
| **Which process listens on port X?** | `ss -tlnp` (TCP listeners with PIDs), `ss -s` for a summary, `lsof -i :X`. |
| **DNS or connectivity broken** | `ip addr`, `ip route`, `ip route get <dst>`, `ping` the gateway, `dig <name>` (+trace), `/etc/resolv.conf`, `curl -v`, `traceroute`/`mtr`, `nc -vz host port`, firewall (`nft list ruleset` / `iptables -S`), `tcpdump -ni any host <ip>`. |
| **Service won't start** | `systemctl status <svc>`, `journalctl -u <svc> -b --no-pager`, then check unit file, env, permissions, port conflicts, SELinux/AppArmor. |
| **What happens on `fork`/`exec`?** | `fork` clones the process with copy-on-write pages. `exec` replaces the address space with a new program image. The shell runs fork, then exec in the child, then `wait` in the parent. |
| **Signals** | SIGTERM (15) asks a process to exit gracefully; SIGKILL (9) can't be caught; SIGHUP (1) often means reload; SIGCHLD goes to the parent. D-state processes ignore even SIGKILL until their I/O completes. |
| **Where does the kernel expose process info?** | `/proc/<pid>/{status,maps,fd,limits,cgroup,stack}`, `/proc/meminfo`, `/proc/loadavg`, `/sys` for devices and cgroups. |

---

## L1. "What is the benefit of RDMA?" ✅

| Field | Value |
|---|---|
| Role / year | HPC Support Engineer · Nov 2025 (rated easy; negative experience; no offer) |
| Source | [Glassdoor review RVW101380867](https://www.glassdoor.co.uk/Interview/Lambda-Interview-E1349943-RVW101380867.htm) |

**Model answer (🔍)**
- **What it is.** Remote Direct Memory Access lets a NIC read or write **another machine's memory directly**. The data path bypasses the remote CPU and both kernels: user space posts work requests to the NIC through the verbs API.
- **Benefits:**
  - **Low latency** (single-digit microseconds on InfiniBand, vs tens of µs for kernel TCP).
  - **High bandwidth** at line rate (e.g., 200–400 Gb/s per port).
  - **Zero-copy**: no copies between user and kernel buffers.
  - **CPU offload**: the CPU is free for compute.
  - Predictable tail latency.
- **Why it matters for GPU clouds.** **GPUDirect RDMA** lets the NIC DMA straight to and from **GPU memory**, skipping host bounce buffers. NCCL uses it for multi-node all-reduce, which is what makes distributed training scale. Storage can use RDMA as well (NVMe-oF, GPUDirect Storage).
- **Transports.** **InfiniBand**, a native lossless fabric with credit-based flow control. **RoCEv2**, RDMA over UDP/IP on Ethernet, which needs a lossless or congestion-managed network (PFC plus ECN/DCQCN). **iWARP**, over TCP.
- **Costs and caveats.** Memory must be **registered (pinned)**. Fabric configuration is complex (subnet manager, PFC tuning). Debugging is harder (`ibstat`, `ibv_devinfo`, `perftest`'s `ib_write_bw`/`ib_read_lat`, `ibdiagnet`). Isolation between tenants needs care, e.g., InfiniBand partition keys (P_Keys).

---

## L2. Kubernetes reconciliation loop and workload management ✅

| Field | Value |
|---|---|
| Role / round / year | Software Engineer · recruiter/HR screen · Sep 2025 |
| Source | [PracHub experience](https://prachub.com/interview-experiences/lambda-software-engineer-interview-experience-recruiter-screen-grills-you-on-k8s-bare-metal-and-fleet-management) |

**30-second answer for a recruiter screen (🔍):** "A controller watches the API server for objects it owns. On each change, or on a periodic resync, it compares the desired state in `spec` with the actual state and takes idempotent actions to close the gap, then updates `status`. It's level-triggered, so missing an event is fine: the next pass corrects it. Deployments, ReplicaSets, and custom operators all work this way."

**Workload management strategy (🔍):**
- Requests and limits, which determine the QoS class: Guaranteed, Burstable, BestEffort.
- PriorityClasses with preemption.
- Placement: node affinity, taints and tolerations (e.g., GPU nodes tainted), topology spread.
- Per-namespace ResourceQuota and LimitRange.
- Autoscaling: HPA/VPA, cluster autoscaler.
- PodDisruptionBudgets for safe drains.
- For GPUs:
  - `nvidia.com/gpu` via the device plugin or GPU Operator
  - MIG profiles for small workloads
  - **Gang scheduling** (Kueue/Volcano) for multi-node training

More depth in `02_system_design.md` SD2.

---

## L3. How do routing tables work? ✅

| Field | Value |
|---|---|
| Role / round / year | Software Engineer · recruiter/HR screen · Sep 2025 |
| Source | [PracHub experience](https://prachub.com/interview-experiences/lambda-software-engineer-interview-experience-recruiter-screen-grills-you-on-k8s-bare-metal-and-fleet-management) |

**Model answer (🔍)**
- **What a route is.** A destination prefix (CIDR) mapped to a **next hop** (gateway IP) and/or an **outgoing interface**, plus a metric and a preferred source address. On Linux, `ip route show` lists the routes; a `default` route (0.0.0.0/0) catches everything else.
- **Lookup.** **Longest-prefix match**: the most specific matching prefix wins (a /24 beats a /16 beats the default). Ties are broken by metric/administrative distance. Equal-cost routes can **ECMP**-hash flows across next hops.
- **After the lookup.** If the next hop is on-link, the kernel resolves its MAC via ARP/NDP (`ip neigh`) and sends the frame out the interface. Routers decrement TTL hop by hop.
- **Policy routing (Linux).** `ip rule` selects among multiple tables (`local`, `main`, `default`, or custom) by source address, fwmark, and so on. Used for multi-homed hosts, VRFs, and per-tenant networks.
- **Static vs dynamic.** Static routes are configured by hand. Dynamic protocols learn routes: OSPF inside a domain; **BGP** between domains and, very commonly, inside data-center Clos fabrics, sometimes down to the host.
- **Debugging:**
  - `ip route get <dst>` shows the kernel's actual decision.
  - `traceroute`/`mtr` show the path.
  - `tcpdump` checks both directions.
  - **Asymmetric routing** is commonly dropped by strict `rp_filter` or by stateful firewalls.
  - **Blackholes** come from a missing return route, a more-specific wrong route, or MTU/PMTUD problems (ICMP "fragmentation needed" blocked, especially with VXLAN overhead or jumbo frames).

---

## L4. Bare metal, IaC, firmware and fleet management, homelab ✅

| Field | Value |
|---|---|
| Role / round / year | Software Engineer · recruiter/HR screen · Sep 2025. The answers are written down for the hiring manager. |
| Source | [PracHub experience](https://prachub.com/interview-experiences/lambda-software-engineer-interview-experience-recruiter-screen-grills-you-on-k8s-bare-metal-and-fleet-management) |

What to have ready (🔍):
- **Bare metal:** BMC access (IPMI/**Redfish**), PXE/iPXE provisioning, BIOS settings (SR-IOV, IOMMU, NUMA, power profiles), burn-in testing, and handling hardware failures (ECC DIMM errors, NVMe failures, GPU "fallen off the bus" (NVIDIA Xid 79), cabling) through the **RMA** workflow. One concrete story with numbers: fleet size, MTTR.
- **IaC:** Terraform plan/apply workflow, state management, modules, drift detection; Ansible or another config tool for host state; GitOps (Argo CD/Flux) for clusters. Be ready to explain idempotency.
- **Firmware and fleet management:** inventory of firmware versions, staged waves (canary node → rack → fleet) with health gates, cordon and drain before updating, rollback limits. See `02` SD2(3).
- **Homelab:** if you have one, describe its topology, automation, and something you debugged. If not, offer an equivalent such as a personal K8s cluster, a cloud sandbox with IaC, or open-source infra work.

---

## L5. Security Engineer technical round ✅ (topics only)

| Field | Value |
|---|---|
| Report | Recruiter conversation, then a technical interview on **cybersecurity concepts, security tools, troubleshooting, and hands-on experience**. Described as well organized. |
| Role / year | Security Engineer · 2025–2026 (Glassdoor page snapshot) |
| Source | [Glassdoor: Lambda interview questions](https://www.glassdoor.com/Interview/Lambda-Interview-Questions-E1349943.htm) (search snippet) |

**Limited public data. No specific security questions were found.** Topics to prepare, inferred from Lambda security job postings and the business (🔍):
- **Job-posting signals:** hands-on Linux on **bare metal and cloud**, from kernel to application; **incident response in cloud (AWS/GCP/Azure) and bare-metal environments**; large-scale production operations; virtualization at scale (KVM, Hyper-V, Xen). Source: [Senior Security Engineer, Product Security](https://jobs.ashbyhq.com/Lambda/140ec386-5d50-4cfb-b24c-eeb2b0c08afc).
- **Multi-tenant bare-metal / GPU isolation (🔍):**
  - Between tenants: wipe disks (NVMe crypto erase), **verify or re-flash firmware** (BIOS, BMC, NIC) against implants, reset GPUs and clear their memory.
  - Put BMCs on an isolated management network.
  - Secure or measured boot with TPM attestation.
  - Tenant network isolation (VLAN/VXLAN/VRF; InfiniBand P_Keys).
  - In VMs: IOMMU plus VFIO for GPU passthrough.
- **Cloud security basics:**
  - Least-privilege IAM, short-lived credentials (no long-lived keys), secrets management.
  - Audit logging, EDR/host telemetry.
  - Kernel and driver patching cadence, image hardening (CIS benchmarks).
- **Incident-response lifecycle** (NIST SP 800-61): prepare → detect and analyze → contain → eradicate → recover → post-incident review. Have one end-to-end story ready.
- **Tools to discuss hands-on:** `auditd`, osquery, Falco, `tcpdump`/Wireshark, Zeek/Suricata, SIEM queries, `ss`/`lsof`/`ps` triage, YARA.

---

## L6–L8. Prep-site topics (⚠️ not candidate-reported)

### L6. Kernel scheduling and memory under high utilization; filesystems and storage I/O (Dataford)
Source: [Dataford SRE](https://dataford.io/interview-guides/lambda/site-reliability-engineer) and SWE guides (paywalled; seen via search snippets; sourcing not stated).

**Model answers (🔍)**
- **CPU scheduling.** The fair scheduler (CFS, replaced by **EEVDF** as of Linux 6.6) shares CPU by weight (`nice`, cgroup `cpu.weight`). Under saturation: run-queue length rises (`vmstat` r > nproc), latency grows, context switches climb. In containers, **cgroup CPU quotas (`cpu.max`) cause throttling**: check `nr_throttled`/`throttled_usec` in `cpu.stat`, which often explains p99 spikes at low average CPU. On VMs, check steal time (`%st`). For latency-sensitive work, CPU pinning and `isolcpus` with NUMA locality help.
- **Memory.** Virtual memory with demand paging. The page cache uses free RAM and gets reclaimed under pressure: first by `kswapd` in the background, then by **direct reclaim**, which stalls allocating tasks. Swap. Overcommit (`vm.overcommit_memory`). The **OOM killer**, global or per cgroup. `memory.high` throttles while `memory.max` OOM-kills. THP can cause latency spikes from compaction. On multi-socket GPU servers, NUMA placement matters for both CPU-side data loading and GPU affinity.
- **Block devices and mounts.** `/dev/nvme0n1` etc. come up through the block layer. `lsblk`, `blkid`, `mount`/`findmnt`, `/etc/fstab`. Mount options such as `noatime` matter.
- **IOPS optimization.** Measure with `fio` (block size, queue depth, random vs sequential). Use the `none`/`mq-deadline` scheduler on NVMe. Raise queue depth and parallelism. Align partitions. Avoid small synchronous writes (batch them, `O_DIRECT` where appropriate). `iostat -x`: `await` and `aqu-sz` show saturation; `%util` misleads on parallel devices like NVMe.
- **Inodes.** An inode holds metadata and data-block pointers but not the name; names live in directory entries, and hard links share an inode. Exhaustion: `df -i`. Many small files also overload metadata on shared filesystems (Lustre MDS, NFS).

### L7. File descriptors and inode limits for a high-throughput app (PracHub practice)
**Model answer (🔍)**
- Every socket, file, pipe, and epoll instance uses an fd. The per-process limit is `RLIMIT_NOFILE` (`ulimit -n`, systemd `LimitNOFILE`); the system-wide limit is `fs.file-max`. Errors: **EMFILE** (per process) vs **ENFILE** (system-wide).
- Symptoms: `accept()` failures, "Too many open files". Diagnose with `ls /proc/<pid>/fd | wc -l` and `cat /proc/<pid>/limits`, and watch for leaks (count rising steadily).
- Related limits for high-connection services: ephemeral port range (`net.ipv4.ip_local_port_range`), TIME_WAIT buildup on clients (use connection pooling and keep-alive), `somaxconn` and the listen backlog.
- Inode limits: see L6. Design to avoid millions of tiny files: pack them, or use object storage.

### L8. GPU and HPC fabric topics (techinterview.org, Dataford SRE)
Sources: [techinterview.org](https://www.techinterview.org/companies/lambda-labs-interview-guide/) (editorial); [Dataford SRE](https://dataford.io/interview-guides/lambda/site-reliability-engineer) lists RDMA/InfiniBand, Ceph/Lustre, and AI/ML infrastructure as expected background. The topics fit Lambda's business; the reported RDMA question (L1) and HPC/data-center job postings support them.

**Things to know (🔍)**
- **GPU node health:**
  - Status: `nvidia-smi`, `nvidia-smi topo -m` (GPU, NIC, and NUMA topology), `nvidia-smi -q -d ECC`, `nvidia-smi nvlink -s`.
  - Diagnostics: **DCGM** (`dcgmi diag`).
  - Kernel log: NVIDIA **Xid** errors in `dmesg`, e.g., Xid 48 double-bit ECC, Xid 79 GPU fallen off the bus.
  - On NVSwitch-based HGX systems, the **fabric manager** service must be running.
- **Interconnects.** NVLink/NVSwitch inside a node (much higher bandwidth than PCIe); InfiniBand or RoCE between nodes, often **rail-optimized** (one NIC per GPU, each on its own rail/leaf).
- **All-reduce performance.** Run `nccl-tests` (`all_reduce_perf`) and compare bus bandwidth with the expected value. Use `NCCL_DEBUG=INFO` to see which transport was chosen (NVLink, IB, or socket fallback). A **bad cable or downed rail** shows as one slow rank or a lower IB port rate (`ibstat`), so the whole job slows to the slowest link.
- **GPU sharing.** **MIG** gives hardware partitions with isolated memory and SMs (A100/H100 class, up to 7 instances). **MPS** runs processes concurrently with limited isolation. **Time-slicing** has no memory isolation.
- **Schedulers.** **Slurm** for HPC: partitions, `sbatch`/`srun`, topology-aware scheduling, gang allocation. Kubernetes with the GPU Operator and Kueue/Volcano for cloud-native stacks.
- **Data-center hardware** (from Data Center Support Engineer postings): NVIDIA **NVL72** racks, air vs **liquid** cooling, RMA flows.
