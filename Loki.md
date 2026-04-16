# Loki — 日誌聚合系統

> **學習目標**：理解 Loki 的架構與設計哲學，掌握 LogQL 基礎查詢語法，了解 Loki 與 Prometheus 的異同，以及如何在 Kubernetes 中整合日誌收集。

**相關筆記**：[[Prometheus]] | [[Grafana]] | [[Kubernetes]] | [[Observability]]

---

## 一、什麼是 Loki？

> **白話比喻**：[[Prometheus]] 是量體溫的護理師（指標），Loki 是記錄病歷本的護理師（日誌）。兩者一起，才能知道「體溫升高」（指標）以及「當時病人說了什麼」（日誌）。

Loki 是 Grafana Labs 開發的**日誌聚合系統**，設計哲學：

> **「Like Prometheus, but for logs」**（像 Prometheus，但是針對日誌）

| 特點 | 說明 |
|------|------|
| **只索引標籤** | 不對日誌內容建索引（Elasticsearch 會全文索引），儲存成本低 |
| **原生整合 K8s** | 自動抓取 Pod 的 labels 作為 log 標籤 |
| **搭配 Grafana** | 在同一個 Grafana 介面同時看 metrics 和 logs |
| **水平可擴展** | 分散式架構，適合大規模部署 |

---

## 二、Loki vs Elasticsearch 的關鍵差異

> 這是最常被問的比較。

| 比較項目 | Loki | Elasticsearch |
|---------|------|---------------|
| 索引方式 | **只索引 Labels**（不索引內容） | **全文索引**（內容可搜索）|
| 儲存成本 | 低（原始 log 壓縮存放） | 高（索引會佔大量空間）|
| 查詢方式 | 先篩 Labels，再 grep 內容 | 全文搜索，速度快 |
| 適用場景 | 雲原生、K8s 日誌 | 需要複雜全文搜索的場景 |
| 學習曲線 | 較平緩 | 較陡 |

> [!note] Loki 的設計取捨
> Loki 犧牲了「全文搜索速度」，換取「低儲存成本和簡單維護」。在 K8s 環境中，通常先用 Labels 縮小範圍，再用 grep 找關鍵字，這個模式很實用。

---

## 三、核心架構：PLG Stack

Loki 通常搭配以下三個元件使用（PLG Stack）：

```
┌───────────────────────────────────────────────────────────┐
│                       PLG Stack                           │
│                                                           │
│  ┌──────────┐   push logs   ┌──────────┐                 │
│  │Promtail  │ ────────────→ │          │                 │
│  │(採集器)  │               │   Loki   │ ←── query ──── Grafana │
│  └──────────┘               │(儲存系統) │                 │
│       ↑                     └──────────┘                 │
│       │ 讀取                                               │
│  ┌──────────────────────────────────────┐                 │
│  │  Pod A logs │ Pod B logs │ Node logs │                 │
│  └──────────────────────────────────────┘                 │
└───────────────────────────────────────────────────────────┘
```

| 元件 | 角色 | 類比 |
|------|------|------|
| **Promtail** | Log 採集 Agent，部署在每個節點 | 收件員，負責收集日誌送給 Loki |
| **Loki** | Log 儲存與查詢引擎 | 郵局倉庫，存放所有日誌 |
| **Grafana** | 視覺化與查詢介面 | 取件視窗，讓你查詢和查看日誌 |

---

## 四、Labels — Loki 的靈魂

> Loki 不索引 log 內容，但**強烈依賴 Labels** 來分類和篩選日誌。

在 Kubernetes 中，Promtail 會自動幫每條 log 加上：

```
{
  namespace="production",
  pod="my-app-7d8c9f-xkj2p",
  container="my-app",
  app="my-app",
  node="worker-1"
}
```

> [!warning] Labels 不要太多！
> Labels 的組合（cardinality）越多，Loki 的負擔越重。Labels 應該是**低 cardinality** 的值（如 namespace、app、env），**不要** 把 user_id、request_id 這種高變動的值放進 Label。

---

## 五、LogQL 基礎查詢

> **LogQL** 是 Loki 的查詢語言，語法像 PromQL + 加了日誌過濾器。

### 查詢語法結構

```
{labels 選擇器} | 過濾器 | 格式化 | 聚合
```

### Log Stream Selector — 選擇 Log 流

```logql
# 查詢所有 production namespace 的 log
{namespace="production"}

# 查詢特定 app 的 log
{namespace="production", app="my-app"}

# 正規表達式匹配 label
{app=~"my-app|other-app"}

# 排除某個 label
{namespace="production", app!="test"}
```

### Log Pipeline — 過濾與處理

```logql
# 只看包含 "ERROR" 的 log
{app="my-app"} |= "ERROR"

# 排除包含 "healthcheck" 的 log（過濾雜訊）
{app="my-app"} != "healthcheck"

# 正規表達式過濾
{app="my-app"} |~ "error|exception|panic"

# 不分大小寫搜索
{app="my-app"} |~ "(?i)error"
```

### 解析結構化 Log

```logql
# 解析 JSON log，讓欄位可以被篩選
{app="my-app"} | json

# 解析後篩選特定欄位
{app="my-app"} | json | level="error"

# 解析 logfmt 格式（key=value 格式）
{app="my-app"} | logfmt | status_code="500"

# 用 pattern 解析非結構化 log
{app="nginx"} | pattern `<ip> - - [<_>] "<method> <path> HTTP/<_>" <status> <_>`
```

### 指標查詢（Metrics Query）

```logql
# 計算每分鐘 ERROR 日誌的數量
count_over_time({app="my-app"} |= "ERROR" [1m])

# 計算 log 速率（每秒幾行）
rate({app="my-app"}[5m])

# 按 namespace 分組計算錯誤數
sum by (namespace) (
  count_over_time({namespace=~".+"} |= "ERROR" [5m])
)
```

---

## 六、在 Kubernetes 中部署 Loki

### 使用 Helm 安裝 Loki Stack

```bash
# 安裝 Loki + Promtail（日誌採集器）
helm repo add grafana https://grafana.github.io/helm-charts

# 輕量版（適合開發環境）
helm install loki grafana/loki-stack \
  -n monitoring \
  --set grafana.enabled=false    # 通常已有 Grafana

# 查看 Promtail 是否在每個節點上運行（DaemonSet）
kubectl get pods -n monitoring -l app=promtail
```

### Promtail 設定（自動探索 Pod）

Promtail 在 K8s 中會自動：
1. 偵測新 Pod 的建立
2. 讀取 Pod 的 log（`/var/log/pods/`）
3. 把 Pod 的 K8s labels 加到 log 的標籤
4. 推送到 Loki

```yaml
# Promtail 設定片段（通常不需要手動改）
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
```

### 在 Grafana 中加入 Loki Data Source

```
Grafana → Configuration → Data Sources → Add data source
→ 選 Loki
→ URL: http://loki:3100
→ Save & Test
```

加入後，在 Grafana 的 **Explore** 頁面就可以直接用 LogQL 查詢 log。

---

## 七、實際使用場景

### 場景一：應用程式出錯，快速排障

```logql
# 1. 先找出錯誤 log
{namespace="production", app="my-app"} |= "ERROR" | json

# 2. 找特定時間範圍的 panic
{app="my-app"} |~ "panic|fatal" | json | line_format "{{.ts}} {{.message}}"

# 3. 查看某個 HTTP request 的完整 trace（如果 log 有 request_id）
{app="my-app"} | json | request_id="abc-123-xyz"
```

### 場景二：搭配 Prometheus 同步分析

在 Grafana 中，一個 Dashboard 左邊放 Prometheus 的請求錯誤率圖表，右邊放 Loki 的對應時間段 ERROR log，對比分析。

```
時間軸上，錯誤率在 14:32 突然飆高
    ↓ 切到 Loki，查同一時間的 log
{app="my-app"} |= "ERROR" | json
    ↓ 發現大量 "database connection timeout" 錯誤
    ↓ 再切到 [[Prometheus]] 查資料庫的 connection pool 指標
```

---

## 八、知識地圖

```
Loki 生態系（PLG Stack）

  K8s 節點上的 Pod logs
          │
          ↓
      Promtail（DaemonSet）
      ├── 讀取 /var/log/pods/
      ├── 自動加上 K8s labels
      └── 推送到 Loki
          │
          ↓
        Loki
        ├── 以 Labels 為索引
        ├── Log 內容壓縮儲存
        └── 支援 LogQL 查詢
          │
          ↓
       Grafana（Explore / Dashboard）
        ├── 用 LogQL 查詢 log
        └── 與 Prometheus metrics 並排分析
```

**延伸學習**：
- 指標監控 → [[Prometheus]]
- 統一視覺化 → [[Grafana]]
- 可觀測性三支柱 → [[Observability]]
- 在 K8s 部署 → [[Kubernetes]] | [[Helm]]

---

## 九、面試快速複習

> [!note] Loki 的三個關鍵特點

1. **只索引 Labels，不索引內容**：儲存成本低，但查詢需先用 Labels 縮小範圍
2. **PLG Stack**：Promtail（採集）+ Loki（儲存）+ Grafana（視覺化）
3. **LogQL**：`{labels}` 選流 → `|=` 過濾關鍵字 → `| json` 解析 → `count_over_time()` 轉指標

| 工具 | 資料類型 | 查詢語言 | 類比 |
|------|---------|---------|------|
| Prometheus | Metrics（指標） | PromQL | 量體溫的護理師 |
| Loki | Logs（日誌） | LogQL | 記病歷的護理師 |
| Grafana | 視覺化 | — | 儀表板工廠 |
