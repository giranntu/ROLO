# 05 — values.yaml 模板（RoCE / IB 雙版本，逐行註解）

> 這份是給 cowork 當天直接拿來改的範本。**所有 `# TODO:` 標記都要在 apply 前填掉**。
> 版本標記為 v24.10 系列，cowork 前跟 NV 確認最新 stable。

---

## Helm chart 結構速查

`nvidia/network-operator` chart 主要 values 區塊：

```
operator.*                # operator deployment 本體
nfd.enabled               # 內建 NFD（建議獨立裝 = false）
sriovNetworkOperator.*    # SR-IOV operator（用 RDMA Shared 模式 = false）
deployCR                  # 是否由 chart 直接部署 NicClusterPolicy
nicClusterPolicy.*        # 如果 deployCR=true，這裡寫 CR spec

# 重要：v24.x 之後，建議 deployCR=false，獨立 apply CR。
# 因為 helm upgrade 跟 CR 狀態管理混在一起會出意外。
```

---

## A. Network Operator chart values.yaml（RoCE 用，host DOCA-OFED 模式）

```yaml
# network-operator-values.yaml
nfd:
  enabled: false        # 已在 step 1 獨立裝

sriovNetworkOperator:
  enabled: false        # 訓練場景用 RDMA Shared

upgradeCRDs: true

operator:
  repository: nvcr.io/nvidia/cloud-native
  image: network-operator
  tag: ""               # 用 chart 預設，不要鎖
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: node-role.kubernetes.io/control-plane
            operator: DoesNotExist     # operator 不跑在 master
  resources:
    requests:
      cpu: 100m
      memory: 200Mi

deployCR: false         # ★ 重要：CR 獨立 apply
```

---

## B. NicClusterPolicy CR（RoCEv2 + RDMA Shared + Multus + NV-IPAM）

**這是主菜。** 檔名建議 `nic-cluster-policy.roce.yaml`。

```yaml
apiVersion: mellanox.com/v1alpha1
kind: NicClusterPolicy
metadata:
  name: nic-cluster-policy   # 全集群只能一份，名字固定
spec:

  # ──────────────────────────────────────────────────────────────
  # 1) OFED Driver
  #    Host 已裝 DOCA-OFED → 整段不寫（或 image 留空 + deploy 邏輯關閉）
  #    若要用 container driver，取消下面註解並把 host 那邊 purge 乾淨
  # ──────────────────────────────────────────────────────────────
  # ofedDriver:
  #   image: doca-driver
  #   repository: nvcr.io/nvidia/mellanox
  #   version: 25.04-0.6.1.0   # TODO: 跟 NV 確認當週版本
  #   startupProbe:
  #     initialDelaySeconds: 10
  #     periodSeconds: 20
  #   livenessProbe:
  #     initialDelaySeconds: 30
  #     periodSeconds: 30
  #   readinessProbe:
  #     initialDelaySeconds: 10
  #     periodSeconds: 30
  #   env:
  #     - name: UNLOAD_STORAGE_MODULES
  #       value: "true"
  #     - name: RESTORE_DRIVER_ON_POD_TERMINATION
  #       value: "true"
  #     - name: CREATE_IFNAMES_UDEV
  #       value: "true"
  #   upgradePolicy:
  #     autoUpgrade: true
  #     maxParallelUpgrades: 1
  #     drain:
  #       enable: true
  #       force: false
  #       podSelector: ""
  #       timeoutSeconds: 300
  #       deleteEmptyDir: false

  # ──────────────────────────────────────────────────────────────
  # 2) RDMA Shared Device Plugin
  #    每張 NIC 一個 device，多 pod 共享 HCA。
  # ──────────────────────────────────────────────────────────────
  rdmaSharedDevicePlugin:
    image: k8s-rdma-shared-dev-plugin
    repository: ghcr.io/mellanox
    version: v1.5.2           # TODO: 確認最新
    # 重點 config：B200 host 8 張 CX-7 全包進來
    config: |
      {
        "configList": [
          {
            "resourceName": "rdma_shared_device_a",
            "rdmaHcaMax": 63,
            "selectors": {
              "vendors": ["15b3"],
              "deviceIDs": ["1021"],
              "ifNames": [
                "ens6f0np0","ens6f1np0",
                "ens7f0np0","ens7f1np0",
                "ens8f0np0","ens8f1np0",
                "ens9f0np0","ens9f1np0"
              ]
            }
          }
        ]
      }
    # 註：ifNames 必須跟 `ip link` 上顯示的一致。
    # B200 reference 板 8 NIC 通常是 ens6/7/8/9 的 dual-port。
    # 若不同主機名字不一樣，改成用 vendors+deviceIDs filter（範例上方已包含），
    # 然後把 ifNames 刪掉，讓 plugin 自動抓。

  # ──────────────────────────────────────────────────────────────
  # 3) Secondary Network: Multus + CNI plugins + Whereabouts (備援)
  #    主要 IPAM 用 NV-IPAM（下方），whereabouts 留著當 fallback。
  # ──────────────────────────────────────────────────────────────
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
    # ipoib:           # 走 Ethernet/RoCE 不需要
    #   image: ipoib-cni
    #   repository: ghcr.io/mellanox
    #   version: v1.2.0

  # ──────────────────────────────────────────────────────────────
  # 4) NV-IPAM（推薦使用）
  # ──────────────────────────────────────────────────────────────
  nvIpam:
    image: nvidia-k8s-ipam
    repository: ghcr.io/mellanox
    version: v0.2.0           # TODO: 確認最新
    enableWebhook: false      # 自架環境先關，要 webhook 需 cert-manager 接好

  # ──────────────────────────────────────────────────────────────
  # 5) NIC Feature Discovery（補 NFD 看不出來的 NIC 特性）
  # ──────────────────────────────────────────────────────────────
  nicFeatureDiscovery:
    image: nic-feature-discovery
    repository: ghcr.io/mellanox
    version: v0.0.1           # TODO: 確認最新

  # ──────────────────────────────────────────────────────────────
  # 6) DOCA Telemetry（可選）
  # ──────────────────────────────────────────────────────────────
  # docaTelemetryService:
  #   image: doca_telemetry
  #   repository: nvcr.io/nvidia/doca
  #   version: 1.16.5-doca2.6.0-host

  # ──────────────────────────────────────────────────────────────
  # 7) IB Kubernetes（InfiniBand 才需要，RoCE 不寫）
  # ──────────────────────────────────────────────────────────────
  # ibKubernetes:
  #   image: ib-kubernetes
  #   repository: ghcr.io/mellanox
  #   version: v1.0.3
  #   pKeyGUIDPoolRangeStart: "02:00:00:00:00:00:00:00"
  #   pKeyGUIDPoolRangeEnd:   "02:00:00:00:00:00:FF:FF"
  #   ufmSecret: ufm-secret    # 需要先建 secret

  # ──────────────────────────────────────────────────────────────
  # 8) Node Affinity for NicClusterPolicy 部署目標
  # ──────────────────────────────────────────────────────────────
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: feature.node.kubernetes.io/pci-15b3.present
          operator: In
          values: ["true"]

  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
```

---

## C. NicClusterPolicy CR（InfiniBand 版差異）

如果決定走 IB：

1. 把 `rdmaSharedDevicePlugin.config` 的 `deviceIDs` 改成 IB 對應的 device ID（CX-7 IB 是 `1021`，跟 ETH 一樣，靠 `linkTypes` 區分）：
   ```json
   "selectors": {
     "vendors": ["15b3"],
     "linkTypes": ["infiniband"]
   }
   ```
2. 加上 `ibKubernetes`（要 UFM secret）：
   ```yaml
   ibKubernetes:
     image: ib-kubernetes
     repository: ghcr.io/mellanox
     version: v1.0.3
     pKeyGUIDPoolRangeStart: "02:00:00:00:00:00:00:00"
     pKeyGUIDPoolRangeEnd:   "02:00:00:00:00:00:FF:FF"
     ufmSecret: ib-kubernetes-ufm-secret
   ```
3. 加 IPoIB CNI：
   ```yaml
   secondaryNetwork:
     ipoib:
       image: ipoib-cni
       repository: ghcr.io/mellanox
       version: v1.2.0
   ```
4. NetworkAttachmentDefinition 用 IPoIB 或 host-device，不是 macvlan。

---

## D. NetworkAttachmentDefinition + IPPool（RoCE）

```yaml
# nad-rdma.yaml
apiVersion: nv-ipam.nvidia.com/v1alpha1
kind: IPPool
metadata:
  name: rdma-pool
  namespace: nvidia-network-operator
spec:
  subnet: 192.168.100.0/22         # TODO: 跟 networking team 對齊
  perNodeBlockSize: 64
  gateway: 192.168.100.1
  exclusions:
    - startIP: 192.168.100.1
      endIP:   192.168.100.10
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
        "poolName": "rdma-pool"
      }
    }
```

> 如果要每張 NIC 一個 NAD（rail-optimized），複製 8 份，`master` 改成對應 ifname、`name` 改 rdma-net-0..7、IPPool 切 8 個 /24 subnet。

---

## E. GPU Operator values.yaml（搭配 Network Operator 的關鍵欄位）

```yaml
# gpu-operator-values.yaml
operator:
  defaultRuntime: containerd

driver:
  enabled: true
  version: "570.86.10"      # TODO: 跟 NV 對齊
  rdma:
    enabled: true           # ★ 載入 nvidia-peermem
    useHostMofed: true      # ★ host 已裝 DOCA-OFED
  upgradePolicy:
    autoUpgrade: false

toolkit:
  enabled: true
  installDir: /usr/local/nvidia

devicePlugin:
  enabled: true

dcgmExporter:
  enabled: true
  serviceMonitor:
    enabled: true           # 有 Prometheus 才開

gfd:
  enabled: true             # GPU Feature Discovery

migManager:
  enabled: false            # B200 訓練不切

nodeStatusExporter:
  enabled: true

validator:
  plugin:
    env:
      - name: WITH_WORKLOAD
        value: "true"

ccManager:
  enabled: false            # Confidential Computing 不需要

vfioManager:
  enabled: false

sandboxWorkloads:
  enabled: false
```

---

## F. 完整檔案清單（cowork 當天進到 Git）

```
ops/
└── nv-network-operator/
    ├── 00-namespaces.yaml
    ├── 01-helm-values/
    │   ├── nfd-values.yaml
    │   ├── cert-manager-values.yaml
    │   ├── gpu-operator-values.yaml
    │   └── network-operator-values.yaml
    ├── 02-crs/
    │   ├── nic-cluster-policy.roce.yaml
    │   ├── ippool-rdma.yaml
    │   └── nad-rdma.yaml
    ├── 03-tests/
    │   ├── pod-rdma-test-a.yaml
    │   ├── pod-rdma-test-b.yaml
    │   └── job-nccl-allreduce.yaml
    └── README.md
```

**全部 GitOps 化**，不要用 `kubectl edit` 改線上。任何手改都要寫回 Git。
