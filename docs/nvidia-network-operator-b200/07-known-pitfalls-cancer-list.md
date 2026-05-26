# 07 — 高頻踩坑（癌症清單） & 解法

> 按「死亡頻率 × 復原成本」排序。每一條都是真的有人死過。看到症狀直接對。
> 標記：🔥 = production 級爛攤  /  ⚠️ = 常見  /  💡 = 小坑但會浪費 1 小時

---

## ☠ CANCER #1 — `nvidia-peermem` 沒載到，GDR 完全沒走 🔥

**症狀：**
- `lsmod | grep peermem` 是空的
- NCCL log 看不到 `using NCCL_NET_GDR_READ`
- `--use_cuda` perftest 帶寬只剩 1/3 ~ 1/2

**根因（按發生率）：**
1. GPU Operator `driver.rdma.enabled=false`
2. host 上 MOFED 跟 GPU driver 版本錯位（peermem KMOD 跟 driver KO 不匹配）
3. `useHostMofed=true` 但 host 其實沒 DOCA-OFED（或裝到一半）
4. Secure Boot 開著沒簽 module

**解法：**
```bash
# 確認 peermem source
find / -name 'nvidia-peermem*' 2>/dev/null
modinfo nvidia-peermem
sudo modprobe nvidia-peermem
dmesg | grep -i peermem | tail
```
找到 `Unknown symbol ib_register_peer_memory_client` → MOFED 跟 driver KMOD 不匹配，重灌對應版本。

---

## ☠ CANCER #2 — `mlx5_core` inbox 跟 DOCA-OFED 版本打架 🔥

**症狀：**
- `dmesg`：`mlx5_core: probe of 0000:xx:00.0 failed with error -22`
- 8 張 NIC 載入順序不一致，半數 missing
- `ofed_info -s` 跟 `modinfo mlx5_core` 版本對不上

**根因：** DKMS build 過了但 modules.dep 沒更新；或 distro update 之後 kernel 升了，DKMS 沒重 build。

**解法：**
```bash
sudo dpkg-reconfigure mlnx-ofed-kernel-dkms
sudo depmod -a
sudo update-initramfs -u
sudo reboot
```
重開後再驗。**Pin distro 不要自動 upgrade**：
```bash
sudo apt-mark hold linux-image-* linux-headers-* linux-generic-hwe-*
```

---

## ☠ CANCER #3 — PCIe ACS 開著，GDR P2P 走 CPU 🔥

**症狀：**
- `nvidia-smi topo -m` 顯示 GPU↔NIC 是 `NODE` 或 `SYS`，不是 `PIX/PXB`
- `--use_cuda` 帶寬掉 5 倍
- NCCL log 「`NET/IB ... via CPU`」

**解法：** grub 加 `pcie_acs_override=downstream,multifunction`，見 `02-pre-flight-checklist.md` A4。

**注意：** RHEL 9 預設 kernel 不開 ACS override patch，必要時換 kernel-ml 或自己編。Ubuntu HWE 都有。

---

## ☠ CANCER #4 — Switch 沒開 PFC/ECN，跨機 NCCL 從 280GB/s 掉到 30GB/s 🔥

**症狀：**
- 單機 NCCL 漂亮
- 跨機 NCCL `busbw` 只有線速 1/10
- `ethtool -S ens6f0np0 | grep -i pause` 看到大量 `rx_pause_ctrl_phy`、`tx_pause_ctrl_phy`
- Switch counter 看到大量 drop / ECN mark

**根因：** RoCEv2 是 lossless 協定，丟一個 packet 整個 QP 重來。switch 沒 PFC = 大流量必丟 = 帶寬崩。

**解法（這要 networking team 進來）：**
- Switch port 進入 RoCE priority queue 開 PFC（通常 priority 3）
- WRED ECN marking enable
- DSCP 26 mapping to priority 3 / lossless queue
- 跨 leaf 跨 spine 整條路徑都要設

**驗證：**
```bash
mlnx_qos -i ens6f0np0
# 期望 priority 3 PFC enabled
ethtool -S ens6f0np0 | grep -iE 'pause|ecn|cnp'
```

---

## ☠ CANCER #5 — MTU 不一致 🔥

**症狀：**
- 小封包 RDMA OK，大封包卡住或退 8KB MTU
- ib_write_bw 帶寬只剩 1/3
- 偶發 NCCL `socket timeout`

**解法：**
```bash
sudo ip link set ens6f0np0 mtu 9216
ping -M do -s 8972 <peer>          # 必過
```
**Switch 端也要 9216**。CNI NAD 設 9000（留 header 空間）。

---

## ☠ CANCER #6 — SR-IOV 在 firmware 沒開、BIOS 有開（或反之）🔥

**症狀：** `lspci -vvv | grep "Total VFs"` 顯示 0；`mlxconfig query | grep SRIOV_EN` 是 False。

**解法：**
```bash
sudo mlxconfig -d /dev/mst/mt4129_pciconf0 set SRIOV_EN=1 NUM_OF_VFS=8
sudo mlxfwreset -d /dev/mst/mt4129_pciconf0 reset
# 重開機更保險
```
**BIOS 也要開 SR-IOV Global Enable + IOMMU**，兩個都要。

---

## ⚠ CANCER #7 — `kubeadm` cgroup driver 不對 ⚠

**症狀：** kubelet 上不來；containerd 跟 kubelet log 提示 cgroup driver mismatch。

**解法：** 兩邊都 systemd（K8s 1.25+ 標配）。`kubeadm-config.yaml` 跟 `/etc/containerd/config.toml` 對齊。

---

## ⚠ CANCER #8 — Pod Security Admission 阻擋 privileged pod ⚠

**症狀：** operator pod `forbidden: violates PodSecurity "restricted:latest"`

**解法：**
```bash
kubectl label ns gpu-operator pod-security.kubernetes.io/enforce=privileged --overwrite
kubectl label ns nvidia-network-operator pod-security.kubernetes.io/enforce=privileged --overwrite
```

---

## ⚠ CANCER #9 — `helm upgrade` 之後 CR 被改回去 ⚠

**症狀：** 手動 `kubectl edit nicclusterpolicy` 改完，helm upgrade 一次又被覆蓋。

**解法：** **`deployCR=false`，CR 獨立 apply**，這份文件全程這樣做。不要在 chart values 內定義 nicClusterPolicySpec。

---

## ⚠ CANCER #10 — Multus 跟 Cilium native chaining 衝突 ⚠

**症狀：** 第二介面 IP 拿到了，但 pod 出不去；或 pod 起來 init container 卡 5 分鐘 timeout。

**解法：**
- Cilium 用 `cni.exclusive=false`、`cni.chainingMode=none`
- 確認 Multus 是 thin / thick 一致
- Calico 沒這問題，**自架優先 Calico**

---

## ⚠ CANCER #11 — NCCL 跑得起來但效能爛 ⚠

**症狀：** NCCL log 看到 `Net/Socket` 而不是 `Net/IB`。

**解法：**
```bash
export NCCL_NET=IB                   # 強制走 IB
export NCCL_IB_HCA=mlx5              # 限定 device
export NCCL_IB_GID_INDEX=3           # RoCEv2 通常 3，看 `show_gids`
export NCCL_NET_GDR_LEVEL=PHB
export NCCL_IB_TIMEOUT=22            # 預設太短
export NCCL_IB_RETRY_CNT=7
```
**GID_INDEX 找法：**
```bash
show_gids                            # MOFED 工具
# 找 v2_RoCE 對應的 idx
```

---

## ⚠ CANCER #12 — `rdma/...` resource 永遠 0 ⚠

**症狀：** `kubectl describe node b200` 看不到 rdma resource。

**根因排查：**
```bash
kubectl -n nvidia-network-operator logs -l app=rdma-shared-dp
```
常見原因：
- `ifNames` 拼錯
- node 沒打 `feature.node.kubernetes.io/pci-15b3.present=true` label（NFD 沒裝或沒跑完）
- daemonset 因為 taint 沒上去

**解法：**
- `kubectl get node b200-worker-1 -o yaml` 比對 label
- daemonset 加 `tolerations: nvidia.com/gpu`

---

## ⚠ CANCER #13 — Whereabouts IPAM CR 卡住 ⚠

**症狀：** Pod 卡 `ContainerCreating` 很久，event：`failed to allocate for range`。

**解法：** 換 NV-IPAM（我們預設）。或 Whereabouts 升 v0.7+ 並調 leader election timeout。

---

## ⚠ CANCER #14 — DOCA-OFED 跟 kernel HWE 不對版 ⚠

**症狀：** `apt install doca-ofed` 提示 dependency 找不到、或 DKMS build 失敗。

**解法：** 鎖 kernel 版本後再裝 DOCA-OFED。Ubuntu 24.04 HWE 升 kernel 後要重新 dkms。

---

## ⚠ CANCER #15 — GPU Operator 把 containerd 改壞 ⚠

**症狀：** GPU Operator 裝完，containerd 重啟，所有非 GPU pod 也跟著重啟（甚至 evict）。

**解法：** 預期行為，但要在**冷集群**做（cordon 其他 workload）。`toolkit.installDir` 設好，不要混 host runtime。

---

## ⚠ CANCER #16 — node 重開後 mlx5 載入順序變 → ifname 改了 ⚠

**症狀：** 重開機後 `ens6f0np0` 變成 `ens9f0np0`，rdma-shared-dp 把它當不存在。

**解法：**
- Network Operator 24.x 有 `CREATE_IFNAMES_UDEV=true`，名字改成 `ibsX` 之類穩定名
- 或自己寫 udev rule 綁 MAC

---

## ⚠ CANCER #17 — Secure Boot 簽 module 沒簽 ⚠

**症狀：** driver pod CrashLoop，pod log 「`Key was rejected by service`」。

**解法：**
- 短期：BIOS 關 Secure Boot
- 長期：MOK enroll，幫 NV driver + MOFED module 簽

---

## ⚠ CANCER #18 — NUMA / Topology Manager 把 pod 卡死 ⚠

**症狀：** Pod 一直 `PodTopologyAffinityError`。

**解法：**
- pod resources requests == limits（Guaranteed QoS）
- requests 對齊 single-numa-node（GPU + NIC + CPU + memory 都來自同一個 NUMA）
- 或退 `topologyManagerPolicy=best-effort`

---

## 💡 CANCER #19 — `nvidia-smi` 在 pod 內看不到 GPU 💡

**症狀：** pod resource 拿到了，但 `nvidia-smi` 顯示 No devices。

**解法：**
- `nvidia-container-toolkit` 沒在 containerd 設好
- pod 沒帶 nvidia runtime class
- LD_LIBRARY_PATH 路徑被覆寫
- 看 GPU Operator validator log

---

## 💡 CANCER #20 — etcd 在大量 CRD 寫入時崩 💡

**症狀：** Network Operator apply 大堆 CRD 那一刻，apiserver 5xx。

**解法：** 控制 etcd 用 SSD（NVMe 最好）；CRD 分批 apply（chart pre-install hook → 再 apply CR）。

---

## 💡 CANCER #21 — Helm chart pull image 失敗（內網環境）💡

**解法：** 所有 image 預先 mirror 到內網 registry。values.yaml 每個 component 都改 `repository` 欄位。

---

## 💡 CANCER #22 — `nvidia-peermem` vs `nv_peer_mem` 舊版混用 💡

**症狀：** `lsmod` 同時看到兩個。

**解法：** 新版用 `nvidia-peermem`（內建 driver 包），舊的 `nv_peer_mem` 卸掉：
```bash
sudo rmmod nv_peer_mem
sudo apt purge nvidia-peer-memory-dkms
```

---

## 💡 CANCER #23 — B200 上 BAR 大小不夠 💡

**症狀：** dmesg `BAR 0: no space for [mem size ...]`

**解法：** BIOS 開 Above 4G + Resize BAR。沒得開 → 升 BIOS。

---

## 💡 CANCER #24 — DCGM exporter port 衝突 💡

**症狀：** dcgm-exporter CrashLoop，error `bind: address already in use`。

**解法：** 別人 9400 port 被佔，改 service port 或關掉內建。

---

## 💡 CANCER #25 — `kubectl drain` 把 daemonset evict 不掉 → 升級卡住 💡

**解法：** `--ignore-daemonsets --delete-emptydir-data`。

---

## 🔍 萬用排查順序（卡住了就照這個跑）

```bash
# 1. operator 自己的 log
kubectl -n nvidia-network-operator logs deploy/network-operator --tail=200
kubectl -n gpu-operator logs deploy/gpu-operator --tail=200

# 2. CR 狀態
kubectl get nicclusterpolicy -o yaml | yq '.status'
kubectl get clusterpolicy   -o yaml | yq '.status'

# 3. 每個 daemonset pod 的 log
for ds in $(kubectl -n nvidia-network-operator get ds -o name); do
  echo "=== $ds ==="
  kubectl -n nvidia-network-operator describe $ds | grep -A5 Events
done

# 4. node events
kubectl get events -A --sort-by='.lastTimestamp' | tail -50

# 5. host dmesg
ssh b200-worker-1 sudo dmesg -T | tail -100

# 6. driver / module
ssh b200-worker-1 'lsmod | grep -E "mlx5|nvidia"; ofed_info -s; nvidia-smi'
```

不會修就把上面全跑一遍貼給 NV。
