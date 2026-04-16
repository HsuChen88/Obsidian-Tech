# Prometheus — 指標監控系統

> **學習目標**：理解 Prometheus 的架構與運作原理，認識四種 Metrics 類型，能夠撰寫基本 PromQL 查詢，並了解如何在 Kubernetes 中整合監控。

**相關筆記**：[[Grafana]] | [[Loki]] | [[Kubernetes]] | [[Observability]]

---

## 一、什麼是 Prometheus？

> **白話比喻**：Prometheus 是一個**持續量體溫的護理師**，定期去每個服務「量一下」目前的狀況（CPU 使用率、請求數、錯誤率…），把數字記下來，並在超標時發出警報。

Prometheus 是 CNCF 畢業的**開源指標監控系統**，特點：

| 特點 | 說明 |
|------|------|
| **Pull 模式** | 主動去抓（scrape）目標的 metrics，而非等目標推送 |
| **時間序列資料庫** | 每筆資料都有時間戳，適合查「某時間點的狀態」 |
| **強大的查詢語言** | PromQL，可做複雜的聚合計算 |
| **自帶 Alerting** | 可設定規則，超過閾值發警報到 Alertmanager |

---

## 二、核心架構

```
┌─────────────────────────────────────────────────────────┐
│                     Prometheus 生態系                    │
│                                                         │
│  目標服務                                                │
│  ┌──────────┐  /metrics   ┌───────────────┐            │
│  │  App A   │ ←─ scrape ─ │               │            │
│  └──────────┘             │  Prometheus   │ ─→ Grafana │
│  ┌──────────┐             │    Server     │            │
│  │  App B   │ ←─ scrape ─ │               │            │
│  └──────────┘             └───────┬───────┘            │
│  ┌──────────┐                     │ alert               │
│  │ Exporter │ ←─ scrape ─         ↓                    │
│  │(Node/DB) │             ┌───────────────┐            │
│  └──────────┘             │ Alertmanager  │ → Slack/   │
│                           └───────────────┘   Email    │
└─────────────────────────────────────────────────────────┘
```

### 主要元件

| 元件 | 角色 | 說明 |
|------|------|------|
| **Prometheus Server** | 核心 | 定期 scrape metrics、儲存時間序列資料 |
| **Exporter** | 資料轉換器 | 把非原生 metrics 轉成 Prometheus 格式（如 Node Exporter、MySQL Exporter） |
| **Pushgateway** | 短命任務用 | 批次任務/Cronjob 主動推送 metrics 的中繼站 |
| **Alertmanager** | 警報路由器 | 接收 Prometheus 的警報，去重、分組、發送到 Slack/Email |
| **Grafana** | 視覺化 | 用 PromQL 查詢並繪製儀表板（參考 [[Grafana]]） |

---

## 三、Metrics 資料格式

每個 Prometheus metrics 長這樣：

```
# HELP http_requests_total The total number of HTTP requests.
# TYPE http_requests_total counter
http_requests_total{method="GET", status="200"} 1234
http_requests_total{method="POST", status="500"} 5
```

- **Metric 名稱**：`http_requests_total`
- **標籤（Labels）**：`{method="GET", status="200"}` — 用來區分維度
- **值**：`1234`

---

## 四、四種 Metrics 類型

### Counter — 只增不減的計數器

> **比喻**：汽車的里程表，只會增加，不會倒退。

- 永遠遞增（重啟後歸零）
- 適合：請求總數、錯誤總數、任務完成數

```
http_requests_total{method="GET"} 10234
http_errors_total{code="500"} 42
```

> [!tip] Counter 搭配 `rate()` 才有意義
> Counter 本身的數值意義不大，要用 `rate()` 計算「每秒增加多少」才有用。

### Gauge — 可上可下的儀表

> **比喻**：溫度計，可以升高也可以降低。

- 可以任意增減
- 適合：CPU 使用率、記憶體用量、目前連線數、Queue 長度

```
cpu_usage_percent 72.5
memory_used_bytes 536870912
active_connections 127
```

### Histogram — 分桶統計分布

> **比喻**：把請求時間分成幾個「桶」（<100ms, <500ms, <1s…），統計各桶的數量。

- 自動將觀測值分到預定義的 buckets
- 適合：請求延遲分布、Response 大小分布
- 衍生：可計算百分位數（p95、p99）

```
http_request_duration_seconds_bucket{le="0.1"} 856    # ≤100ms 的有 856 個
http_request_duration_seconds_bucket{le="0.5"} 1234
http_request_duration_seconds_bucket{le="1.0"} 1290
http_request_duration_seconds_bucket{le="+Inf"} 1300  # 總數
http_request_duration_seconds_sum 432.5               # 總時間
http_request_duration_seconds_count 1300              # 總請求數
```

### Summary — 預先計算百分位

> **比喻**：考試成績的百分等級，直接告訴你 p90 是幾分。

- 在客戶端直接計算百分位數（與 Histogram 不同）
- 缺點：跨多個實例無法聚合計算
- 現代應用建議優先用 Histogram

| 類型 | 適用場景 | 關鍵特徵 |
|------|---------|---------|
| **Counter** | 請求數、錯誤數 | 只增不減 |
| **Gauge** | CPU、記憶體、Queue | 可增可減 |
| **Histogram** | 延遲分布（推薦） | 分桶，可跨實例聚合 |
| **Summary** | 延遲分布（舊式） | 客戶端計算，不可聚合 |

---

## 五、PromQL 基礎查詢

> **PromQL**（Prometheus Query Language）是專門用來查詢時間序列資料的語言。

### 即時查詢

```promql
# 查詢所有 HTTP 請求數
http_requests_total

# 用 Label 篩選
http_requests_total{method="GET"}
http_requests_total{status=~"5.."}    # 正規表達式：5xx 錯誤

# 排除某個 label
http_requests_total{method!="OPTIONS"}
```

### 常用函數

```promql
# rate()：計算 Counter 在時間窗口內的每秒增長率
# 意思：過去 5 分鐘，每秒平均有幾個請求
rate(http_requests_total[5m])

# irate()：瞬時增長率（對峰值更敏感）
irate(http_requests_total[5m])

# increase()：在時間窗口內增加的總量
increase(http_requests_total[1h])

# sum()：加總（聚合多個時間序列）
sum(rate(http_requests_total[5m]))

# sum by：按指定 label 分組加總
sum by (method) (rate(http_requests_total[5m]))

# avg / max / min
avg(cpu_usage_percent)
max by (instance) (cpu_usage_percent)
```

### 實用監控查詢

```promql
# 過去 5 分鐘的 HTTP 錯誤率
sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
sum(rate(http_requests_total[5m]))

# 請求 p99 延遲（需要 Histogram）
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# CPU 使用率（Node Exporter）
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 記憶體使用率
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

---

## 六、在 Kubernetes 中整合 Prometheus

### Prometheus Operator + ServiceMonitor

在 K8s 中，通常用 **Prometheus Operator**（或 kube-prometheus-stack）管理 Prometheus。

```yaml
# ServiceMonitor：告訴 Prometheus 要 scrape 哪些 Service
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
spec:
  selector:
    matchLabels:
      app: my-app             # 選擇有此 label 的 Service
  endpoints:
    - port: metrics           # Service 上暴露 metrics 的 port 名稱
      path: /metrics
      interval: 30s           # 每 30 秒 scrape 一次
```

### 安裝 kube-prometheus-stack（推薦）

```bash
# 一鍵安裝 Prometheus + Grafana + AlertManager + Node Exporter
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

---

## 七、Alerting Rules 警報規則

```yaml
# 定義警報規則
groups:
  - name: app-alerts
    rules:
      # 服務掛了超過 5 分鐘
      - alert: ServiceDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "服務 {{ $labels.instance }} 已下線"

      # 錯誤率超過 5%
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m])) > 0.05
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "HTTP 錯誤率超過 5%"
```

---

## 八、知識地圖

```
Prometheus 生態系
    │
    ├── 資料收集
    │     ├── Pull（scrape /metrics endpoint）
    │     ├── Exporter（Node/MySQL/Redis/K8s...）
    │     └── Pushgateway（短命任務）
    │
    ├── 資料類型
    │     ├── Counter（計數）
    │     ├── Gauge（儀表）
    │     ├── Histogram（分布）
    │     └── Summary（百分位）
    │
    ├── 查詢
    │     └── PromQL（rate / sum / histogram_quantile...）
    │
    └── 警報
          └── Alertmanager → Slack / PagerDuty / Email
```

**延伸學習**：
- 視覺化儀表板 → [[Grafana]]
- 日誌收集（Logs） → [[Loki]]
- 可觀測性概念 → [[Observability]]
- 在 K8s 中部署 → [[Kubernetes]] | [[Helm]]
