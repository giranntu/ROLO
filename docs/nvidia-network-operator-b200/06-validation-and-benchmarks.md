# 06 — 驗證與效能基準

> 沒過這份的驗收，不算裝完。NV 窗口簽收前要看到這裡的數字。

---

## L1. 集群層驗證（必過）

```bash
# 1. operator 全綠
kubectl -n gpu-operator get pods
kubectl -n nvidia-network-operator get pods

# 2. CR 狀態
kubectl get nicclusterpolicy nic-cluster-policy -o jsonpath='{.status.state}'
# 期望：ready

# 3. node resource
kubectl get node b200-worker-1 -o jsonpath='{.status.allocatable}' | jq
# 必要 key：
#   nvidia.com/gpu: "8"
#   rdma/rdma_shared_device_a: "63"
#   hugepages-1Gi: 視 D6 設定
```

---

## L2. Host 層驗證

```bash
# B200 node 上跑
ssh b200-worker-1
sudo dmesg | grep -i -E 'mlx5|nvidia|peermem' | tail -30
lsmod | grep -E 'mlx5_core|mlx5_ib|nvidia_peermem|nvidia$'

# 預期看到：
#   mlx5_core, mlx5_ib (DOCA-OFED 版本)
#   nvidia, nvidia_uvm, nvidia_drm, nvidia_modeset, nvidia_peermem
```

```bash
# RDMA 介面狀態
ibstat
ibdev2netdev
rdma link
rdma statistic

# 期望：
#   每張 mlx5_X port 1 State: Active
#   Physical state: LinkUp
#   Rate: 400 Gb/sec
```

```bash
# NIC<->GPU 拓樸對齊
nvidia-smi topo -m
# 期望：每個 GPU 跟對應 NIC（mlx5_X）是 PIX 或 PXB，不要 SYS/NODE
```

---

## L3. Pod 內驗證

```bash
kubectl exec -it rdma-test-a -- bash
# 容器內：
ibv_devinfo                         # 看 device
ucx_info -d | head -50              # UCX 看到 GDR
nvidia-smi
ls /dev/infiniband                  # 必須有 uverbsX, issm, umad
cat /proc/driver/nvidia/gpus/*/information
```

**判準：**
- `ibv_devinfo` 至少看到 1 個 `mlx5_X`，state PORT_ACTIVE，max_msg_size 2GB
- `/dev/infiniband` 有 char device
- `IPC_LOCK` capability 有（pod spec 必須加 `capabilities: add: ["IPC_LOCK"]`）

---

## L4. perftest（兩台機器 P2P）

A 端（server）：
```bash
kubectl exec -it rdma-test-a -- bash
ib_write_bw -d mlx5_0 -F --report_gbits -D 30
```

B 端（client）：
```bash
kubectl exec -it rdma-test-b -- bash
ib_write_bw -d mlx5_0 -F --report_gbits -D 30 <A_pod_RDMA_IP>
```

**判準（CX-7 400G）：**
| Test | 通過門檻 |
|---|---|
| ib_write_bw | ≥ 380 Gbps |
| ib_read_bw | ≥ 370 Gbps |
| ib_write_lat (typical) | ≤ 2.5 µs |

低於門檻 → PFC/ECN/MTU/ACS 任一個沒設好。

---

## L5. GPUDirect RDMA 專用測試

```bash
# pod 內
git clone https://github.com/NVIDIA/gdrcopy.git
cd gdrcopy && make
./tests/sanity            # 不應有 error
./tests/copybw            # 帶寬約 25 GB/s（PCIe Gen5 x16 理論 64GB/s，sanity 用）
```

```bash
# perftest 帶 --use_cuda
ib_write_bw -d mlx5_0 --use_cuda=0 -F --report_gbits -D 30
# 或新版： --use_cuda=0 對應 GPU 0
```

**判準：** 用 `--use_cuda` 跑的帶寬要 ≥ 90% 不帶 GPU 的版本。差距大 = GDR 沒走通，回頭看 nvidia-peermem 是否載到 + ACS。

---

## L6. NCCL all_reduce（壓軸）

### L6.1 單機（8× B200）

```bash
NCCL_DEBUG=INFO \
NCCL_IB_HCA=mlx5 \
NCCL_NET_GDR_LEVEL=PHB \
./build/all_reduce_perf -b 8 -e 16G -f 2 -g 8
```

**判準：**

| size | 期望 busbw (B200, NVLink5 內) |
|---|---|
| 128MB | ≥ 350 GB/s |
| 1GB   | ≥ 380 GB/s |
| 8GB   | ≥ 400 GB/s |

NCCL log 必須看到：
```
NCCL INFO ... NET/IB : Using ... mlx5_X
NCCL INFO ... using NCCL_NET_GDR_READ ... [enabled]
```

### L6.2 雙機（2× node × 8 GPU = 16 ranks）

```bash
mpirun --allow-run-as-root -np 16 \
  -H b200-worker-1:8,peer-node:8 \
  -mca pml ob1 -mca btl ^openib -mca btl_tcp_if_include eth0 \
  -x NCCL_DEBUG=INFO \
  -x NCCL_IB_HCA=mlx5 \
  -x NCCL_IB_GID_INDEX=3 \
  -x NCCL_NET_GDR_LEVEL=PHB \
  -x NCCL_TOPO_FILE=/etc/nccl-topo.xml \
  ./build/all_reduce_perf -b 8 -e 8G -f 2 -g 1
```

**判準（跨機，8× 400G = 3.2Tbps）：**

| size | 期望 busbw |
|---|---|
| 1GB | ≥ 200 GB/s |
| 8GB | ≥ 280 GB/s |

> 跨機 busbw 受限於網路 fabric，**這個數字是檢驗 fabric 設定的金標準**。低於 200 GB/s = 你的 switch PFC/ECN 沒對。

---

## L7. DCGM / 持續性檢查

```bash
kubectl -n gpu-operator port-forward svc/nvidia-dcgm-exporter 9400:9400 &
curl -s localhost:9400/metrics | grep -E 'DCGM_FI_DEV_GPU_TEMP|DCGM_FI_PROF_NVLINK'

# 跑 nccl-test 同時看溫度
```

**判準：**
- GPU temp 跑 NCCL 期間 ≤ 80°C
- 沒有 `DCGM_FI_DEV_XID_ERRORS` > 0
- NVLink throughput counter 動

---

## L8. 長時間 soak（4 小時）

```bash
# 一直跑 all_reduce
for i in $(seq 1 480); do
  ./build/all_reduce_perf -b 1G -e 8G -f 2 -g 8 -n 50 -w 5 \
    >> /tmp/soak.log 2>&1
  sleep 5
done
```

**判準：**
- 4 小時沒任何 hang / NaN / XID error
- busbw 不退化（首 30 min 平均 vs 末 30 min 平均，差 < 5%）

---

## L9. 故意製造故障（chaos）

過了正常 case，**主動製造問題確認 operator 撐得住**：

1. `kubectl delete pod -n nvidia-network-operator <rdma-shared-dp-pod>` → 自動重生
2. `ip link set ens6f0np0 down && sleep 30 && ip link set ens6f0np0 up` → state 自動恢復
3. `kubectl drain b200-worker-1 --ignore-daemonsets` → daemonset 留下、其他 evict
4. 重開 B200 worker → 開機後 nicclusterpolicy 自動恢復，**5 分鐘內**所有 pod 重新 Running

過不了 #4 = production 上你的單一 GPU node 重開機要救 30 分鐘，不可接受。

---

## 驗收簽收表（給 NV 窗口簽）

| 編號 | 項目 | 通過 | 備註 |
|---|---|---|---|
| L1.1 | GPU Operator 全 pod Ready | ☐ | |
| L1.2 | Network Operator 全 pod Ready | ☐ | |
| L1.3 | NicClusterPolicy state=ready | ☐ | |
| L1.4 | node 看得到 `nvidia.com/gpu:8` + `rdma/...:63` | ☐ | |
| L2.1 | mlx5 / nvidia_peermem 載入 | ☐ | |
| L2.2 | 8 NIC port active @ 400Gbps | ☐ | |
| L2.3 | nvidia-smi topo PIX/PXB | ☐ | |
| L3.1 | Pod 內 ibv_devinfo OK | ☐ | |
| L4.1 | ib_write_bw ≥ 380 Gbps | ☐ | |
| L5.1 | --use_cuda perftest ≥ 90% | ☐ | |
| L6.1 | NCCL 單機 8GB busbw ≥ 400 GB/s | ☐ | |
| L6.2 | NCCL 跨機 8GB busbw ≥ 280 GB/s | ☐ | |
| L7.1 | DCGM 無 XID error | ☐ | |
| L8.1 | 4hr soak 通過 | ☐ | （可 cowork 後跑） |
| L9.4 | Reboot 5 min 內恢復 | ☐ | |

**14 項全綠 = 簽收。**
