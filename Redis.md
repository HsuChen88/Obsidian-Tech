# Redis — 記憶體內鍵值儲存

> **學習目標**：理解 Redis 的核心特性，掌握五種主要資料結構及其對應的應用場景，能夠說明 TTL 的用途，並了解 Cache 的常見問題與解法。

**相關筆記**：[[Database]] | [[Kafka]] | [[Kubernetes]] | [[Cloud Computing]]

---

## 一、什麼是 Redis？

> **白話比喻**：Redis 就像辦公室的**白板**。傳統資料庫是倉庫（硬碟），拿東西要走到倉庫找——很慢。Redis 是把最常用的東西直接寫在白板上（記憶體）——一眼就能看到，速度快幾百倍。但白板有限，而且斷電就沒了（除非有持久化備份）。

Redis（Remote Dictionary Server）的核心特點：

| 特點 | 說明 |
|------|------|
| **In-Memory** | 資料存在 RAM，讀寫速度約 **100,000 次/秒** |
| **豐富資料結構** | 不只是 key-value，支援 List、Hash、Set 等 |
| **TTL（自動過期）** | 可以設定資料多久後自動刪除 |
| **持久化選項** | RDB 快照或 AOF 日誌，可恢復資料 |
| **單執行緒** | 命令執行是單執行緒，不用擔心競態條件（Race Condition） |

---

## 二、五種核心資料結構

### 1. String（字串）— 最基本

> 可以存文字、數字、序列化的 JSON，也是 Counter 的基礎。

```bash
# 基本存取
SET name "Alice"
GET name                  # "Alice"

# 設 TTL（60 秒後自動刪除）
SET session:user123 "token_abc" EX 3600

# 數字操作（原子性，適合計數）
SET page_views 0
INCR page_views           # 1
INCRBY page_views 10      # 11
DECR page_views           # 10

# 只有不存在時才設定（防止覆蓋，分散式鎖常用）
SET lock:order-456 "processing" NX EX 30
```

**適用場景**：快取、Session Token、計數器、分散式鎖

---

### 2. Hash（雜湊）— 儲存物件

> 把一個物件的多個欄位存在一個 key 下，比序列化整個物件更節省空間。

```bash
# 儲存 User 物件
HSET user:1001 name "Alice" email "alice@example.com" age 30

# 取得單一欄位
HGET user:1001 name        # "Alice"

# 取得所有欄位
HGETALL user:1001
# 1) "name"
# 2) "Alice"
# 3) "email"
# 4) "alice@example.com"
# 5) "age"
# 6) "30"

# 更新單一欄位（不需要讀出整個物件）
HSET user:1001 age 31

# 刪除欄位
HDEL user:1001 age
```

**適用場景**：儲存使用者資料、商品資料等有多個欄位的物件

---

### 3. List（列表）— 有序可重複

> 雙向鏈結串列，可以從頭或尾加入/取出元素，天然適合做佇列。

```bash
# 加入元素（L = left/頭部，R = right/尾部）
LPUSH notifications:user1 "你有新訊息"
RPUSH notifications:user1 "你的訂單已出貨"

# 取得元素（0 到 -1 = 全部）
LRANGE notifications:user1 0 -1
# 1) "你有新訊息"    （最新加的在前）
# 2) "你的訂單已出貨"

# 取出並移除（做 Queue 用）
LPOP notifications:user1   # 取出頭部
RPOP notifications:user1   # 取出尾部

# 限制長度（只保留最新 100 筆）
LTRIM notifications:user1 0 99

# 查看長度
LLEN notifications:user1
```

**適用場景**：訊息佇列、通知列表、最新活動記錄（只保留最近 N 筆）

---

### 4. Set（集合）— 無序不重複

> 集合運算（交集、聯集、差集）是其強項。

```bash
# 加入元素（自動去重）
SADD tags:article1 "javascript" "nodejs" "backend"
SADD tags:article2 "javascript" "react" "frontend"

# 查看所有成員
SMEMBERS tags:article1     # {"javascript", "nodejs", "backend"}

# 交集（兩篇文章共同的標籤）
SINTER tags:article1 tags:article2    # {"javascript"}

# 聯集
SUNION tags:article1 tags:article2    # 全部標籤

# 差集（article1 有但 article2 沒有的）
SDIFF tags:article1 tags:article2     # {"nodejs", "backend"}

# 判斷是否存在
SISMEMBER tags:article1 "javascript"  # 1（存在）

# 記錄今日活躍用戶（Set 自動去重）
SADD active_users:2024-01-15 "user123" "user456" "user123"
SCARD active_users:2024-01-15  # 2（自動去重）
```

**適用場景**：標籤系統、好友關係（共同好友 = 交集）、活躍用戶統計、抽獎（隨機取出）

---

### 5. Sorted Set（有序集合）— 排行榜神器

> 每個成員有一個**分數（Score）**，按分數自動排序，是做排行榜的最佳資料結構。

```bash
# 加入成員（score member）
ZADD leaderboard 1500 "Alice"
ZADD leaderboard 2300 "Bob"
ZADD leaderboard 1800 "Charlie"
ZADD leaderboard 2300 "Dave"

# 取得排行榜（低分到高分，0 = 第1名索引）
ZRANGE leaderboard 0 -1 WITHSCORES
# 1) "Alice"   2) "1500"
# 3) "Charlie" 4) "1800"
# 5) "Bob"     6) "2300"
# 7) "Dave"    8) "2300"

# 取得排行榜（高分到低分，前 3 名）
ZREVRANGE leaderboard 0 2 WITHSCORES

# 取得某人的排名（0-based，從低到高）
ZRANK leaderboard "Bob"     # 2（第3名，從0算）
ZREVRANK leaderboard "Bob"  # 1（倒數第2名 = 正數第2名）

# 更新分數（+100 分）
ZINCRBY leaderboard 100 "Alice"

# 取得某分數範圍的成員
ZRANGEBYSCORE leaderboard 1800 2500 WITHSCORES
```

**適用場景**：遊戲排行榜、熱門文章排序（按瀏覽量）、延遲任務（Score = 執行時間戳）

---

## 三、TTL — 自動過期機制

> **比喻**：TTL 就像食物的「有效期限」。過期後 Redis 自動丟棄，不需要程式主動清理。

```bash
# 設定 key 的過期時間（秒）
SET session:abc123 "user_data" EX 3600    # 1 小時後過期
SET temp_code:456  "verification" EX 300  # 5 分鐘後過期

# 對已有的 key 設定過期時間
EXPIRE user:1001 86400              # 24 小時後過期

# 查看還剩多少秒
TTL session:abc123                  # 3543（還有 3543 秒）
TTL permanent_key                   # -1（永久，沒有過期時間）
TTL deleted_key                     # -2（key 不存在）

# 移除過期時間（變為永久）
PERSIST session:abc123
```

**TTL 的常見應用**：

| 場景 | TTL 設定 |
|------|---------|
| 登入 Session Token | 30 分鐘 ~ 1 天 |
| Email 驗證碼 | 5 ~ 15 分鐘 |
| API 快取 | 1 分鐘 ~ 1 小時（視資料變動頻率） |
| 限流計數器 | 1 秒 ~ 1 分鐘 |

---

## 四、主要使用場景

### 場景一：Cache（快取）

> **模式**：先查 Redis，沒有才查資料庫，查完存入 Redis。

```
請求來了
    │
    ↓
查 Redis（快）
    ├── 命中（Cache Hit）→ 直接回傳，不查 DB
    └── 未命中（Cache Miss）
            │
            ↓
        查資料庫（慢）
            │
            ↓
        存入 Redis（設 TTL）
            │
            ↓
        回傳結果
```

```javascript
// Node.js 快取範例
async function getUser(userId) {
  const cacheKey = `user:${userId}`;

  // 1. 先查 Redis
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);   // Cache Hit
  }

  // 2. 查資料庫
  const user = await db.users.findById(userId);

  // 3. 存入 Redis，10 分鐘後過期
  await redis.setex(cacheKey, 600, JSON.stringify(user));

  return user;
}
```

---

### 場景二：Session 管理

```javascript
// 登入時建立 Session
const sessionId = generateUUID();
await redis.setex(
  `session:${sessionId}`,
  3600,                              // 1 小時過期
  JSON.stringify({ userId, role })
);

// 每次請求時驗證 Session
const session = await redis.get(`session:${req.sessionId}`);
if (!session) throw new Error('Session 已過期，請重新登入');
```

---

### 場景三：排行榜

```javascript
// 使用者答題得分
await redis.zincrby('daily_rank', score, userId);

// 取得前 10 名
const top10 = await redis.zrevrange('daily_rank', 0, 9, 'WITHSCORES');

// 取得自己的名次
const rank = await redis.zrevrank('daily_rank', userId);
console.log(`你目前排名第 ${rank + 1} 名`);
```

---

### 場景四：Pub/Sub（發布/訂閱）

```bash
# 訂閱頻道（等待訊息）
SUBSCRIBE notifications:user123

# 發布訊息
PUBLISH notifications:user123 "你有新的留言！"
```

> [!note] Redis Pub/Sub vs Kafka
> Redis Pub/Sub 是即發即收，訂閱者不在線就收不到（沒有持久化）。  
> Kafka 會保留訊息，適合需要可靠傳遞的場景。  
> Redis Pub/Sub 適合即時通知，如 WebSocket 推播。

---

## 五、Cache 的常見問題

### 問題一：Cache Miss（快取未命中）

> 正常現象，但大量 Cache Miss 會讓資料庫壓力倍增。

```
解法：
- 適當的 TTL（不要太短）
- 快取預熱（系統啟動時主動把熱門資料載入快取）
- 讀多寫少的資料適合長 TTL
```

### 問題二：Cache Penetration（快取穿透）

> **問題**：查詢一個**根本不存在**的資料（如 userId = -1）。Redis 沒有，每次都打到資料庫，大量此類請求會癱瘓 DB。

```
解法一：快取空值
    → 即使 DB 也沒有，也在 Redis 存 null（短 TTL）
    → 下次同樣查詢直接從 Redis 回傳 null，不打 DB

解法二：Bloom Filter
    → 在快取層前加一個過濾器
    → 如果資料「肯定不存在」，直接拒絕，不查 Redis 也不查 DB
```

### 問題三：Cache Avalanche（快取雪崩）

> **問題**：大量 key 在**同一時間**過期，所有請求同時打到資料庫，DB 瞬間被壓垮。

```
解法：TTL 加上隨機值（避免同時過期）
    原本：TTL = 3600
    改為：TTL = 3600 + random(0, 300)  // 加減 5 分鐘的隨機值
```

### 問題四：Cache Breakdown（快取擊穿）

> **問題**：某個**熱門 key** 突然過期，大量並發請求同時去查 DB。

```
解法：互斥鎖（Mutex）
    → 只讓第一個請求去查 DB，其他請求等待
    → 第一個查完後存入 Redis，其他人讀快取
```

---

## 六、Redis vs Memcached

| 比較項目 | Redis | Memcached |
|---------|-------|-----------|
| **資料結構** | 豐富（String/Hash/List/Set/ZSet） | 只有 String |
| **持久化** | 支援（RDB/AOF） | 不支援 |
| **Pub/Sub** | 支援 | 不支援 |
| **叢集** | 原生支援 Redis Cluster | 需要客戶端分片 |
| **記憶體效率** | 略低（功能更多） | 略高（更精簡）|
| **適用場景** | 絕大多數場景 | 純快取，需要極致效能 |

> 現代開發幾乎都選 Redis，功能更豐富，Memcached 的優勢已不明顯。

---

## 七、知識地圖

```
Redis 全景

  五種資料結構：
  String   → 快取、計數器、Session、分散式鎖
  Hash     → 物件儲存（User、Product）
  List     → 訊息佇列、通知列表
  Set      → 標籤、好友關係（交集/聯集）
  ZSet     → 排行榜、延遲任務

  TTL：
  設定過期時間 → 快取自動失效，不需手動清理

  Cache 問題：
  Cache Miss      → 正常，快取預熱改善
  Cache Penetration → 查詢不存在的資料 → 快取空值 / Bloom Filter
  Cache Avalanche   → 大量 key 同時過期 → TTL 加隨機值
  Cache Breakdown   → 熱門 key 過期 → 互斥鎖
```

**延伸學習**：
- 資料持久化比較 → [[Database]]
- 非同步訊息傳遞 → [[Kafka]]
- 在 K8s 部署 Redis → [[Kubernetes]] | [[Helm]]

---

## 八、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Redis 是什麼**：In-memory key-value store，資料存在 RAM，讀寫速度極快（~100,000 ops/s）。

2. **五種資料結構**：
   - **String**：快取、計數器
   - **Hash**：物件（User 資料）
   - **List**：佇列、通知列表
   - **Set**：標籤、集合運算
   - **Sorted Set**：排行榜（有分數排序）

3. **TTL**：`EXPIRE key seconds` 設定過期時間，到期自動刪除，是 Cache 管理的核心機制。

4. **Cache 三大問題**：
   - **穿透**：查不存在的資料 → 快取空值
   - **雪崩**：大量 key 同時過期 → TTL 加隨機值
   - **擊穿**：熱門 key 過期 → 互斥鎖
