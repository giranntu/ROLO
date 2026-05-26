# 01 — 架構抉擇（cowork 前必須拍板）

> 這些決策在裝下去之前就要定，現場改一個要重來。NV 的人來了之後沒辦法幫你做這些決定，他們只能告訴你各選項的代價。

---

## D1. Fabric 拓樸：RoCEv2 (Ethernet) vs InfiniBand

| 維度 | RoCEv2 | InfiniBand |
|---|---|---|
| 自架難度 | 中（switch 要會配 PFC/ECN/DCQCN） | 高（要 SM / opensm，UFM 更好） |
| 同一條線跑儲存/管理 | 可 | 不行（IB 不跨界） |
| Network Operator 支援 | 完整 | 完整 |
| B200 reference design 預設 | **RoCE (Spectrum-X)** | HGX 部分 SKU |
| 跨機房 / leaf-spine | 容易 | 需要 IB router |
| **建議** | ✅ **自架選這個** | 已經有 IB fabric 才選 |

**決策：** ☐ RoCEv2  ☐ InfiniBand

---

## D2. NIC 工作模式：SR-IOV vs RDMA Shared Device Plugin vs Host Networking

NCCL / 訓練 workload 通常**只需要 RDMA 流量能進 pod**，不需要每個 pod 一張獨立 PF/VF。

| 模式 | 適用情境 | 優點 | 缺點 |
|---|---|---|---|
| **RDMA Shared Device Plugin** | 訓練（多 pod 共享 HCA） | 設定簡單、不切 VF、不吃 BIOS SR-IOV | 一張卡多 pod 共用 PD/QP quota |
| **SR-IOV Device Plugin** | 推論 multi-tenant / VNF / 強隔離 | 每個 pod 一張 VF，隔離乾淨 | BIOS 要開 SR-IOV、firmware 要 enable、VF 數量要對 |
| **IPoIB / Host Network** | 老 workload、不想動 CNI | 簡單 | 跟雲原生哲學打架 |
| **Network Operator + Multus Secondary** | 標配 | 主 CNI 管理 / 訓練面走 RDMA 第二介面 | 略複雜，但這是業界標準姿勢 |

**建議組合（B200 訓練）：**
- 主 CNI：Calico/Cilium 走管理面
- Multus 第二介面：**RDMA Shared Device Plugin** + macvlan/host-device CNI
- IPAM：**NV-IPAM**（不要用 Whereabouts，etcd 寫爆過）
- 8× CX-7 全部 expose 給 pod，NCCL 自己挑

**決策：** ☐ RDMA Shared  ☐ SR-IOV  ☐ Hybrid

---

## D3. Driver 從哪來：Inbox vs DOCA-OFED Container vs Host-installed

| 模式 | 細節 | 建議 |
|---|---|---|
| **Inbox `mlx5_core`** | distro 自帶，版本舊，不支援所有新功能 | ❌ B200 必失敗 |
| **Host-installed DOCA-OFED** | apt/yum 裝在 host 上，pin 死版本 | ✅ **可控性最高，推薦** |
| **Network Operator 的 OFED container** | `ofedDriver.deploy=true`，container 內 build/load module | ⚠️ 自動，但 kernel 升級會自動重 build；如果 host kernel 鎖住、又是 closed network，會炸 |

**Linus 風格建議：**
> 自架環境、kernel 不會亂動 → **host 裝 DOCA-OFED 25.04 (LTS 線) 對應 kernel**，Network Operator 那邊 `ofedDriver.deploy=false`。出事好 debug。
>
> 完全 immutable OS（Talos / Flatcar） → 只能用 container driver，那就接受重 build 的命。

**決策：** ☐ Host DOCA-OFED  ☐ Container Driver  ☐ Inbox（不要選）

---

## D4. GPU Driver / nvidia-peermem 怎麼上

GPUDirect RDMA 的命脈是 `nvidia-peermem`（舊名 nv_peer_mem）。

| 來源 | 說明 |
|---|---|
| **GPU Operator 內建 driver container + peermem 自動載入** | ✅ **官方推薦**，跟 Network Operator 透過 `nicClusterPolicy` 整合 |
| 手動裝 driver + 手動 modprobe nvidia-peermem | 可，但失去 operator 統管的意義 |

**關鍵**：GPU Operator 的 `driver.rdma.enabled=true` 必須開，否則 peermem 不會載。

**決策：** ☑ GPU Operator 管 driver + peermem（**強制**）

---

## D5. BlueField-3 / DPU 模式

| 模式 | 說明 | 是否選 |
|---|---|---|
| **NIC mode（host driver）** | BF-3 當普通 CX 用，host 直接看到 NIC | ✅ 訓練場景幾乎都這個 |
| **DPU mode（offload）** | ARM 跑 DOCA service，host 看到 representor | ❌ 除非你要做 BF-3 加密/防火牆 offload |

**決策：** ☐ NIC mode  ☐ DPU mode  ☐ N/A (CX-7 only)

> ⚠️ B200 板載通常是 CX-7。若另外有 BF-3 NIC，**先決定模式**，因為 BF-3 切模式要 `mlxconfig` 改 + 冷重開 + firmware reset，跟 K8s 一點關係都沒有，但會卡住整個流程。

---

## D6. Multus IPAM：NV-IPAM vs Whereabouts vs static

| IPAM | 評語 |
|---|---|
| **NV-IPAM** | ✅ NV 出的，跟 Network Operator 整合最好，CRD 管理，CR 直接定義 pool |
| Whereabouts | 開源、夠用、但 etcd-backed 在大規模 pod 啟動時會慢 |
| static / DHCP | 不要 |

**決策：** ☑ NV-IPAM

---

## D7. 安裝順序（強制）

```
1. OS / Kernel / DOCA-OFED on host          ← T-7 ~ T-2
2. K8s 集群、CNI primary、Helm、NFD          ← T-2
3. cert-manager (GPU Operator 依賴)         ← T-1
4. GPU Operator                              ← 6/1 上午
5. 驗 nvidia-smi、driver pod ready、peermem ← 6/1 上午
6. Network Operator (CRDs first → operator) ← 6/1 下午
7. NicClusterPolicy CR apply                 ← 6/1 下午
8. 驗 device plugin、Multus、secondary net   ← 6/1 下午
9. NetworkAttachmentDefinition + 測 pod     ← 6/1 傍晚
10. perftest / NCCL benchmark               ← 6/2 上午
11. 收尾、文件、handover                     ← 6/2 下午
```

**任何一步沒過，不准跳下一步。** 這是 Linus 紀律。

---

## D8. 版本鎖定建議（cowork 前確認 NV 推薦的最新穩定組合）

| 元件 | 建議 pinned 版本（出文當時） | 確認方式 |
|---|---|---|
| Ubuntu | 24.04.2 LTS | `lsb_release -a` |
| Kernel | 6.8.0-generic 系列 | `uname -r` |
| containerd | 1.7.20+ | `containerd --version` |
| K8s | 1.31.x | `kubectl version` |
| Helm | 3.15+ | `helm version` |
| DOCA-OFED | 25.04 LTS 或 NV cowork 當週推薦 | `ofed_info -s` |
| GPU Driver | 570.x 或當週 LTS branch | `nvidia-smi` |
| GPU Operator | v24.9.x | `helm search repo nvidia/gpu-operator` |
| Network Operator | v24.10.x | `helm search repo nvidia/network-operator` |
| NFD | v0.16+ | helm |
| cert-manager | v1.15+ | helm |

**沙盤推演：** 開 cowork 前 3 天，請 NV 窗口給你一份「他們內部驗過的 BOM (Bill of Materials)」。一字不差地裝。
