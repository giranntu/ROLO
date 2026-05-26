# 09 — Escalation 路徑 與 Log Bundle 收集

> 出事不要慌、不要亂改。**先 snapshot 現場、再開 case**。

---

## 1. NV 對外的求助管道

| 等級 | 管道 | 用在 |
|---|---|---|
| L0 | 你方 PM ↔ NV TAM（你的客戶經理） | 一般 cowork、排人、要文件 |
| L1 | NV Enterprise Support Portal (https://enterprisesupport.nvidia.com) | 開 ticket，**有 contract** 才用 |
| L2 | NV NGC Forum / DevTalk | 沒 contract 的話，公開技術問題 |
| L3 | GitHub: NVIDIA/network-operator, NVIDIA/gpu-operator issues | 套件本身 bug |
| L4 | NV TAM 直接拉 product engineer（緊急 P0） | 客戶經理出馬 |

**如果你方有 NV NPN / NCP partner**：透過 partner 進 case **速度通常比直接開 ticket 快**。

---

## 2. 開 ticket 前 must-have

```bash
# 跑這個收集 bundle
mkdir -p /tmp/nv-bundle && cd /tmp/nv-bundle

# 集群整體
kubectl version              > version.txt
kubectl get nodes -o wide   > nodes.txt
kubectl get pods -A -o wide > pods.txt
kubectl get crds            > crds.txt
kubectl describe node b200-worker-1 > node-b200.txt

# operator 狀態
kubectl get nicclusterpolicy -o yaml > ncp.yaml
kubectl get clusterpolicy -o yaml    > cp.yaml
kubectl -n nvidia-network-operator get all -o wide > netop-all.txt
kubectl -n gpu-operator get all -o wide              > gpuop-all.txt

# operator log
kubectl -n nvidia-network-operator logs deploy/network-operator --tail=2000 > netop.log
kubectl -n gpu-operator logs deploy/gpu-operator --tail=2000 > gpuop.log

# 各 daemonset pod 在 B200 上的 log
for ns in nvidia-network-operator gpu-operator; do
  for p in $(kubectl -n $ns get pods -o name --field-selector spec.nodeName=b200-worker-1); do
    kubectl -n $ns logs $p --all-containers --tail=1000 > "${ns}_$(echo $p | tr / _).log"
  done
done

# CR 狀態
kubectl get ippool -A -o yaml > ippools.yaml
kubectl get net-attach-def -A -o yaml > nads.yaml

# Helm
helm -n nvidia-network-operator get values network-operator -o yaml > netop-values.yaml
helm -n gpu-operator get values gpu-operator -o yaml > gpuop-values.yaml

# events
kubectl get events -A --sort-by='.lastTimestamp' > events.txt
```

```bash
# 在 B200 node 上
ssh b200-worker-1 'sudo bash -s' <<'EOF' > host-info.txt
echo "=== uname ==="; uname -a
echo "=== os ==="; cat /etc/os-release
echo "=== kernel cmdline ==="; cat /proc/cmdline
echo "=== nvidia-smi ==="; nvidia-smi
echo "=== nvidia-smi topo ==="; nvidia-smi topo -m
echo "=== ofed_info ==="; ofed_info -s
echo "=== mst status ==="; mst status -v
echo "=== lspci 15b3 ==="; lspci -nn | grep 15b3
echo "=== lspci 10de ==="; lspci -nn | grep 10de
echo "=== lsmod ==="; lsmod | grep -E 'mlx5|nvidia|peermem|ib_'
echo "=== ip link ==="; ip -d link show
echo "=== ibstat ==="; ibstat
echo "=== ibdev2netdev ==="; ibdev2netdev
echo "=== ethtool driver ==="; for i in $(ls /sys/class/net/); do ethtool -i $i 2>/dev/null; done
echo "=== containerd ==="; containerd --version; cat /etc/containerd/config.toml
echo "=== kubelet ==="; cat /var/lib/kubelet/config.yaml
echo "=== dmesg(tail) ==="; dmesg -T | tail -300
EOF
```

打包：
```bash
cd /tmp && tar czf nv-bundle-$(date +%Y%m%d_%H%M).tar.gz nv-bundle/
```

把 tarball 給 NV。**不要只貼 screenshot**。

---

## 3. 進階：NV sosreport-like 工具

NV 自己也有 collection script，可以跟 NV 窗口要：
- `gpu-operator-must-gather` script
- `network-operator-must-gather` script
- DOCA 的 `bf_collect_logs.sh`（BF-3 才用）

如果他們提供，**信任他們的，蓋過上面手刻版**。

---

## 4. 嚴重度判定（給 PM 用）

| Severity | 定義 | 行動 |
|---|---|---|
| **S1 - Outage** | 整個 K8s 或 B200 node 不可用 | 立刻 escalate L4，全員 stop 其他事 |
| **S2 - Critical** | NCCL 跨機跑不動，但單機可 | 開 L1 ticket，cowork 持續，調 workaround |
| **S3 - Degraded** | 效能不達標但 functional | 開 L1 / L3 ticket，繼續主流程 |
| **S4 - Cosmetic** | log 警告但不影響 | 記下，事後再追 |

---

## 5. cowork 後 follow-up

cowork 結束不代表 case 結束。下面這些通常 cowork 當天不會完，要追：

- ☐ Soak 4hr / 24hr 結果
- ☐ 第二台 B200 到貨後跨機重測
- ☐ Production traffic 上線後第一週的 NCCL P99 latency
- ☐ NV 給的 NVBug ID 修復追蹤
- ☐ DOCA / GPU driver 下一個 LTS 升級計畫

**每週 sync 1 次跟 NV TAM，至少 4 週**。production 環境穩定前不要結案。

---

## 6. 聯絡資訊範本（填好放這）

| 角色 | 姓名 | 公司 | Email | Slack/Teams | 時差 |
|---|---|---|---|---|---|
| 你方 PM | | | | | TW |
| 你方主操作 | | | | | TW |
| 你方 Network | | | | | TW |
| NV TAM | | NVIDIA | | | |
| NV SA | | NVIDIA | | | |
| NV Support PM | | NVIDIA | | | |
| NV After-hours | | NVIDIA | | | |

cowork 前一週填好。
