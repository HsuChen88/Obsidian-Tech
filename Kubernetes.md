# Kubernetes 容器編排

> **學習目標**：理解 Kubernetes 核心架構與物件關係，能夠操作 kubectl 常用指令，區分 Service 類型差異，並了解 ConfigMap/Secret/Ingress/Probe 的用途。

**相關筆記**：[[Docker]] | [[Helm]] | [[ArgoCD]] | [[Nginx]] | [[Prometheus]]

---

## 一、為什麼需要 Kubernetes？

> **從 Docker 到 Kubernetes 的思路跳躍**

[[Docker]] 解決了「單一容器的打包與執行」，但實際生產環境會遇到：

| 問題 | 說明 |
|------|------|
| 容器掛了怎麼辦？ | 需要自動重啟 |
| 流量太大怎麼辦？ | 需要自動水平擴展（Scale Out） |
| 怎麼做零停機更新？ | 需要滾動更新（Rolling Update） |
| 多個容器怎麼互相找到對方？ | 需要服務發現（Service Discovery） |
| 怎麼分配到多台機器？ | 需要調度（Scheduling） |

> **白話比喻**：Docker 是廚師，負責做菜（容器）。Kubernetes 是餐廳經理，負責決定幾個廚師、哪個廚師做哪道菜、哪個廚師累了要換人，確保餐廳永遠正常運作。

---

## 二、核心架構：Pod / Deployment / Service 三角關係

### 2.1 Pod — 最小部署單位

> **比喻**：Pod 是一個「宿舍」，裡面可以住一個或多個容器（室友），共用網路和儲存空間。

- Kubernetes 不直接管理 Container，而是管理 **Pod**
- 一個 Pod 通常只跑 **一個主要 Container**（偶爾搭配 sidecar）
- Pod 有自己的 IP，但 **Pod 重啟後 IP 會變**（所以需要 Service）

```yaml
# Pod 定義範例（通常不直接建 Pod，透過 Deployment 管理）
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
spec:
  containers:
    - name: my-app
      image: my-app:1.0
      ports:
        - containerPort: 3000
```

### 2.2 Deployment — Pod 的管理者

> **比喻**：Deployment 是「人力資源部門」。你告訴它「我要 3 個工程師（Pod）」，它負責招募、確保隨時都有 3 個、有人離職（Pod 掛掉）就補人。

**Deployment 的核心能力**：
- **自我修復**：Pod 掛掉自動重啟
- **水平擴展**：調整 `replicas` 數量
- **滾動更新**：逐步替換舊版 Pod，不中斷服務
- **版本回滾**：更新出問題可以回到上一版

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3                      # 我要 3 個 Pod
  selector:
    matchLabels:
      app: my-app                  # 管理有此 label 的 Pod
  template:                        # 以下是 Pod 的模板
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: my-app:1.0
          ports:
            - containerPort: 3000
```

### 2.3 Service — 固定的訪問入口

> **比喻**：Pod 的 IP 不固定（像外送員換人了），Service 是一個**固定的電話號碼**，不管後面是哪個 Pod 在接電話，你永遠打同一個號碼就能到達。

**Service 解決的核心問題**：Pod 重啟後 IP 變了，外部怎麼找到它？

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-svc
spec:
  selector:
    app: my-app                    # 找到有此 label 的所有 Pod
  ports:
    - port: 80                     # Service 對外的 port
      targetPort: 3000             # 轉發到 Pod 的 port
  type: ClusterIP                  # Service 類型（見下節）
```

### 三者的關係圖

```
外部請求
    │
    ▼
┌─────────┐       選擇器 (selector)      ┌─────────────────────────┐
│ Service │ ─────────────────────────→  │ Pod A  │ Pod B  │ Pod C  │
│（固定IP） │  ← 負載均衡，轉發請求 →      └─────────────────────────┘
└─────────┘                                        ↑
                                                   │ 管理/確保數量
                                            ┌──────┴──────┐
                                            │  Deployment  │
                                            └─────────────┘
```

---

## 三、kubectl 常用指令

> **比喻**：`kubectl` 是你對 Kubernetes 叫指令的「遙控器」。

### 查詢資源狀態

```bash
# 查看 Pod 狀態
kubectl get pods

# 查看特定 namespace 的 Pod
kubectl get pods -n production

# 查看所有資源類型
kubectl get all

# 顯示更多資訊（包含 IP、所在節點）
kubectl get pods -o wide

# 持續監看（like watch）
kubectl get pods -w
```

### 部署與更新

```bash
# 套用 yaml 設定（建立或更新）
kubectl apply -f deployment.yaml

# 套用整個目錄
kubectl apply -f ./k8s/

# 刪除資源
kubectl delete -f deployment.yaml

# 快速調整副本數
kubectl scale deployment my-app --replicas=5

# 更新 Image（觸發滾動更新）
kubectl set image deployment/my-app my-app=my-app:2.0
```

### 除錯指令

```bash
# 查看 Pod 的 log
kubectl logs my-app-pod-xxx

# 即時追蹤 log
kubectl logs -f my-app-pod-xxx

# 查看 Deployment 的 Pod log（自動找到其中一個）
kubectl logs deployment/my-app

# 進入 Pod 內部
kubectl exec -it my-app-pod-xxx -- /bin/sh

# 查看 Pod 詳細資訊（排障神器）
kubectl describe pod my-app-pod-xxx

# 查看 Deployment 詳細資訊
kubectl describe deployment my-app

# 查看 Event（排障必看）
kubectl get events --sort-by=.metadata.creationTimestamp
```

> [!tip] 排障流程
> Pod 出問題時，依序執行：
> 1. `kubectl get pods` → 看 STATUS 和 RESTARTS 次數
> 2. `kubectl describe pod <name>` → 看 Events 區塊，通常有錯誤原因
> 3. `kubectl logs <pod>` → 看應用程式層的錯誤訊息

---

## 四、Service 三種類型比較

> [!note] 核心問題：你想讓誰訪問這個服務？

| 類型 | 訪問範圍 | 用途 | 比喻 |
|------|---------|------|------|
| **ClusterIP** | 只有叢集內部 | 服務之間互相溝通 | 公司內部電話 |
| **NodePort** | 從叢集外部訪問（透過節點 IP） | 開發測試用 | 工廠大門上的對講機 |
| **LoadBalancer** | 外部訪問（透過雲端 LB） | 生產環境對外服務 | 公司的官方客服電話（有總機） |

### ClusterIP（預設）

```yaml
spec:
  type: ClusterIP
  ports:
    - port: 80
      targetPort: 3000
```

- 分配一個叢集內部虛擬 IP
- **只有叢集內的 Pod 可以訪問**
- 適用：前端呼叫後端 API、後端連資料庫

### NodePort

```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 30080      # 必須在 30000–32767 範圍內
```

- 在**每個節點（Node）的 IP** 上開一個固定 port
- 從外部用 `<NodeIP>:30080` 訪問
- 缺點：要知道節點 IP、port 範圍受限
- 適用：測試環境快速驗證

### LoadBalancer

```yaml
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 3000
```

- 向雲端供應商（AWS/GCP/Azure）申請一個**外部 Load Balancer**
- 自動分配公網 IP
- 缺點：每個 Service 都需要一個 LB，費用高
- 適用：生產環境，但通常搭配 [[Ingress]] 使用更省錢

```
外部用戶
   │
   ▼
LoadBalancer（雲端外部 IP）
   │
   ├─→ Node 1 → Pod
   ├─→ Node 2 → Pod
   └─→ Node 3 → Pod
```

---

## 五、ConfigMap vs Secret

> **共同目的**：將設定與程式碼分離，不同環境（開發/正式）用不同設定，不用重新 build Image。

### ConfigMap — 一般設定

> **比喻**：公佈欄，貼著可以公開看的設定（環境名稱、API endpoint 等）。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  API_URL: "https://api.example.com"
```

### Secret — 敏感資料

> **比喻**：保險箱，放不能公開的機密（密碼、API key、憑證）。

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  DB_PASSWORD: cGFzc3dvcmQxMjM=    # base64 編碼（不是加密！）
  API_KEY: c2VjcmV0a2V5MTIz
```

> [!warning] Secret 不等於加密
> Secret 的值只是 **base64 編碼**，不是加密。若需要真正的加密，需搭配 External Secrets Operator 或 Vault。

### 如何使用 ConfigMap/Secret

```yaml
# 方法一：注入為環境變數
spec:
  containers:
    - name: my-app
      envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secret

# 方法二：掛載為檔案（適合憑證）
      volumeMounts:
        - name: config-volume
          mountPath: /app/config
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```

| 比較 | ConfigMap | Secret |
|------|-----------|--------|
| 資料性質 | 非敏感設定 | 密碼、憑證、Key |
| 儲存方式 | 明文 | base64 編碼 |
| 存取控制 | 一般 RBAC | 更嚴格的 RBAC |
| 使用方式 | 環境變數或 Volume | 環境變數或 Volume |

---

## 六、（加分）Ingress — 統一流量入口

> **為什麼需要 Ingress？**
> 
> 如果每個 Service 都用 LoadBalancer，10 個服務要 10 個雲端 LB，費用暴增。
>
> **比喻**：Ingress 是大樓的**大廳接待員**，所有訪客（流量）都先到大廳，接待員根據你要找的部門（URL path/domain）把你引導到對應的辦公室（Service）。

```
外部用戶
   │
   ▼
┌──────────────────────────────────────┐
│  Ingress Controller（一個 LB 搞定）  │
│                                      │
│  /api/*   →  api-service             │
│  /web/*   →  frontend-service        │
│  admin.*  →  admin-service           │
└──────────────────────────────────────┘
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: myapp.example.com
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

常見的 Ingress Controller：**Nginx Ingress Controller**（參考 [[Nginx]]）、Traefik、HAProxy

---

## 七、（加分）Liveness Probe vs Readiness Probe

> **核心問題**：Kubernetes 要怎麼知道你的 Pod 健不健康？

### Liveness Probe — 還活著嗎？

> **比喻**：定期戳一下容器，沒反應就**重啟**它。

- 判斷 Pod 是否需要**重啟**
- 適用：應用程式 deadlock（卡住了但沒有崩潰）

### Readiness Probe — 準備好接流量了嗎？

> **比喻**：新員工（Pod）報到，先問他「你準備好開始接客了嗎？」沒準備好就不分流量給他。

- 判斷 Pod 是否可以**接收流量**
- Ready = false 時，Service 不會把流量導向它
- 適用：應用程式啟動慢（需要時間載入快取、連資料庫）

```yaml
spec:
  containers:
    - name: my-app
      # Liveness Probe：每 30 秒檢查一次，失敗 3 次就重啟
      livenessProbe:
        httpGet:
          path: /healthz
          port: 3000
        initialDelaySeconds: 15    # 啟動後等 15 秒才開始檢查
        periodSeconds: 30          # 每 30 秒檢查一次
        failureThreshold: 3        # 失敗 3 次才重啟

      # Readiness Probe：沒通過就不接流量
      readinessProbe:
        httpGet:
          path: /ready
          port: 3000
        initialDelaySeconds: 5
        periodSeconds: 10
```

### 三種檢查方式

| 方式 | 說明 | 範例 |
|------|------|------|
| `httpGet` | 呼叫 HTTP endpoint，2xx/3xx 算成功 | `/healthz` |
| `tcpSocket` | 嘗試建立 TCP 連線 | 資料庫 port 3306 |
| `exec` | 在容器內執行指令，exit 0 算成功 | `pg_isready` |

| 比較 | Liveness Probe | Readiness Probe |
|------|---------------|-----------------|
| 目的 | 是否需要**重啟** | 是否可以**接流量** |
| 失敗後果 | 容器被**重啟** | 從 Service 的端點**移除** |
| 應用場景 | 偵測 deadlock、記憶體洩漏 | 應用程式暖機、依賴服務未就緒 |

---

## 八、知識地圖

```
                        Kubernetes 叢集
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   外部流量 → Ingress → Service → Pod (由 Deployment 管理) │
│                                                          │
│   Pod 設定來源：                                          │
│     ├── ConfigMap（一般設定）                             │
│     └── Secret（敏感設定）                                │
│                                                          │
│   Pod 健康監控：                                          │
│     ├── Liveness Probe（重啟判斷）                        │
│     └── Readiness Probe（流量判斷）                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**延伸學習**：
- 打包 K8s yaml → [[Helm]]
- GitOps 自動部署 → [[ArgoCD]]
- K8s 監控 → [[Prometheus]] | [[Grafana]]
- 日誌收集 → [[Loki]]

---

## 九、面試必答重點整理

> [!note] 要能說出的核心概念

1. **Pod / Deployment / Service 的關係**：
   - Pod = 最小部署單位（一個或多個容器）
   - Deployment = 管理 Pod 的控制器（確保數量、滾動更新）
   - Service = 固定入口，負載均衡到後端 Pod

2. **kubectl 常用指令**：
   - `kubectl get pods`：查狀態
   - `kubectl apply -f`：部署/更新
   - `kubectl logs <pod>`：查 log
   - `kubectl exec -it <pod> -- /bin/sh`：進入容器
   - `kubectl describe pod <pod>`：排障

3. **Service 類型**：
   - ClusterIP：叢集內部通訊
   - NodePort：透過節點 IP 對外（測試用）
   - LoadBalancer：雲端 LB 對外（生產用）

4. **ConfigMap vs Secret**：
   - ConfigMap：非敏感設定（環境、URL）
   - Secret：敏感資料（密碼、Key），base64 編碼不是加密

5. **Ingress**：單一入口，根據 URL/domain 路由到不同 Service，省 LB 費用

6. **Probe**：
   - Liveness：失敗就重啟容器
   - Readiness：失敗就不分流量，等它準備好
