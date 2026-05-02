# SEO

> 相關筆記：[[Javascript]] | [[React]] | [[Vue]] | [[Performance]] | [[Nginx]] | [[UIUX]]

---

## 一句話理解 SEO

> SEO（搜尋引擎優化）就是**讓 Google 看得懂你的網站、覺得你有價值、然後把你排在前面**。分三個層面：讓爬蟲**找得到**、讓演算法**讀得懂**、讓使用者**願意點**。

---

## 搜尋引擎如何運作？

```
Google 的三步驟：

1. 爬取（Crawling）
   Googlebot 像蜘蛛一樣，從已知網頁順著連結爬遍全網
   ↓
2. 索引（Indexing）
   分析頁面內容、結構、關鍵字，存進巨大的資料庫
   ↓
3. 排名（Ranking）
   使用者搜尋時，從資料庫裡找最相關、最有品質的結果排序顯示

你的優化工作，就是讓這三步都順暢！
```

---

## On-Page SEO（頁面內容優化）

### HTML 基本設定

```html
<head>
  <!-- Title Tag：最重要！顯示在搜尋結果標題 -->
  <!-- 建議 50-60 字元，包含主要關鍵字 -->
  <title>Vue 3 教學完全指南 | 前端工程師筆記</title>

  <!-- Meta Description：搜尋結果的摘要說明（不直接影響排名，但影響點擊率） -->
  <!-- 建議 120-160 字元 -->
  <meta name="description" content="完整的 Vue 3 教學，涵蓋 Composition API、Pinia 狀態管理、Vue Router 等核心概念，附大量程式碼範例。" />

  <!-- Canonical：告訴 Google「這是正版網址」，避免重複內容問題 -->
  <link rel="canonical" href="https://yoursite.com/vue-guide" />

  <!-- Viewport：行動裝置必備 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Open Graph：社群媒體分享時的外觀 -->
  <meta property="og:title" content="Vue 3 教學完全指南" />
  <meta property="og:description" content="完整的 Vue 3 教學..." />
  <meta property="og:image" content="https://yoursite.com/og-vue.png" />
  <meta property="og:url" content="https://yoursite.com/vue-guide" />
  <meta property="og:type" content="article" />

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Vue 3 教學完全指南" />
</head>
```

### 標題層級（Heading Hierarchy）

```html
<!-- ✅ 正確：清楚的層級結構，每頁只有一個 H1 -->
<h1>Vue 3 完整教學</h1>           <!-- 主題關鍵字 -->
  <h2>Composition API</h2>        <!-- 主要章節 -->
    <h3>ref vs reactive</h3>      <!-- 子章節 -->
    <h3>computed 計算屬性</h3>
  <h2>狀態管理 Pinia</h2>
    <h3>安裝與設定</h3>

<!-- ❌ 錯誤：跳層、多個 H1 -->
<h1>標題一</h1>
<h1>標題二</h1>   ← 兩個 H1！
<h3>直接跳到 H3</h3>  ← 跳過 H2！
```

### URL 結構

```
✅ 好的 URL：
https://yoursite.com/frontend/vue-3-guide
- 有意義的路徑
- 用 - 連接單詞（不用底線 _）
- 全小寫
- 包含關鍵字

❌ 差的 URL：
https://yoursite.com/page?id=123&cat=2
https://yoursite.com/Article_Detail_Page_001
https://yoursite.com/p/a/g/e/s
```

### 圖片優化

```html
<!-- alt 屬性：描述圖片內容（爬蟲看不到圖） -->
<img
  src="/images/vue-lifecycle.webp"
  alt="Vue 3 元件生命週期流程圖"
  width="800"
  height="450"
  loading="lazy"       <!-- 延遲載入，提升效能 -->
  decoding="async"
/>

<!-- 現代圖片格式 -->
<picture>
  <source srcset="image.avif" type="image/avif" />  <!-- 最佳壓縮 -->
  <source srcset="image.webp" type="image/webp" />  <!-- 廣泛支援 -->
  <img src="image.jpg" alt="描述文字" />             <!-- fallback -->
</picture>
```

### 內部連結策略

```html
<!-- 用描述性文字當連結文字（Anchor Text），不要用「點我」、「這裡」 -->

<!-- ❌ 差 -->
<a href="/vue-guide">點這裡</a>查看 Vue 教學

<!-- ✅ 好 -->
查看完整的 <a href="/vue-guide">Vue 3 教學指南</a>

<!-- 外部連結加 rel 屬性 -->
<a href="https://vuejs.org" rel="noopener noreferrer">Vue 官方文件</a>
```

---

## Technical SEO（技術面優化）

### robots.txt

```
# 放在網站根目錄：https://yoursite.com/robots.txt
# 告訴爬蟲哪些頁面不要爬

User-agent: *          # 對所有爬蟲
Disallow: /admin/      # 不爬 admin
Disallow: /api/        # 不爬 API 路徑
Disallow: /private/
Allow: /               # 其他都允許

Sitemap: https://yoursite.com/sitemap.xml
```

### sitemap.xml

```xml
<!-- 告訴 Google 你的網站有哪些頁面 -->
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yoursite.com/</loc>
    <lastmod>2026-05-01</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>         <!-- 重要程度 0.0 ~ 1.0 -->
  </url>
  <url>
    <loc>https://yoursite.com/vue-guide</loc>
    <lastmod>2026-04-20</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

### 結構化資料（Schema.org / JSON-LD）

> 讓 Google 更精準理解頁面內容，可能觸發「豐富摘要（Rich Results）」顯示。

```html
<!-- 文章結構化資料 -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Vue 3 完整教學",
  "description": "涵蓋 Composition API 的完整 Vue 3 教學",
  "author": {
    "@type": "Person",
    "name": "Shawn"
  },
  "datePublished": "2026-04-01",
  "dateModified": "2026-05-01",
  "image": "https://yoursite.com/og-vue.png"
}
</script>

<!-- FAQ 結構化資料（搜尋結果可展開 FAQ） -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "Vue 3 和 Vue 2 有什麼差異？",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Vue 3 引入了 Composition API、更好的 TypeScript 支援..."
    }
  }]
}
</script>
```

### Canonical（處理重複內容）

```html
<!-- 情境：同一內容有多個 URL -->
<!-- https://yoursite.com/article -->
<!-- https://yoursite.com/article?utm_source=newsletter -->
<!-- https://www.yoursite.com/article -->

<!-- 在每個版本的頁面都加上 canonical，指向「正版」 -->
<link rel="canonical" href="https://yoursite.com/article" />

<!-- 多語言網站用 hreflang -->
<link rel="alternate" hreflang="zh-TW" href="https://yoursite.com/tw/article" />
<link rel="alternate" hreflang="en" href="https://yoursite.com/en/article" />
```

---

## Core Web Vitals（核心網頁指標）

> Google 的排名因子！代表使用者體驗的三個關鍵指標。詳細優化方法見 [[Performance]]。

```
三個核心指標：

LCP（Largest Contentful Paint）最大內容繪製
  → 頁面主要內容載入完成的時間
  好：≤ 2.5 秒 | 需改善：≤ 4 秒 | 差：> 4 秒

INP（Interaction to Next Paint）互動回應時間  ← 2024 取代 FID
  → 使用者互動（點擊、鍵盤）到畫面回應的時間
  好：≤ 200ms | 需改善：≤ 500ms | 差：> 500ms

CLS（Cumulative Layout Shift）累積版面配置位移
  → 頁面元素跳動的程度（載入時突然移位）
  好：≤ 0.1 | 需改善：≤ 0.25 | 差：> 0.25
```

---

## CSR vs SSR vs SSG 對 SEO 的影響

#### CSR（Client-Side Rendering）：瀏覽器端渲染
- 流程：HTML 空殼 → 下載 JS → 執行 JS → 渲染內容
- SEO 問題：Google 爬蟲拿到的是空 HTML！雖然 Google 能執行 JS，但時間差可能導致索引延遲。電商、部落格不適合純 CSR。

#### SSR（Server-Side Rendering）：伺服器端渲染
 - 流程：伺服器執行 JS → 回傳完整 HTML → 瀏覽器顯示
 - SEO 優點：爬蟲拿到完整內容，立即可索引
 - 缺點：每次請求都要算，伺服器負擔大

#### SSG（Static Site Generation）：靜態網站生成
- 流程：Build 時預先產生 HTML 檔案 → 部署到 CDN
- SEO 優點：最快！純靜態，CDN 直接回傳
- 缺點：內容需 rebuild 才能更新，不適合動態資料

#### ISR（Incremental Static Regeneration）：增量靜態再生（Next.js 特有）
- 流程：SSG + 背景定期重新生成
- SEO 優點：快 + 內容可定期更新


### 框架選擇對照

| 情境 | 建議方案 | 框架 |
|------|----------|------|
| 部落格、文件網站 | SSG | Next.js / Nuxt.js / Astro |
| 電商、新聞網站 | SSR 或 ISR | Next.js / Nuxt.js |
| 後台管理系統 | CSR（不需 SEO） | Vue / React |
| 混合需求 | SSR + SSG 混用 | Next.js / Nuxt.js |

---

## React / Vue 的 SEO 實作

### Next.js（React SSR/SSG）

```tsx
// app/vue-guide/page.tsx（App Router）
import { Metadata } from 'next'

// 靜態 Metadata
export const metadata: Metadata = {
  title: 'Vue 3 教學完全指南',
  description: '完整的 Vue 3 教學，涵蓋 Composition API...',
  openGraph: {
    title: 'Vue 3 教學完全指南',
    images: ['/og-vue.png'],
  },
  alternates: {
    canonical: 'https://yoursite.com/vue-guide',
  },
}

// 動態 Metadata（根據資料產生）
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await fetchPost(params.slug)
  return {
    title: post.title,
    description: post.excerpt,
  }
}

// SSG：Build 時預先產生所有路由
export async function generateStaticParams() {
  const posts = await fetchAllPosts()
  return posts.map(post => ({ slug: post.slug }))
}
```

### Nuxt.js（Vue SSR/SSG）

```vue
<!-- pages/vue-guide.vue -->
<script setup>
// useSeoMeta：Nuxt 內建 SEO 工具
useSeoMeta({
  title: 'Vue 3 教學完全指南',
  description: '完整的 Vue 3 教學，涵蓋 Composition API...',
  ogTitle: 'Vue 3 教學完全指南',
  ogDescription: '完整的 Vue 3 教學...',
  ogImage: '/og-vue.png',
  twitterCard: 'summary_large_image',
})

// useHead：更完整的 head 控制
useHead({
  link: [
    { rel: 'canonical', href: 'https://yoursite.com/vue-guide' }
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({ "@context": "...", "@type": "Article" })
    }
  ]
})
</script>
```

---

## SEO 工具與監測

| 工具 | 用途 | 費用 |
|------|------|------|
| Google Search Console | 檢視索引狀況、搜尋流量、Core Web Vitals | 免費 |
| Google PageSpeed Insights | 分析頁面效能分數與建議 | 免費 |
| Lighthouse（Chrome DevTools） | 本地測試 SEO、效能、可及性 | 免費 |
| Ahrefs / SEMrush | 關鍵字研究、競品分析、反向連結 | 付費 |
| Screaming Frog | 爬取整個網站，找出 SEO 問題 | 免費（限 500 頁） |

#### Lighthouse 分數四大項：
- Performance（效能）  → Core Web Vitals 為主
- Accessibility（可及性）→ 視障友善、語義化 HTML
- Best Practices（最佳實踐）→ HTTPS、安全性
- SEO → 基本 SEO 設定檢查


---

## SEO 常見錯誤清單

```
❌ 沒有 meta description
❌ 多個 H1 標籤
❌ 圖片沒有 alt 屬性
❌ 重複的 Title（多個頁面標題一樣）
❌ 沒有 canonical（多個 URL 指向同一內容）
❌ 純 CSR 而內容需要 SEO
❌ 頁面載入超過 3 秒
❌ 沒有 sitemap.xml
❌ robots.txt 誤封鎖重要頁面
❌ HTTP 沒導向 HTTPS
❌ 行動裝置沒有 responsive 設計
❌ 連結文字全是「點我」、「這裡」
```

---

## 面試快速複習

- [ ] SEO 優化的三個層面是什麼？
- [ ] `<title>` 和 `<meta description>` 各自的作用？
- [ ] Canonical Tag 解決什麼問題？
- [ ] Core Web Vitals 三個指標分別代表什麼？
- [ ] CSR 對 SEO 有什麼問題？如何解決？
- [ ] SSR、SSG、ISR 的差異與適用場景？
- [ ] 結構化資料（Schema.org）有什麼好處？
