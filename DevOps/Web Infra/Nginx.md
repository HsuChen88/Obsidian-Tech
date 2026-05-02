# Nginx — Web 伺服器與反向代理

> **學習目標**：理解 Nginx 作為 Web Server 和 Reverse Proxy 的角色，掌握核心設定檔語法，能夠設定反向代理、負載均衡、SSL 終止，以及理解 Nginx 在微服務架構和 Kubernetes 中的應用。

**相關筆記**：[[DNS]] | [[Kubernetes]] | [[Docker]] | [[Cloud Computing]]

---

## 一、什麼是 Nginx？

> **白話比喻**：Nginx 就像一個多功能的**大樓門衛**。它站在最前面：
> - 有人要拿靜態文件（HTML、圖片）？直接從倉庫給他（Web Server）
> - 有人要使用服務？引導他去後面對應的辦公室（Reverse Proxy）
> - 同時來了一千個人？均勻分配到不同的接待台（Load Balancer）
> - 加密通訊的解密？在門口解密，讓後面的辦公室不用處理（SSL Termination）

Nginx 的核心能力：

| 角色 | 說明 |
|------|------|
| **Web Server** | 直接提供靜態檔案（HTML、CSS、JS、圖片） |
| **Reverse Proxy** | 接收請求，轉發給後端應用程式 |
| **Load Balancer** | 把流量分散到多個後端伺服器 |
| **SSL Termination** | 處理 HTTPS 加密/解密，後端走 HTTP |
| **API Gateway** | 路由、限流、認證（搭配 Lua 或 OpenResty） |

---

## 二、Web Server vs Reverse Proxy

> 這是最常被混淆的概念，用圖來看清楚。

### 純 Web Server

```
使用者（瀏覽器）
        │  GET /index.html
        ↓
     Nginx（Web Server）
        │  讀取 /var/www/html/index.html
        ↓
     回傳 HTML 檔案
```

### 反向代理（Reverse Proxy）

```
使用者（瀏覽器）
        │  GET /api/users
        ↓
     Nginx（Reverse Proxy）
        │  轉發到 http://localhost:3000/api/users
        ↓
  Node.js App（Port 3000）
        │  查詢資料庫，組合回應
        ↓
     Nginx 收到回應，轉給使用者
```

> [!note] 為什麼要用反向代理？
> - **隱藏後端細節**：外部不知道後端用的是 Node.js、Python 還是什麼 Port
> - **SSL 集中管理**：只有 Nginx 需要 SSL 憑證，後端走 HTTP 就好
> - **統一入口**：`/api/*` 轉到 API 服務，`/static/*` 直接服務靜態檔
> - **負載均衡**：多個後端自動分流

---

## 三、Nginx 設定檔結構

Nginx 的設定都寫在 `/etc/nginx/nginx.conf`，通常再拆到 `/etc/nginx/conf.d/` 或 `/etc/nginx/sites-available/`。

### 整體結構

```nginx
# 主要設定檔骨架
user nginx;
worker_processes auto;          # 通常設為 CPU 核心數

events {
    worker_connections 1024;    # 每個 worker 最大連線數
}

http {
    # HTTP 層的全域設定
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Log 格式
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent';

    access_log /var/log/nginx/access.log main;
    error_log  /var/log/nginx/error.log warn;

    # 引入各站點設定
    include /etc/nginx/conf.d/*.conf;
}
```

### 設定檔的層級概念

```
http { }
  └── server { }          ← 一個 Virtual Host（一個網站）
        └── location { }  ← 路徑規則（/api、/static、/）
```

---

## 四、核心設定場景

### 場景一：靜態網站

```nginx
server {
    listen 80;
    server_name mywebsite.com www.mywebsite.com;

    root /var/www/html;     # 靜態檔案的根目錄
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # SPA 的標準設定
    }

    # 靜態資源快取
    location ~* \.(js|css|png|jpg|gif|ico|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 場景二：反向代理到 Node.js App

```nginx
upstream nodejs_backend {
    server localhost:3000;      # 後端 App 的地址
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://nodejs_backend;

        # 重要：把原始請求資訊傳給後端
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeout 設定
        proxy_connect_timeout 60s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;
    }
}
```

### 場景三：負載均衡

```nginx
upstream app_servers {
    # 預設：Round Robin（輪流分配）
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
    server 10.0.0.3:3000;

    # 依權重分配（weight 越高分到越多流量）
    # server 10.0.0.1:3000 weight=3;
    # server 10.0.0.2:3000 weight=1;

    # 最少連線（發給目前連線最少的伺服器）
    # least_conn;

    # IP Hash（同一個 IP 永遠打到同一台，適合有狀態的應用）
    # ip_hash;

    # 標記某台為備用（正常伺服器都掛了才用）
    # server 10.0.0.4:3000 backup;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://app_servers;
        proxy_set_header Host $host;
    }
}
```

### 場景四：HTTPS（SSL Termination）

```nginx
# 把 HTTP 強制重導向到 HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

# HTTPS 設定
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    # SSL 憑證（可用 Let's Encrypt 免費取得）
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # 安全的 SSL 設定
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # HSTS（告訴瀏覽器下次直接用 HTTPS）
    add_header Strict-Transport-Security "max-age=31536000" always;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;  # 讓後端知道是 HTTPS
    }
}
```

### 場景五：多路徑路由（微服務常用）

```nginx
# 一個網域，根據路徑分流到不同後端服務
server {
    listen 443 ssl;
    server_name api.example.com;

    # 用戶服務
    location /api/users/ {
        proxy_pass http://user-service:8080/;
    }

    # 訂單服務
    location /api/orders/ {
        proxy_pass http://order-service:8081/;
    }

    # 靜態前端
    location / {
        root /var/www/frontend;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 五、location 匹配規則

> location 的匹配方式很重要，寫錯會導致請求路由到錯誤的後端。

| 語法 | 匹配類型 | 優先級 | 範例 |
|------|---------|--------|------|
| `location = /path` | 完全匹配 | 最高 | `= /favicon.ico` |
| `location ^~ /path` | 前綴匹配（確定優先） | 第二 | `^~ /static/` |
| `location ~ regex` | 正規表達式（區分大小寫） | 第三 | `~ \.php$` |
| `location ~* regex` | 正規表達式（不分大小寫） | 第三 | `~* \.(jpg|png)$` |
| `location /path` | 前綴匹配（一般） | 最低 | `/api/` |

```nginx
# 匹配優先級範例
location = /health {           # 精確匹配 /health
    return 200 "OK";
}

location ^~ /static/ {         # /static/ 開頭，不再比對 regex
    root /var/www;
}

location ~* \.(jpg|png|gif)$ { # 圖片副檔名（不分大小寫）
    expires 7d;
}

location / {                   # 其他所有請求
    proxy_pass http://backend;
}
```

---

## 六、常用操作指令

```bash
# 測試設定檔語法是否正確（改完設定必做！）
nginx -t

# 重新載入設定（不中斷服務）
nginx -s reload
# 或
systemctl reload nginx

# 重啟 Nginx
systemctl restart nginx

# 查看狀態
systemctl status nginx

# 查看 access log（即時）
tail -f /var/log/nginx/access.log

# 查看 error log
tail -f /var/log/nginx/error.log
```

---

## 七、Let's Encrypt — 免費 SSL 憑證

> **比喻**：Let's Encrypt 是一個免費的憑證頒發機構（CA），Certbot 是幫你申請和自動更新憑證的工具。

```bash
# 安裝 Certbot
sudo apt install certbot python3-certbot-nginx

# 自動申請憑證並設定 Nginx
sudo certbot --nginx -d example.com -d www.example.com

# 測試自動更新（憑證 90 天到期，certbot 會自動更新）
sudo certbot renew --dry-run

# 查看已有的憑證
sudo certbot certificates
```

Certbot 會自動修改你的 Nginx 設定，加入 SSL 相關設定。

---

## 八、Nginx 在 Kubernetes 中的應用

> 在 K8s 中，Nginx 最常以 **Ingress Controller** 的形式出現，作為整個叢集的流量入口。

### Ingress Controller 架構

```
外部流量（瀏覽器、API Client）
        │
        ↓
   LoadBalancer Service（雲端負載均衡器）
        │
        ↓
   Nginx Ingress Controller（Pod）
        │ 根據 Ingress 規則路由
        ├── /api/*     → api-service（ClusterIP）→ API Pods
        ├── /web/*     → web-service（ClusterIP）→ Web Pods
        └── /admin/*   → admin-service（ClusterIP）→ Admin Pods
```

### 安裝 Nginx Ingress Controller

```bash
# 用 Helm 安裝（最常用方式）
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx --create-namespace
```

### Ingress 資源設定

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    # 使用 Nginx Ingress Controller
    kubernetes.io/ingress.class: nginx
    # 強制 HTTPS
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    # 限制請求速率（選用）
    nginx.ingress.kubernetes.io/limit-rps: "10"

spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-secret   # 存放 SSL 憑證的 Secret

  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

### cert-manager — K8s 中自動管理 SSL 憑證

```bash
# 安裝 cert-manager（自動管理憑證）
helm install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --set installCRDs=true
```

```yaml
# ClusterIssuer：設定使用 Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
```

加上 annotation 後，cert-manager 就會自動申請和更新 SSL 憑證：

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

---

## 九、效能調優參考

```nginx
# /etc/nginx/nginx.conf 效能相關設定

worker_processes auto;              # = CPU 核心數
worker_rlimit_nofile 65535;         # 每個 worker 最大開啟檔案數

events {
    worker_connections 4096;        # 每個 worker 的最大連線
    multi_accept on;                # 一次 accept 多個連線
    use epoll;                      # Linux 最高效的 I/O 模型
}

http {
    sendfile on;                    # 零拷貝傳輸靜態檔案
    tcp_nopush on;                  # 搭配 sendfile 使用
    tcp_nodelay on;                 # 減少延遲

    keepalive_timeout 65;           # 保持連線時間
    keepalive_requests 100;         # 每個連線最多處理的請求數

    # Gzip 壓縮（減少傳輸大小）
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_min_length 1024;
    gzip_comp_level 6;

    # 緩衝區設定
    client_body_buffer_size 128k;
    client_max_body_size 100m;      # 最大上傳檔案大小
    proxy_buffer_size 128k;
    proxy_buffers 4 256k;
}
```

---

## 十、知識地圖

```
Nginx 的多重角色

  使用者請求
       │
       ↓
  ┌────────────────────────────────┐
  │           Nginx                │
  │                                │
  │  ① Web Server                  │
  │     └── 靜態檔案（HTML/CSS/JS）│
  │                                │
  │  ② Reverse Proxy               │
  │     └── 轉發到後端 App         │
  │                                │
  │  ③ Load Balancer               │
  │     └── 分流到多個後端         │
  │                                │
  │  ④ SSL Termination             │
  │     └── HTTPS → HTTP（後端）   │
  └────────────────────────────────┘
       │
       ↓
  後端服務（Node.js / Python / Java）
       │
       ↓
  資料庫

  在 Kubernetes 中：
  Nginx Ingress Controller = 叢集的統一入口
  cert-manager = 自動管理 SSL 憑證
```

**延伸學習**：
- DNS 設定（讓域名指向 Nginx）→ [[DNS]]
- K8s 部署 Nginx Ingress → [[Kubernetes]]
- 容器化 Nginx → [[Docker]]
- 雲端 Load Balancer → [[Cloud Computing]]

---

## 十一、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Nginx 的主要角色**：Web Server（靜態檔案）、Reverse Proxy（轉發到後端）、Load Balancer（分流）、SSL Termination（HTTPS 解密）。

2. **反向代理的優點**：隱藏後端細節、集中管理 SSL、統一流量入口、可做負載均衡。

3. **負載均衡策略**：
   - Round Robin（預設，輪流）
   - Least Connections（最少連線）
   - IP Hash（同 IP 打同一台，有狀態應用）

4. **設定檔層級**：`http` → `server`（Virtual Host）→ `location`（路徑規則）

5. **K8s 中的角色**：作為 **Ingress Controller**，是整個叢集的流量入口，根據 Ingress 資源的規則路由到不同的 Service。
