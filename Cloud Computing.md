# Cloud Computing — 雲端運算

> **學習目標**：理解雲端運算的三種服務模型（IaaS/PaaS/SaaS），掌握公有/私有/混合雲的差異，能夠解釋 Scalability、Availability、Fault Tolerance 的概念，並理解 Serverless 的本質。

**相關筆記**：[[AWS SAM]] | [[Kubernetes]] | [[Docker]] | [[Nginx]] | [[DNS]]

---

## 一、什麼是雲端運算？

> **白話比喻**：以前蓋房子要自己買地、蓋牆、拉電線。雲端就像「租房子」，你需要什麼規格的房間，按月付費，不需要自己維護水電管線。要搬更大的房間？打個電話就好。

雲端的核心價值：

| 問題 | 雲端的解法 |
|------|-----------|
| 流量突然暴增，伺服器撐不住 | 自動 Auto Scaling，瞬間擴充 |
| 購買伺服器需要大量前期資本 | 按使用量付費（Pay-as-you-go） |
| 機房停電導致服務中斷 | 多可用區部署，自動容錯 |
| 維護伺服器佔用工程師時間 | 託管服務（雲商負責底層維護） |

---

## 二、三種服務模型：IaaS / PaaS / SaaS

> **最常被問的概念之一！** 用「蓋房子 vs 租房子 vs 住飯店」來記。

### 比喻：披薩店

```
自己開店（On-Premises）
    └── 店面、烤箱、食材、廚師、服務員，全部自己管

IaaS（租廚房）
    └── 雲商提供：電、水、廚房設備
    └── 你負責：食材、廚師、服務員、菜單

PaaS（半成品）
    └── 雲商提供：電、水、廚房設備、基本食材、廚師
    └── 你負責：菜單（只要寫程式）

SaaS（叫外賣）
    └── 全部都好了，你只要用就好
```

### 正式定義與例子

| 模型 | 全名 | 你管什麼 | 雲商管什麼 | 典型範例 |
|------|------|---------|-----------|---------|
| **IaaS** | Infrastructure as a Service | OS、Runtime、應用程式、資料 | 硬體、網路、虛擬化 | AWS EC2、GCP Compute Engine、Azure VM |
| **PaaS** | Platform as a Service | 應用程式、資料 | OS、Runtime、中介軟體、硬體 | Heroku、AWS Elastic Beanstalk、Google App Engine |
| **SaaS** | Software as a Service | 使用與設定 | 一切 | Gmail、Slack、GitHub、Notion、Salesforce |

### 責任範圍圖

```
              你管    雲商管
              ↓        ↓
On-Premises：[全部]
IaaS：       [應用 | 資料 | OS | Runtime] [硬體 | 虛擬化 | 網路]
PaaS：       [應用 | 資料]               [OS | Runtime | 中介 | 硬體]
SaaS：       [設定 | 使用]               [全部]
```

---

## 三、三種雲端部署模型

| 模型 | 說明 | 優點 | 缺點 | 適用場景 |
|------|------|------|------|---------|
| **Public Cloud** | 資源由雲商擁有，多租戶共用 | 低成本、高彈性、零維護 | 資料主控權較低 | 新創公司、一般 SaaS 產品 |
| **Private Cloud** | 資源專屬一個組織（自建或租用） | 資料主控、高安全性 | 成本高、需要維護 | 政府、金融、醫療等高監管行業 |
| **Hybrid Cloud** | 公有 + 私有雲混合 | 靈活、核心資料放私有 | 架構複雜 | 大型企業：敏感資料在私有，彈性擴展用公有 |

> [!note] 實務中的 Hybrid Cloud 場景
> 銀行案例：
> - 客戶帳戶資料 → 自家私有雲（合規要求）
> - 行銷網站、分析報表 → AWS Public Cloud（彈性低成本）
> - 兩者透過 VPN 或 Direct Connect 互通

---

## 四、核心概念三角形

### Scalability（可擴展性）

> **比喻**：生意好，要能增開分店或讓每家店更大。

```
垂直擴展（Scale Up）：把一台伺服器升級
    └── 1 vCPU → 8 vCPU；4GB RAM → 64GB RAM
    └── 有上限，成本高，有停機風險

水平擴展（Scale Out）：增加更多台伺服器
    └── 1 台 → 10 台 → 100 台（前面放 Load Balancer）
    └── 幾乎無上限，雲端的主流做法
```

**Auto Scaling**：根據流量自動增減機器數量

```
流量低峰（凌晨）：2 台 → 成本低
流量高峰（午餐）：自動擴展到 20 台
流量退去：自動縮減回 2 台
```

### Availability（可用性）

> **比喻**：服務「幾乎永遠開著」。用 99.9% / 99.99% 來衡量。

```
可用性      每年允許停機時間
99%         87.6 小時
99.9%       8.76 小時（俗稱「三個9」）
99.99%      52.6 分鐘（「四個9」）
99.999%     5.26 分鐘（「五個9」）
```

**提高可用性的方法**：
- 多可用區（Multi-AZ）部署：一個 AZ 出問題，其他 AZ 接手
- Load Balancer：把流量分散，避免單點故障
- Health Check：自動偵測並移除不健康的節點

### Fault Tolerance（容錯性）

> **比喻**：飛機有四個引擎，一個壞了還能飛，服務完全不受影響。  
> 與 High Availability 的差異：HA 是「盡快恢復」，FT 是「完全不中斷」。

```
High Availability（高可用）：
    → 有短暫中斷但很快恢復（秒級）
    → 成本較低

Fault Tolerance（容錯）：
    → 零中斷，使用者完全感知不到故障
    → 需要即時備援，成本高
```

### Elasticity（彈性）vs Scalability

| 概念 | 說明 |
|------|------|
| **Scalability** | 系統能夠擴展（通常是手動或計劃性的） |
| **Elasticity** | 系統能夠根據需求**自動**伸縮（雲端的強項） |

---

## 五、Serverless — 無伺服器運算

> **白話比喻**：傳統後端是「租一個房間，24 小時付租金，不管有沒有人來」。Serverless 是「按摩椅，只有坐的時候才付錢，沒人坐的時候不收費」。

**Serverless 的本質**：
- 你只寫「函數邏輯」，不管伺服器
- 有請求進來才執行，執行完就消失
- 按「執行次數 × 執行時間」計費
- 雲商負責伸縮、容錯、底層維護

```
傳統後端（EC2）：
  伺服器 24 小時運行 → 付全天費用 → 無流量也在跑

Serverless（Lambda）：
  有請求 → 函數啟動（毫秒級）→ 執行 → 結束
  無請求 → 不存在，不收費
```

### 主要 Serverless 服務

| 雲商 | 服務 | 說明 |
|------|------|------|
| **AWS** | Lambda | 最常見，支援 Node.js、Python、Java 等 |
| **GCP** | Cloud Functions / Cloud Run | Cloud Run 支援容器，更彈性 |
| **Azure** | Azure Functions | 微軟生態 |

### Serverless 的優缺點

| 優點 | 缺點 |
|------|------|
| 不用管伺服器 | 冷啟動（Cold Start）延遲 |
| 自動伸縮到零 | 執行時間限制（AWS Lambda 最多 15 分鐘） |
| 按用量計費（量少時極便宜） | 無狀態（State 需要外部儲存） |
| 快速部署 | Debug 相對困難 |

> [!note] 冷啟動（Cold Start）是什麼？
> 當函數一段時間沒有請求，底層環境會被回收。下次有請求時需要重新初始化（載入 Runtime、Code），這段時間就是「冷啟動」，通常 100ms ~ 1000ms。
> 解決方法：Provisioned Concurrency（預熱），但會增加費用。

---

## 六、重要雲端概念

### Region 和 Availability Zone（AZ）

```
AWS 全球架構

  Region（地區）：ap-northeast-1（東京）
      │
      ├── AZ-a（ap-northeast-1a）── 獨立機房
      ├── AZ-b（ap-northeast-1b）── 獨立機房
      └── AZ-c（ap-northeast-1c）── 獨立機房

  Region 之間：光纜連接，延遲 > 50ms
  AZ 之間：低延遲連接（< 2ms），但電力/網路獨立
```

**為什麼要跨 AZ 部署？**
- 一個 AZ 的電力或網路出問題，其他 AZ 不受影響
- 這是雲端高可用的基礎設計

### CDN（Content Delivery Network）

> **比喻**：出版社在全台灣各縣市都有倉庫，書單出來後立刻分發到各地倉庫。讀者到附近的倉庫取書，不用每次都去台北總部。

```
使用者（高雄）
    │  GET /image/logo.png
    ↓
CDN 邊緣節點（高雄）← 有快取 → 直接回傳（低延遲）
    │                  無快取 ↓
                  Origin Server（美國）→ 回傳並快取到邊緣節點
```

代表服務：AWS CloudFront、Cloudflare、Akamai

---

## 七、主流雲商比較

| 服務類別 | AWS | GCP | Azure |
|---------|-----|-----|-------|
| **VM** | EC2 | Compute Engine | Virtual Machine |
| **Serverless** | Lambda | Cloud Functions | Azure Functions |
| **容器服務** | ECS / EKS | GKE | AKS |
| **物件儲存** | S3 | Cloud Storage | Blob Storage |
| **關聯式 DB** | RDS | Cloud SQL | Azure SQL |
| **NoSQL** | DynamoDB | Firestore | Cosmos DB |
| **DNS** | Route 53 | Cloud DNS | Azure DNS |
| **CDN** | CloudFront | Cloud CDN | Azure CDN |

---

## 八、知識地圖

```
雲端運算全景

  服務模型（你管多少？）
  IaaS → PaaS → SaaS
  （管得多）    （管得少）

  部署模型：
  Public（彈性低成本）
  Private（安全合規）
  Hybrid（兩者兼顧）

  核心能力：
  Scalability → 能擴展（Scale Up / Scale Out）
  Availability → 能持續運行（多 AZ 部署）
  Fault Tolerance → 出錯不中斷
  Elasticity → 自動伸縮

  Serverless：
  不管伺服器，按執行計費，冷啟動是主要缺點
```

**延伸學習**：
- AWS Serverless 開發框架 → [[AWS SAM]]
- 容器編排在雲端 → [[Kubernetes]]
- 雲端 DNS 服務 → [[DNS]]

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **IaaS / PaaS / SaaS**：
   - IaaS：租虛擬機（AWS EC2），你管 OS 以上
   - PaaS：租平台（Heroku），你只管程式碼
   - SaaS：直接用產品（Gmail），你只負責使用

2. **Public / Private / Hybrid Cloud**：
   - Public：多租戶共用，彈性高成本低
   - Private：專屬一個組織，安全性高
   - Hybrid：兩者結合，敏感資料私有，彈性擴展公有

3. **Scalability vs Availability vs Fault Tolerance**：
   - Scalability：能擴展（垂直/水平）
   - Availability：持續可用（99.9%，多 AZ）
   - Fault Tolerance：容錯，故障時零中斷

4. **Serverless**：不管伺服器，函數按需執行，按用量計費，適合事件驅動的輕量工作。主要缺點：冷啟動延遲。
