# GitHub Actions — 雲端 CI/CD 平台

> **學習目標**：理解 GitHub Actions 的 workflow/job/step 三層結構，掌握觸發條件設定，能夠讀懂並撰寫完整的 CI pipeline，並了解 Secrets、Cache、Artifact 的使用方式。

**相關筆記**：[[Jenkins]] | [[Docker]] | [[Kubernetes]] | [[ArgoCD]]

---

## 一、什麼是 GitHub Actions？

> **白話比喻**：GitHub Actions 是 GitHub 自帶的「自動化助理」。你把規則寫進 `.github/workflows/` 目錄，之後每次有特定事件發生（push code、開 PR、發 release），GitHub 就自動幫你執行對應的工作。

GitHub Actions 特點：

| 特點 | 說明 |
|------|------|
| **原生整合** | 與 GitHub PR、Issue、Release 無縫整合 |
| **零維護成本** | GitHub 管理 Runner，不用自己架伺服器 |
| **免費額度** | Public repo 免費，Private repo 有 2000 分鐘/月（免費方案） |
| **Marketplace** | 數萬個現成 Action 可以直接使用 |
| **YAML 設定** | 設定直覺，比 Jenkinsfile 更容易上手 |

---

## 二、三層結構：Workflow / Job / Step

> **比喻**：
> - **Workflow** = 一本劇本（整個 CI/CD 流程）
> - **Job** = 劇本中的一幕（可以平行執行的獨立任務）
> - **Step** = 每一幕裡的一個動作（一個指令或一個 Action）

```
Workflow（.github/workflows/ci.yml）
    │
    ├── Job: test（在 ubuntu-latest 上跑）
    │     ├── Step: Checkout code
    │     ├── Step: Setup Node.js
    │     ├── Step: Install dependencies
    │     └── Step: Run tests
    │
    └── Job: build（需要 test 完成才跑）
          ├── Step: Checkout code
          ├── Step: Docker build
          └── Step: Docker push
```

### 結構對應表

| 層級 | 說明 | 執行環境 |
|------|------|---------|
| **Workflow** | 一個 `.yml` 檔案，整個自動化流程 | — |
| **Job** | Workflow 中的獨立工作單元，預設**平行執行** | 一個獨立的 Runner（虛擬機） |
| **Step** | Job 中的單一操作，**依序執行** | 同一個 Runner 上 |

---

## 三、觸發條件（Triggers）

觸發條件寫在 `on:` 區塊。

```yaml
on:
  # 推送到指定 branch 時觸發
  push:
    branches:
      - main
      - 'release/**'      # glob 匹配

  # 開 PR 到指定 branch 時觸發
  pull_request:
    branches:
      - main

  # 排程觸發（cron 語法）
  schedule:
    - cron: '0 2 * * *'   # 每天凌晨 2 點

  # 手動觸發（在 GitHub UI 上按按鈕）
  workflow_dispatch:
    inputs:
      environment:
        description: '要部署的環境'
        required: true
        default: 'staging'

  # 其他 Workflow 完成後觸發
  workflow_run:
    workflows: ["CI"]
    types: [completed]
```

---

## 四、Runner — 執行環境

> **比喻**：Runner 就是幫你執行指令的「工讀生電腦」。GitHub 提供雲端的，你也可以用自己的電腦。

| Runner 類型 | 說明 | 適用場景 |
|------------|------|---------|
| **GitHub-hosted** | GitHub 提供的雲端虛擬機，用完即丟 | 大多數情境 |
| **Self-hosted** | 你自己架的機器 | 需要存取內部網路、特殊硬體 |

**GitHub-hosted Runner 常用規格**：
- `ubuntu-latest`（最常用）
- `windows-latest`
- `macos-latest`

```yaml
jobs:
  build:
    runs-on: ubuntu-latest    # 指定 Runner
```

---

## 五、完整 CI Pipeline 範例

### Node.js 專案 CI

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Run Tests
    runs-on: ubuntu-latest

    steps:
      # Step 1：取得程式碼
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2：設定 Node.js 環境
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'          # 快取 node_modules（加分項！）

      # Step 3：安裝依賴
      - name: Install dependencies
        run: npm ci

      # Step 4：執行 Lint
      - name: Run lint
        run: npm run lint

      # Step 5：執行測試
      - name: Run tests
        run: npm test

  build:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: test                 # 需要 test job 完成才執行

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t my-app:${{ github.sha }} .
```

### 讀懂每個關鍵語法

```yaml
uses: actions/checkout@v4       # 使用 Marketplace 上現成的 Action
run: npm test                   # 直接執行 shell 指令
with:                           # 傳給 Action 的參數
  node-version: '20'
needs: test                     # job 之間的依賴（test 通過才 build）
${{ github.sha }}               # GitHub 內建變數（目前 commit 的 SHA）
```

---

## 六、（加分）Secrets — 儲存敏感資訊

> **比喻**：Secrets 是 GitHub 幫你保管的保險箱，workflow 可以取用，但人眼看不到明文。

### 設定 Secret

```
GitHub Repo → Settings → Secrets and variables → Actions → New repository secret
Name: DOCKER_PASSWORD
Value: your-password-here
```

### 在 Workflow 中使用

```yaml
steps:
  - name: Login to Docker Hub
    uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKER_USERNAME }}   # 取用 Secret
      password: ${{ secrets.DOCKER_PASSWORD }}

  - name: Build and push
    run: |
      docker build -t myimage:latest .
      docker push myimage:latest
```

> [!warning] Secret 的安全性
> - Secret 在 log 中會自動被 `***` 遮蓋
> - Fork 的 PR 預設**無法**存取 secrets（安全考量）
> - 不要用 `echo` 把 secret 印出來

---

## 七、（加分）Cache — 快取加速建構

> **比喻**：每次 CI 都要重新下載 npm 套件，就像每次出門前都要重新買所有食材。Cache 讓你把食材放在冰箱，下次直接取用。

```yaml
- name: Cache node_modules
  uses: actions/cache@v4
  with:
    path: ~/.npm                    # 要快取的路徑
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-       # 找不到完全匹配時的備用 key

- name: Install dependencies
  run: npm ci
```

> [!tip] `setup-node` 的 `cache` 參數
> 上面的 `actions/setup-node@v4` 有內建 `cache: 'npm'` 參數，直接用那個更簡單，不需要手動寫 `actions/cache`。

---

## 八、（加分）Artifact — 建構產物傳遞

> **比喻**：不同 Job 跑在不同的虛擬機上，彼此之間無法共享檔案。Artifact 就是在不同 Job 之間「快遞包裹」的機制。

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build           # 產生 dist/ 目錄

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist-files
          path: dist/

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: dist-files
          path: dist/

      - name: Deploy
        run: rsync -r dist/ user@server:/var/www/html/
```

---

## 九、完整 CI/CD with Docker + K8s

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

env:
  IMAGE_NAME: ghcr.io/${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci && npm test

  build-push:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # 內建 Token，不需要手動設定

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.IMAGE_NAME }}:${{ github.sha }}

  deploy:
    runs-on: ubuntu-latest
    needs: build-push
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Kubernetes via Helm
        run: |
          helm upgrade --install my-app ./chart \
            --set image.tag=${{ github.sha }} \
            -n production
        env:
          KUBECONFIG: ${{ secrets.KUBECONFIG }}
```

---

## 十、知識地圖

```
GitHub Actions 結構

  事件觸發（on:）
      │ push / PR / schedule / manual
      ↓
  Workflow（.yml 檔）
      │
      ├── Job 1（test）── ubuntu Runner ── Step → Step → Step
      ├── Job 2（build）── ubuntu Runner ── Step → Step
      └── Job 3（deploy）── ubuntu Runner ── Step

  輔助機制：
      ├── Secrets（敏感資訊）
      ├── Cache（加速建構）
      └── Artifact（跨 Job 傳遞檔案）
```

**延伸學習**：
- 自架 CI/CD → [[Jenkins]]
- 容器化建構 → [[Docker]]
- GitOps 自動部署 → [[ArgoCD]]
- K8s 部署 → [[Helm]]

---

## 十一、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Workflow / Job / Step**：
   - Workflow = 整個流程（一個 yml 檔）
   - Job = 獨立工作單元（各自的虛擬機，預設平行）
   - Step = 單一操作（依序執行）

2. **觸發條件**：`on: push`（push 時）、`on: pull_request`（PR 時）、`on: schedule`（排程）

3. **Runner**：執行 Workflow 的機器。GitHub-hosted（雲端，免維護）或 Self-hosted（自己的機器）

4. **讀懂基本 YAML**：`uses:` 用現成 Action、`run:` 執行指令、`needs:` Job 依賴、`${{ secrets.XXX }}` 取 Secret
