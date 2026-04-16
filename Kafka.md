# Kafka — 分散式訊息串流平台

> **學習目標**：理解 Kafka 的核心架構（Producer/Consumer/Broker/Topic/Partition），能夠說明為何使用 Kafka（非同步解耦、削峰填谷），掌握 Consumer Group 和 Offset 的概念，並了解訊息傳遞保證（At-least-once / Exactly-once）。

**相關筆記**：[[Redis]] | [[Database]] | [[Kubernetes]] | [[Cloud Computing]]

---

## 一、什麼是 Kafka？為什麼要用它？

> **白話比喻一（沒有 Kafka 的世界）**：
> 電商下單後，系統要同時：扣庫存、寄確認信、通知倉庫、更新 CRM、計算業績...
> 如果每個步驟都是直接呼叫，任何一個子系統掛掉，整個下單就失敗了。而且流量高峰時每秒 10,000 筆訂單，每個系統都要直接扛這個壓力。
>
> **白話比喻二（有 Kafka 的世界）**：
> Kafka 就像一個**超大容量的郵局中轉站**。下單服務只要把「訂單已建立」這個訊息投遞到郵局，就可以回應使用者「下單成功」了。其他系統各自從郵局取件（按自己的速度），郵局也不會把信丟掉（訊息持久化）。

Kafka 解決的核心問題：

| 問題 | Kafka 的解法 |
|------|------------|
| 系統緊耦合（A 壞 B 也壞） | 非同步解耦，生產者/消費者互不依賴 |
| 流量高峰壓垮後端 | 削峰填谷，訊息先存 Kafka，消費者按能力消費 |
| 多個系統需要同一份資料 | 一個 Topic 可以有多個 Consumer Group 各自消費 |
| 資料管道需要高吞吐 | 分散式架構，吞吐量可達每秒數百萬條訊息 |

---

## 二、核心架構

```
Producer（生產者）
    │  發送訊息到 Topic
    ↓
┌───────────────────────────────────────────────────────┐
│                    Kafka Cluster                       │
│                                                       │
│  Broker 1        Broker 2        Broker 3             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐          │
│  │ Topic A  │   │ Topic A  │   │ Topic A  │          │
│  │ Part. 0  │   │ Part. 1  │   │ Part. 2  │          │
│  │[msg1][msg2]  │[msg3][msg4]  │[msg5][msg6]         │
│  └──────────┘   └──────────┘   └──────────┘          │
│                                                       │
└───────────────────────────────────────────────────────┘
    │  從 Partition 讀取訊息
    ↓
Consumer Group A              Consumer Group B
（訂單系統）                  （分析系統）
  Consumer 1 → Partition 0    Consumer 4 → 全部 Partition
  Consumer 2 → Partition 1
  Consumer 3 → Partition 2
```

---

## 三、五個核心概念

### Broker — Kafka 伺服器

> 就是一台 Kafka 伺服器節點。多個 Broker 組成 Kafka Cluster，負責儲存和傳遞訊息。

```
Kafka Cluster = 多台 Broker
一個 Broker 掛掉 → 其他 Broker 的副本接管（高可用）
```

### Topic — 訊息分類

> **比喻**：郵局的「信件分類格」。`order-created` 放訂單訊息，`user-registered` 放註冊訊息，不同類型的訊息放不同格子。

```bash
# 常見的 Topic 命名方式
order-created          # 訂單建立
order-paid             # 訂單付款
user-registered        # 用戶註冊
inventory-updated      # 庫存更新
notification-email     # Email 通知任務
```

### Partition — 分區（擴展吞吐量的關鍵）

> **比喻**：超市收銀台。一個收銀台（Partition 0）只能一個一個結帳（有序）。多開幾台收銀台（多個 Partition），整體吞吐量就成倍提升。

```
Topic: order-created
  ├── Partition 0：[msg1, msg4, msg7, ...]  ← 同一個 Partition 內有序
  ├── Partition 1：[msg2, msg5, msg8, ...]
  └── Partition 2：[msg3, msg6, msg9, ...]

訊息如何決定進哪個 Partition？
  ├── 指定 Key → Hash(Key) % PartitionCount
  │   （同一個 Key 的訊息永遠在同一個 Partition，保證有序）
  └── 沒有 Key → Round Robin（輪流分配）
```

> [!note] 為什麼 Partition 很重要？
> - **吞吐量**：Partition 數 = 最大並行消費者數（Consumer Group 內）
> - **有序性**：Kafka 保證**同一個 Partition 內**訊息有序，跨 Partition 不保證
> - **一旦建立不能減少**：Partition 數量只能增加，不能減少，要謹慎設計

### Offset — 訊息位置指標

> **比喻**：書籤。每條訊息在 Partition 裡都有一個遞增的編號（Offset），Consumer 記住自己讀到哪個 Offset，下次從那裡繼續。

```
Partition 0：
  Offset 0: {"orderId": "001", "amount": 500}   ← 已消費
  Offset 1: {"orderId": "002", "amount": 300}   ← 已消費
  Offset 2: {"orderId": "003", "amount": 700}   ← Consumer 正在這裡
  Offset 3: {"orderId": "004", "amount": 200}   ← 未消費
  Offset 4: {"orderId": "005", "amount": 900}   ← 未消費
```

**Offset 的關鍵特性**：
- 訊息不會因為被消費而刪除（保留到設定的 `retention.ms` 時間）
- Consumer 可以重播（Replay）：把 Offset 倒回去重新消費歷史訊息
- Consumer 崩潰重啟後，從上次 Commit 的 Offset 繼續，不會漏訊息

### Consumer Group — 水平擴展消費能力

> **比喻**：快遞公司分配送貨區域。一個 Consumer Group 就是一個送貨團隊，每個 Consumer（送貨員）負責幾個 Partition（送貨區域）。加人（Consumer）可以分攤工作，但 Consumer 數不能超過 Partition 數（多的人會閒著）。

```
Topic: order-created（3 個 Partition）

情境 1：1 個 Consumer
    Consumer 1 → Partition 0, 1, 2（一個人扛所有）

情境 2：3 個 Consumer（最佳）
    Consumer 1 → Partition 0
    Consumer 2 → Partition 1
    Consumer 3 → Partition 2

情境 3：4 個 Consumer（多一個閒著）
    Consumer 1 → Partition 0
    Consumer 2 → Partition 1
    Consumer 3 → Partition 2
    Consumer 4 → 閒置（沒有 Partition 可分）

情境 4：兩個獨立的 Consumer Group
    Group A（訂單系統）：獨立消費，有自己的 Offset
    Group B（分析系統）：獨立消費，有自己的 Offset
    → 同一個 Topic 的訊息，兩組各自消費一份完整的
```

---

## 四、為什麼用 Kafka？兩大核心場景

### 場景一：非同步解耦

```
沒有 Kafka（同步，緊耦合）：
  下單 → [扣庫存] → [寄信] → [通知倉庫] → [更新CRM] → 回應用戶
  任一步驟失敗 → 整個下單失敗
  整體耗時 = 所有步驟加總

有了 Kafka（非同步，鬆耦合）：
  下單 → 發送 "order-created" 到 Kafka → 立即回應用戶
           │
           ├── 庫存服務消費（按自己速度）
           ├── Email 服務消費（按自己速度）
           ├── 倉庫系統消費（按自己速度）
           └── CRM 系統消費（按自己速度）
  Email 服務掛掉 → 其他服務不受影響，Email 服務恢復後繼續消費
```

### 場景二：削峰填谷

```
流量高峰（例：秒殺活動）：
  瞬間 50,000 req/s → 直接打後端 → DB 壓力爆炸

有 Kafka：
  50,000 req/s 訊息寫入 Kafka（Kafka 撐得住）
      ↓
  後端服務按照自己能力（如 5,000 req/s）慢慢消費
      ↓
  DB 壓力平穩，不被瞬間峰值壓垮
```

---

## 五、訊息傳遞保證

> **面試加分項！** Kafka 提供三種傳遞語意，要能說清楚差異。

| 語意 | 說明 | 可能情況 | 適用場景 |
|------|------|---------|---------|
| **At-most-once** | 最多一次，可能丟訊息 | Consumer 消費後 Crash，訊息遺失 | 日誌收集（少量丟失可接受） |
| **At-least-once** | 至少一次，可能重複 | Consumer 消費後 Commit 前 Crash，重啟後重複消費 | **Kafka 預設**，大多數場景 |
| **Exactly-once** | 恰好一次，不重複不遺失 | 最嚴格的保證 | 金融交易、不能重複扣款 |

### At-least-once（預設）的處理方式

```
問題：訊息可能被處理兩次（重複消費）

解法：**冪等性（Idempotency）**
    → 設計消費者邏輯，讓同一條訊息被處理兩次和一次結果相同

例子：
  訂單付款訊息 → 用 orderId 作為去重 key
  → 資料庫設 UNIQUE constraint 在 orderId
  → 即使消費兩次，INSERT 第二次時失敗，不會重複扣款
```

### Kafka 的 Offset Commit 策略

```
Auto Commit（自動，at-least-once 風險）：
  Consumer 消費訊息
  定時自動 commit offset（不管有沒有處理完）
  → 如果處理到一半 Crash，重啟後可能跳過一些訊息

Manual Commit（手動，更可靠）：
  Consumer 消費並成功處理訊息
  主動呼叫 commitSync() / commitAsync()
  → 確保處理完才記錄 Offset，不會遺失
```

---

## 六、SDK 使用範例

### Python（kafka-python）

```python
from kafka import KafkaProducer, KafkaConsumer
import json

# ── Producer ──────────────────────────────────
producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    key_serializer=lambda k: k.encode('utf-8') if k else None
)

# 發送訊息（帶 Key，確保同一 orderId 進同一 Partition）
producer.send(
    topic='order-created',
    key='order-001',
    value={
        'orderId': 'order-001',
        'userId': 'user-123',
        'amount': 599,
        'items': ['product-A', 'product-B']
    }
)
producer.flush()    # 確保訊息送出
print("訊息已發送")

# ── Consumer ──────────────────────────────────
consumer = KafkaConsumer(
    'order-created',
    bootstrap_servers=['localhost:9092'],
    group_id='inventory-service',       # Consumer Group ID
    value_deserializer=lambda x: json.loads(x.decode('utf-8')),
    auto_offset_reset='earliest',       # 從最舊的訊息開始消費
    enable_auto_commit=False            # 關閉自動 commit（手動控制）
)

for message in consumer:
    order = message.value
    print(f"收到訂單: {order['orderId']}, 金額: {order['amount']}")

    # 處理業務邏輯（扣庫存）
    try:
        deduct_inventory(order['items'])
        consumer.commit()               # 處理成功才 commit offset
    except Exception as e:
        print(f"處理失敗: {e}")
        # 不 commit，下次重新消費這條訊息
```

### Node.js（kafkajs）

```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

// ── Producer ──────────────────────────────────
const producer = kafka.producer();

async function sendOrder(order) {
  await producer.connect();
  await producer.send({
    topic: 'order-created',
    messages: [{
      key: order.orderId,           // Key 決定進哪個 Partition
      value: JSON.stringify(order)
    }]
  });
  console.log('訊息已發送:', order.orderId);
}

// ── Consumer ──────────────────────────────────
const consumer = kafka.consumer({ groupId: 'email-service' });

async function startConsumer() {
  await consumer.connect();
  await consumer.subscribe({ topic: 'order-created', fromBeginning: false });

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const order = JSON.parse(message.value.toString());
      console.log(`處理訂單 ${order.orderId}，Partition: ${partition}`);

      // 寄出確認信
      await sendConfirmationEmail(order);
    }
  });
}
```

---

## 七、Kafka vs Redis Pub/Sub vs RabbitMQ

| 比較項目 | Kafka | Redis Pub/Sub | RabbitMQ |
|---------|-------|--------------|---------|
| **訊息持久化** | 是（保留到 retention 時間） | 否（即發即失） | 是 |
| **訊息重播** | 是（調整 Offset） | 否 | 否 |
| **吞吐量** | 極高（百萬/秒） | 高 | 中 |
| **訊息順序** | Partition 內有序 | 無 | 有（Queue 內） |
| **Consumer Group** | 是（多 Group 獨立消費） | 否 | 是（但不同模式） |
| **適用場景** | 高吞吐、需要重播、事件溯源 | 即時通知、Pub/Sub | 任務佇列、路由複雜的場景 |
| **學習曲線** | 陡 | 平緩 | 中等 |

---

## 八、知識地圖

```
Kafka 核心架構

  Producer
    │ 發送訊息（可帶 Key）
    ↓
  Topic（訊息分類）
    ├── Partition 0 [offset 0, 1, 2, ...]
    ├── Partition 1 [offset 0, 1, 2, ...]
    └── Partition 2 [offset 0, 1, 2, ...]
    ↓
  Consumer Group A          Consumer Group B
  （每個 Partition 分給      （獨立消費全部 Partition）
    一個 Consumer）

  核心概念：
  ├── Partition → 水平擴展吞吐量，同內有序
  ├── Offset → Consumer 的書籤，可重播
  └── Consumer Group → 多個消費者分攤工作

  使用原因：
  ├── 非同步解耦（生產者/消費者互不依賴）
  └── 削峰填谷（先存 Kafka，後端按能力消費）
```

**延伸學習**：
- 即時通知的輕量替代 → [[Redis]]（Pub/Sub）
- 在 K8s 部署 Kafka → [[Kubernetes]] | [[Helm]]
- 雲端托管 Kafka 服務 → [[Cloud Computing]]（AWS MSK、Confluent Cloud）

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Kafka 是什麼**：分散式訊息串流平台，核心用途是非同步解耦和削峰填谷，吞吐量可達每秒百萬條訊息。

2. **五個核心概念**：
   - **Broker**：Kafka 伺服器
   - **Topic**：訊息分類（如 `order-created`）
   - **Partition**：Topic 的分片，同一 Partition 內有序，決定最大並行消費數
   - **Offset**：訊息在 Partition 內的位置，Consumer 的書籤，訊息不因消費而刪除
   - **Consumer Group**：同 Group 的 Consumer 分攤 Partition，不同 Group 各自獨立消費

3. **為什麼用 Kafka**：
   - **非同步解耦**：下單後只發訊息，各下游系統獨立處理，互不影響
   - **削峰填谷**：高峰流量先存 Kafka，後端按能力消費，DB 不被瞬間壓垮

4. **At-least-once vs Exactly-once**：
   - At-least-once（預設）：可能重複消費，需要消費者做冪等處理
   - Exactly-once：不重不漏，成本高，用於金融等不能重複的場景
