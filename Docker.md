# Docker 容器化技術

> **學習目標**：理解容器化的核心概念，能夠獨立撰寫 Dockerfile、操作常用指令、使用 Volume/Port mapping，並了解進階的 multi-stage build 和 docker-compose。

**相關筆記**：[[Kubernetes]] | [[Github Actions]] | [[Jenkins]] | [[Nginx]]

---

## 一、為什麼需要 Docker？

> **白話比喻**：你做了一道菜，在自己廚房很好吃。朋友照著食譜在他的廚房做，卻失敗了——因為他的瓦斯爐火力不同、鍋子不一樣。
>
> Docker 的解法是：**連廚房一起打包帶走**。

傳統部署的問題：

| 問題 | 說明 |
|------|------|
| 環境不一致 | 「在我電腦上沒問題」的經典困境 |
| 依賴衝突 | A 服務要 Python 3.8，B 服務要 Python 3.11 |
| 部署繁瑣 | 每台機器都要重新安裝、設定依賴 |

Docker 的解法：把**應用程式 + 所有依賴 + 執行環境**一起打包成一個可攜帶的單元。

---

## 二、Image vs Container

> **白話比喻**：
> - **Image** = 食譜（不可變的模板，寫死了用什麼食材、怎麼做）
> - **Container** = 按食譜煮出來的一盤菜（執行中的實例，可以有很多份）

```
Image（食譜）
    ↓ docker run（開始煮）
Container（一盤菜）── 可以同時跑多個
```

| 比較項目 | Image | Container |
|---------|-------|-----------|
| 狀態 | 靜態、不可變 | 動態、執行中 |
| 存放 | 磁碟上的檔案層 | 記憶體中的程序 |
| 來源 | Dockerfile build 或 pull | 從 Image 啟動 |
| 數量 | 一個 Image | 可以啟動無數個 Container |
| 類比 | 程式安裝檔（.exe） | 執行中的程式視窗 |

> [!note] 關鍵觀念
> Image 是唯讀的。Container 啟動後，寫入的資料只在該 Container 的可寫層，**Container 刪掉資料就消失**，除非使用 Volume。

---

## 三、Dockerfile 基本語法

Dockerfile 是一份**建構 Image 的指令腳本**，從上到下逐行執行。

### 核心指令速查表

| 指令 | 用途 | 範例 |
|------|------|------|
| `FROM` | 指定基底 Image（站在巨人肩膀上） | `FROM node:20-alpine` |
| `RUN` | **建構階段**執行指令（安裝套件等） | `RUN npm install` |
| `COPY` | 把本機檔案複製進 Image | `COPY . /app` |
| `WORKDIR` | 設定工作目錄 | `WORKDIR /app` |
| `EXPOSE` | 宣告容器使用的 port（文件用途） | `EXPOSE 3000` |
| `CMD` | **容器啟動時**預設執行的指令 | `CMD ["node", "index.js"]` |
| `ENV` | 設定環境變數 | `ENV NODE_ENV=production` |
| `ARG` | 建構時的參數 | `ARG VERSION=1.0` |

> [!warning] RUN vs CMD 的差異
> - `RUN`：**建構 Image 時**執行（每個 RUN 會產生一個新的 Image 層）
> - `CMD`：**Container 啟動時**執行（只有最後一個 CMD 有效）

### 完整範例：Node.js 應用程式

```dockerfile
# 1. 從官方 Node.js 20 Alpine 版本開始（輕量版）
FROM node:20-alpine

# 2. 設定容器內的工作目錄
WORKDIR /app

# 3. 先複製 package.json（利用快取層優化）
COPY package*.json ./

# 4. 安裝依賴（這層會被快取，package.json 沒變就不重跑）
RUN npm install

# 5. 複製其他所有原始碼
COPY . .

# 6. 宣告使用 3000 port
EXPOSE 3000

# 7. 啟動應用程式
CMD ["node", "index.js"]
```

> [!tip] 為什麼 COPY package.json 要放在 COPY . . 之前？
> Docker 每一層都有快取。只要 package.json 沒變，`npm install` 就不會重跑，大幅加速後續 build 速度。先複製 source code 會導致任何一行程式碼改動都讓 install 重跑。

---

## 四、常用 Docker 指令

### 建構與管理 Image

```bash
# 建構 Image，-t 指定名稱和標籤
docker build -t my-app:1.0 .

# 列出所有 Image
docker images

# 刪除 Image
docker rmi my-app:1.0

# 從 Docker Hub 拉取 Image
docker pull nginx:latest
```

### 執行與管理 Container

```bash
# 基本啟動
docker run my-app:1.0

# 背景執行（detach mode）
docker run -d my-app:1.0

# 指定容器名稱
docker run -d --name my-container my-app:1.0

# port mapping：本機 8080 → 容器 3000
docker run -d -p 8080:3000 my-app:1.0

# volume 掛載：本機目錄 → 容器目錄
docker run -d -v /host/data:/app/data my-app:1.0

# 設定環境變數
docker run -d -e DATABASE_URL=postgres://... my-app:1.0
```

### 檢查執行狀態

```bash
# 列出執行中的 Container
docker ps

# 列出所有 Container（包含已停止的）
docker ps -a

# 查看 Container 的 log
docker logs my-container

# 即時追蹤 log
docker logs -f my-container
```

### 進入 Container 內部除錯

```bash
# 進入執行中的 Container（開啟互動式 shell）
docker exec -it my-container /bin/sh

# 執行單一指令
docker exec my-container ls /app

# 停止 Container
docker stop my-container

# 強制停止
docker kill my-container

# 刪除 Container
docker rm my-container
```

> [!tip] 指令記憶口訣
> - `docker build` → 建食譜（Image）
> - `docker run` → 按食譜開始煮（啟動 Container）
> - `docker ps` → 查看爐子上有幾個鍋子（Container 狀態）
> - `docker exec` → 掀開鍋蓋看裡面（進入 Container）

---

## 五、Volume 和 Port Mapping

### Port Mapping（端口映射）

> **比喻**：Container 是一棟獨立的大樓，Port Mapping 是幫大樓的某扇門接上城市的道路。

```
本機（宿主機）         Container
   localhost:8080  ──→  :3000（應用程式在這裡跑）
   
語法：-p <本機port>:<容器port>
```

```bash
# 常見範例
docker run -p 80:80 nginx        # nginx 的 80 接到本機 80
docker run -p 5432:5432 postgres  # postgres 接到本機 5432
docker run -p 8080:3000 my-app    # 本機用 8080 訪問容器的 3000
```

### Volume（掛載卷）

> **比喻**：Container 是一個房間，Volume 是從外面接進來的插座。房間拆掉重建，插座和電還在。

**為什麼需要 Volume？**
Container 刪掉後，裡面的資料全部消失。Volume 讓資料**持久化**在本機。

```
本機目錄 /data/postgres  ←→  容器內 /var/lib/postgresql/data
                 ↑
        Volume 就是這條橋
```

```bash
# Bind Mount：把本機的指定目錄掛進容器
docker run -v /my/host/path:/container/path my-app

# Named Volume：讓 Docker 管理儲存位置（推薦用於資料庫）
docker run -v my-data:/var/lib/postgresql/data postgres

# 查看所有 Volume
docker volume ls

# 刪除未使用的 Volume
docker volume prune
```

| 類型 | 說明 | 適用場景 |
|------|------|---------|
| **Bind Mount** | 直接對應本機路徑 | 開發時同步程式碼 |
| **Named Volume** | Docker 管理路徑 | 資料庫持久化 |
| **tmpfs** | 只存在記憶體中 | 暫存敏感資料 |

---

## 六、（加分）Multi-stage Build

> **問題情境**：編譯 Java 或 Go 程式需要整個 JDK/compiler，但執行時只需要 JRE 或小型 runtime。如果把開發工具一起打包進 Image，Image 會很肥大（數 GB）。

**Multi-stage Build** = 分多個階段建構，最終只保留需要的成品。

```dockerfile
# === 第一階段：建構（Builder）===
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build          # 產生 /app/dist

# === 第二階段：執行（Production）===
FROM node:20-alpine         # 換成輕量版
WORKDIR /app
COPY --from=builder /app/dist ./dist   # 只複製 build 產物
COPY package*.json ./
RUN npm install --only=production      # 只安裝 production 依賴
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

| 比較 | 一般 Build | Multi-stage Build |
|------|-----------|-------------------|
| Image 大小 | 包含所有開發工具（大） | 只含執行環境（小） |
| 安全性 | 原始碼、建構工具都在 | 只有執行檔 |
| 速度 | 較慢（大 Image 傳輸） | 較快 |

---

## 七、（加分）Docker Compose

> **比喻**：一個 App 通常需要多個容器協作（Web + 資料庫 + Redis + Nginx）。分別用 `docker run` 啟動，每次都要手動設定網路、依賴順序，很麻煩。
>
> Docker Compose 就像一份**樂團演出腳本**，一個指令，所有樂手同時就位。

### docker-compose.yml 範例

```yaml
version: "3.8"

services:
  # 前端/後端 App
  app:
    build: .
    ports:
      - "8080:3000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      - db
      - redis
    volumes:
      - .:/app              # 開發時同步程式碼

  # 資料庫
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres-data:/var/lib/postgresql/data

  # 快取
  redis:
    image: redis:7-alpine

volumes:
  postgres-data:
```

### 常用 Compose 指令

```bash
# 啟動所有服務（背景執行）
docker compose up -d

# 啟動並重新 build
docker compose up -d --build

# 查看所有服務狀態
docker compose ps

# 查看某個服務的 log
docker compose logs -f app

# 進入某個服務的容器
docker compose exec app /bin/sh

# 停止並刪除所有容器（資料 volume 保留）
docker compose down

# 停止並刪除容器 + volume（資料全清）
docker compose down -v
```

---

## 八、知識地圖

```
                    ┌─────────────────────────────────────┐
                    │           Docker 生態系              │
                    └─────────────────────────────────────┘
                                      │
          ┌───────────────────────────┼──────────────────────┐
          ↓                           ↓                       ↓
    Dockerfile                    docker CLI             docker-compose
   （定義 Image）              （管理單個容器）          （管理多容器）
          │
          ↓
     Docker Image ──→ Docker Container
    （不可變模板）      （執行中實例）
                              │
               ┌──────────────┼───────────────┐
               ↓              ↓               ↓
          Port Mapping     Volume          Network
         （對外通訊）     （資料持久化）    （容器間通訊）
```

**延伸學習**：
- 多個 Container 如何協作 → [[Kubernetes]]
- CI/CD 自動 build Image → [[Github Actions]] | [[Jenkins]]
- 反向代理與流量管理 → [[Nginx]]

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Image vs Container**：Image 是唯讀模板（食譜），Container 是執行中的實例（菜）。一個 Image 可以啟動多個 Container。

2. **Dockerfile 核心指令**：
   - `FROM`：基底 Image
   - `RUN`：build 時執行（安裝套件）
   - `COPY`：複製檔案進 Image
   - `CMD`：容器啟動時的預設指令
   - `EXPOSE`：聲明使用的 port

3. **常用指令**：
   - `docker build -t name .`：建構 Image
   - `docker run -d -p 8080:3000 name`：背景啟動，port mapping
   - `docker ps`：查看執行中容器
   - `docker exec -it container /bin/sh`：進入容器

4. **Volume**：讓容器資料持久化，容器刪除後資料不消失。

5. **Port Mapping**：`-p 本機port:容器port`，讓外部能訪問容器內的服務。
