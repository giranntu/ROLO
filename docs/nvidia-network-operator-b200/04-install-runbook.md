# 04 — 安裝主流程 Runbook（6/1 當天逐行執行）

> 每一步都有「執行」「驗證」「卡住怎麼辦」三段。**不通過驗證，不准跳下一步。**
> 預期總時長：第一輪約 4 小時（不含網路 debug）。

---

## Step 0 — 開場（10 min）

```bash
# 切到 jump host / bastion
export KUBECONFIG=~/.kube/config-prod

kubectl cluster-info
kubectl get nodes -o wide
kubectl get ns
```

**判準：** apiserver 通、6 個 node Ready（B200 還 cordon 中）。
**卡住：** kubelet 連不上 → 看 `journalctl -u kubelet`，containerd socket、cgroup driver 最常見。

---

## Step 1 — 裝 NFD（5 min，已裝跳過）

```bash
helm repo add nfd https://kubernetes-sigs.github.io/node-feature-discovery/charts
helm repo update

helm upgrade --install nfd nfd/node-feature-discovery \
  -n nfd --create-namespace \
  --version 0.16.6 \
  --set master.config.extraLabelNs='{nvidia.com,mellanox.com}'
```

**驗證：**
```bash
kubectl -n nfd get pods
kubectl get node -o json | jq '.items[].metadata.labels' | grep -E '15b3|10de' | sort -u
```
**判準：** B200 node 上看到 `pci-15b3.present=true`、`pci-10de.present=true`。

**卡住：** NFD master 起不來 → 大概率是 PSA。給 ns 加 privileged label 重試。

---

## Step 2 — 裝 cert-manager（3 min）

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm upgrade --install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --version v1.15.3 \
  --set installCRDs=true
```

**驗證：**
```bash
kubectl -n cert-manager get pods
# 三個 pod 全 Running
```

---

## Step 3 — uncordon B200，但先打 taint（5 min）

避免一般 workload 跑上來：

```bash
kubectl uncordon b200-worker-1
kubectl taint node b200-worker-1 nvidia.com/gpu=:NoSchedule --overwrite
kubectl label node b200-worker-1 \
  node-role.kubernetes.io/gpu-worker=true \
  nvidia.com/gpu.product=B200 \
  --overwrite
```

---

## Step 4 — 裝 GPU Operator（20 min）

**先決：** Host 上**不要**自己裝 nvidia driver，由 operator 管。

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update

# 看 NV 建議的 chart 版本
helm search repo nvidia/gpu-operator --versions | head
```

`gpu-operator-values.yaml`：

```yaml
operator:
  defaultRuntime: containerd
  cleanupCRD: false

driver:
  enabled: true
  version: "570.86.10"        # 改成 NV 推薦
  rdma:
    enabled: true             # ★ peermem 自動載
    useHostMofed: true        # ★ 我們用 host DOCA-OFED 模式
  upgradePolicy:
    autoUpgrade: false

toolkit:
  enabled: true

devicePlugin:
  enabled: true
  config:
    name: ""
    default: ""

dcgmExporter:
  enabled: true

gfd:
  enabled: true

migManager:
  enabled: false              # B200 訓練不切 MIG

nodeStatusExporter:
  enabled: true

validator:
  plugin:
    env:
      - name: WITH_WORKLOAD
        value: "true"

# 跟 Network Operator 整合的關鍵
mig:
  strategy: single
```

> **關鍵兩行：** `driver.rdma.enabled: true` + `driver.rdma.useHostMofed: true`
> 第一個讓 operator 載 `nvidia-peermem`；第二個告訴它「host 已經有 DOCA-OFED 了，不要自己再裝一份 MOFED container」。

```bash
helm upgrade --install gpu-operator nvidia/gpu-operator \
  -n gpu-operator --create-namespace \
  --version v24.9.2 \
  -f gpu-operator-values.yaml
```

**驗證（重要）：**

```bash
# 1. 所有 component pod ready
kubectl -n gpu-operator get pods -w
# nvidia-driver-daemonset 起來最慢，3~5 分鐘

# 2. driver 載入成功
kubectl -n gpu-operator exec -it nvidia-driver-daemonset-xxxxx -- nvidia-smi

# 3. peermem 載入
kubectl debug node/b200-worker-1 -it --image=ubuntu:24.04 -- chroot /host lsmod | grep -E 'nvidia_peermem|nvidia'

# 4. node 上看到 GPU resource
kubectl describe node b200-worker-1 | grep -E 'nvidia.com/gpu|rdma'
# 期望：nvidia.com/gpu: 8

# 5. validator 跑過
kubectl -n gpu-operator logs nvidia-cuda-validator-xxxxx
kubectl -n gpu-operator logs nvidia-operator-validator-xxxxx
```

**判準：** `nvidia.com/gpu: 8` + `nvidia_peermem` 載入 + validator 全綠。

**卡住：**
- driver-daemonset CrashLoop → 99% 是 kernel header / mismatch / secure boot。看 pod log + `dmesg` on host。
- peermem 沒載 → `useHostMofed` 跟 host 實際狀態不一致。重看 `02-pre-flight-checklist.md` B4。
- `nvidia.com/gpu: 0` → device plugin pod 沒在 node 上 / NFD label 沒對齊 / containerd runtime 還沒切 nvidia。

---

## Step 5 — 裝 Network Operator（10 min）

**先 CRDs：**

```bash
helm pull nvidia/network-operator --version v24.10.0 --untar
# 把 crds/ 拿出來先 apply（避免 helm hook 在某些環境跑不過）
kubectl apply -f ./network-operator/crds/
```

**接著 operator 本體（先不部署 NicClusterPolicy）：**

`network-operator-values.yaml`：

```yaml
nfd:
  enabled: false              # 我們已經自己裝了，這裡關掉

sriovNetworkOperator:
  enabled: false              # 我們用 RDMA Shared，不啟用 SR-IOV operator

operator:
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule

# 不在 chart values 裡定義 nicClusterPolicySpec，
# 我們用獨立 CR 套，方便 step-by-step。
deployCR: false
```

```bash
helm upgrade --install network-operator nvidia/network-operator \
  -n nvidia-network-operator --create-namespace \
  --version v24.10.0 \
  -f network-operator-values.yaml
```

**驗證：**
```bash
kubectl -n nvidia-network-operator get pods
# network-operator-xxxxx 應該 Running 1/1

kubectl get crds | grep mellanox
# 應看到 nicclusterpolicies / macvlannetworks / hostdevicenetworks
# / ipoibnetworks / nvipam.nvidia.com 系列
```

---

## Step 6 — 套 NicClusterPolicy CR（B200 上的真正工作）

**這是核心。** 完整 manifest 在 `05-values-yaml-templates.md`。RoCE 版本精簡示意：

```yaml
apiVersion: mellanox.com/v1alpha1
kind: NicClusterPolicy
metadata:
  name: nic-cluster-policy
spec:
  # 我們 host 上已有 DOCA-OFED，所以不部署 OFED driver container
  # ofedDriver: 整段不寫

  rdmaSharedDevicePlugin:
    image: k8s-rdma-shared-dev-plugin
    repository: ghcr.io/mellanox
    version: v1.5.2
    config: |
      {
        "configList": [
          {
            "resourceName": "rdma_shared_device_a",
            "rdmaHcaMax": 63,
            "selectors": {
              "vendors": ["15b3"],
              "deviceIDs": ["1021"],
              "ifNames": ["ens6f0np0","ens6f1np0","ens7f0np0","ens7f1np0",
                          "ens8f0np0","ens8f1np0","ens9f0np0","ens9f1np0"]
            }
          }
        ]
      }

  secondaryNetwork:
    multus:
      image: multus-cni
      repository: ghcr.io/k8snetworkplumbingwg
      version: v4.1.0
    cniPlugins:
      image: plugins
      repository: ghcr.io/k8snetworkplumbingwg
      version: v1.5.1
    ipamPlugin:
      image: whereabouts
      repository: ghcr.io/k8snetworkplumbingwg
      version: v0.7.0

  nvIpam:
    image: nvidia-k8s-ipam
    repository: ghcr.io/mellanox
    version: v0.2.0
    enableWebhook: false

  nicFeatureDiscovery:
    image: nic-feature-discovery
    repository: ghcr.io/mellanox
    version: v0.0.1
```

```bash
kubectl apply -f nic-cluster-policy.yaml
```

**驗證（按順序）：**

```bash
# 1. CR Ready
kubectl get nicclusterpolicy nic-cluster-policy -o yaml | yq '.status'
# 期望：state: ready, appliedStates 全部 ready

# 2. DaemonSet 上 B200 node
kubectl -n nvidia-network-operator get pods -o wide | grep b200-worker-1
# 應看到：rdma-shared-dp-ds, kube-multus-ds, cni-plugins-ds, whereabouts,
#         nv-ipam-node, nic-feature-discovery

# 3. RDMA resource expose 出來
kubectl describe node b200-worker-1 | grep -E 'rdma/'
# 期望：rdma/rdma_shared_device_a: 63

# 4. NIC feature labels
kubectl get node b200-worker-1 -o json | jq '.metadata.labels' | grep mellanox
# 應看到一堆 NIC capability label
```

**卡住：**
- daemonset 沒上 node：node selector / NFD label / taint toleration 三選一沒對齊。
- rdma/ resource = 0：`ifNames` 寫錯，或 host 上看不到 device。`ls /sys/class/infiniband/` 對照。

---

## Step 7 — 定義第二網路（NetworkAttachmentDefinition）

`nad-roce-shared.yaml`：

```yaml
apiVersion: nv-ipam.nvidia.com/v1alpha1
kind: IPPool
metadata:
  name: pool-rdma
  namespace: nvidia-network-operator
spec:
  subnet: 192.168.100.0/22
  perNodeBlockSize: 64
  gateway: 192.168.100.1
---
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: rdma-net
  namespace: default
  annotations:
    k8s.v1.cni.cncf.io/resourceName: rdma/rdma_shared_device_a
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "rdma-net",
      "type": "macvlan",
      "master": "ens6f0np0",
      "mode": "bridge",
      "mtu": 9000,
      "ipam": {
        "type": "nv-ipam",
        "poolName": "pool-rdma"
      }
    }
```

```bash
kubectl apply -f nad-roce-shared.yaml
```

**驗證：**
```bash
kubectl get net-attach-def
kubectl get ippool -n nvidia-network-operator
```

---

## Step 8 — 起測試 Pod（GDR / IB perftest）

`test-pod-rdma.yaml`：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rdma-test-a
  annotations:
    k8s.v1.cni.cncf.io/networks: rdma-net
spec:
  nodeName: b200-worker-1
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
  restartPolicy: Never
  containers:
  - name: tester
    image: nvcr.io/nvidia/pytorch:24.10-py3
    securityContext:
      capabilities:
        add: ["IPC_LOCK"]
    command: ["sleep","infinity"]
    resources:
      limits:
        nvidia.com/gpu: 1
        rdma/rdma_shared_device_a: 1
      requests:
        nvidia.com/gpu: 1
        rdma/rdma_shared_device_a: 1
```

> ⚠️ 只有一台 B200，**單機 GDR loop-back** 沒意義。要兩台才能跑 `ib_write_bw` peer-to-peer。
> 如果 cowork 只有 1 台 B200：
>   - 找一台 CPU worker 也插 CX-7 暫時當 peer（最理想）
>   - 否則只能驗「pod 拿到 rdma resource」「ibv_devinfo 跑得起來」「nccl-test 在同一台 B200 跨 GPU 跑」

```bash
kubectl apply -f test-pod-rdma.yaml
kubectl exec -it rdma-test-a -- bash

# 容器內：
ibv_devinfo
ip a               # 看到 net1 帶有 192.168.x.x
ucx_info -d
nvidia-smi
```

**判準：** `ibv_devinfo` 看到至少一個 `mlx5` device，state ACTIVE，port 1 ACTIVE_RATE 400 Gb/s。

---

## Step 9 — NCCL all_reduce 驗收（單機 8-GPU）

```bash
kubectl exec -it rdma-test-a -- bash
cd /opt
git clone https://github.com/NVIDIA/nccl-tests.git
cd nccl-tests && make MPI=0
NCCL_DEBUG=INFO NCCL_IB_HCA=mlx5 ./build/all_reduce_perf -b 8 -e 8G -f 2 -g 8
```

**判準：**
- `NCCL INFO ... using [send/recv]_buffer over NET/IB` 行有出現
- `# busbw out-of-place` 在 1GB 以上時 > **300 GB/s**（B200 NVLink5 內部）
- 沒有 `NCCL WARN` / `failed to register memory`

**卡住：** 看 `07-known-pitfalls-cancer-list.md` NCCL 段。

---

## Step 10 — 兩台 B200（或 B200 + 有 CX-7 的 peer）跨機驗收

複製一份 pod 到第二台節點：

```bash
mpirun -np 16 -H b200-worker-1:8,peer-worker:8 \
  -mca pml ob1 -mca btl ^openib \
  -x NCCL_DEBUG=INFO \
  -x NCCL_IB_HCA=mlx5 \
  -x NCCL_IB_GID_INDEX=3 \
  -x NCCL_NET_GDR_LEVEL=PHB \
  ./all_reduce_perf -b 8 -e 8G -f 2 -g 1
```

**判準：** 跨機 busbw ≥ 線速的 85%（400G × 8 ≈ 320 GB/s 理論，實測 ≥ 270 GB/s 算過關）。

---

## Step 11 — 收尾

1. 拔掉 `nvidia.com/gpu=:NoSchedule` 的暫時 taint（如果你的 workload 都正常會帶 toleration）
2. 把所有 `kubectl apply -f` 的檔案進 Git
3. 全部 helm release 打 `helm get values <r> -n <ns> > release-values.yaml` 存底
4. `kubectl get nicclusterpolicy -o yaml > nicclusterpolicy.backup.yaml`
5. NV 窗口確認驗收後簽收

---

## 緊急回滾

```bash
kubectl delete nicclusterpolicy nic-cluster-policy
helm -n nvidia-network-operator uninstall network-operator
kubectl delete -f ./network-operator/crds/

# GPU Operator 不要輕易 uninstall（會 unload driver，trigger node reboot 才乾淨）
# 真要 rollback：
helm -n gpu-operator uninstall gpu-operator
# 然後重開 B200 node
```
