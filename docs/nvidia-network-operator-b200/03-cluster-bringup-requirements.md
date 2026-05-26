# 03 — K8s 集群建置硬性要求

> 如果集群已經建好且符合下表，跳過。如果還沒建，**照這個建**，不要照網路教學亂混。

---

## 1. Topology

```
            ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
            │  master-1    │    │  master-2    │    │  master-3    │
            │ etcd + ctrl  │    │ etcd + ctrl  │    │ etcd + ctrl  │
            └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
                   └──────── kube-apiserver LB ────────────┘
                                     │
        ┌──────────┬──────────┬──────┴───────┐
        │          │          │              │
   ┌────┴────┐┌────┴────┐┌────┴────┐  ┌──────┴─────────┐
   │worker-1 ││worker-2 ││worker-3 │  │ b200-worker-1  │
   │  CPU    ││  CPU    ││  CPU    │  │  8× B200 GPU   │
   │         ││         ││         │  │  8× CX-7 NIC   │
   └─────────┘└─────────┘└─────────┘  └────────────────┘
```

apiserver 前面一定要 LB（kube-vip / HAProxy / 雲 LB）。**不要用 round-robin DNS**，B200 task 重啟的時候你會哭。

---

## 2. kubeadm 建議 init 設定

`kubeadm-config.yaml`：

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.31.4
controlPlaneEndpoint: "k8s-api.example.internal:6443"
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/12
  dnsDomain: cluster.local
apiServer:
  extraArgs:
    - name: feature-gates
      value: "TopologyManager=true,CPUManagerPolicyOptions=true"
controllerManager:
  extraArgs:
    - name: bind-address
      value: 0.0.0.0
scheduler:
  extraArgs:
    - name: bind-address
      value: 0.0.0.0
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    - name: cgroup-driver
      value: systemd
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
cpuManagerPolicy: static
cpuManagerPolicyOptions:
  full-pcpus-only: "true"
topologyManagerPolicy: single-numa-node
topologyManagerScope: container
reservedSystemCPUs: "0-3"
systemReserved:
  cpu: "500m"
  memory: "1Gi"
kubeReserved:
  cpu: "500m"
  memory: "1Gi"
featureGates:
  TopologyManager: true
  KubeletPodResources: true
maxPods: 250
```

> ⚠️ `cpuManagerPolicy: static` 一旦開了，**所有 pod 都 Guaranteed QoS 才能拿 exclusive CPU**。訓練 pod 必須寫好 `resources.requests == limits`。

---

## 3. containerd 設定（B200 node 額外要點）

`/etc/containerd/config.toml` 關鍵段：

```toml
version = 2

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"

[plugins."io.containerd.grpc.v1.cri".containerd]
  default_runtime_name = "nvidia"     # GPU Operator 部署後會改

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  runtime_type = "io.containerd.runc.v2"
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia]
  runtime_type = "io.containerd.runc.v2"
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.nvidia.options]
    BinaryName = "/usr/bin/nvidia-container-runtime"
    SystemdCgroup = true
```

`systemctl restart containerd` 之後 `crictl info | jq '.config.containerd.defaultRuntimeName'` 看一眼。

---

## 4. CNI Primary 選擇

| CNI | B200 場景優劣 |
|---|---|
| **Calico** | 成熟、好 debug、跟 Multus 相容良好。**首選。** |
| **Cilium** | 功能強、eBPF、但跟 Multus 整合要小心；訓練場景沒 benefit |
| Flannel | 別用 |
| Antrea | 也行，台灣較少人熟 |

**Calico 安裝快速版：**
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.2/manifests/tigera-operator.yaml
kubectl apply -f - <<EOF
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Disabled
    ipPools:
    - cidr: 10.244.0.0/16
      encapsulation: VXLANCrossSubnet
      natOutgoing: Enabled
      nodeSelector: all()
EOF
```

> 為什麼 `VXLANCrossSubnet`：管理面跨 leaf 也能跑；訓練 RDMA 走 secondary 介面，不會被 VXLAN 包。

---

## 5. NFD（Node Feature Discovery）

Network Operator chart 內建會幫你裝（`nfd.enabled=true`）。如果你想自己控版本，先裝：

```bash
helm repo add nfd https://kubernetes-sigs.github.io/node-feature-discovery/charts
helm install nfd nfd/node-feature-discovery -n nfd --create-namespace \
  --set master.config.extraLabelNs='{nvidia.com}' \
  --version 0.16.6
```

**判準：**
```bash
kubectl get node b200-worker-1 -o json | jq '.metadata.labels' | grep -E 'pci-15b3|pci-10de'
```
看到 `feature.node.kubernetes.io/pci-15b3.present=true`（Mellanox）跟 `pci-10de.present=true`（NVIDIA）。

---

## 6. RBAC / PSA

Network Operator 跟 GPU Operator 都需要 **privileged** namespace。

```bash
kubectl create ns nvidia-network-operator
kubectl label ns nvidia-network-operator \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/audit=privileged \
  pod-security.kubernetes.io/warn=privileged

kubectl create ns gpu-operator
kubectl label ns gpu-operator \
  pod-security.kubernetes.io/enforce=privileged
```

漏這步 → operator pod 起不來，error message 又長又難讀。

---

## 7. Image Registry

集群在內網的話，先 mirror：
- `nvcr.io/nvidia/cloud-native/*`
- `nvcr.io/nvidia/mellanox/*`
- `nvcr.io/nvstaging/*`（NV beta 偶爾用到）
- `ghcr.io/k8snetworkplumbingwg/*`（Multus、Whereabouts、SR-IOV）

**ngc cli + skopeo** sync 過去，values.yaml 把 image repo 全部改成內網。

---

## 8. 預驗收

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl top nodes
kubectl get crds | wc -l   # 純 K8s 應該 ~70 左右，沒有奇怪殘留
```

OK 之後才走下一份。
