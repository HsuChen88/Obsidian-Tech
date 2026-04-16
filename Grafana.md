# Grafana — 可觀測性視覺化平台

> **學習目標**：理解 Grafana 的定位與架構，能夠設定 Data Source、建立 Dashboard 和 Panel，使用變數讓儀表板動態化，並了解 Grafana 在可觀測性三支柱中的角色。

**相關筆記**：[[Prometheus]] | [[Loki]] | [[Observability]] | [[Kubernetes]]

---

## 一、什麼是 Grafana？

> **白話比喻**：Grafana 是一個**儀表板工廠**。它自己不收集資料，但可以連接各種資料來源（Prometheus、Loki、MySQL…），把原始數字變成直觀的圖表。
>
> 就像汽車儀表板——速度資料來自感測器，但顯示在一個清楚的圓形表盤上。

| Grafana 的定位 | 說明 |
|--------------|------|
| **不收集資料** | 純粹是視覺化工具 |
| **連接多種資料源** | Prometheus、Loki、Elasticsearch、MySQL、InfluxDB… |
| **統一監控入口** | 一個 Grafana 看所有系統的健康狀態 |

---

## 二、可觀測性三支柱中的位置

```
可觀測性（Observability）三支柱

  Metrics（指標）   →  Prometheus  ─┐
  Logs（日誌）      →  Loki        ─┤→  Grafana（統一視覺化）
  Traces（追蹤）    →  Tempo/Jaeger─┘
```

Grafana 是三者的統一入口，參考 [[Observability]]。

---

## 三、核心概念

### Data Source — 資料來源

> **比喻**：Data Source 就是連接插座。你告訴 Grafana「這個插座連到 Prometheus、那個插座連到資料庫」，之後建圖表時就選用哪個插座。

常見 Data Source：

| Data Source | 用途 |
|-------------|------|
| **Prometheus** | 系統指標（CPU、記憶體、請求數） |
| **Loki** | 日誌查詢（參考 [[Loki]]） |
| **Tempo** | 分散式追蹤 |
| **Elasticsearch** | 全文搜索、日誌分析 |
| **MySQL/PostgreSQL** | 業務資料庫 |
| **InfluxDB** | 時間序列資料庫 |

設定 Prometheus Data Source：
```
Grafana UI → Configuration → Data Sources → Add data source
→ 選 Prometheus → 填入 URL（如 http://prometheus:9090）→ Save & Test
```

### Dashboard — 儀表板

> **比喻**：Dashboard 就是汽車的整個儀表板，由多個面板（Panel）組成，每個面板顯示一種資訊。

- 一個 Dashboard 包含多個 Panel
- 可以設定時間範圍（右上角）
- 可以設定**自動刷新**間隔（10s、1m…）
- Dashboard 可以**匯入/匯出 JSON**，方便分享

### Panel — 面板（圖表）

> **比喻**：Panel 是儀表板上的單一圓形表盤或數字顯示，每個 Panel 負責顯示一種指標。

常見 Panel 類型：

| Panel 類型 | 適用場景 | 範例 |
|-----------|---------|------|
| **Time series** | 時間趨勢折線圖 | CPU 使用率趨勢 |
| **Stat** | 單一數值顯示 | 目前錯誤率 |
| **Gauge** | 儀表盤（0-100%） | 磁碟使用率 |
| **Bar chart** | 分類比較 | 各服務請求數比較 |
| **Table** | 表格顯示 | 所有 Pod 的狀態 |
| **Logs** | 日誌串流 | 搭配 Loki 顯示 log |
| **Heatmap** | 熱力圖（分布） | 請求延遲分布 |

---

## 四、建立第一個 Dashboard

### 步驟流程

```
1. 點左側 + → New Dashboard
2. 點 Add visualization（新增 Panel）
3. 選擇 Data Source（如 Prometheus）
4. 在 Metrics browser 輸入 PromQL
5. 調整圖表類型、標題、顏色
6. 點 Apply 儲存 Panel
7. 重複步驟 2-6 新增更多 Panel
8. 點右上角 Save Dashboard 存檔
```

### 實用 Panel 範例

```promql
# Panel 1：HTTP 請求速率（Time series）
sum by (method) (rate(http_requests_total[5m]))

# Panel 2：HTTP 錯誤率（Stat）
sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
sum(rate(http_requests_total[5m])) * 100

# Panel 3：CPU 使用率（Gauge）
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Panel 4：p99 請求延遲（Time series）
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Panel 5：記憶體使用率（Gauge）
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

---

## 五、Variables — 讓 Dashboard 動態化

> **比喻**：Variables 就像 Dashboard 上的下拉選單，選不同的選項，整個 Dashboard 的圖表都跟著換。

常見用途：
- 選擇要查看哪個 `namespace`
- 選擇要查看哪個 `instance`（Pod）
- 選擇環境：`dev / staging / prod`

### 設定 Variable

```
Dashboard Settings → Variables → New Variable

Type: Query
Name: namespace
Query: label_values(kube_pod_info, namespace)   ← 從 Prometheus 取得所有值
```

### 在 PromQL 中使用 Variable

```promql
# $namespace 會被替換成下拉選單選到的值
sum by (pod) (
  rate(http_requests_total{namespace="$namespace"}[5m])
)
```

這樣一個 Dashboard 就能看所有 namespace，不用每個 namespace 建一個 Dashboard。

---

## 六、Alerting — Grafana 警報

> 除了 [[Prometheus]] 的 Alertmanager，Grafana 本身也可以設定警報規則。

```
Panel → Edit → Alert → Create alert rule

設定條件：
  WHEN avg() OF query(A, 5m, now) IS ABOVE 0.05
  ↑ 當過去 5 分鐘的平均值超過 0.05

設定通知：
  Notification channel → Slack / Email / PagerDuty
```

---

## 七、匯入現成 Dashboard

Grafana 官方有大量社群貢獻的 Dashboard，可以直接匯入使用。

```
Grafana UI → Dashboards → Import
→ 輸入 Dashboard ID（從 grafana.com/grafana/dashboards 取得）
→ 選擇 Data Source → Import
```

常用 Dashboard ID：

| Dashboard | ID | 說明 |
|-----------|-----|------|
| Node Exporter Full | 1860 | 完整系統資源監控 |
| Kubernetes Cluster | 7249 | K8s 叢集總覽 |
| Kubernetes Pods | 6417 | Pod 層級監控 |
| Nginx Ingress | 9614 | Nginx 流量監控 |

---

## 八、知識地圖

```
Grafana 核心架構

   資料來源                   Grafana                  使用者
   ┌──────────┐              ┌──────────────────┐
   │Prometheus│ ──PromQL──→  │  Dashboard       │
   │  (指標)   │              │  ┌──────────────┐│
   └──────────┘              │  │ Panel (圖表) ││ ──→ 工程師
   ┌──────────┐              │  │ Panel (圖表) ││ ──→ 維運人員
   │   Loki   │ ──LogQL──→   │  │ Panel (圖表) ││ ──→ 管理者
   │  (日誌)   │              │  └──────────────┘│
   └──────────┘              │  Variables（篩選）│
                             │  Alerting（警報） │
                             └──────────────────┘
```

**延伸學習**：
- 指標資料來源 → [[Prometheus]]
- 日誌資料來源 → [[Loki]]
- 可觀測性概念 → [[Observability]]
