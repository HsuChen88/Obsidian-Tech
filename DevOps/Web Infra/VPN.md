# VPN — 虛擬私人網路

> **學習目標**：理解 VPN 的核心原理，能說明 VPN 如何建立加密隧道，掌握 Site-to-Site 與 Remote Access VPN 的差異，並了解現代企業中 VPN 的應用場景與替代方案。

**相關筆記**：[[DNS]] | [[Nginx]] | [[Cloud Computing]] | [[Kubernetes]]

---

## 一、什麼是 VPN？

> **白話比喻**：VPN 就像在公開的道路（網際網路）上建了一條**專屬的加密隧道**。外面的人看到的只是「有一台車進了隧道」，看不到車裡裝了什麼、要去哪、做什麼。

VPN（Virtual Private Network）的核心價值：

| 問題 | VPN 的解法 |
|------|-----------|
| 在外面連公司內網，但又不想暴露在公開網路 | 建立加密隧道，偽裝成在公司內部 |
| 兩個不同地點的辦公室要互通，但成本高 | Site-to-Site VPN，虛擬私人廣域網路 |
| 出差時要用到公司的資料庫、內部系統 | Remote Access VPN，讓遠端裝置「加入」內網 |
| 想隱藏自己的真實 IP 和地理位置 | 流量都從 VPN 伺服器出去，別人只看到 VPN 的 IP |

---

## 二、VPN 的兩大類型

### 類型一：Remote Access VPN（遠端存取 VPN）

> **場景**：工程師在家工作，需要連到公司的內部開發環境、資料庫、或只有內網才能訪問的系統。

```
家裡的電腦（公網 IP: 1.2.3.4）
    │
    │  VPN 加密隧道
    ↓
VPN Gateway（公司邊界）
    │
    ↓
公司內網（192.168.1.0/24）
    ├── 開發伺服器（192.168.1.10）
    ├── 資料庫（192.168.1.20）
    └── Jenkins / GitLab（192.168.1.30）
```

**特點**：
- 每個員工裝置各自連接到 VPN
- 裝置取得一個「虛擬的內網 IP」
- 就像電腦「插到了公司的交換器上」

### 類型二：Site-to-Site VPN（站點對站點 VPN）

> **場景**：台北總部和高雄分部需要互通，讓兩地的電腦像在同一個網路一樣溝通。

```
台北辦公室（192.168.1.0/24）          高雄辦公室（192.168.2.0/24）
        │                                       │
        VPN Router ─────── 網際網路 ────────── VPN Router
        │                  （加密隧道）          │
        └── 員工 A                               └── 員工 B
```

**特點**：
- VPN 建立在路由器/防火牆上，員工無感
- 兩個子網路自動透過加密隧道互通
- 常見於企業多分部、混合雲架構

---

## 三、VPN 的運作原理

```
原始封包（明文）：
  [來源 IP: 192.168.1.5] [目標: 公司DB] [HTTP Data]
  
加密後（透過 VPN 隧道）：
  [外層: 來源 1.2.3.4 → VPN Gateway] [加密的原始封包]
  
別人（ISP、中間路由器）只看到：
  「有人從 1.2.3.4 送了一堆加密資料到 VPN Gateway」
```

### VPN 的三個核心機制

| 機制 | 說明 | 技術實現 |
|------|------|---------|
| **身份驗證** | 確認對方是誰（帳號密碼、憑證） | 憑證（Certificate）、Pre-shared Key |
| **加密** | 保護資料在傳輸中不被讀取 | AES-256、ChaCha20 |
| **隧道協定** | 把原始封包包裝起來傳輸 | OpenVPN、WireGuard、IPSec |

---

## 四、主流 VPN 協定比較

| 協定 | 速度 | 安全性 | 設定複雜度 | 適用場景 |
|------|------|--------|-----------|---------|
| **WireGuard** | 極快 | 高（現代密碼學） | 低（設定簡單） | 現代首選，個人和企業都適合 |
| **OpenVPN** | 中等 | 高（成熟穩定） | 中 | 企業 VPN，相容性好 |
| **IPSec/IKEv2** | 快 | 高 | 高 | 企業 Site-to-Site，路由器內建支援 |
| **L2TP/IPSec** | 慢 | 中 | 中 | 老式設備相容，不建議新部署 |
| **PPTP** | 快 | 低（已有已知漏洞） | 低 | **不建議使用** |

> [!note] WireGuard 為什麼越來越受歡迎？
> - 程式碼只有約 **4,000 行**（OpenVPN 有 70,000+ 行），更容易審計安全性
> - 比 OpenVPN 快 **3-4 倍**
> - 設定極簡單，幾行設定就能建立
> - 已被整合進 Linux Kernel（5.6+）

---

## 五、WireGuard 快速上手

WireGuard 用公私鑰來建立連線，每個 Peer（節點）都有一對 key pair。

### 安裝

```bash
# Ubuntu/Debian
sudo apt install wireguard

# macOS
brew install wireguard-tools
```

### 產生 Key Pair

```bash
# 產生私鑰
wg genkey | tee privatekey

# 從私鑰產生公鑰
cat privatekey | wg pubkey | tee publickey
```

### Server 設定（`/etc/wireguard/wg0.conf`）

```ini
[Interface]
Address = 10.0.0.1/24          # VPN 內的 IP
ListenPort = 51820             # 監聽的 Port（UDP）
PrivateKey = <server-privatekey>

# 啟用流量轉發（讓 Client 能存取內網）
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Client A 的設定
[Peer]
PublicKey = <client-a-publickey>
AllowedIPs = 10.0.0.2/32       # 這個 Client 被允許用的 IP
```

### Client 設定（`/etc/wireguard/wg0.conf`）

```ini
[Interface]
Address = 10.0.0.2/24          # 這個 Client 在 VPN 內的 IP
PrivateKey = <client-privatekey>
DNS = 10.0.0.1                 # 使用 VPN Server 的 DNS

[Peer]
PublicKey = <server-publickey>
Endpoint = vpn.example.com:51820   # VPN Server 的公網地址
AllowedIPs = 0.0.0.0/0         # 所有流量都走 VPN（Full Tunnel）
# AllowedIPs = 192.168.1.0/24  # 只有公司內網走 VPN（Split Tunnel）
PersistentKeepalive = 25        # 每 25 秒發心跳包維持連線
```

### 啟動 VPN

```bash
# 啟動
sudo wg-quick up wg0

# 設為開機自啟
sudo systemctl enable wg-quick@wg0

# 查看狀態
sudo wg show

# 關閉
sudo wg-quick down wg0
```

---

## 六、Full Tunnel vs Split Tunnel

> **關鍵設計決策**：決定哪些流量要走 VPN 隧道。

```
Full Tunnel（AllowedIPs = 0.0.0.0/0）
    ├── 所有流量（包括 Google、YouTube）都走 VPN Server
    ├── VPN Server 是外界看到的 IP
    ├── 優點：隱私好，適合在不信任的網路（公共 WiFi）
    └── 缺點：VPN Server 成為瓶頸，速度較慢

Split Tunnel（AllowedIPs = 192.168.0.0/16）
    ├── 只有「公司內網」的流量走 VPN
    ├── 其他流量（上 YouTube）直接走本機網路
    ├── 優點：速度快，VPN 負擔小
    └── 缺點：只適合存取內部資源的場景
```

---

## 七、企業場景：VPN 與雲端整合

### 混合雲 VPN（Hybrid Cloud）

```
公司內部資料中心（On-Premises）
        │
        │  Site-to-Site VPN（IPSec）
        ↓
AWS VPC / Azure VNet / GCP VPC
        ├── 應用伺服器
        ├── 雲端資料庫
        └── K8s 叢集
```

常見的雲端 VPN 服務：
- **AWS**：AWS VPN Gateway + Client VPN
- **Azure**：Azure VPN Gateway
- **GCP**：Cloud VPN

### VPN 在 CI/CD 中的應用

```yaml
# GitHub Actions 中，透過 WireGuard 連到內部 Registry
- name: Setup WireGuard VPN
  run: |
    echo "${{ secrets.WG_CONFIG }}" > /etc/wireguard/wg0.conf
    sudo wg-quick up wg0

- name: Build and Push to Private Registry
  run: |
    docker build -t registry.internal.example.com/my-app:latest .
    docker push registry.internal.example.com/my-app:latest
```

---

## 八、VPN vs Zero Trust（現代趨勢）

> 傳統 VPN 的問題：「進了 VPN 就信任一切」——如果 VPN 帳號被盜，攻擊者可以存取內網所有資源。

| 比較項目 | 傳統 VPN | Zero Trust |
|---------|---------|-----------|
| **信任模型** | 進了 VPN 就信任 | 永遠不信任，每次都驗證 |
| **存取控制** | 以網路邊界為主 | 以身份和裝置為主 |
| **橫向移動** | 攻擊者進入後可自由移動 | 每個資源都需要獨立授權 |
| **使用者體驗** | 需要手動連 VPN | 通常更透明、無感 |
| **代表工具** | WireGuard、OpenVPN | Cloudflare Access、Tailscale、BeyondCorp |

> [!note] Tailscale — 現代 VPN 的代表
> Tailscale 基於 WireGuard，但加上了 Zero Trust 的概念：
> - 用 Google/GitHub 帳號登入（不需要管理憑證）
> - 每個裝置自動取得一個固定 IP
> - 可以精細設定「哪些裝置可以存取哪些服務」
> - 非常適合小型團隊和個人開發者

---

## 九、知識地圖

```
VPN 核心概念

  兩種類型：
  ├── Remote Access VPN
  │   （員工裝置 → VPN Gateway → 公司內網）
  └── Site-to-Site VPN
      （辦公室A ↔ 辦公室B，路由器對路由器）

  三個機制：
  ├── 身份驗證（憑證/帳密）
  ├── 加密（AES-256/ChaCha20）
  └── 隧道協定（WireGuard / OpenVPN / IPSec）

  設計選擇：
  ├── Full Tunnel（全部走 VPN）
  └── Split Tunnel（只有特定流量走 VPN）

  現代趨勢：
  VPN → Zero Trust（永遠不信任，每次都驗證）
```

**延伸學習**：
- 網路基礎 → [[DNS]]
- 反向代理與安全 → [[Nginx]]
- 雲端網路 → [[Cloud Computing]]

---

## 十、面試必答重點整理

> [!note] 要能說出的核心概念

1. **VPN 是什麼**：在公開網路上建立加密隧道，讓流量安全傳輸，常用於遠端存取內部網路。

2. **兩種類型**：
   - **Remote Access**：個別裝置連到 VPN Gateway（遠端工作場景）
   - **Site-to-Site**：兩個網路透過路由器對路由器的隧道互通（多辦公室場景）

3. **核心機制**：身份驗證 + 加密 + 隧道協定

4. **WireGuard vs OpenVPN**：WireGuard 更快、更簡單、程式碼更少；OpenVPN 更成熟、相容性更好。

5. **Full vs Split Tunnel**：Full Tunnel 所有流量走 VPN（隱私好）；Split Tunnel 只有特定流量走 VPN（速度快）。
