### Grafana / Prometheus / Loki

**要能說出：**

- **Prometheus**：pull-based metrics 收集，使用 PromQL 查詢
- **Grafana**：視覺化儀表板，可接 Prometheus、Loki 等 data source
- **Loki**：log 聚合系統（類比 Prometheus 但針對 log）
- 三者的關係：Prometheus 收 metrics，Loki 收 logs，Grafana 統一顯示
- 知道 alerting 的概念（設定 threshold 自動告警）