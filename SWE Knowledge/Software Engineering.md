# Software Engineering 軟體工程

> 相關筆記：[[Git]] | [[Github Actions]] | [[Jenkins]] | [[Docker]] | [[OOP]]

---

## 一句話理解軟體工程

> 軟體工程不是「寫程式」，是用**系統化的方法**，讓對的人、在對的時間、用對的流程，交付出能長期維護的軟體。

---

## SDLC 軟體開發生命週期

> Software Development Life Cycle：一個軟體從無到有，再到退役的完整旅程。

```
需求分析 → 系統設計 → 實作開發 → 測試驗證 → 部署上線 → 維護運營
   ↑___________________________________________________|（持續迭代）
```

### 各階段說明

| 階段 | 做什麼 | 產出物 | 誰負責 |
|------|--------|--------|--------|
| **需求分析** | 搞清楚要做什麼 | 需求文件（PRD）、User Story | PM、BA、客戶 |
| **系統設計** | 決定怎麼做 | 架構圖、資料庫設計、API 文件 | 架構師、資深工程師 |
| **實作開發** | 真正寫程式 | 原始碼、Unit Test | 工程師 |
| **測試驗證** | 確認符合需求 | 測試報告、Bug Report | QA、工程師 |
| **部署上線** | 把程式放到伺服器 | 部署腳本、Release Note | DevOps、工程師 |
| **維護運營** | 修 Bug、效能優化 | Hotfix、效能報告 | 全體 |

### 常見開發模型

**瀑布模型（Waterfall）：**
```
需求 → 設計 → 開發 → 測試 → 上線

特點：
✅ 流程清晰，文件完整
❌ 需求凍結後很難改，發現問題時已到後期，成本高
適合：需求明確且穩定的專案（如政府採購）
```

**敏捷模型（Agile）：**
```
Sprint 1（2週）：需求→設計→開發→測試→上線 小版本
Sprint 2（2週）：需求→設計→開發→測試→上線 小版本
Sprint 3...

特點：
✅ 快速交付、擁抱變化、持續改善
❌ 需要高度協作，文件較少
適合：需求會變動的現代軟體開發
```

---

## Agile 敏捷開發

> 核心思想：**不要試圖預測未來**，而是快速交付、快速回饋、快速調整。

**Agile 四大價值觀（Agile Manifesto）：**

| 重視 | 勝於 |
|------|------|
| 個人與互動 | 流程與工具 |
| 可運作的軟體 | 詳盡的文件 |
| 與客戶協作 | 合約談判 |
| 回應變化 | 遵循計畫 |

---

## Scrum 框架

> Agile 的一種具體實踐方式，把開發拆成固定週期（Sprint）。

### 核心角色

| 角色 | 職責 |
|------|------|
| **Product Owner（PO）** | 決定做什麼、排優先序，代表客戶/商業需求 |
| **Scrum Master（SM）** | 確保 Scrum 流程運作，移除障礙，不是管人的 |
| **Development Team** | 跨職能團隊（工程師、QA、設計師），自我組織 |

### 核心產出物

```
Product Backlog（產品待辦清單）
│  全部要做的功能/需求，按優先序排列
│  由 PO 維護
│
└── Sprint Backlog（衝刺待辦清單）
       這個 Sprint 要做的項目（從 Product Backlog 挑出來）
       由 Dev Team 維護
       │
       └── Increment（可交付的增量）
              Sprint 結束後，可運作的軟體版本
```

### Sprint 週期（通常 1-4 週）

```
Sprint Planning    實際開發中         Sprint Review      Sprint Retrospective
（衝刺規劃會）      （Daily Standup）   （成果展示）         （回顧會議）
    │                   │                  │                    │
    │ 決定這個           │ 每天 15 分鐘     │ Demo 給             │ 我們做得
    │ Sprint 做什麼      │ 三個問題：       │ Stakeholders        │ 好的？
    │                   │ 1. 昨天做了什麼  │ 看，收集回饋         │ 哪裡可以
    │                   │ 2. 今天要做什麼  │                     │ 改進？
    │                   │ 3. 有什麼阻礙   │                     │
    ▼                   ▼                  ▼                    ▼
[Sprint 開始] ────────────────────────── [Sprint 結束] ────────▶ [下個 Sprint]
```

### Daily Standup（每日站立會議）

三個問題：
1. **昨天**完成了什麼？
2. **今天**打算做什麼？
3. 有什麼**阻礙**？

> 站立是為了讓會議短（15 分鐘內），不是真的要站著。

### Sprint Retrospective（回顧會議）

常用框架（Start / Stop / Continue）：

| 類型 | 說明 | 範例 |
|------|------|------|
| **Start** | 應該開始做但還沒做 | 開始寫 Unit Test |
| **Stop** | 有害的事要停止 | 停止 commit 前不測試 |
| **Continue** | 做得好要繼續 | 繼續每日 Code Review |

---

## 測試的分層

> 測試分層就像「測試金字塔」——越底層越多、越快、越便宜。

```
           /\
          /  \
         / E2E \        少量（最貴、最慢）
        /  Test \
       /──────────\
      /Integration \    中量
     /     Test     \
    /────────────────\
   /    Unit Test     \  大量（最便宜、最快）
  /────────────────────\
```

### Unit Test（單元測試）

**目標：** 測試最小的程式碼單位（一個函式、一個方法）

```python
# FastAPI / pytest 範例
def calculate_discount(price: float, discount_pct: float) -> float:
    """計算折扣後的價格"""
    if discount_pct < 0 or discount_pct > 100:
        raise ValueError("折扣百分比必須在 0-100 之間")
    return price * (1 - discount_pct / 100)

# 測試
def test_calculate_discount_normal():
    assert calculate_discount(100, 20) == 80.0

def test_calculate_discount_zero():
    assert calculate_discount(100, 0) == 100.0

def test_calculate_discount_invalid():
    with pytest.raises(ValueError):
        calculate_discount(100, -10)
```

```java
// Spring Boot / JUnit 範例
@Test
void calculateDiscount_ShouldReturnCorrectPrice() {
    // Arrange（準備）
    double price = 100.0;
    double discount = 20.0;

    // Act（執行）
    double result = discountService.calculate(price, discount);

    // Assert（驗證）
    assertEquals(80.0, result);
}
```

**特點：**
- 快（毫秒級）
- 不依賴外部（資料庫、API）→ 用 Mock
- 一個測試只測一件事
- 文件化程式碼的預期行為

### Integration Test（整合測試）

**目標：** 測試多個元件合作的行為（如 API + 資料庫）

```python
# 測試 API endpoint 是否正確存取資料庫
def test_create_user_endpoint(client, db):
    response = client.post("/users", json={
        "name": "Shawn",
        "email": "shawn@example.com"
    })

    assert response.status_code == 201
    assert response.json()["name"] == "Shawn"

    # 確認資料真的存進資料庫
    user = db.query(User).filter_by(email="shawn@example.com").first()
    assert user is not None
```

**特點：**
- 比 Unit Test 慢
- 需要實際的資料庫、服務（或 Docker 起測試環境）
- 測試元件之間的介面是否正確

### E2E Test（端對端測試）

**目標：** 模擬真實用戶從頭到尾操作整個系統

```javascript
// Playwright / Cypress 範例
test("用戶可以登入並查看訂單", async ({ page }) => {
    // 1. 打開登入頁
    await page.goto("https://myapp.com/login");

    // 2. 填入帳密
    await page.fill("#email", "shawn@example.com");
    await page.fill("#password", "secret123");
    await page.click("#login-btn");

    // 3. 確認跳轉到首頁
    await expect(page).toHaveURL("/dashboard");

    // 4. 確認能看到訂單
    await page.click("#orders-tab");
    await expect(page.locator(".order-list")).toBeVisible();
});
```

**特點：**
- 最慢（秒到分鐘級）
- 最接近真實用戶行為
- 最難維護（UI 改了就要改測試）
- 通常在 CI/CD Pipeline 的最後階段跑

### 測試對照表

| | Unit Test | Integration Test | E2E Test |
|--|-----------|-----------------|---------|
| 速度 | 極快（ms） | 中等（s） | 慢（s-min） |
| 範圍 | 單一函式 | 多元件合作 | 整個系統 |
| 隔離性 | 高（Mock） | 中 | 低（真實環境） |
| 維護成本 | 低 | 中 | 高 |
| 數量比例 | 多（70%） | 中（20%） | 少（10%） |

---

## Code Review（程式碼審查）

> 不是在挑毛病，是**集體保衛程式碼品質**的機制。

### 為什麼要 Code Review？

- **找 Bug**：多一雙眼睛，早發現早修復
- **知識傳遞**：新人學習、老手分享最佳實踐
- **一致性**：確保整個 codebase 風格統一
- **防止技術債**：避免「能動就好」的快速解法被合入主分支

### 作為 Reviewer 的原則

```
✅ 評論程式碼，不評論人
   ❌ "你這裡寫錯了"
   ✅ "這裡如果 input 是 null 會怎樣？可以加個判斷"

✅ 提問而不是命令
   ❌ "這裡要改成 HashMap"
   ✅ "這裡用 HashMap 查找速度會是 O(1)，你覺得呢？"

✅ 說明原因
   ❌ "這裡要用 Optional"
   ✅ "這裡回傳 null 可能讓呼叫端忘記處理，用 Optional 強制呼叫端處理比較安全"

✅ 肯定好的設計
   ✅ "這個抽象設計得很好！"

✅ 區分必改與建議
   [必改] 這裡有 SQL Injection 風險
   [建議] 這個變數名可以更清楚一些
```

### 作為 Author 的原則

```
✅ PR 要小（< 400 行改動）
   大 PR = 沒人想認真看 = Code Review 形同虛設

✅ 寫清楚 PR 描述
   - 做了什麼？
   - 為什麼這樣做？
   - 怎麼測試？

✅ 自己先 Review 一遍再發 PR

✅ 虛心接受 Review 意見，有不同意見說明原因討論
```

### Code Review Checklist

```
功能面：
□ 邏輯是否正確？
□ Edge case 是否處理？
□ 是否有安全漏洞（SQL Injection、XSS...）？

設計面：
□ 是否符合 SOLID 原則？（見 [[OOP]]）
□ 是否有重複程式碼（DRY 原則）？
□ 命名是否清晰？

效能面：
□ 是否有 N+1 Query 問題？
□ 是否有不必要的迴圈？

測試面：
□ 是否有足夠的測試涵蓋？
□ 邊界條件是否有測？
```

---

## CI/CD 持續整合 / 持續交付

> 把「寫完 → 測試 → 部署」的流程**自動化**，讓發布變成日常小事而非驚天大事。

### CI（Continuous Integration，持續整合）

> 每次有人 push 程式碼，就自動跑測試和檢查。

**目標：** 早發現問題（在你的機器 OK，但別人的環境不 OK？CI 會抓到！）

```
開發者 git push
       ↓
   CI Pipeline 觸發
       ↓
   ┌─────────────────────────────────┐
   │  1. 安裝依賴（npm install）      │
   │  2. Lint 檢查（程式碼風格）      │
   │  3. Unit Test                   │
   │  4. Integration Test            │
   │  5. 建構（Build）               │
   └─────────────────────────────────┘
       ↓
   ✅ 全過 → 允許 Merge PR
   ❌ 失敗 → 通知開發者修復
```

### CD（Continuous Delivery / Deployment，持續交付 / 部署）

```
持續交付（Delivery）：自動化到「準備好可以部署」，部署需人工確認
持續部署（Deployment）：全自動，測試過了就自動部到正式環境
```

```
CI Pipeline 通過
       ↓
   建構 Docker Image
       ↓
   推送到 Container Registry
       ↓
   ┌──────────────────────────────────┐
   │  自動部署到測試環境（staging）    │
   │       ↓                          │
   │  E2E Test                        │
   │       ↓                          │
   │  ✅ 通過 → 部署到正式環境（prod） │  ← Continuous Deployment
   │  🔔 通知人工確認 → 部署           │  ← Continuous Delivery
   └──────────────────────────────────┘
```

### 為什麼 CI/CD 重要？

| 沒有 CI/CD | 有 CI/CD |
|-----------|---------|
| 發布是「大事」，幾週一次 | 發布是日常，每天多次 |
| 問題在上線後才發現 | 問題在 PR 時就抓到 |
| 部署靠手工，容易人為失誤 | 全自動，可重現 |
| 「在我電腦上是好的」 | 統一環境，不存在這個問題 |
| 技術債越積越多 | 持續重構，保持健康 |

### CI/CD 工具比較

| 工具 | 特性 | 適合 |
|------|------|------|
| [[Github Actions]] | 與 GitHub 深度整合，設定簡單 | GitHub 托管的專案 |
| [[Jenkins]] | 功能強大、高度可客製 | 自架、複雜 Pipeline |
| GitLab CI | 與 GitLab 整合，功能完整 | GitLab 托管的專案 |
| CircleCI | 雲端服務，設定簡單 | 中小型團隊 |

---

## 技術債（Technical Debt）

> 為了快速交付而走的捷徑，未來要「還債」（重構）。

```
類比：
信用卡消費（技術債）= 快速交付
↓
每個月要還利息（維護成本越來越高）
↓
如果一直不還，最後破產（系統無法維護）
```

**常見技術債來源：**
- 硬編碼（Magic Number）：`if (status == 3)` 而不是 `if (status == Status.APPROVED)`
- 複製貼上的程式碼（違反 DRY）
- 沒有測試的核心邏輯
- 過時的依賴版本
- 「臨時」的解法從沒被重構

---

## DRY / KISS / YAGNI 原則

| 原則 | 全名 | 意思 |
|------|------|------|
| **DRY** | Don't Repeat Yourself | 不要重複同樣的邏輯，抽成函式或模組 |
| **KISS** | Keep It Simple, Stupid | 用最簡單的方式解決問題，不要過度設計 |
| **YAGNI** | You Aren't Gonna Need It | 不要預先實作「未來可能會用到」的功能 |

```python
# 違反 DRY
def get_user_discount(user):
    if user.level == "gold":
        return price * 0.8
    return price

def get_product_discount(product):
    if product.category == "sale":
        return price * 0.8  # 重複了！
    return price

# 符合 DRY
DISCOUNT_RATE = 0.8

def apply_discount(price: float) -> float:
    return price * DISCOUNT_RATE
```

---

## 完整開發流程總覽

```
1. 需求討論（PM + 工程師）
         ↓
2. 技術設計（架構圖、API 設計）
         ↓
3. git checkout -b feature/xxx    ← [[Git]]
         ↓
4. 開發 + 寫 Unit Test
         ↓
5. git push → PR
         ↓
6. CI 自動跑測試                  ← [[Github Actions]] / [[Jenkins]]
         ↓
7. Code Review（同事審查）
         ↓
8. Merge → CD 自動部署到 Staging
         ↓
9. QA 驗收 / E2E Test
         ↓
10. 部署到 Production              ← [[Docker]] / [[Kubernetes]]
         ↓
11. 監控 & 告警                    ← [[Prometheus]] / [[Grafana]] / [[Loki]]
         ↓
12. Sprint Retrospective → 下個 Sprint
```

---

## 面試快速複習

- [ ] 說明 Waterfall 和 Agile 的核心差異
- [ ] Scrum 的三個角色各自的職責
- [ ] Sprint Retrospective 的目的是什麼？
- [ ] Unit / Integration / E2E Test 各測試什麼層次？比例大概是？
- [ ] CI 和 CD 各自的目的
- [ ] Code Review 時，身為 Reviewer 最重要的原則是什麼？
- [ ] 什麼是技術債？怎麼避免？
