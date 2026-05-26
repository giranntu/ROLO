# 02 — Pre-Flight Checklist（T-7 到 T-1 全部做完）

> 這份清單沒做完，cowork 當天 NV 的人來了會直接掛電話。把它當機師起飛前的清單，少一項不准 push。

每一項都附**驗證指令**和**通過判準**。打勾 = 自己跑過、看到結果、截圖存證。

---

## A. 硬體與韌體（B200 worker 那台）

### A1. BIOS / UEFI 設定

| 項目 | 設定 | 為什麼 |
|---|---|---|
| SR-IOV Global Enable | **Enabled**（即使先用 RDMA Shared，也開著留路） | 之後要切 SR-IOV 不用再重開機 |
| Intel VT-d / AMD-Vi (IOMMU) | **Enabled** | SR-IOV 必要 |
| Above 4G Decoding | **Enabled** | 大 BAR 必要 |
| Re-Size BAR Support | **Enabled** | B200 HBM3e BAR 很大 |
| PCIe ACS | **Enabled**（但下面 grub 要 override） | 看下方 A4 |
| ASPM | **Disabled** | RDMA 不想被省電打到 |
| C-States (CPU) | **Disabled** 或 C0/C1 only | latency |
| Hyper-Threading | 看 workload，訓練建議 **Enabled** | — |
| NUMA | **Enabled** | B200 多 socket 必開 |
| Memory Interleaving | **Per-Socket / NPS=1 or NPS=2** | NUMA 對齊 |
| Secure Boot | **Disabled**（除非你要簽 module，麻煩） | driver 載入 |
| TPM | 不影響 | — |

**驗證：**
```bash
sudo dmidecode -t bios
sudo dmesg | grep -i -E 'iommu|sr-iov|secure boot'
# 看到 "DMAR: IOMMU enabled" / "secureboot: Secure boot disabled" 就對了
```

### A2. NIC Firmware

```bash
sudo mst start
sudo mst status -v
# 找到 PCI 位置，例如 /dev/mst/mt4129_pciconf0 (CX-7) 或 mt41692 (BF-3)

sudo flint -d /dev/mst/mt4129_pciconf0 query
# 記下 FW Version
```

**判準：**
- CX-7：FW ≥ **28.41.xxxx**（對應 DOCA-OFED 24.10/25.04）
- BF-3：FW ≥ **32.41.xxxx**
- 落後 → `mlxfwmanager --online -u` 或下載對應 .bin 燒

### A3. NIC Firmware-level 開關（`mlxconfig`）

```bash
sudo mlxconfig -d /dev/mst/mt4129_pciconf0 query | grep -E \
  'SRIOV_EN|NUM_OF_VFS|PF_BAR2|ATS_ENABLED|UCTX_EN|LINK_TYPE|ADVANCED_PCI_SETTINGS'
```

**建議值（RoCE 訓練）：**
```bash
sudo mlxconfig -d /dev/mst/mt4129_pciconf0 set \
  SRIOV_EN=1 \
  NUM_OF_VFS=8 \
  PF_BAR2_ENABLE=0 \
  ATS_ENABLED=1 \
  UCTX_EN=1 \
  ADVANCED_PCI_SETTINGS=1 \
  LINK_TYPE_P1=2          # 2=Ethernet, 1=IB
# 然後 mlxfwreset 或冷重開
sudo mlxfwreset -d /dev/mst/mt4129_pciconf0 reset
```

**8 張卡每張都要設**。寫成 ansible / shell loop。

### A4. PCIe ACS（GPUDirect RDMA 必殺技）

ACS（Access Control Services）開著會讓 GPU↔NIC 的 P2P 走 CPU，GDR 效能直接掉 80%。

```bash
# 開機後檢查
lspci -vvv | grep -i acs
# 看到 "ACSCtl: ... SrcValid+ ..." 那行有 + 號就是開著
```

**解法：grub 加參數**

```bash
sudo vim /etc/default/grub
# GRUB_CMDLINE_LINUX_DEFAULT 加：
#   pci=realloc pcie_acs_override=downstream,multifunction iommu=pt intel_iommu=on
#   (AMD CPU 用 amd_iommu=on)
sudo update-grub && sudo reboot
```

**驗證：**
```bash
nvidia-smi topo -m
# B200 0..7 vs NIC mlx5_0..7，期望看到 PIX 或 PXB，不要 SYS / NODE
```

### A5. NUMA / PCIe Topology

```bash
nvidia-smi topo -m
lstopo --of txt
```

**判準：**
- 每張 GPU 找到「同 NUMA + 同 PCIe switch」的 NIC，1:1 配對
- 通常 B200 8-GPU + 8-NIC reference 是天然對齊的，不對齊代表板子裝錯插槽

### A6. Hugepages（如果跑 DPDK / VPP，訓練可跳過）

```bash
# /etc/default/grub
# 加 default_hugepagesz=1G hugepagesz=1G hugepages=32
```

---

## B. OS / Kernel / Userspace

### B1. OS 版本鎖定

```bash
lsb_release -a
uname -r
```
**判準：** 對應 `01-architecture-decisions.md` 的 BOM。**不要在 cowork 前一週升 distro**。

### B2. Kernel headers / build-essential

```bash
sudo apt install -y linux-headers-$(uname -r) build-essential dkms pkg-config
```

### B3. 把 inbox mlx5 駭爛？不要

**不要 blacklist `mlx5_core`！** DOCA-OFED userspace 工具還是要這個 module。
正確做法是裝 DOCA-OFED，它會把 module 換成它自己的版本。

### B4. 安裝 DOCA-OFED（Host 模式，建議）

```bash
# Ubuntu 24.04 示範
wget https://www.mellanox.com/downloads/DOCA/DOCA_v<X>/host/doca-host_<ver>_ubuntu2404_amd64.deb
sudo dpkg -i doca-host_*.deb
sudo apt update
sudo apt install -y doca-ofed
# 或只裝核心：
# sudo apt install -y doca-ofed-userspace mlnx-ofed-kernel-dkms ibverbs-utils
```

> 版本對應在 cowork 前 24h 跟 NV 窗口確認。

**驗證：**
```bash
ofed_info -s
ibv_devinfo
ibstat        # IB 模式才有意義
ethtool -i ens6f0np0   # driver: mlx5_core, version 對得上
```

### B5. nvidia-peermem 路徑確認

新版 GPU driver 內建 `nvidia-peermem`（不是舊的 nv_peer_mem）。

```bash
modinfo nvidia-peermem
# filename 應該在 /lib/modules/$(uname -r)/extra/ 之下
```
GPU Operator 部署後會自動 `modprobe`，不要手動載。

### B6. Containerd & CRI

```bash
containerd --version
sudo cat /etc/containerd/config.toml | grep -E 'SystemdCgroup|default_runtime_name|nvidia'
```

**判準：**
- `SystemdCgroup = true`（K8s 1.25+ 要求）
- `default_runtime_name = "nvidia"`（GPU Operator 會幫你改，先確認結果）

**GPU Operator 用 toolkit 改 containerd 設定，不要自己手動加 runtime class 然後又被 operator 覆蓋過去。** 兩邊打架，CrashLoop 等你。

### B7. swap

```bash
sudo swapoff -a
sudo sed -i.bak '/ swap / s/^/#/' /etc/fstab
```

### B8. systemd-resolved / 防火牆

```bash
sudo ufw status   # Ubuntu
sudo firewall-cmd --state   # RHEL
```
**內部叢集：直接關**。要留 firewall 的話 K8s ports + 4789(VXLAN) + 4791(RoCEv2 UDP) 全開。

### B9. Time sync

```bash
chronyc tracking || timedatectl status
```
**判準：** offset < 10ms。NCCL / Etcd 對時間很敏感。

---

## C. Switch / Fabric（這是最常被忽略的死亡點）

### C1. MTU 9000 end-to-end

```bash
# Host:
ip link set ens6f0np0 mtu 9216    # NIC 端 9216，留 header 空間
# 跨 host 測:
ping -M do -s 8972 <peer_ip>
```
**判準：** 不分片 8972 byte ping 過。任何中間 switch port MTU < 9216 → RoCE 不會崩，但效能腰斬。

### C2. PFC（Priority Flow Control） — RoCEv2 命脈

- Switch 端在 RoCE 用的 priority（通常 priority 3）開 PFC：lossless
- Host 端 `mlnx_qos`：
```bash
sudo mlnx_qos -i ens6f0np0 --pfc 0,0,0,1,0,0,0,0 --trust dscp
# DSCP 26 → priority 3（RoCEv2 預設）
```

**判準：** `mlnx_qos -i <iface>` 看到 priority 3 PFC enabled。

### C3. ECN / DCQCN

- Switch 端開 WRED + ECN marking on RoCE queue
- Host 端：
```bash
sudo sysctl -w net.ipv4.tcp_ecn=1
# CC algorithm（DCQCN 是 NIC firmware 跑，不用 host 設）
sudo cma_roce_mode -d mlx5_0 -p 1 -m 2   # RoCE v2
sudo cma_roce_tos -d mlx5_0 -t 106       # DSCP 26 << 2 = 106
```

### C4. Spectrum-X / Spectrum-4 額外確認

如果是 NV Spectrum-X switch：
- adaptive routing enabled
- congestion control enabled
- 跟 NV 拿 reference switch config（**cowork 前要到**）

### C5. LLDP / Topology 可視化

```bash
sudo apt install -y lldpd
sudo systemctl enable --now lldpd
lldpctl
```
**判準：** 每張 NIC 都看得到對端 switch port，畫一張 cabling map 給 NV 看。

### C6. IP / Subnet 規劃

- RDMA 介面**獨立 subnet**，不跟管理面打架
- 每張 NIC 一個 /24 或全部同一個 /16，**避免 multi-path 但同 subnet** 造成 ARP / GARP 大戰
- B200 8 NIC 通常切成 8 個 rail（rail-optimized topology），8 條獨立 subnet 走 8 個 leaf

> **這是設計題，cowork 前 PM 必須跟 networking team 拍板，現場改一條線整個 rail 重來。**

---

## D. Kubernetes 集群

### D1. kubelet flags

`/var/lib/kubelet/config.yaml` 必須有：
```yaml
cpuManagerPolicy: static
topologyManagerPolicy: single-numa-node
topologyManagerScope: container
reservedSystemCPUs: "0-3"     # B200 host 的 housekeeping
featureGates:
  CPUManagerPolicyOptions: true
  TopologyManager: true
  KubeletPodResources: true
```

**為什麼：** 訓練 pod 必須 NUMA-pin，不然 GPU 在 NUMA0 但 CPU 在 NUMA1，記憶體跨 socket 走 UPI，效能爛。

### D2. CNI primary

```bash
kubectl get pods -A | grep -i -E 'calico|cilium'
kubectl get nodes -o wide
```
**判準：** 全 Ready，pod CIDR 不跟 RDMA subnet 衝突。

### D3. node labels

確認 NFD 之後會打上：
- `feature.node.kubernetes.io/pci-15b3.present=true` （Mellanox vendor）
- `nvidia.com/gpu.present=true`
- `node-role.kubernetes.io/worker=true`

### D4. cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager -n cert-manager \
  --create-namespace --set installCRDs=true --version v1.15.3
```

### D5. Storage（不直接相關，但 operator 有 PV 在抓）

確認 default StorageClass 存在或不需要 PV。Network Operator 不直接用 PV，GPU Operator 部分 component（DCGM 之類）可能會。

---

## E. 預先 dry-run

### E1. 先在「沒有 GPU 的 worker」上裝 Network Operator + GPU Operator 的 CRD

只裝 CRD 跟 operator deployment，不部署 CR。確認：
- helm install 沒崩
- operator pod Ready
- CRDs 列出來看得到

```bash
kubectl get crds | grep -E 'mellanox|nvidia'
```

### E2. 把 B200 node cordon 起來，先別讓 operator 跳上去

```bash
kubectl cordon <b200-node>
```
等 6/1 cowork 當天 NV 在場再 uncordon，方便 step-by-step debug。

---

## F. 文件與資料準備（給 NV 窗口）

- [ ] 集群拓樸圖（含 RDMA cabling）
- [ ] `nvidia-smi topo -m` 輸出
- [ ] `mlxconfig query` 輸出
- [ ] `ofed_info -s` 輸出
- [ ] kubelet config、containerd config
- [ ] CNI 設定
- [ ] 已決定的 D1~D6 抉擇結果
- [ ] 預計 6/1 開始時間、screen-share 工具、誰負責主機操作

**全部打勾才算 ready。**
