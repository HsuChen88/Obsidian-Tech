# ArgoCD — Kubernetes GitOps CD 工具

> **學習目標**：理解 GitOps 的核心理念，能夠說明 ArgoCD 的運作原理、Application 的三種 Sync 狀態，並了解 ArgoCD 在 CI/CD 流程中的定位。

**相關筆記**：[[Kubernetes]] | [[Helm]] | [[Github Actions]] | [[Jenkins]]

---

## 一、什麼是 GitOps？

> **一句話定義**：**Git 是唯一事實來源（Single Source of Truth）**。

GitOps 的核心理念：

> **白話比喻**：傳統部署是「工程師打電話告訴工廠要生產什麼」（指令式），GitOps 是「工廠永遠自動對照設計圖生產，設計圖有變化就自動更新」（宣告式）。

| 傳統 CD（Push-based） | GitOps（Pull-based） |
|---------------------|---------------------|
| CI pipeline 直接 `kubectl apply` 到 K8s | CI pipeline 只更新 Git repo 的設定 |
| 部署動作從外部推送 | K8s 內的 Agent 自己從 Git 拉設定 |
| K8s 的存取權限給 CI/CD 系統 | K8s 的存取權限留在叢集內部 |
| 環境的真實狀態可能與 Git 不一致 | 環境**永遠**與 Git 保持一致 |

### GitOps 的四個原則

1. **宣告式**（Declarative）：用 yaml 描述「期望狀態」，不是「操作步驟」
2. **版本化**（Versioned）：所有設定存在 Git，有完整歷史紀錄
3. **自動拉取**（Pulled automatically）：系統自動偵測 Git 變更並同步
4. **持續調和**（Continuously reconciled）：系統持續確保實際狀態與 Git 一致

---

## 二、什麼是 ArgoCD？

> **比喻**：ArgoCD 是一個**駐守在 K8s 叢集裡的值班員**，它的工作就是：
> - 盯著你的 Git repo
> - 叢集現在的樣子（實際狀態）和 Git 裡說的（期望狀態）一比較
> - 有差異就自動同步（或提醒你）

ArgoCD 是 CNCF 畢業的 **Kubernetes-native GitOps CD 工具**。

```
Git Repo（期望狀態）
    │
    │  ArgoCD 持續監控差異
    │
    ↓
Kubernetes Cluster（實際狀態）
```

---

## 三、ArgoCD 在 CI/CD 中的定位

> **關鍵分工**：CI 負責「把程式變成 Image」，CD（ArgoCD）負責「把 Image 部署到 K8s」。

```
開發者 push code
    │
    ↓
GitHub Actions / Jenkins（CI）
    ├── 跑測試
    ├── docker build → push Image（如 :abc1234）
    └── 更新 Git 設定 repo（把 image.tag 改成 abc1234）
                │
                │（Git repo 變了）
                ↓
           ArgoCD 偵測到差異
                │
                ↓
           自動 sync 到 K8s（kubectl apply）
                │
                ↓
           新版本的 Pod 跑起來
```

> [!note] 為什麼要分開？
> CI pipeline 不直接操作 K8s，而是改 Git。這樣：
> - 所有部署都有 Git 紀錄（誰、何時、部署什麼）
> - 回滾 = `git revert`，簡單直觀
> - 不需要把 K8s 存取權限給外部 CI 系統

---

## 四、Application — ArgoCD 的核心資源

ArgoCD 的核心概念是 **Application**（應用程式定義）：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default

  # 從哪個 Git repo 取得設定
  source:
    repoURL: https://github.com/my-org/k8s-configs
    targetRevision: main            # 追蹤哪個 branch
    path: apps/my-app               # repo 內的路徑

    # 如果用 Helm Chart
    helm:
      valueFiles:
        - values-prod.yaml

  # 要部署到哪個 K8s 叢集的哪個 namespace
  destination:
    server: https://kubernetes.default.svc   # 叢集 API
    namespace: production

  # 同步策略
  syncPolicy:
    automated:
      prune: true        # 刪除 Git 上已移除的資源
      selfHeal: true     # 有人手動改了 K8s，自動改回 Git 的狀態
```

---

## 五、三種 Sync 狀態

這是面試必考的知識點：

| 狀態 | 說明 | 意思 |
|------|------|------|
| **Synced** | 實際狀態 = Git 期望狀態 | 一切正常，叢集與 Git 一致 |
| **OutOfSync** | 實際狀態 ≠ Git 期望狀態 | 有差異，需要同步（可能是有人手動改了 K8s，或 Git 更新了但還沒 sync） |
| **Degraded** | 資源部署了，但運作不正常 | Sync 進去了，但 Pod 啟動失敗（CrashLoopBackOff 等） |

```
Git 更新（image tag 改了）
    │
    ↓
[OutOfSync]  ← ArgoCD 偵測到差異
    │
    │ Auto Sync 或手動 Sync
    ↓
[Synced] + [Healthy]    ← 正常
    或
[Synced] + [Degraded]   ← 部署進去了但 Pod 有問題
```

### Health 狀態（另一個維度）

除了 Sync 狀態，還有 **Health 狀態**：

| 狀態 | 說明 |
|------|------|
| **Healthy** | 所有資源都正常運行 |
| **Progressing** | 正在進行滾動更新 |
| **Degraded** | 有資源失敗或不健康 |
| **Suspended** | 被暫停（如 CronJob 被暫停） |
| **Missing** | 資源不存在 |

---

## 六、常用操作

### 透過 CLI 操作

```bash
# 安裝 ArgoCD CLI
brew install argocd

# 登入（取得 admin 密碼）
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
argocd login argocd.example.com --username admin

# 查看所有 Application 狀態
argocd app list

# 查看特定 App 詳情
argocd app get my-app

# 手動觸發同步
argocd app sync my-app

# 等待同步完成（CI pipeline 中常用）
argocd app wait my-app --health

# 回滾到上一個版本
argocd app rollback my-app

# 查看同步歷史
argocd app history my-app
```

### 透過 ArgoCD UI

```
ArgoCD UI（http://argocd.example.com）
    ├── 看所有 App 的 Sync/Health 狀態（一目了然的卡片）
    ├── 點進去看資源樹（Deployment → ReplicaSet → Pod）
    ├── 手動 Sync 按鈕
    └── 查看 Diff（Git 期望 vs 目前實際）
```

---

## 七、完整 GitOps 工作流程

### 倉庫設計（推薦：App Repo 與 Config Repo 分開）

```
my-app（應用程式 repo）
    └── src/
    └── Dockerfile
    └── .github/workflows/ci.yml   ← CI：測試 + build Image

k8s-configs（設定 repo）
    └── apps/
        └── my-app/
            └── deployment.yaml   ← 這裡的 image.tag 被 CI 更新
            └── service.yaml
            └── values.yaml
```

### 完整流程

```
① 開發者 push code 到 my-app repo
        ↓
② GitHub Actions CI 觸發：
   - 跑測試
   - docker build && push（tag = git sha）
   - 用 git commit 更新 k8s-configs repo 的 image.tag
        ↓
③ ArgoCD 偵測到 k8s-configs repo 有變更
        ↓
④ ArgoCD 自動 sync（kubectl apply）
        ↓
⑤ 新版本 Pod 滾動更新完成
        ↓
⑥ ArgoCD 狀態：Synced + Healthy
```

---

## 八、知識地圖

```
GitOps 生態系

  Git Repo（期望狀態，唯一事實來源）
       │
       │  ArgoCD 持續監控（Pull）
       ↓
  ArgoCD Controller（駐守在 K8s 內）
       │
       ├── 比較 Git vs 實際
       ├── 偵測 OutOfSync
       └── 自動 Sync → kubectl apply
                │
                ↓
         Kubernetes Cluster（實際狀態）
```

**延伸學習**：
- K8s 基礎 → [[Kubernetes]]
- Helm Chart 管理 → [[Helm]]
- CI 部分 → [[Github Actions]] | [[Jenkins]]

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **GitOps 是什麼**：Git 是唯一事實來源。系統自動與 Git 保持一致，所有變更透過 Git commit 觸發，不直接操作叢集。

2. **ArgoCD 做什麼**：K8s 內的 GitOps CD 工具，持續監控 Git repo，偵測到差異就自動同步到 K8s。

3. **三種 Sync 狀態**：
   - **Synced**：Git 與叢集一致，正常
   - **OutOfSync**：有差異，需要同步
   - **Degraded**：Sync 了但 Pod 有問題

4. **為什麼用 GitOps**：
   - 部署有完整 Git 歷史紀錄
   - 回滾 = `git revert`
   - 不需要外部系統直接存取 K8s
   - 環境狀態永遠與 Git 一致
