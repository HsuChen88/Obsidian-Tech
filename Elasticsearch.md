# Elasticsearch — 分散式全文搜尋引擎

> **學習目標**：理解 Elasticsearch 的核心資料模型，掌握倒排索引的原理，能夠撰寫基本查詢（match、term、range、bool），並了解 ELK Stack 在日誌分析中的應用。

**相關筆記**：[[Loki]] | [[Observability]] | [[Kibana]] | [[Docker]] | [[Kubernetes]]

---

## 一、什麼是 Elasticsearch？

> **白話比喻**：Elasticsearch 就像是一個極其強大的**圖書館索引系統**。傳統資料庫是按照書架位置找書（根據 ID 或欄位索引），Elasticsearch 是把每本書的每個字都建成索引，你只要說「找有提到 '機器學習' 和 '深度學習' 的書」，它瞬間就能告訴你哪些書有，還能按相關度排序。

Elasticsearch 的特點：

| 特點 | 說明 |
|------|------|
| **全文搜尋** | 搜尋文字內容，不只是精確匹配欄位值 |
| **分散式** | 資料自動分片（Shard）儲存在多個節點，可水平擴展 |
| **近即時** | 寫入後約 1 秒即可被搜尋到 |
| **RESTful API** | 所有操作都透過 HTTP JSON API |
| **底層是 Lucene** | 全文搜尋的核心引擎，ES 提供分散式封裝 |

---

## 二、核心資料模型

> ES 的資料模型很像關聯式資料庫，但有不同叫法。

| Elasticsearch | 關聯式資料庫 | 說明 |
|--------------|------------|------|
| **Index** | Database / Table | 同類型文件的集合（如：`logs-2024-01`） |
| **Document** | Row（一筆資料） | 一個 JSON 物件，是最小儲存單位 |
| **Field** | Column（欄位） | Document 裡的每個 key-value |
| **Mapping** | Schema | 定義每個 Field 的資料型別 |
| **Shard** | — | Index 被分割的片段，分散在各節點 |

### Document 範例

```json
// Index: products
// Document ID: 1
{
  "id": 1,
  "name": "MacBook Pro 14吋",
  "description": "搭載 M3 晶片，效能強大，適合開發者使用",
  "price": 59900,
  "category": "laptop",
  "tags": ["apple", "m3", "開發者"],
  "in_stock": true,
  "created_at": "2024-01-15T10:30:00Z"
}
```

---

## 三、倒排索引（Inverted Index）— ES 的核心原理

> **這是 ES 速度快的關鍵，面試必答！**

> **白話比喻**：一般書的目錄是「第 3 章 → 第 50 頁」（正向索引），而書末的「索引」是「機器學習 → 第 50, 128, 203 頁」（倒排索引）。ES 用的就是後者，把每個詞對應到包含它的所有文件。

### 正向索引 vs 倒排索引

```
正向索引（傳統資料庫）：
  文件 1 → ["Elasticsearch", "是", "搜尋", "引擎"]
  文件 2 → ["Elasticsearch", "分散式", "系統"]
  文件 3 → ["搜尋", "功能", "強大"]

倒排索引（ES）：
  "Elasticsearch" → [文件1, 文件2]
  "搜尋"          → [文件1, 文件3]
  "分散式"        → [文件2]
  "引擎"          → [文件1]
```

**搜尋「Elasticsearch 搜尋」時：**
1. 找 "Elasticsearch" → [文件1, 文件2]
2. 找 "搜尋" → [文件1, 文件3]
3. 取交集或聯集 → 文件1（兩個詞都有，相關度最高）
4. 根據 TF-IDF 或 BM25 算法計算相關度分數排序

---

## 四、基本 CRUD 操作

### REST API 基本操作

```bash
# 新增文件（指定 ID）
PUT /products/_doc/1
{
  "name": "MacBook Pro",
  "price": 59900
}

# 新增文件（自動產生 ID）
POST /products/_doc
{
  "name": "iPad Pro",
  "price": 35900
}

# 取得文件
GET /products/_doc/1

# 更新文件（部分更新）
POST /products/_update/1
{
  "doc": {
    "price": 58900
  }
}

# 刪除文件
DELETE /products/_doc/1

# 查看 Index 資訊
GET /products/_mapping
GET /products/_count
```

---

## 五、查詢語法（Query DSL）

ES 的查詢語言叫做 **Query DSL**，用 JSON 描述查詢條件。

### 全文搜尋 — `match`

> 適合搜尋文字內容，會先分詞再搜尋，不需要完全匹配。

```json
GET /products/_search
{
  "query": {
    "match": {
      "description": "開發者 效能"   // 搜尋包含這些詞的文件（OR 邏輯）
    }
  }
}
```

```json
// 要求所有詞都出現（AND 邏輯）
{
  "query": {
    "match": {
      "description": {
        "query": "開發者 效能",
        "operator": "and"
      }
    }
  }
}
```

### 精確匹配 — `term`

> 適合不需要分詞的欄位：數字、布林值、keyword 類型的字串（如 ID、分類標籤）。

```json
GET /products/_search
{
  "query": {
    "term": {
      "category": "laptop"    // 精確匹配，不分詞
    }
  }
}
```

> [!warning] match vs term 的選擇
> - `match` → 用於 `text` 類型欄位（文章內容、說明）：會先分詞
> - `term` → 用於 `keyword` 類型欄位（ID、分類、狀態）：精確匹配
> 
> 對 `text` 欄位用 `term` 通常找不到東西，因為 text 在儲存時已分詞。

### 範圍查詢 — `range`

```json
GET /products/_search
{
  "query": {
    "range": {
      "price": {
        "gte": 10000,     // greater than or equal
        "lte": 60000      // less than or equal
      }
    }
  }
}

// 日期範圍
{
  "query": {
    "range": {
      "created_at": {
        "gte": "2024-01-01",
        "lte": "2024-12-31",
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```

### 複合查詢 — `bool`

> **最重要的查詢！** 用 `must`、`should`、`must_not`、`filter` 組合多個條件。

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "description": "開發者" } }   // 必須匹配（影響分數）
      ],
      "filter": [
        { "term": { "category": "laptop" } },      // 必須匹配（不影響分數，速度快）
        { "range": { "price": { "lte": 60000 } } }
      ],
      "should": [
        { "term": { "tags": "apple" } }            // 有的話分數加分（非必要）
      ],
      "must_not": [
        { "term": { "in_stock": false } }          // 必須不匹配
      ]
    }
  }
}
```

| bool 子句 | 說明 | 影響相關度分數 |
|----------|------|-------------|
| `must` | 必須匹配（AND） | 是 |
| `filter` | 必須匹配，但不計算分數 | 否（更快！） |
| `should` | 匹配的話加分（OR），不強制 | 是 |
| `must_not` | 必須不匹配（NOT） | 否 |

> [!tip] 效能優化：用 filter 取代 must
> 如果條件只是過濾（不需要相關度排序），用 `filter` 取代 `must`。
> filter 的結果會被快取，查詢速度更快。

---

## 六、聚合（Aggregations）

> **比喻**：就像 SQL 的 `GROUP BY + COUNT / SUM / AVG`，但更強大。

```json
// 統計各分類的商品數量和平均價格
GET /products/_search
{
  "size": 0,          // 只要統計結果，不需要文件內容
  "aggs": {
    "by_category": {
      "terms": {      // GROUP BY category
        "field": "category",
        "size": 10
      },
      "aggs": {       // 巢狀聚合：每個分類的平均價格
        "avg_price": {
          "avg": { "field": "price" }
        }
      }
    }
  }
}

// 回應範例
{
  "aggregations": {
    "by_category": {
      "buckets": [
        { "key": "laptop",  "doc_count": 42, "avg_price": { "value": 45000 } },
        { "key": "phone",   "doc_count": 89, "avg_price": { "value": 28000 } }
      ]
    }
  }
}
```

---

## 七、ELK Stack — 日誌分析的黃金組合

> ELK 是 ES 最常見的應用場景：把應用程式的 log 集中收集、儲存、分析。

```
應用程式 / 伺服器 / K8s Pod
        │  輸出 logs
        ↓
  Logstash / Filebeat（採集與處理）
        │  解析、過濾、轉換
        ↓
  Elasticsearch（儲存與索引）
        │  全文索引，支援複雜查詢
        ↓
     Kibana（視覺化）
        ├── Discover（搜尋 log）
        ├── Dashboard（圖表）
        └── Alerting（告警）
```

| 元件 | 角色 | 類比 |
|------|------|------|
| **Filebeat** | 輕量 Log 採集 Agent（部署在每台機器） | 郵差，收信 |
| **Logstash** | Log 處理管道（解析、過濾、轉換） | 分揀中心 |
| **Elasticsearch** | 儲存與搜尋引擎 | 超級圖書館 |
| **Kibana** | 視覺化與查詢介面 | 圖書館查詢台 |

### 與 Loki 的比較

| 比較項目 | Elasticsearch（ELK） | Loki（PLG） |
|---------|---------------------|------------|
| **索引方式** | 全文索引（所有內容） | 只索引 Labels |
| **儲存成本** | 高 | 低 |
| **搜尋能力** | 強（任意欄位全文搜尋） | 需先用 Labels 篩選 |
| **適用場景** | 需要複雜全文搜尋、多欄位分析 | 雲原生、K8s 日誌、成本優先 |
| **查詢語言** | Query DSL（JSON） | LogQL |

---

## 八、知識地圖

```
Elasticsearch 核心

  資料模型：
  Index → Document（JSON）→ Field
  （類比：Table → Row → Column）

  搜尋原理：
  倒排索引（詞 → 文件列表）
  └── 比正向索引（文件 → 詞）快得多

  查詢語法（Query DSL）：
  ├── match   → 全文搜尋（text 欄位）
  ├── term    → 精確匹配（keyword 欄位）
  ├── range   → 範圍查詢（數字、日期）
  └── bool    → 組合查詢（must/filter/should/must_not）

  ELK Stack：
  Filebeat → Logstash → Elasticsearch → Kibana
```

**延伸學習**：
- 雲原生日誌替代方案 → [[Loki]]
- 可觀測性全貌 → [[Observability]]
- K8s 中部署 ELK → [[Kubernetes]] | [[Helm]]

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **ES 是什麼**：分散式全文搜尋引擎，底層是 Lucene，特色是全文索引和近即時搜尋。

2. **資料模型**：Index（Table）→ Document（Row）→ Field（Column）。

3. **倒排索引**：把「詞 → 文件列表」建成索引，搜尋時直接查詞找文件，比逐筆掃描快得多。

4. **核心查詢**：
   - `match`：全文搜尋，會分詞
   - `term`：精確匹配，不分詞
   - `range`：範圍查詢
   - `bool`：組合多個條件（must / filter / should / must_not）

5. **ELK Stack**：Filebeat（採集）+ Logstash（處理）+ Elasticsearch（儲存）+ Kibana（視覺化），常用於集中式日誌分析。
