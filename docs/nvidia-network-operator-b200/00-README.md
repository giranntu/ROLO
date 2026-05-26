# NVIDIA Network Operator on Self-Hosted K8s (3 master + 3 worker + 1× B200) — Runbook 主目錄

> 給 6/1–6/2 NV 技術支援 cowork 使用。這不是行銷簡報，這是給做事的人看的。
> 風格：Linus mode。寫錯了直接改，不要爭。
> 目標：當天上線、當天驗證 GPUDirect RDMA / NCCL all_reduce 過、當天交付。

---

## 0. 為什麼要這份文件

Network Operator 在「乾淨的 DGX / HGX reference rack + 原廠 BCM/Base Command」上裝是 30 分鐘的事。
在「**自架 kubeadm/RKE2/k3s + 自己挑的 OS + 自己刷的 BIOS + 自己接的 switch**」上，會死在以下幾個地方（按發生機率排序）：

1. Kernel 版本 vs DOCA-OFED / MOFED precompiled driver 不匹配 → mlx5_core 拒絕載入
2. inbox `mlx5_core` 已經被 distro 載入，container driver 卡在 modprobe
3. Secure Boot 開著，沒簽 module → driver pod CrashLoopBackOff
4. NFD 沒打 label → Network Operator 的 daemonset 不上 node
5. GPU Operator 跟 Network Operator 安裝順序錯 → `nvidia-peermem` 沒載到 → GPUDirect RDMA 沒有
6. Switch 端沒開 PFC / ECN / MTU 9000 → NCCL 跑得起來但效能爛到像 TCP
7. SR-IOV 在 BIOS / firmware `mlxconfig` 沒打開 → VF 全部 0 個
8. B200 host 的 NUMA / PCIe topology 沒對齊 → GPU 跟 NIC 不在同個 root complex，GDR 完全不會走

這份 runbook 把上面每一項都當 P0 對待，事前全部驗光。

---

## 1. 文件導覽

| 檔案 | 用途 | 何時看 |
|---|---|---|
| `01-architecture-decisions.md` | 架構抉擇（RoCE vs IB / SR-IOV vs RDMA-Shared / Host vs DPU mode） | **cowork 前必看**，定方向 |
| `02-pre-flight-checklist.md` | 硬體、韌體、OS、Kernel、BIOS、Switch 前置檢查 | T-7 ~ T-1 天執行 |
| `03-cluster-bringup-requirements.md` | K8s 集群本身的硬性要求（kubelet flags / containerd / CNI / topology manager） | 建集群當下 |
| `04-install-runbook.md` | **當天主流程** — GPU Operator → Network Operator → 驗證 | 6/1 當天 |
| `05-values-yaml-templates.md` | values.yaml 兩套模板（RoCE 版 / IB 版）+ 註解 | 6/1 當天 |
| `06-validation-and-benchmarks.md` | `ib_write_bw` / `perftest` / NCCL all_reduce / DCGM 驗收 | 6/1 收尾 |
| `07-known-pitfalls-cancer-list.md` | 高頻踩坑（癌症清單）+ 解法 | 出事就翻 |
| `08-cowork-day-playbook.md` | cowork 當天小時級時程表 + 角色分工 | 6/1 早上 stand-up |
| `09-escalation-and-data-collection.md` | 出事時要 collect 什麼 log 給 NV、怎麼開 case、誰找誰 | 跟 NV PM 同步用 |

---

## 2. 假設的目標叢集規格（請現場確認）

| 項目 | 假設值 | 必須確認 |
|---|---|---|
| Master x3 | 一般 x86 server，無 GPU，無 RDMA NIC | ✅ |
| Worker x3 | 一般 x86 server，無 GPU 或只有 L40S | ✅ |
| B200 worker x1 | HGX B200 8-GPU 或 DGX B200，配 8× ConnectX-7 (400G) + 1~2× 儲存 NIC，或 BlueField-3 | ✅ **這台是主角** |
| K8s 版本 | v1.30 ~ v1.32 | ✅ |
| OS | Ubuntu 22.04 LTS 或 24.04 LTS（首選） / RHEL 9.4+ | ✅ |
| Kernel | 6.8+ (Ubuntu 24.04) 或 HWE 6.5 (22.04) | ✅ |
| 容器 runtime | containerd 1.7+ | ✅ |
| CNI (primary) | Calico / Cilium（**不要用 Flannel**） | ✅ |
| Helm | v3.14+ | ✅ |
| GPU Operator | v24.9+ | ✅ |
| Network Operator | v24.10+ (對齊 DOCA-OFED 24.10) | ✅ |

> ⚠️ **這份文件預設 B200 worker 走 RoCEv2 (Ethernet)**，因為自架環境用 IB 的比例極低。
> 若是 IB fabric，看 `05-values-yaml-templates.md` 的第二套。

---

## 3. cowork 前 NV 窗口要的東西

請 PM 在 cowork 前 **24 小時** 提供給 NV TAM/Solution Architect：

1. `kubectl get nodes -o wide` 全輸出
2. `kubectl version`、`helm version`、`containerd --version`
3. B200 node 上的：
   - `uname -a`
   - `lsmod | grep -E 'mlx5|nv_peer|nvidia'`
   - `lspci -nn | grep -i -E 'mellanox|nvidia'`
   - `nvidia-smi`、`nvidia-smi topo -m`
   - `mst start && mlxconfig -d <pci> q`
   - `ofed_info -s`（如有）
   - `ip -d link show`
4. Switch 廠牌型號（Spectrum-X？Arista？Cisco？）+ port config 範本
5. 已決定的 `01-architecture-decisions.md` 抉擇結果

**沒有上面這些，cowork 當天前 2 小時都在收資料，不要浪費 NV 的人。**

---

## 4. 心理建設

- B200 + Network Operator 是 2025 才大量普及的組合，bug 還在補。**版本選新但不選最新**，留一個 minor version 的安全距離。
- 如果現場 NV 的人說「這個是 known issue 我們下版本修」→ 記下 Jira / NVBug ID，不要爭、不要等，直接走 workaround。
- 任何「重開機就好」的問題都要 root cause，不然 production 會在凌晨三點還你。
- 沒過 `validation/06-validation-and-benchmarks.md` 的全部項目，**不算裝完**。
