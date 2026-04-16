# DNS — 網域名稱系統

> **學習目標**：理解 DNS 的運作原理，能說明一個網址如何被解析成 IP 的完整流程，掌握常見的 DNS 記錄類型，並了解 DNS 在 Kubernetes 中的角色。

**相關筆記**：[[Nginx]] | [[Kubernetes]] | [[VPN]] | [[Cloud Computing]]

---

## 一、什麼是 DNS？

> **白話比喻**：你要打電話給朋友，你記得的是「小明」，但電話系統要的是「0912-345-678」。DNS 就是這本**電話號碼簿**——你輸入人類看得懂的名字（`google.com`），DNS 幫你找到電腦需要的 IP 位址（`142.250.66.78`）。

DNS（Domain Name System）是網際網路的目錄服務：

| 沒有 DNS | 有了 DNS |
|---------|---------|
| 要記住 `142.250.66.78` 才能上 Google | 只要記 `google.com` |
| 伺服器 IP 換了就要通知所有人 | 只要更新 DNS 記錄，使用者無感 |
| 無法建立有意義的網域層級結構 | 可以有 `api.prod.mycompany.com` 這樣的結構 |

---

## 二、DNS 解析的完整流程

> **比喻**：你問朋友「小明家在哪？」朋友說「我不知道，你去問里長」，里長說「你去問戶政事務所」，戶政事務所說「在 XX 路 123 號」。這就是 DNS 的遞迴查詢。

```
你在瀏覽器輸入 www.example.com
        │
        ↓
① 本機 DNS 快取（/etc/hosts 或系統快取）
   有 → 直接用
   沒有 ↓
        │
② 遞迴解析器（Recursive Resolver）
   通常是你的 ISP 或公共 DNS（如 8.8.8.8）
   有快取 → 直接回傳
   沒有 ↓
        │
③ 根域名伺服器（Root DNS Server）
   「.com 的事去問 .com TLD 伺服器」
        │
④ TLD 伺服器（.com Top-Level Domain Server）
   「example.com 的事去問 ns1.example.com」
        │
⑤ 權威域名伺服器（Authoritative DNS Server）
   「www.example.com 的 IP 是 93.184.216.34」
        │
        ↓
   回傳 IP 給瀏覽器，建立 TCP 連線
```

### 解析流程中的角色

| 角色 | 說明 | 比喻 |
|------|------|------|
| **DNS Client（Stub Resolver）** | 你的電腦 | 問路的人 |
| **Recursive Resolver** | ISP 或 8.8.8.8、1.1.1.1 | 幫你問到底的嚮導 |
| **Root DNS Server** | 全球只有 13 組，知道所有 TLD 在哪 | 總戶政事務所 |
| **TLD Server** | 管 `.com`、`.tw`、`.org` 等頂層域 | 各縣市戶政事務所 |
| **Authoritative Server** | 真正儲存你網域記錄的伺服器 | 你家的戶籍資料 |

---

## 三、DNS 記錄類型

這是最重要的知識點之一，各類型記錄對應不同用途：

| 記錄類型 | 全名 | 說明 | 範例 |
|---------|------|------|------|
| **A** | Address | 域名 → IPv4 | `www.example.com → 93.184.216.34` |
| **AAAA** | IPv6 Address | 域名 → IPv6 | `www.example.com → 2606:2800::1` |
| **CNAME** | Canonical Name | 域名 → 另一個域名（別名） | `blog.example.com → example.github.io` |
| **MX** | Mail Exchange | 郵件要送去哪個伺服器 | `example.com → mail.example.com (priority 10)` |
| **TXT** | Text | 任意文字，常用於驗證和 SPF | `v=spf1 include:google.com ~all` |
| **NS** | Name Server | 這個域名由哪個 DNS 伺服器管 | `example.com → ns1.cloudflare.com` |
| **SOA** | Start of Authority | 域名的基本資訊（主要 NS、管理員 email）| 通常自動產生 |
| **PTR** | Pointer | IP → 域名（反向查詢） | `34.216.184.93 → www.example.com` |
| **SRV** | Service | 服務的位置和 Port（K8s 常用） | `_http._tcp.example.com` |

### A vs CNAME 的選擇

```
用 A Record（直接指向 IP）
    ├── 根域名 example.com（@ 記錄）必須用 A
    └── 需要最快速度時

用 CNAME（指向另一個域名）
    ├── blog.example.com → myblog.github.io
    ├── API 有多個子域名要指向同一服務
    └── 使用 CDN 或雲服務（IP 可能會變）
```

> [!warning] CNAME 不能用在根域名
> `example.com`（根域名）不能設 CNAME，只能設 A 或 AAAA。這是 DNS 規範限制。  
> 許多 DNS 服務商提供 ALIAS 或 ANAME 記錄來解決這個問題。

---

## 四、TTL — 快取存活時間

> **比喻**：你抄了一份電話號碼簿，TTL 就是「這份抄本多久後要重抄一次（因為可能更新了）」。

```yaml
# DNS 記錄範例
www.example.com.  TTL=3600  IN  A  93.184.216.34
#                 ↑ 單位：秒
#                 3600 秒 = 1 小時後，快取失效，需要重新查詢
```

| TTL 設定 | 優點 | 缺點 | 適用場景 |
|---------|------|------|---------|
| **短 TTL**（60~300 秒） | IP 變更快速生效 | DNS 查詢流量大 | 計劃中的遷移前夕、故障切換 |
| **長 TTL**（3600~86400 秒） | 查詢快、減少 DNS 伺服器負擔 | IP 變更需要等待 | 穩定的正式環境 |

> [!tip] 遷移前的最佳實踐
> 計劃將伺服器 IP 從 A 切換到 B 時：
> 1. **提前 24 小時**把 TTL 改短（如 60 秒）
> 2. 等待原本的長 TTL 過期（所有快取清空）
> 3. 切換 IP
> 4. 確認切換成功後，把 TTL 改回正常值

---

## 五、常用診斷工具

### dig — 最強大的 DNS 查詢工具

```bash
# 基本查詢（A 記錄）
dig google.com

# 查詢特定記錄類型
dig google.com MX      # 查郵件伺服器
dig google.com NS      # 查域名伺服器
dig google.com TXT     # 查文字記錄

# 指定使用特定 DNS 伺服器查詢（@後面是DNS伺服器）
dig @8.8.8.8 google.com
dig @1.1.1.1 google.com AAAA

# 簡短輸出（只看答案）
dig google.com +short

# 反向查詢（IP → 域名）
dig -x 8.8.8.8

# 追蹤完整解析流程
dig google.com +trace
```

### nslookup — 簡單快速查詢

```bash
# 查詢 A 記錄
nslookup google.com

# 指定 DNS 伺服器
nslookup google.com 8.8.8.8

# 互動模式（可以連續查詢）
nslookup
> set type=MX
> google.com
```

### host — 簡潔輸出

```bash
host google.com          # 查 A 記錄
host -t MX google.com    # 查 MX 記錄
```

---

## 六、DNS 在 Kubernetes 中的角色

> **重點**：Kubernetes 內部有自己的 DNS 系統（CoreDNS），讓 Pod 可以用 **服務名稱** 互相溝通，不需要知道 IP。

### CoreDNS — K8s 內建 DNS

```bash
# 查看 CoreDNS 是否運行
kubectl get pods -n kube-system -l k8s-app=kube-dns

# CoreDNS 通常的 ClusterIP
kubectl get svc -n kube-system kube-dns
```

### K8s 的 DNS 命名規則

```
<service-name>.<namespace>.svc.cluster.local

範例：
  my-app.production.svc.cluster.local
  mysql.default.svc.cluster.local
  redis.staging.svc.cluster.local
```

### 實際使用場景

```yaml
# 在同一個 namespace 的 Pod，可以直接用 service 名稱
env:
  - name: DB_HOST
    value: "mysql"          # 等同於 mysql.default.svc.cluster.local

# 跨 namespace 必須加上 namespace
env:
  - name: REDIS_HOST
    value: "redis.cache"    # 等同於 redis.cache.svc.cluster.local
```

```
Pod A（namespace: production）
    │ 發出請求 http://my-api
    ↓
CoreDNS 解析
    │ my-api → my-api.production.svc.cluster.local → ClusterIP: 10.96.45.23
    ↓
Service: my-api（ClusterIP: 10.96.45.23）
    ↓
Pod B（實際的 API Pod）
```

---

## 七、DNS 安全概念

### 常見攻擊與防護

| 攻擊類型 | 說明 | 防護方式 |
|---------|------|---------|
| **DNS Spoofing / Cache Poisoning** | 偽造 DNS 回應，讓使用者連到惡意 IP | DNSSEC（DNS 記錄簽名驗證） |
| **DNS Hijacking** | 劫持 DNS 查詢，重導向到假網站 | 使用可信任的 DNS（1.1.1.1、8.8.8.8）、DoH |
| **DNS DDoS** | 大量 DNS 查詢癱瘓伺服器 | Anycast、Rate Limiting |
| **DNS Tunneling** | 將惡意資料藏在 DNS 查詢中傳遞 | DNS 流量監控、Firewall |

### DNS over HTTPS（DoH）

> 傳統 DNS 查詢是明文，任何人都能看到你在查詢哪個域名。DoH 把 DNS 查詢包在 HTTPS 裡，加密傳輸。

```
傳統 DNS（Port 53，明文）：ISP、路由器都能看到你的查詢
DNS over HTTPS（DoH）：查詢加密，只有 DoH 伺服器知道你查了什麼
```

---

## 八、常見 DNS 提供商

| 提供商 | DNS 地址 | 特點 |
|-------|---------|------|
| **Google** | `8.8.8.8` / `8.8.4.4` | 最廣為人知，速度快 |
| **Cloudflare** | `1.1.1.1` / `1.0.0.1` | 主打隱私，速度最快 |
| **OpenDNS** | `208.67.222.222` | 支援內容過濾 |
| **Route 53**（AWS） | 依 VPC 設定 | 雲原生，與 AWS 服務深度整合 |

---

## 九、知識地圖

```
DNS 解析流程

  使用者輸入 www.example.com
          │
          ↓
  ① 本機快取（/etc/hosts）
          │ 無
          ↓
  ② Recursive Resolver（8.8.8.8）
          │ 無快取
          ↓
  ③ Root Server → 告知 .com TLD 位置
          ↓
  ④ .com TLD Server → 告知 ns1.example.com 位置
          ↓
  ⑤ Authoritative Server → 回傳 IP（並帶 TTL）
          │
          ↓
  TCP 連線建立，頁面載入

  記錄類型：
  A（IPv4） | AAAA（IPv6） | CNAME（別名）
  MX（郵件） | TXT（驗證） | NS（名稱伺服器）

  K8s 中：
  CoreDNS 解析 <service>.<namespace>.svc.cluster.local
```

**延伸學習**：
- 反向代理設定 → [[Nginx]]
- 容器網路 → [[Kubernetes]]
- 雲端 DNS 服務 → [[Cloud Computing]]

---

## 十、面試必答重點整理

> [!note] 要能說出的核心概念

1. **DNS 是什麼**：Domain Name System，把人類可讀的域名（`google.com`）轉換為 IP 位址的系統，就像電話號碼簿。

2. **解析流程**：
   - 本機快取 → Recursive Resolver → Root Server → TLD Server → Authoritative Server
   - 每一層都有快取（TTL 控制）

3. **核心記錄類型**：
   - **A**：域名 → IPv4
   - **CNAME**：域名 → 域名（別名）
   - **MX**：郵件路由
   - **TXT**：驗證、SPF

4. **TTL 的意義**：快取存活時間。TTL 短 = 變更快速生效；TTL 長 = 減少查詢負擔。

5. **K8s 中的 DNS**：CoreDNS 讓 Pod 用服務名稱（`<service>.<namespace>`）溝通，不需要知道 IP。
