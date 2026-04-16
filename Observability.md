# Observability — 可觀測性

> **學習目標**：理解可觀測性（Observability）的三支柱概念，能說明 Prometheus、Loki、Grafana 各自的角色與三者的關係，並了解 Alerting 的運作方式。

**相關筆記**：[[Prometheus]] | [[Grafana]] | [[Loki]] | [[Kubernetes]]

---

## 一、什麼是可觀測性（Observability）？

> **白話比喻**：你開車上高速公路，儀表板上有速度表（metrics）、警示燈（alerting），出問題時你要看行車記錄器（logs），如果車子震動方式很奇怪，你要追查是哪個零件在哪個路段開始抖的（traces）。
>
> 可觀測性就是：**當系統出問題時，你能夠從外部的輸出推測出系統內部在發生什麼事**。

### Monitoring vs Observability 的差異

| 概念 | 說明 |
|------|------|
| **Monitoring（監控）** | 你事先知道會壞什麼，設好警報等它發生（已知的未知） |
| **Observability（可觀測性）** | 系統出問題時，能夠探索和診斷你**不知道**會發生的問題（未知的未知） |

---

## 二、可觀測性三支柱

```
                   可觀測性三支柱
                        │
        ┌───────────────┼───────────────┐
        ↓               ↓               ↓
    Metrics           Logs            Traces
    （指標）           （日誌）          （追蹤）
   Prometheus         Loki          Tempo/Jaeger
        │               │               │
        └───────────────┴───────────────┘
                        │
                     Grafana
                   （統一視覺化）
```

### Pillar 1：Metrics（指標）→ [[Prometheus]]

> **比喻**：體溫計、血壓計，定期量測系統的健康數字。

- **是什麼**：隨時間變化的**數值資料**（CPU 70%、每秒 500 請求、錯誤率 2%）
- **特點**：低儲存成本、適合做趨勢分析和警報
- **工具**：Prometheus + PromQL
- **適合回答**：「現在系統負載是多少？」「過去一小時錯誤率是多少？」

### Pillar 2：Logs（日誌）→ [[Loki]]

> **比喻**：病歷本，詳細記錄每一件發生的事。

- **是什麼**：系統產生的**文字事件紀錄**（有時間戳的文字訊息）
- **特點**：資訊最豐富、儲存成本高、適合深入排障
- **工具**：Loki + LogQL（雲原生）、Elasticsearch（全文搜索）
- **適合回答**：「14:32 到底發生了什麼事？」「這個 user 的請求為什麼失敗？」

### Pillar 3：Traces（追蹤）→ Tempo / Jaeger

> **比喻**：包裹追蹤系統，一個請求從下單到送達，每個中間站都有記錄。

- **是什麼**：跨多個服務的**請求鏈路追蹤**
- **特點**：能看到一個請求在微服務架構中的完整路徑和各段耗時
- **工具**：Grafana Tempo、Jaeger、Zipkin
- **適合回答**：「這個 API 為什麼慢？是哪個微服務拖慢的？」

---

## 三、三者的關係與使用場景

### 搭配使用的黃金流程

```
步驟 1：從 Grafana Dashboard 看到異常
          → Prometheus 圖表顯示錯誤率在 14:30 突然升高

步驟 2：切到 Loki 查同時間的 log
          → 發現大量 "database connection refused" 錯誤

步驟 3：切到 Traces 追查特定請求
          → 發現某個微服務對 DB 的呼叫 timeout 超過 5 秒

步驟 4：結合三者，定位問題
          → 資料庫連線池耗盡，14:30 有一批定時任務同時執行
```

### 三支柱比較表

| | Metrics | Logs | Traces |
|---|---------|------|--------|
| **資料形態** | 數字（時間序列） | 文字行 | 樹狀結構（Span） |
| **儲存成本** | 低 | 中 | 中 |
| **查詢速度** | 快 | 中（依工具） | 中 |
| **適合場景** | 趨勢、警報、SLO | 排障、審計 | 效能瓶頸、依賴分析 |
| **主要工具** | Prometheus | Loki / ELK | Tempo / Jaeger |

---

## 四、Alerting — 自動告警

> **比喻**：你不可能 24 小時盯著儀表板。Alerting 就是「超過閾值就打電話叫你」的機制。

### Alerting 的完整流程

```
Prometheus 評估 Alert Rule（每 15 秒）
    │
    │  條件成立（如 error_rate > 5%）
    ↓
Alertmanager 接收警報
    │
    ├── 去重（同樣的警報不重複發）
    ├── 分組（把相關警報合併）
    ├── 靜默（maintenance 時間不發警報）
    │
    └── 路由到通知管道
         ├── Slack（常用）
         ├── Email
         ├── PagerDuty（On-call）
         └── Webhook
```

### Alert Rule 範例

```yaml
# Prometheus Alert Rules
groups:
  - name: sre-alerts
    rules:
      # 服務掛掉
      - alert: ServiceDown
        expr: up == 0
        for: 1m                  # 持續 1 分鐘才觸發（避免暫時抖動）
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }} 服務已下線"

      # 錯誤率過高
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.05
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "HTTP 錯誤率超過 5%，目前為 {{ $value | humanizePercentage }}"
```

### SLO / SLA / SLI 的概念

| 術語 | 全名 | 說明 | 範例 |
|------|------|------|------|
| **SLA** | Service Level Agreement | 對客戶的服務保證合約 | 99.9% 可用性，違約賠錢 |
| **SLO** | Service Level Objective | 內部的服務目標 | 錯誤率 < 0.1%，p99 延遲 < 500ms |
| **SLI** | Service Level Indicator | 實際量測的指標 | 目前錯誤率 0.03%（用 PromQL 算出來的） |

> SLI 是你量的數字，SLO 是你設的目標，SLA 是你對客戶的承諾。

---

## 五、在 Kubernetes 中的 Observability Stack

```bash
# 用一個 Helm Chart 安裝完整 Stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts

# kube-prometheus-stack：Prometheus + Grafana + Alertmanager + Node Exporter
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# Loki + Promtail（日誌收集）
helm install loki grafana/loki-stack \
  -n monitoring \
  --set grafana.enabled=false
```

安裝完成後：
- Prometheus：`http://prometheus:9090`
- Grafana：`http://grafana:3000`（預設帳號 admin/prom-operator）
- 自動監控所有 K8s 節點、Pod、系統資源

---

## 六、知識地圖

```
可觀測性生態系

  系統輸出
  ├── 數字（Metrics） → Prometheus → PromQL → Grafana Dashboard
  ├── 文字（Logs）   → Loki      → LogQL  → Grafana Explore
  └── 路徑（Traces） → Tempo     → TraceQL→ Grafana Explore

  問題發生時
  └── Alert → Alertmanager → Slack / PagerDuty → 工程師
```

**延伸學習**：
- 指標詳解 → [[Prometheus]]
- 日誌詳解 → [[Loki]]
- 視覺化詳解 → [[Grafana]]
- K8s 部署 → [[Kubernetes]] | [[Helm]]
