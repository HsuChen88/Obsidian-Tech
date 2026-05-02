# Helm — Kubernetes 的套件管理器

> **學習目標**：理解 Helm 的核心概念（Chart / Values / Release），能夠使用 helm install、upgrade、rollback 管理應用程式部署，並掌握 values.yaml 參數化部署的技巧。

**相關筆記**：[[Kubernetes]] | [[ArgoCD]] | [[Github Actions]]

---

## 一、為什麼需要 Helm？

> **情境問題**：部署一個後端服務到 K8s，需要寫：Deployment.yaml + Service.yaml + Ingress.yaml + ConfigMap.yaml + Secret.yaml + HPA.yaml……
>
> 每次換環境（dev/staging/prod）還要改一堆設定，容易出錯。

**Helm 的解法**：把這些 yaml 打包成一個**可重複使用、可參數化的套件**。

> **白話比喻**：
> - 沒有 Helm → 每次蓋房子都要自己搬磚頭、訂窗戶、叫水電工
> - 有了 Helm → 直接叫一個「建商套餐」，只要告訴他「我要三房兩廳」（values），細節他處理

| 沒有 Helm | 有 Helm |
|----------|---------|
| 手動管理多個 yaml | 一個 Chart 打包所有 yaml |
| 不同環境複製貼上改設定 | 用不同 values.yaml 覆蓋參數 |
| 沒有版本管理 | 支援版本歷史、回滾 |
| 重複安裝同樣元件 | 直接從 Helm Hub 安裝（如 nginx、postgres） |

---

## 二、三個核心概念

### Chart — 套件本身

> **比喻**：Chart 就像一個 **npm package**，或是一個裝了所有食材和食譜的禮盒。

- 一個 Chart 是一組 **K8s yaml 模板**的集合
- 可以自己寫，也可以從 Helm Hub 下載別人寫好的（nginx、prometheus、postgresql…）
- Chart 有版本號，可以升級/降版

```
my-app/                     ← Chart 根目錄（即 Chart 名稱）
├── Chart.yaml              ← Chart 的基本資訊（名稱、版本）
├── values.yaml             ← 預設參數值
└── templates/              ← K8s yaml 模板目錄
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── _helpers.tpl        ← 共用模板函式
```

```yaml
# Chart.yaml 範例
apiVersion: v2
name: my-app
description: My application Helm chart
version: 1.0.0          # Chart 本身的版本
appVersion: "2.3.1"     # 應用程式的版本
```

### Values — 參數設定

> **比喻**：Values 是你對建商說「我要幾房幾廳、要不要車庫、預算多少」的**規格書**。

- `values.yaml` 儲存所有可調整的參數預設值
- 模板用 `{{ .Values.xxx }}` 語法取用這些值
- 安裝時可以用 `--set` 或 `-f custom.yaml` 覆蓋

```yaml
# values.yaml 預設值
replicaCount: 2

image:
  repository: my-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  host: ""

resources:
  limits:
    cpu: 500m
    memory: 256Mi
```

```yaml
# templates/deployment.yaml — 使用 {{ .Values.xxx }} 取值
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: {{ .Values.replicaCount }}   # 取 replicaCount 的值
  template:
    spec:
      containers:
        - name: my-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources:
            limits:
              cpu: {{ .Values.resources.limits.cpu }}
              memory: {{ .Values.resources.limits.memory }}
```

### Release — 安裝的實例

> **比喻**：Release 是「這次安裝的成果」。同一個 Chart 安裝兩次（給不同環境），就會有兩個 Release，彼此獨立。

- 每個 Release 有自己的**名稱**和**版本歷史**
- `helm list` 可以看到目前所有 Release
- 同一個 Chart 可以在同一個叢集裝多次（不同 Release 名稱）

```
Chart（my-app）
    ├── Release: my-app-dev   （安裝在 dev namespace）
    ├── Release: my-app-staging
    └── Release: my-app-prod
```

---

## 三、常用指令

### 安裝與部署

```bash
# 安裝 Chart，指定 Release 名稱
helm install <release-name> <chart>

# 範例：從本地 Chart 安裝
helm install my-app ./my-app

# 安裝到指定 namespace
helm install my-app ./my-app -n production

# 覆蓋特定 values
helm install my-app ./my-app --set replicaCount=3

# 用外部 values 檔覆蓋（更推薦）
helm install my-app ./my-app -f prod-values.yaml

# 從 Helm Hub 安裝（先 add repo）
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-postgres bitnami/postgresql
```

### 升級與回滾

```bash
# 升級已安裝的 Release（更新 Image 版本）
helm upgrade my-app ./my-app --set image.tag=2.0.0

# 升級，不存在就安裝（--install 旗標，CI/CD 常用）
helm upgrade --install my-app ./my-app -f prod-values.yaml

# 查看 Release 版本歷史
helm history my-app

# 回滾到上一個版本
helm rollback my-app

# 回滾到指定版本號
helm rollback my-app 2
```

### 查詢與除錯

```bash
# 查看所有 Release
helm list
helm list -n production     # 指定 namespace
helm list -A                # 所有 namespace

# 查看 Release 的目前狀態
helm status my-app

# 查看 Release 目前套用的 values
helm get values my-app

# 預覽會產生哪些 yaml（不實際部署，排障神器）
helm template my-app ./my-app -f prod-values.yaml

# 刪除 Release
helm uninstall my-app
```

> [!tip] `helm template` 是開發和排障的好工具
> 部署前先用 `helm template` 把產生的 yaml 印出來看，確認參數替換是否正確。

---

## 四、values.yaml 參數化部署的精髓

**核心思想**：不同環境只需要換 values 檔，Chart 本身不動。

```
my-app Chart（不變）
    ├── values.yaml          （預設值 / 開發環境）
    ├── values-staging.yaml  （staging 覆蓋值）
    └── values-prod.yaml     （正式環境覆蓋值）
```

```yaml
# values-prod.yaml — 只寫要覆蓋的部分
replicaCount: 5            # prod 要更多副本

image:
  tag: "2.3.1"             # prod 用穩定版本

ingress:
  enabled: true            # prod 才開 ingress
  host: "app.example.com"

resources:
  limits:
    cpu: 2000m             # prod 給更多資源
    memory: 1Gi
```

```bash
# 部署到 prod
helm upgrade --install my-app ./my-app \
  -f values.yaml \
  -f values-prod.yaml \
  -n production
```

> [!note] 多個 -f 的合併規則
> 後面的 `-f` 會**覆蓋**前面的相同 key，所以 `values-prod.yaml` 只需要寫「與預設不同的部分」。

---

## 五、完整工作流程

```
開發者
  │
  │  1. 寫 Chart（templates/ + values.yaml）
  ↓
helm template  →  預覽產生的 yaml（驗證）
  │
  │  2. 準備不同環境的 values
  ↓
helm upgrade --install  →  部署到 K8s
  │
  ├── 有問題 → helm rollback 回到上一版
  └── 正常  → helm history 查看版本紀錄
```

**搭配 CI/CD**（參考 [[ArgoCD]] / [[Github Actions]]）：
```bash
# CI/CD pipeline 中常見的部署指令
helm upgrade --install $APP_NAME ./chart \
  -f values.yaml \
  -f values-${ENV}.yaml \
  --set image.tag=${GIT_SHA} \
  -n ${NAMESPACE} \
  --wait                    # 等待 Pod 都 Ready 才返回
```

---

## 六、知識地圖

```
Helm 生態系
    │
    ├── Chart（模板套件）
    │     └── templates/ + values.yaml
    │
    ├── Release（安裝實例）
    │     ├── helm install
    │     ├── helm upgrade
    │     └── helm rollback
    │
    └── Helm Hub（公共 Chart 倉庫）
          ├── bitnami（常用：postgresql, redis, nginx...）
          └── 其他社群 Chart
```

**延伸學習**：
- 搭配 GitOps 自動部署 → [[ArgoCD]]
- 在 CI/CD pipeline 中使用 Helm → [[Github Actions]] | [[Jenkins]]
- 管理 K8s 資源 → [[Kubernetes]]

---

## 七、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Helm 是什麼**：Kubernetes 的套件管理器，把多個 K8s yaml 打包成可重複使用、可參數化的 Chart。

2. **三個核心概念**：
   - **Chart**：模板套件（包含 templates/ 和 values.yaml）
   - **Values**：參數設定，讓同一個 Chart 適應不同環境
   - **Release**：Chart 安裝後的實例，有版本歷史

3. **常用指令**：
   - `helm install`：首次安裝
   - `helm upgrade`：更新已存在的 Release
   - `helm rollback`：回滾到上一個版本
   - `helm list`：查看所有 Release

4. **values.yaml 的作用**：將設定與模板分離，不同環境用不同 values 檔，不需要改 Chart 本身。
