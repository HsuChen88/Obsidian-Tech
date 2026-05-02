# CORS

> 相關筆記：[[Javascript]] | [[Nginx]] | [[Spring Boot]] | [[FastAPI]]

---

## 一句話理解 CORS

> CORS（跨來源資源共享）是**瀏覽器的安全機制**——當你的前端網頁（`http://localhost:3000`）想呼叫不同來源的 API（`http://api.example.com`），瀏覽器會先問伺服器「你允許我嗎？」，沒得到許可就直接擋下來。

---

## 為什麼需要 CORS？同源政策（SOP）

### 同源的定義

```
來源（Origin）= 協定 + 域名 + 連接埠

http://example.com:80/page

協定: http
域名: example.com
連接埠: 80

以下哪些與 http://example.com 同源？

http://example.com/other-page    ✅ 同源（路徑不算）
https://example.com              ❌ 不同（協定不同）
http://api.example.com           ❌ 不同（子域名不同）
http://example.com:8080          ❌ 不同（port 不同）
http://other.com                 ❌ 不同（域名不同）
```

### 為什麼瀏覽器要有同源政策？

```
沒有 SOP 的世界（危險！）：

你登入了 bank.com → 瀏覽器存了 cookie
你不小心點進 evil.com
evil.com 的 JS 向 bank.com/api/transfer 發請求
瀏覽器自動帶上 bank.com 的 cookie
錢就被轉走了！ ← CSRF 攻擊

有了 SOP：
evil.com 的腳本無法讀取 bank.com 的回應
（雖然請求還是可能送出，但結果被瀏覽器擋住）
```

> **重點：** SOP 是瀏覽器的安全保護，**後端 Server 對 Server 的請求不受 SOP 限制**！

---

## CORS 的運作流程

### 簡單請求（Simple Request）

符合以下條件的請求：
- 方法：`GET`、`POST`、`HEAD`
- 標頭：只有安全標頭（`Content-Type` 限 `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded`）

```
瀏覽器                              伺服器
   │                                   │
   │  GET /api/users                   │
   │  Origin: http://localhost:3000    │
   │──────────────────────────────────▶│
   │                                   │
   │  200 OK                           │
   │  Access-Control-Allow-Origin: *   │
   │◀──────────────────────────────────│
   │                                   │
   │ 瀏覽器檢查：有允許的 Origin？       │
   │ 有 → 讓 JS 取得回應                │
   │ 沒有 → 擋住！JS 看不到回應         │
```

### 預檢請求（Preflight Request）

不符合簡單請求條件時（如 `PUT`、`DELETE`、自訂標頭、`Content-Type: application/json`），瀏覽器先送 `OPTIONS`：

```
瀏覽器                                    伺服器
   │                                         │
   │ OPTIONS /api/users  ← 先問              │
   │ Origin: http://localhost:3000           │
   │ Access-Control-Request-Method: POST     │
   │ Access-Control-Request-Headers: Content-Type, Authorization
   │─────────────────────────────────────────▶│
   │                                         │
   │ 204 No Content  ← 伺服器回答            │
   │ Access-Control-Allow-Origin: http://localhost:3000
   │ Access-Control-Allow-Methods: GET, POST, PUT, DELETE
   │ Access-Control-Allow-Headers: Content-Type, Authorization
   │ Access-Control-Max-Age: 86400  ← 快取這個預檢結果 24 小時
   │◀─────────────────────────────────────────│
   │                                         │
   │ 預檢通過！送真正的請求                    │
   │ POST /api/users                         │
   │─────────────────────────────────────────▶│
```

---

## CORS 相關的 HTTP 標頭

### 回應標頭（伺服器設定）

| 標頭 | 說明 | 範例 |
|------|------|------|
| `Access-Control-Allow-Origin` | 允許哪些來源 | `*` 或 `http://localhost:3000` |
| `Access-Control-Allow-Methods` | 允許哪些 HTTP 方法 | `GET, POST, PUT, DELETE` |
| `Access-Control-Allow-Headers` | 允許哪些請求標頭 | `Content-Type, Authorization` |
| `Access-Control-Allow-Credentials` | 是否允許帶 cookie | `true` |
| `Access-Control-Max-Age` | 預檢快取秒數 | `86400` |
| `Access-Control-Expose-Headers` | 允許 JS 讀取的回應標頭 | `X-Custom-Header` |

> **重要：** `Access-Control-Allow-Origin: *` 與 `Access-Control-Allow-Credentials: true` **不能同時使用**！帶憑證時必須指定確切的 Origin。

---

## 各後端框架的 CORS 設定

### FastAPI（Python）

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://yoursite.com"],
    allow_credentials=True,
    allow_methods=["*"],  # 或指定 ["GET", "POST", "PUT", "DELETE"]
    allow_headers=["*"],  # 或指定 ["Content-Type", "Authorization"]
)
```

### Spring Boot（Java）

```java
// 方法一：全域設定（推薦）
@Configuration
public class CorsConfig {
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}

// 方法二：Controller 層級設定
@CrossOrigin(origins = "http://localhost:3000")
@RestController
public class UserController { ... }
```

### Nginx（反向代理）

```nginx
server {
    location /api/ {
        proxy_pass http://backend:8080/;

        # 加入 CORS 標頭
        add_header 'Access-Control-Allow-Origin' 'http://localhost:3000' always;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS' always;
        add_header 'Access-Control-Allow-Headers' 'Content-Type, Authorization' always;

        # 處理 OPTIONS 預檢請求
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Max-Age' 86400;
            add_header 'Content-Length' 0;
            return 204;
        }
    }
}
```

---

## 開發環境的 CORS 處理

### 方法一：前端 Dev Server Proxy（最常用！）

```javascript
// vite.config.ts（Vue / React 都適用）
export default defineConfig({
    server: {
        proxy: {
            '/api': {
                target: 'http://localhost:8080',
                changeOrigin: true,
                // rewrite: (path) => path.replace(/^\/api/, '') // 選填：移除 /api 前綴
            }
        }
    }
});
```

```
前端請求 http://localhost:5173/api/users
         ↓ Vite Proxy 轉發（同源！不觸發 CORS）
後端收到 http://localhost:8080/api/users

瀏覽器眼中，請求來源和目標都是 localhost:5173 → 同源 → 無 CORS 問題
```

### 方法二：後端直接允許 localhost

```python
# 開發環境設定（別帶到生產！）
ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://localhost:5173",
    "http://127.0.0.1:3000",
]
```

---

## 帶憑證的跨來源請求（Cookies / Auth）

```javascript
// 前端：必須明確告訴 fetch 帶上憑證
fetch("http://api.example.com/user", {
    credentials: "include"  // 帶 cookie
});

// axios
axios.defaults.withCredentials = true;
// 或單次請求
axios.get("/api/user", { withCredentials: true });
```

```python
# 後端：必須指定確切 Origin（不能用 *）
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 不能用 ["*"]
    allow_credentials=True,                   # 必須開啟
)
```

---

## 常見 CORS 錯誤排查

```
錯誤訊息：
Access to fetch at 'http://api.example.com' from origin 'http://localhost:3000'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header

診斷步驟：
1. 打開 DevTools → Network → 找到被擋的請求
2. 查看 Response Headers 有沒有 Access-Control-Allow-Origin
   ├── 沒有 → 後端沒設定 CORS（最常見）
   ├── 有但值不對 → Origin 白名單設定錯誤
   └── 有 * 但有帶 credentials → 設定衝突

3. 如果是 OPTIONS 請求回 4xx
   └── 後端沒處理預檢請求（需要允許 OPTIONS 方法）
```

| 錯誤情況 | 原因 | 解法 |
|----------|------|------|
| 沒有 `Allow-Origin` 標頭 | 後端未設定 CORS | 加上 CORS 中介層 |
| `Allow-Origin` 是 `*` 但帶 cookie | 設定衝突 | 改成指定 Origin |
| OPTIONS 請求回 404/405 | 未處理預檢 | 允許 OPTIONS 方法 |
| 自訂標頭被擋 | 未加入 `Allow-Headers` | 加入對應標頭 |

---

## CORS vs CSRF

> 這兩個常被混淆，但方向完全相反！

| | CORS | CSRF |
|-|------|------|
| 全名 | 跨來源資源共享 | 跨站請求偽造 |
| 目的 | 控制**哪些跨來源請求被允許** | **防止**惡意跨站請求 |
| 保護對象 | 保護使用者資料不被惡意讀取 | 保護伺服器不被偽造操作 |
| 機制 | 瀏覽器檢查回應標頭 | CSRF Token / SameSite Cookie |
| 誰設定 | 後端設定允許清單 | 後端產生 token，前端帶上 |

---

## 面試快速複習

- [ ] 什麼是同源政策？為什麼需要它？
- [ ] CORS 是前端問題還是後端問題？（後端！瀏覽器只是執行者）
- [ ] 預檢請求（Preflight）是什麼？什麼情況下會觸發？
- [ ] `Access-Control-Allow-Origin: *` 的限制是什麼？
- [ ] 開發時如何避免 CORS 問題而不改後端設定？（Proxy）
- [ ] CORS 和 CSRF 有什麼差異？
