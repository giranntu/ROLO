# 08 — Cowork 當天 Playbook（6/1–6/2 小時級時程）

> 不是專案管理表，是執行手冊。每個時段有「主操作員」「副手」「NV 角色」「明確產出」。
> 6/1 主目標：裝完 + 單機驗收。6/2 主目標：跨機驗收 + soak + 文件交付。

---

## 角色定義

| 角色 | 職責 |
|---|---|
| **Driver（主機操作員）** | 你方 1 人，全程操作 K8s/host，share screen |
| **Navigator** | 你方 1 人，照 runbook 對指令、記筆記、計時 |
| **Network Eng** | 你方 1 人，random 進來救 switch / cabling |
| **NV TAM / SA** | NV 主窗口，看畫面、給 input、open ticket |
| **NV Engineer (on-call)** | NV 後援，遇到 known bug 接案 |
| **PM** | 你方 1 人，主持會議、控時、escalate |

**Screen share 工具**：Zoom / Teams 都行，**確認 NV 端可看到 terminal 字夠大**。

---

## 6/1 (Day 1)

### 09:00–09:30  ｜ Kickoff（PM + 全員）

- 過 `00-README.md` 章節 2「目標叢集規格」一遍，全員 acknowledge
- 過 `01-architecture-decisions.md` 的 D1–D7 抉擇紀錄
- 過 `02-pre-flight-checklist.md` 的勾選表（**任何一項沒過，現場補完才能往下**）
- 確認今日 stop criteria：單機 NCCL 8GB busbw ≥ 350 GB/s

### 09:30–10:00  ｜ Pre-flight 補驗（Driver + Navigator）

逐項跑：
```bash
# 在 jump host
kubectl get nodes -o wide
kubectl version
helm version

# 在 b200-worker-1
ssh b200-worker-1
uname -r
ofed_info -s
nvidia-smi || echo "no driver yet (預期)"
mst status -v
mlxconfig -d /dev/mst/mt4129_pciconf0 query | grep -E 'SRIOV|LINK_TYPE'
lspci -vvv | grep -i acs | head -5
nvidia-smi topo -m 2>/dev/null || ls /sys/class/infiniband/
```

如有問題 → 暫停主流程，先補。

### 10:00–10:30  ｜ NFD / cert-manager / namespace

照 `04-install-runbook.md` Step 1 ~ Step 3。

### 10:30–12:00  ｜ GPU Operator

照 `04-install-runbook.md` Step 4。
- 預期 driver-daemonset build module 約 5–10 分鐘
- 同步準備午餐，**driver 上來之前不要去吃**
- driver Ready 後立刻：
  - `nvidia-smi`
  - `lsmod | grep peermem`
  - validator log

**Stop criteria：** `nvidia.com/gpu: 8` + peermem 載入 + validator 綠。

### 12:00–13:00  ｜ 午餐 + 階段檢討（PM 主持）

- 上半場有沒有 deviation？
- 下半場風險預警
- NV 是否需要 escalation？

### 13:00–14:30  ｜ Network Operator + CRDs

照 `04-install-runbook.md` Step 5 + Step 6。

**這段最容易出狀況的地方：**
1. CRDs apply 後 helm install 必須等 CRDs ready（30秒）
2. NicClusterPolicy apply 後**先看 events**，不要一直 watch pod
3. daemonset 沒上 node → 看 node label / taint / nodeSelector

### 14:30–15:30  ｜ NAD + Pod 起來

照 `04-install-runbook.md` Step 7 + Step 8。
- IPPool / NAD apply
- 起 `rdma-test-a` pod
- 容器內 `ibv_devinfo` / `ip a` 驗證

### 15:30–16:30  ｜ 單機 NCCL 驗收

照 `06-validation-and-benchmarks.md` L6.1。
- 跑 nccl-tests
- 紀錄 busbw 數字 + log
- **過 350 GB/s 才算 Day 1 完成**

如沒過：開 `07-known-pitfalls-cancer-list.md`，按優先順序排查。

### 16:30–17:00  ｜ Day 1 收尾

- 把今天所有 apply 過的檔案 commit 到 Git
- helm release values dump
- 寫今日 daily report（兩段：完成 / 待處理）
- 跟 NV 確認 Day 2 議程

**Stop criteria（Day 1 整體）：**
- ☐ NCCL 單機 8GB busbw ≥ 350 GB/s
- ☐ 沒有 unresolved P0 bug
- ☐ 所有 apply 內容已進 Git

---

## 6/2 (Day 2)

### 09:00–09:30  ｜ Day 1 回顧 + Day 2 計畫

- 過 Day 1 stop criteria
- 過 Day 2 目標：跨機 NCCL + chaos + soak

### 09:30–11:30  ｜ 跨機驗證

需要 peer node：
- 最佳：第二台 B200（如果只有 1 台 B200，跳到 sub-task）
- 次佳：CPU worker + CX-7 NIC 暫時當 peer
- 沒得測：先設 mocked test，把跨機 case 列為「待第二台 B200 到貨後補測」（**這要 PM 跟客戶說明清楚**）

照 `06-validation-and-benchmarks.md` L4 / L5 / L6.2。

**Stop criteria：** ib_write_bw ≥ 380 Gbps，NCCL 跨機 8GB busbw ≥ 280 GB/s。

### 11:30–12:30  ｜ Chaos 測試

照 `06-validation-and-benchmarks.md` L9。
- 殺 daemonset pod → 自動 recover
- NIC down → recover
- node reboot → 5 min 內全恢復

### 12:30–13:30  ｜ 午餐

### 13:30–15:00  ｜ Soak + 監控接入

- 啟動 4 小時 soak（背景跑）
- 把 DCGM exporter 接到 Prometheus / Grafana
- 設好 alert：XID error / NIC down / 帶寬退化

### 15:00–16:00  ｜ Handover 文件

- 更新本 runbook 為「實際版」：寫入版本、實際遇到的問題、解法
- 列出未完成事項與 ETA
- 列出 NV 內部 ticket / NVBug ID（如果有）
- 列出 known limitations

### 16:00–17:00  ｜ 驗收會議

照 `06-validation-and-benchmarks.md` 簽收表，逐項過。
- 全綠 → 簽收
- 有 yellow → 列入 follow-up，agreed by NV + 你方 PM
- 有 red → 不簽，escalate

---

## 通用紀律（兩天都適用）

### Rule 1: 一個人改、其他人看

K8s cluster 同時兩個人 `kubectl apply` 會打架。**只有 Driver 動手**。

### Rule 2: 每 30 分鐘 snapshot 一次

```bash
kubectl get all -A > /tmp/snapshot-$(date +%H%M).txt
kubectl get crds > /tmp/crds-$(date +%H%M).txt
kubectl get nicclusterpolicy -o yaml > /tmp/ncp-$(date +%H%M).yaml
```
**出事好回溯**。

### Rule 3: 任何手改要立刻寫進 Git

不要先口頭說「我先測一下」然後忘了 commit。**測 OK 馬上 commit，測不 OK 馬上 revert。**

### Rule 4: NV 給的指令也要過你的 review

不要被權威壓著直接執行 `rm -rf /var/lib/kubelet/...`。確認影響範圍才 enter。

### Rule 5: 沒過驗收不要催收尾

PM 控時間是好事，但 6/2 16:00 沒過驗收，**寧可延到 6/3，也不要簽**。

---

## 應急方案

| 事件 | 應對 |
|---|---|
| NV 主窗口臨時請假 | PM 即刻找 NV 二窗，並 escalate 到 NV PM/SE manager |
| B200 機器突然 down | 切到 dry-run 模式，繼續驗 operator 行為；hardware vendor 通知 |
| Switch 設定改不下去（網管 team 缺席） | 暫退到「同 leaf 內 single-rack」驗證，跨 leaf 列待測 |
| 集群已經被改髒 | 走 `04-install-runbook.md` 緊急回滾 → 重來。**比硬救快。** |
| Network 中斷（外網斷） | 內網 mirror 必須 ready；事前已備 image，今天進度不停 |

---

## 交付清單

Day 2 結束時，PM 收齊以下：

- ☐ 本 runbook 更新版（commit hash 記錄）
- ☐ 所有 Helm values.yaml（含註解）
- ☐ 所有 K8s manifest（CR + NAD + IPPool + Test Pod）
- ☐ `06-validation-and-benchmarks.md` 簽收表（NV + PM 雙簽）
- ☐ NCCL 測試 log（單機 / 跨機）
- ☐ 監控 dashboard 截圖
- ☐ known issue & follow-up list
- ☐ 下次 review meeting 排程
