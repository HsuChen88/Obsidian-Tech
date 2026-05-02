# UI/UX 設計

> 相關筆記：[[React]] | [[Vue]] | [[Performance]] | [[SEO]] | [[Javascript]]

---

## 一句話理解 UI 與 UX

> **UI（User Interface）** 是使用者**看到的**——按鈕、顏色、字體、排版。
> **UX（User Experience）** 是使用者**感受到的**——操作順不順、找不找得到、會不會迷路。

```
類比：一間餐廳

UI = 餐廳的裝潢、桌椅設計、菜單的排版
UX = 從訂位、入座、點餐、等待、用餐、結帳、離開的整體體驗

裝潢再漂亮，但菜單看不懂、服務員愛理不理 → UX 很差
服務再好，但環境髒亂、字體太小看不清 → UI 很差

好的產品：UI 和 UX 缺一不可
```

---

## UX 設計的五個層次

> Jesse James Garrett 的經典模型，由抽象到具體：

```
5. Surface（表面層）   ← UI 設計的主戰場
   視覺設計：顏色、字型、圖示、版面

4. Skeleton（骨架層）
   介面設計：按鈕放哪、資訊怎麼排列（線框稿）

3. Structure（結構層）
   互動設計：使用者可以做什麼操作、操作後發生什麼

2. Scope（範疇層）
   功能規格：這個產品要有哪些功能

1. Strategy（策略層）  ← 最底層，最重要
   使用者需求 + 商業目標：為什麼做這個產品？誰要用？
```
![[1_DtmvTofQCiIhSZ6Rm_Edmw.png]]

---

## 核心 UX 設計原則

### 1. 尼爾森十大可用性原則（Nielsen's 10 Usability Heuristics）

```
1. 系統狀態可見性（Visibility of system status）
   使用者隨時知道發生什麼事
   ✅ 上傳進度條、按鈕 loading 狀態、「已儲存」提示

2. 系統與真實世界的對應（Match between system and real world）
   用使用者熟悉的語言和概念
   ✅ 「購物車」不叫「臨時訂單緩存」
   ✅ 「刪除」用垃圾桶圖示，不用 X 或 DEL

3. 使用者控制與自由（User control and freedom）
   讓使用者可以「後退」、「復原」
   ✅ 刪除後可復原（Gmail 的「撤銷傳送」）
   ✅ 表單填到一半可以儲存草稿

4. 一致性與標準（Consistency and standards）
   同樣的操作、同樣的視覺效果，不要在不同地方行為不一樣
   ✅ 所有頁面的「儲存」按鈕都在右下角
   ✅ 所有錯誤訊息都是紅色

5. 錯誤預防（Error prevention）
   與其讓使用者出錯後再補救，不如一開始就防止
   ✅ 表單即時驗證（不等送出才報錯）
   ✅ 刪除前跳出確認對話框

6. 辨識而非記憶（Recognition rather than recall）
   讓資訊可見，不要強迫使用者記住
   ✅ 下拉選單而非手動輸入
   ✅ 搜尋時顯示最近搜尋紀錄

7. 彈性與效率（Flexibility and efficiency of use）
   新手和專家都能用
   ✅ 快捷鍵（給專家）+ 按鈕操作（給新手）
   ✅ 自訂常用操作的捷徑

8. 美觀與簡約（Aesthetic and minimalist design）
   只顯示必要的資訊，多餘的都是雜訊
   ✅ 每個頁面只有一個主要行動呼籲（CTA）

9. 幫助使用者識別、診斷和從錯誤中恢復
   錯誤訊息要說人話，告訴使用者怎麼解決
   ✅「密碼需至少 8 個字元，包含大小寫」
   ❌「Error: validation failed」

10. 說明文件與幫助（Help and documentation）
    最好不需要說明，若需要則要好找、好懂
    ✅ 工具提示（Tooltip）、空狀態引導、FAQ
```

### 2. 費茨定律（Fitts' Law）

> 點擊目標的時間，取決於**目標大小**和**距離**。

```
時間 ∝ 距離 / 大小

越大、越近 → 越容易點到

實務應用：
✅ 手機上的主要按鈕至少 44px × 44px（Apple HIG 建議）
✅ 「送出」等重要按鈕要大、要明顯
✅ 螢幕角落和邊緣是「無限大」的目標（不需要精準停止）
✅ 右鍵選單出現在游標旁邊，不是螢幕角落
❌ 把刪除按鈕緊鄰儲存按鈕（容易誤點）
```

### 3. Hick's Law（希克定律）

> 選項越多，決策時間越長。

```
時間 ∝ log₂(選項數量)

實務應用：
✅ 導覽列選項控制在 5-7 個
✅ 分步驟表單（不要一次顯示所有欄位）
✅ 將複雜功能收進次選單、進階設定
✅ 精選推薦（不要給 100 個選項，幫使用者篩選）
❌ 功能全部堆在首頁
```

---

## 視覺設計基礎

### 色彩系統

```
色彩的角色分工：

Primary Color（主色）
  品牌識別色，用在最重要的 CTA、Active 狀態
  例：Notion 的黑色、Figma 的紫色、LINE 的綠色

Secondary Color（輔助色）
  搭配主色使用，次要操作或強調

Neutral Color（中性色）
  灰階系列，用在背景、文字、分隔線
  通常是最大面積使用的顏色

Semantic Color（語意色）
  有固定含義，不要亂用：
  🔴 紅色 → 錯誤、危險、刪除
  🟡 黃色 → 警告、注意
  🟢 綠色 → 成功、完成、安全
  🔵 藍色 → 資訊、連結
```

```css
/* 實作：CSS 設計 Token（Design Token） */
:root {
  /* Primary */
  --color-primary-500: #3B82F6;    /* 主色 */
  --color-primary-400: #60A5FA;    /* 較淺，hover 狀態 */
  --color-primary-600: #2563EB;    /* 較深，pressed 狀態 */

  /* Neutral */
  --color-gray-50:  #F9FAFB;       /* 頁面背景 */
  --color-gray-100: #F3F4F6;       /* 卡片背景 */
  --color-gray-400: #9CA3AF;       /* placeholder 文字 */
  --color-gray-700: #374151;       /* 次要文字 */
  --color-gray-900: #111827;       /* 主要文字 */

  /* Semantic */
  --color-success: #10B981;
  --color-warning: #F59E0B;
  --color-error:   #EF4444;
  --color-info:    #3B82F6;
}
```

### 對比度與可及性（Accessibility）

```
WCAG 2.1 對比度標準：

AA 級（一般標準）：
  正常文字：對比度 ≥ 4.5:1
  大文字（18px+ 或粗體 14px+）：≥ 3:1

AAA 級（最高標準）：
  正常文字：≥ 7:1

常見問題：
  ❌ 淺灰色文字放在白色背景（對比不足）
  ❌ 白色文字放在黃色按鈕（對比不足）

驗證工具：
  Chrome DevTools → Accessibility → Contrast Ratio
  WebAIM Contrast Checker
```

### 排版（Typography）

```
字體大小比例（Modular Scale）：

  Display:  48-72px  → 英雄區塊標題
  H1:       36-48px  → 頁面主標題
  H2:       24-30px  → 章節標題
  H3:       20-24px  → 子章節
  Body:     16px     → 正文（最小！手機上不要低於 16px）
  Small:    14px     → 輔助說明、標籤
  Tiny:     12px     → 版權、時間戳記
```

```css
/* 行高（Line Height）規則 */
h1, h2 { line-height: 1.2; }   /* 標題：緊湊 */
p       { line-height: 1.6; }   /* 正文：舒適 */
small   { line-height: 1.4; }

/* 行寬（Measure）：正文理想寬度 45-75 個字元 */
.article-body {
  max-width: 65ch;  /* ch = 字元寬度單位 */
}
```

### 間距系統（Spacing System）

```css
/* 使用 4px 或 8px 為基礎的倍數系統，保持視覺一致性 */
:root {
  --space-1:  4px;
  --space-2:  8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
}

/* 就近原則：相關的元素間距小，不相關的間距大 */
.card {
  padding: var(--space-6);          /* 內部統一間距 */
}

.card-title {
  margin-bottom: var(--space-2);    /* 標題和副標 → 相關，距離近 */
}

.card + .card {
  margin-top: var(--space-8);       /* 卡片之間 → 不相關，距離大 */
}
```

---

## 常用 UI 元件設計規範

### 按鈕（Button）

```
按鈕層級（Hierarchy）：

Primary Button    → 最重要的操作，每個頁面最多 1-2 個
                   實心、主色背景
Secondary Button  → 次要操作（如「取消」、「預覽」）
                   線框或淺色背景
Tertiary Button   → 輔助操作（如「了解更多」）
                   純文字連結樣式
Danger Button     → 不可逆操作（如「刪除帳號」）
                   紅色，通常需要二次確認
```

```css
/* 按鈕狀態設計 */
.btn-primary {
  background: var(--color-primary-500);
  color: white;
  padding: 10px 20px;
  border-radius: 6px;
  font-weight: 500;
  transition: all 0.15s ease;
}

.btn-primary:hover    { background: var(--color-primary-400); }  /* 滑入：稍亮 */
.btn-primary:active   { background: var(--color-primary-600); }  /* 點擊：稍暗 */
.btn-primary:focus-visible {                                      /* 鍵盤聚焦 */
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}
.btn-primary:disabled {                                           /* 禁用狀態 */
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}
```

### 表單（Form）

```html
<!-- 完整的表單可及性設計 -->
<div class="form-field">
  <!-- label 必須連結到 input（for + id） -->
  <label for="email">電子郵件 <span aria-label="必填">*</span></label>

  <input
    id="email"
    type="email"
    name="email"
    placeholder="example@email.com"
    autocomplete="email"
    aria-describedby="email-hint email-error"
    aria-invalid="true"
    required
  />

  <!-- 提示文字 -->
  <p id="email-hint" class="hint">我們不會分享你的電子郵件</p>

  <!-- 錯誤訊息（aria-live 讓螢幕閱讀器即時播報） -->
  <p id="email-error" class="error" role="alert">
    請輸入有效的電子郵件格式
  </p>
</div>
```

```
表單設計黃金法則：

✅ 標籤（Label）永遠在輸入框上方（不要只用 placeholder 代替 label）
✅ 即時驗證（Inline Validation）：失去焦點後立即反映錯誤
✅ 錯誤訊息在輸入框下方，說清楚怎麼修正
✅ 必填欄位要標示，但若全部都必填，標選填反而更清楚
✅ 密碼欄位提供「顯示密碼」功能
✅ 送出按鈕要有 loading 狀態，防止重複點擊
```

### 空狀態（Empty State）

```
空狀態設計三要素：

1. 說明現在的狀態（為什麼是空的）
2. 告訴使用者可以做什麼
3. 提供直接的行動入口

❌ 差的空狀態：
   [空白的表格，什麼都沒有]

✅ 好的空狀態：
   🗂️ 還沒有任何專案
   建立你的第一個專案，開始管理你的工作
   [+ 新增專案]   ← 直接的 CTA
```

### 載入狀態（Loading States）

```
三種載入模式，依使用情境選擇：

1. Spinner（轉圈）
   用途：短暫等待（< 3 秒）、操作回饋
   ✅ 按鈕送出後、資料更新中

2. Skeleton Screen（骨架屏）
   用途：頁面初次載入，讓使用者感受到「結構在了，內容快來了」
   優點：比 Spinner 體感更快（有具體的佔位形狀）
   ✅ 文章列表、卡片、個人頁面

3. Progressive Loading（漸進載入）
   用途：圖片、大量資料
   ✅ 先顯示模糊縮圖，載入後替換清晰圖
   ✅ 無限捲動（Infinite Scroll）
```

---

## 響應式設計（Responsive Design）

### Breakpoint（斷點）設計

```css
/* Mobile First 策略：從小到大寫 */
/* 先寫手機版，再用 min-width 覆蓋 */

/* 手機（預設） */
.container {
  padding: 16px;
  font-size: 16px;
}

/* 平板 ≥ 768px */
@media (min-width: 768px) {
  .container {
    padding: 24px;
    max-width: 720px;
    margin: 0 auto;
  }
}

/* 桌機 ≥ 1024px */
@media (min-width: 1024px) {
  .container {
    padding: 32px;
    max-width: 1200px;
  }
}
```

### 常用 Tailwind CSS 斷點對照

| 前綴 | 最小寬度 | 目標裝置 |
|------|----------|----------|
| （無） | 0px | 手機（Mobile First） |
| `sm:` | 640px | 大手機、小平板 |
| `md:` | 768px | 平板 |
| `lg:` | 1024px | 筆電 |
| `xl:` | 1280px | 桌機 |
| `2xl:` | 1536px | 大螢幕 |

```html
<!-- Tailwind 響應式範例 -->
<div class="
  grid
  grid-cols-1        <!-- 手機：單欄 -->
  md:grid-cols-2     <!-- 平板：雙欄 -->
  lg:grid-cols-3     <!-- 桌機：三欄 -->
  gap-4
  md:gap-6
">
  <div class="
    text-sm          <!-- 手機：小字 -->
    md:text-base     <!-- 平板以上：標準字 -->
    p-4
    md:p-6
  ">...</div>
</div>
```

---

## 動畫與過渡（Animation & Transition）

### 動畫的目的

```
好的動畫是功能性的，不是裝飾性的：

✅ 引導注意力（Toast 通知從上方滑入）
✅ 說明狀態變化（按鈕 loading 轉圈）
✅ 強化空間感（展開折疊，知道內容往哪裡去了）
✅ 回饋操作（按鈕點擊微縮效果）

❌ 純粹炫技（複雜的進場動畫，讓使用者等）
❌ 過長的動畫（超過 400ms 開始讓人不耐煩）
```

### CSS 動畫最佳實踐

```css
/* ✅ 只動 transform 和 opacity（走 GPU，不觸發 Layout/Paint） */
.card {
  transition: transform 0.2s ease, opacity 0.2s ease;
}
.card:hover {
  transform: translateY(-4px);  /* ✅ GPU 加速 */
}

/* ❌ 動 width、height、top、left（觸發 Reflow，效能差） */
.card:hover {
  margin-top: -4px;  /* ❌ 觸發 Layout */
}

/* 尊重使用者的「減少動畫」設定（無障礙！） */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

```css
/* 常用動畫模式 */

/* Fade In */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
.fade-in { animation: fadeIn 0.25s ease forwards; }

/* Skeleton Pulse */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.5; }
}
.skeleton {
  background: #e5e7eb;
  border-radius: 4px;
  animation: pulse 1.5s ease-in-out infinite;
}
```

---

## 可及性（Accessibility / a11y）

> 讓身心障礙者也能使用你的產品。也是 SEO 分數的一部分。

### 語義化 HTML

```html
<!-- ❌ div 地獄：機器完全看不懂結構 -->
<div class="header">
  <div class="nav">
    <div class="nav-item" onclick="...">首頁</div>
  </div>
</div>
<div class="main-content">
  <div class="article-title">標題</div>
</div>

<!-- ✅ 語義化 HTML：結構一目了然 -->
<header>
  <nav aria-label="主要導覽">
    <a href="/">首頁</a>
  </nav>
</header>
<main>
  <article>
    <h1>標題</h1>
  </article>
</main>
<footer>...</footer>
```

### ARIA（Accessible Rich Internet Applications）

```html
<!-- 當語義化 HTML 不夠用時，用 ARIA 補充 -->

<!-- aria-label：為無文字的互動元素加說明 -->
<button aria-label="關閉對話框">✕</button>

<!-- aria-expanded：折疊選單的展開狀態 -->
<button
  aria-expanded="false"
  aria-controls="submenu"
  @click="toggle"
>選單</button>
<ul id="submenu" hidden>...</ul>

<!-- aria-live：動態內容更新時通知螢幕閱讀器 -->
<div aria-live="polite" aria-atomic="true">
  {{ statusMessage }}  <!-- 內容改變時自動播報 -->
</div>

<!-- role：為非語義元素指定角色 -->
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">確認刪除</h2>
</div>
```

### 鍵盤導覽

```css
/* 永遠不要移除 focus outline！（視力不佳、用鍵盤導覽的人需要它） */

/* ❌ 常見惡習 */
* { outline: none; }

/* ✅ 只隱藏滑鼠點擊的 focus，保留鍵盤導覽的 focus */
:focus:not(:focus-visible) { outline: none; }
:focus-visible {
  outline: 2px solid #3B82F6;
  outline-offset: 2px;
}
```

---

## 設計系統（Design System）

> 把 UI 元件、設計規範、互動行為統一管理，讓整個產品視覺一致、開發高效。

```
設計系統的組成：

Foundation（基礎）
  ├── Color Tokens（色彩 Token）
  ├── Typography（字型系統）
  ├── Spacing（間距系統）
  ├── Elevation（陰影層級）
  └── Motion（動畫時間/曲線）

Components（元件庫）
  ├── Atoms（原子）：Button、Input、Badge、Icon
  ├── Molecules（分子）：FormField、SearchBar、Card
  └── Organisms（組織）：Header、DataTable、Modal

Patterns（模式）
  ├── 表單驗證流程
  ├── 空狀態設計
  └── 錯誤處理頁面

Documentation（文件）
  ├── 使用時機
  ├── 禁止用法
  └── 程式碼範例
```

### 知名設計系統參考

| 公司 | 設計系統 | 特色 |
|------|----------|------|
| Google | Material Design 3 | 最完整，有完整 Figma 套件 |
| Apple | Human Interface Guidelines | iOS/macOS 開發必讀 |
| Microsoft | Fluent Design | 企業應用設計 |
| Shopify | Polaris | 電商管理介面參考 |
| Tailwind Labs | Tailwind UI | 實用主義，純 CSS |

---

## UX 研究方法

```
定性研究（了解「為什麼」）：
  使用者訪談（User Interview）
  情境觀察（Contextual Inquiry）
  可用性測試（Usability Testing）← 最高 CP 值

定量研究（了解「是什麼」）：
  問卷調查（Survey）
  A/B 測試（AB Testing）
  漏斗分析（Funnel Analysis）← 看使用者在哪裡流失
  熱圖（Heatmap）← 看使用者點哪裡

低成本啟動建議：
  ① 找 5 個目標使用者做可用性測試
  ② 觀察他們操作，不要解釋，只問「你現在在想什麼？」
  ③ 5 個人已能找出 85% 的主要問題（Jakob Nielsen 研究）
```

---

## 設計工具

| 工具 | 用途 |
|------|------|
| **Figma** | UI 設計、原型製作（業界標準） |
| FigJam | 腦力激盪、使用者旅程圖 |
| Storybook | 前端元件文件化、視覺測試 |
| Zeplin / Figma Dev Mode | 設計稿轉開發規格 |
| Hotjar | 熱圖、錄影、問卷（UX 研究） |
| Maze | 遠端可用性測試 |

---

## 面試快速複習

- [ ] UI 和 UX 有什麼差異？用一個類比說明
- [ ] 列舉三個尼爾森可用性原則並各舉一個實際例子
- [ ] 費茨定律對按鈕設計有什麼影響？
- [ ] 什麼是 Mobile First？為什麼推薦這個策略？
- [ ] 語義化 HTML 是什麼？為什麼重要？（SEO + 可及性）
- [ ] 什麼是設計系統？它解決了什麼問題？
- [ ] `prefers-reduced-motion` 是什麼？為什麼要處理它？
- [ ] 可用性測試為什麼 5 個人就夠？
