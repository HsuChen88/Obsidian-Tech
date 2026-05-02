# Web Performance（網頁效能優化）

> 相關筆記：[[SEO]] | [[Javascript]] | [[React]] | [[Vue]] | [[Nginx]] | [[UIUX]]

---

## 一句話理解網頁效能

> 效能優化就是**讓使用者更快看到內容、更快能互動**。效能差不只影響體驗，還影響 SEO 排名（Core Web Vitals）、跳出率、甚至轉換率。

```
Amazon 研究：每增加 100ms 延遲 → 銷售額減少 1%
Google 研究：頁面載入超過 3 秒 → 53% 手機用戶會離開

效能 = 使用者體驗 = 商業價值
```

---

## 瀏覽器渲染流程

```
1. 解析 HTML → 建立 DOM 樹
2. 解析 CSS  → 建立 CSSOM 樹
3. DOM + CSSOM → Render Tree（只含可見元素）
4. Layout（Reflow）→ 計算每個元素的位置和大小
5. Paint → 將像素畫到螢幕
6. Composite → 合併圖層，顯示最終畫面

關鍵路徑：HTML → CSS → JS → 渲染
優化目標：縮短這條路徑，越快越好！
```

### 什麼會阻塞渲染？

```html
<!-- ❌ JS 在 <head> 且沒有 defer/async：阻塞解析！ -->
<head>
  <script src="app.js"></script>   ← 下載+執行完才繼續解析 HTML
</head>

<!-- ✅ defer：HTML 解析完才執行（保留順序） -->
<script src="app.js" defer></script>

<!-- ✅ async：下載完立刻執行（不保留順序，適合獨立腳本） -->
<script src="analytics.js" async></script>

<!-- ✅ CSS 放在 <head>（避免 FOUC 無樣式閃爍） -->
<!-- ✅ JS 放在 </body> 前 或 用 defer -->
```

---

## Core Web Vitals 優化

### LCP（Largest Contentful Paint）最大內容繪製 → 目標 ≤ 2.5s

> 通常是首屏最大的圖片或文字區塊（Hero Image、H1 標題）。

```html
<!-- 技巧 1：預載入 LCP 資源 -->
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />

<!-- 技巧 2：Hero 圖片不要 lazy loading！ -->
<!-- ❌ 首屏圖片用 lazy -->
<img src="/hero.webp" loading="lazy" alt="..." />

<!-- ✅ 首屏圖片移除 lazy，折疊以下的才用 -->
<img src="/hero.webp" fetchpriority="high" alt="..." />
<img src="/below-fold.webp" loading="lazy" alt="..." />

<!-- 技巧 3：使用現代圖片格式 + 適當尺寸 -->
<picture>
  <source srcset="/hero.avif" type="image/avif" />
  <source srcset="/hero.webp" type="image/webp" />
  <img src="/hero.jpg" alt="首頁主圖" width="1200" height="600" />
</picture>
```

```css
/* 技巧 4：關鍵 CSS 內嵌（Critical CSS），避免 render-blocking */
/* 把首屏需要的 CSS 直接放在 <style> 標籤，其餘異步載入 */
```

```javascript
// 技巧 5：字型優化（字型常是 LCP 瓶頸）
// font-display: swap → 先用系統字型，字型載入後替換（不阻塞渲染）
@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont.woff2') format('woff2');
  font-display: swap;
}
```

---

### CLS（Cumulative Layout Shift）版面位移 → 目標 ≤ 0.1

> 頁面載入時元素突然跑位——最常見於圖片、廣告、動態注入的內容。

```html
<!-- ❌ 圖片沒有寬高：瀏覽器不知道留多少空間 → 圖片載入後把內容推下去 -->
<img src="/photo.jpg" alt="照片" />

<!-- ✅ 明確指定寬高（或用 CSS aspect-ratio） -->
<img src="/photo.jpg" alt="照片" width="800" height="450" />
```

```css
/* ✅ 用 aspect-ratio 保留空間（響應式圖片） */
img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

/* ❌ 動態注入廣告/橫幅（推走內容） */
/* ✅ 預留廣告空間 */
.ad-slot {
  min-height: 90px;   /* 預留高度，廣告載入後不推移其他內容 */
}

/* ❌ 動態加入字型後文字跑位 */
/* ✅ font-display: swap + 預載入字型 */
```

---

### INP（Interaction to Next Paint）互動回應 → 目標 ≤ 200ms

> 使用者點擊 / 鍵入後，頁面多快有視覺回饋。主因是 **Long Task**（執行超過 50ms 的 JS）。

```javascript
// ❌ 同步執行大量計算，阻塞主執行緒
function processData(items) {
  return items
    .map(heavyTransform)     // 每個都很耗時
    .filter(complexFilter)
    .sort(complexSort)
}
button.onclick = () => {
  const result = processData(largeArray)  // 主執行緒卡住！使用者感受到卡頓
  render(result)
}

// ✅ 方法一：分批處理（Chunking）
async function processInChunks(items, chunkSize = 100) {
  const results = []
  for (let i = 0; i < items.length; i += chunkSize) {
    const chunk = items.slice(i, i + chunkSize)
    results.push(...chunk.map(heavyTransform))
    await new Promise(resolve => setTimeout(resolve, 0))  // 讓出主執行緒
  }
  return results
}

// ✅ 方法二：Web Worker（另開執行緒跑複雜計算）
const worker = new Worker('/worker.js')
worker.postMessage({ items: largeArray })
worker.onmessage = (e) => render(e.data.result)
```

---

## JavaScript 效能優化

### 程式碼分割（Code Splitting）

```javascript
// ❌ 所有程式碼打包成一個大 bundle（首次載入慢）

// ✅ 動態 import：只有需要時才載入
// React（React.lazy + Suspense）
import { lazy, Suspense } from 'react'

const AdminDashboard = lazy(() => import('./AdminDashboard'))
const Chart = lazy(() => import('./Chart'))

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <AdminDashboard />
    </Suspense>
  )
}

// Vue（defineAsyncComponent）
import { defineAsyncComponent } from 'vue'

const AdminDashboard = defineAsyncComponent(() =>
  import('./AdminDashboard.vue')
)
```

### Tree Shaking（移除未使用的程式碼）

```javascript
// ❌ 整包 import（會把整個 lodash 打包進去！）
import _ from 'lodash'
_.debounce(fn, 300)

// ✅ 具名 import（只打包用到的）
import { debounce } from 'lodash-es'  // 用 ES Module 版本
debounce(fn, 300)

// ✅ 或用原生替代方案
function debounce(fn, delay) {
  let timer
  return (...args) => {
    clearTimeout(timer)
    timer = setTimeout(() => fn(...args), delay)
  }
}
```

### Debounce & Throttle

```javascript
// Debounce：冷卻時間內只執行最後一次（適合搜尋輸入）
function debounce(fn, delay = 300) {
  let timer
  return (...args) => {
    clearTimeout(timer)
    timer = setTimeout(() => fn(...args), delay)
  }
}

const searchDebounced = debounce((keyword) => {
  fetchSearchResults(keyword)
}, 300)

input.addEventListener('input', (e) => searchDebounced(e.target.value))
// 使用者輸入 "vue"（v、u、e 各觸發一次 input）
// 但 fetch 只會在停止輸入 300ms 後執行一次！

// Throttle：固定時間間隔最多執行一次（適合 scroll、resize）
function throttle(fn, interval = 100) {
  let lastTime = 0
  return (...args) => {
    const now = Date.now()
    if (now - lastTime >= interval) {
      lastTime = now
      fn(...args)
    }
  }
}

window.addEventListener('scroll', throttle(() => {
  updateScrollProgress()
}, 100))
```

---

## 資源載入優化

### Resource Hints（資源提示）

```html
<head>
  <!-- preconnect：提前建立連線（DNS + TCP + TLS），用於第三方域名 -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://api.yoursite.com" crossorigin />

  <!-- dns-prefetch：只做 DNS 解析（比 preconnect 輕量，用於非關鍵資源） -->
  <link rel="dns-prefetch" href="https://cdn.yoursite.com" />

  <!-- preload：告訴瀏覽器「這個資源很重要，現在就載入」 -->
  <link rel="preload" as="font" href="/fonts/main.woff2" crossorigin />
  <link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />
  <link rel="preload" as="script" href="/critical.js" />

  <!-- prefetch：預先載入下一頁可能需要的資源（低優先級） -->
  <link rel="prefetch" href="/next-page-chunk.js" />
</head>
```

### 快取策略（Cache-Control）

```nginx
# Nginx 設定快取

# 靜態資源（帶 hash）：永久快取
location ~* \.(js|css|woff2)$ {
    expires max;
    add_header Cache-Control "public, immutable";
    # immutable：告訴瀏覽器這個 URL 內容永遠不變，不需要 revalidate
}

# 圖片：快取一年
location ~* \.(jpg|webp|avif|png|svg)$ {
    expires 1y;
    add_header Cache-Control "public";
}

# HTML：不快取（或短時間快取）
location ~* \.html$ {
    expires -1;
    add_header Cache-Control "no-cache";
    # no-cache：每次都向伺服器驗證，但若未修改可用快取版本
}
```

---

## 圖片優化完整策略

```
圖片通常佔頁面總重量的 50-70%，是最大的優化機會！

格式選擇：
  AVIF  → 最佳壓縮（比 WebP 小 50%），支援度稍低
  WebP  → 比 JPEG 小 30%，廣泛支援（Chrome、Firefox、Safari）
  JPEG  → fallback，不透明照片用
  PNG   → 需要透明度時用
  SVG   → icon、logo 用向量圖

尺寸優化：
  - 不要用 2000px 圖顯示在 400px 容器裡
  - 用 srcset 提供不同尺寸
  - 使用 CDN 的圖片轉換服務（Cloudinary、Imgix）
```

```html
<!-- srcset：瀏覽器根據設備選最適合的圖 -->
<img
  src="/photo-800.webp"
  srcset="/photo-400.webp 400w,
          /photo-800.webp 800w,
          /photo-1200.webp 1200w"
  sizes="(max-width: 600px) 400px,
         (max-width: 1200px) 800px,
         1200px"
  alt="照片描述"
  loading="lazy"
/>
```

---

## 效能量測工具

```
測量工具：

1. Chrome DevTools → Performance 面板
   - 錄製頁面載入 / 互動過程
   - 找出 Long Tasks（紅色區塊）
   - 查看 Flame Chart 找效能瓶頸

2. Lighthouse（DevTools → Lighthouse 面板）
   - 綜合分數 + 具體改善建議
   - 可模擬手機、慢速網路

3. WebPageTest（webpagetest.org）
   - 真實設備測試
   - 瀑布圖（Waterfall）分析載入順序

4. Google PageSpeed Insights
   - 結合 Lab 數據 + Field 數據（真實用戶數據）
   - 直接給出優先建議

5. web-vitals（JS 函式庫）：在真實用戶端收集數據
```

```javascript
// 在生產環境收集真實用戶的 Core Web Vitals
import { onLCP, onINP, onCLS } from 'web-vitals'

function sendToAnalytics(metric) {
  navigator.sendBeacon('/analytics', JSON.stringify({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,  // 'good' | 'needs-improvement' | 'poor'
  }))
}

onLCP(sendToAnalytics)
onINP(sendToAnalytics)
onCLS(sendToAnalytics)
```

---

## 效能優化優先順序

```
投報率由高到低：

1. 圖片優化（格式 + 壓縮 + lazy loading）      → 影響最大，改動容易
2. 移除 render-blocking 資源（JS defer/async）  → 直接影響 LCP
3. Code Splitting（減少首次載入 JS 體積）        → 影響 LCP + INP
4. 快取策略（Cache-Control）                    → 回訪用戶受益
5. CDN（縮短網路距離）                           → 全球用戶受益
6. 預載入關鍵資源（preload / preconnect）        → 精細調整
7. 字型優化（font-display: swap）               → 解決 FOUT/FOIT
8. Tree Shaking / Bundle 分析                  → 減少 JS 體積
```

---

## 面試快速複習

- [ ] 瀏覽器渲染的關鍵路徑（Critical Rendering Path）是什麼？
- [ ] `defer` 和 `async` 的差異？各適合什麼情境？
- [ ] Core Web Vitals 三個指標的定義與優化方法
- [ ] 如何解決 CLS（版面位移）問題？
- [ ] `preload`、`prefetch`、`preconnect` 各有什麼用？
- [ ] Debounce 和 Throttle 的差異？各舉一個使用場景
- [ ] Code Splitting 是什麼？React 和 Vue 如何實作？
- [ ] 圖片該用什麼格式？`srcset` 的作用是什麼？
