# 10 — 給 NV 技術窗口的單頁 Brief（cowork 前 24h 寄出）

> 這份是 cowork 前發給 NV TAM / SA 的「上下文壓縮版」，避免當天前 2 小時對方還在問背景。

---

## Subject

[Customer XXX] B200 + Network Operator on self-built K8s — Cowork 6/1–6/2 Pre-read

## Body

Hi <NV TAM>,

Below is the pre-read for our cowork session **6/1–6/2 (Asia/Taipei)**. Detailed runbook attached (10 files). Please loop in the appropriate SA/Engineer.

---

### 1. Environment

- **K8s topology:** 3 masters + 3 workers + **1× B200 worker (HGX B200 8-GPU)**
- **K8s version:** v1.31.x (kubeadm)
- **OS:** Ubuntu 24.04 LTS, kernel 6.8 generic
- **Runtime:** containerd 1.7.x, systemd cgroup
- **Primary CNI:** Calico (VXLAN cross-subnet)
- **Fabric on B200:** 8× ConnectX-7 @ 400G, RoCEv2, MTU 9216 end-to-end, PFC prio 3 + ECN configured on switch
- **Switch:** <廠牌型號，填> （reference config: <ref doc>）
- **DOCA-OFED:** Host-installed (NOT container driver), version <填>
- **GPU driver:** Will be installed by GPU Operator v24.9.x, driver branch <填>

### 2. Goals

| # | Goal | Stop criteria |
|---|---|---|
| 1 | Install GPU Operator + Network Operator clean | All component pods Ready, `nvidia.com/gpu:8`, `rdma/...` >0 |
| 2 | GPUDirect RDMA functional on B200 | `nvidia-peermem` loaded, `--use_cuda` perftest ≥ 90% of non-GPU bw |
| 3 | NCCL all_reduce single-node | 8GB busbw ≥ 350 GB/s |
| 4 | NCCL all_reduce multi-node (if 2nd peer available) | 8GB busbw ≥ 280 GB/s |
| 5 | 4-hr soak stable | No XID, busbw drift < 5% |

### 3. Architecture decisions (already locked, please confirm)

| # | Decision | Reason |
|---|---|---|
| Fabric | **RoCEv2** | Existing Ethernet fabric |
| NIC mode | **RDMA Shared Device Plugin** (Multus secondary) | Training, no per-pod isolation needed |
| Driver | **Host DOCA-OFED**, `useHostMofed=true` | Better debuggability |
| GPU driver | Managed by GPU Operator, `driver.rdma.enabled=true` | Standard |
| BF-3 | N/A (CX-7 only on this node) | — |
| IPAM | **NV-IPAM** | NV-recommended |

### 4. Pre-flight status (as of <日期>)

- ☐ BIOS: SR-IOV / IOMMU / Above4G / Resize BAR / ACS off / Secure Boot off — DONE
- ☐ NIC firmware: CX-7 28.41.x — DONE
- ☐ `mlxconfig`: SRIOV_EN=1, NUM_OF_VFS=8, LINK_TYPE_P1=2 — DONE
- ☐ DOCA-OFED installed on B200 host — DONE / `ofed_info -s = <填>`
- ☐ NUMA topology verified (`nvidia-smi topo -m` PIX/PXB) — DONE
- ☐ Switch PFC/ECN configured — DONE (網管 team owner: <填>)
- ☐ MTU 9216 end-to-end ping test — DONE
- ☐ K8s cluster + NFD + cert-manager up — DONE
- ☐ B200 node cordoned awaiting cowork — DONE

### 5. Pre-collected data (attached)

- `cluster-snapshot.tar.gz` — `kubectl get all -A`, node describe, crds
- `b200-host-info.txt` — uname, ofed_info, nvidia-smi topo, mlxconfig query, lspci, ibstat
- `switch-config.txt` — switch port config (sanitized)
- `helm-versions.txt`

### 6. What we need from you

1. **BOM confirmation** (cowork 前 24h): NV-recommended GPU driver / DOCA-OFED / Network Operator / GPU Operator version matrix
2. **Available engineer on-call**: name + Slack/email during 6/1 09:00 – 6/2 17:00 (Asia/Taipei = UTC+8)
3. **NVBug / NPI cross-reference**: any known issues we should pre-empt for this stack
4. **Reference switch config**: if our switch is Spectrum-X, please share latest reference RoCE config

### 7. Logistics

- **Time:** 6/1 09:00 – 17:00, 6/2 09:00 – 17:00 (Asia/Taipei, UTC+8)
- **Tool:** Zoom (link: <填>) / Backup: Teams
- **Screen sharer:** <你方 driver 名字>
- **PM:** <填，含手機>
- **Escalation contact (your side):** <填>

### 8. Risk register

| Risk | Likelihood | Mitigation |
|---|---|---|
| 2nd B200 not yet available | Medium | Use CPU+CX-7 peer; cross-node test deferred |
| Switch team unavailable on 6/1 | Low | They're on-call standby |
| Driver/MOFED version mismatch surface late | Medium | This pre-read targets it; please confirm BOM |
| Egress blocked for image pull | Low | Internal registry mirror ready |

Looking forward to a productive session. Detailed runbook attached.

Best,
<你方 PM>
