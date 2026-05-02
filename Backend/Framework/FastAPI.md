# FastAPI

> 相關筆記：[[Spring Boot]] | [[OOP]] | [[Docker]] | [[Database]]

---

## 一句話理解 FastAPI

> FastAPI 是 Python 最快的 Web 框架，靠 **ASGI + 非同步** 達到高效能，靠 **Pydantic** 做型別驗證，靠 **型別提示** 自動生成 API 文件。

---

## FastAPI vs Flask vs Django

| | FastAPI | Flask | Django |
|--|---------|-------|--------|
| 效能 | 極高（ASGI 非同步） | 中（WSGI 同步） | 中（WSGI 同步） |
| 型別驗證 | 內建（Pydantic） | 無 | 無 |
| API 文件 | 自動生成 /docs | 無 | 需外掛 |
| 學習曲線 | 低-中 | 低 | 高 |
| 全端功能 | 純 API | 輕量 | 全功能（ORM、Admin...） |
| 適合情境 | REST API、ML API | 小型 API | 傳統 Web、後台管理 |

---

## ASGI vs WSGI

> 這是理解 FastAPI 效能的關鍵！

```
WSGI（傳統同步）：
請求 1 ──→ 處理中...（等待資料庫）→ 回應 1
請求 2 ──→ 等待...等待...等待...（被阻塞！）

ASGI（非同步）：
請求 1 ──→ 處理中...（等待資料庫時，先去處理別的）
請求 2 ──→ 馬上開始處理！
請求 1 ←── 資料庫回來了，繼續處理 → 回應 1
請求 2 ←── 同時完成 → 回應 2
```

**類比：** WSGI 像只有一個收銀員（做完一件才做下一件）；ASGI 像一個收銀員同時開好幾個工作，等待期間不浪費時間。

---

## 快速上手

### 安裝與啟動

```bash
pip install fastapi uvicorn

# 啟動
uvicorn main:app --reload  # --reload 是開發模式，儲存後自動重啟
```

### 最小範例

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}

# 啟動後訪問：
# http://localhost:8000/        → API
# http://localhost:8000/docs    → Swagger UI（自動生成！）
# http://localhost:8000/redoc   → ReDoc 文件
```

---

## 路由定義

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")           # GET
@app.post("/users")          # POST
@app.put("/users/{id}")      # PUT
@app.patch("/users/{id}")    # PATCH
@app.delete("/users/{id}")   # DELETE
```

---

## async def vs def

> FastAPI 兩種都支援，但用途不同！

```python
# def（同步）：適合 CPU 密集型、不涉及 I/O 等待的操作
@app.get("/calculate")
def heavy_calculation():
    result = sum(range(1_000_000))  # 純計算
    return {"result": result}

# async def（非同步）：適合 I/O 等待（資料庫、API 呼叫、檔案讀寫）
@app.get("/users/{id}")
async def get_user(id: int):
    user = await database.fetch_one(id)  # 等待資料庫時，讓出控制權
    return user
```

**使用時機判斷：**
| 情況 | 用哪個 |
|------|--------|
| 呼叫非同步函式庫（如 `asyncpg`、`httpx`） | `async def` + `await` |
| 呼叫同步函式庫（如 `requests`、`psycopg2`） | `def`（FastAPI 會放到執行緒池） |
| 純計算邏輯 | `def` |
| 不確定 | `def`（FastAPI 會自動處理） |

> 重要：`async def` 裡面不能呼叫同步的阻塞函式！那樣會卡住整個事件迴圈。

---

## Path / Query / Body 參數

```python
from fastapi import FastAPI, Query, Path
from typing import Optional

app = FastAPI()

# Path Variable：URL 路徑中的參數
@app.get("/users/{user_id}")
async def get_user(user_id: int):  # 型別自動驗證！傳字串會回 422
    return {"user_id": user_id}

# Query Parameter：URL 後面的 ?key=value
@app.get("/users")
async def list_users(
    name: str,                          # 必填
    age: Optional[int] = None,          # 選填
    page: int = Query(default=1, ge=1), # 有額外驗證：>= 1
    limit: int = Query(default=10, le=100)
):
    return {"name": name, "age": age, "page": page}
# 例：GET /users?name=Shawn&page=2
```

---

## Pydantic BaseModel（Request / Response Schema）

> Pydantic 是 FastAPI 的靈魂！負責資料驗證和序列化。

```python
from pydantic import BaseModel, EmailStr, Field
from typing import Optional
from datetime import datetime

# Request Schema（接收前端傳來的資料）
class UserCreateRequest(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    email: EmailStr                      # 自動驗證 Email 格式
    age: int = Field(ge=0, le=150)
    bio: Optional[str] = None            # 選填欄位

# Response Schema（回傳給前端的資料）
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    created_at: datetime

    class Config:
        from_attributes = True  # 允許從 ORM 物件轉換（Pydantic v2）

# 使用
@app.post("/users", response_model=UserResponse)  # 指定回傳格式
async def create_user(body: UserCreateRequest):    # 自動驗證 body
    # 如果 body 格式不對，FastAPI 自動回 422 Unprocessable Entity
    user = await user_service.create(body)
    return user  # 自動按照 UserResponse 格式序列化
```

**型別驗證的魔力：**
```python
# 前端傳來這個 JSON：
{
    "name": "A",         # 太短！min_length=2
    "email": "not-email", # 格式錯誤！
    "age": -5            # 負數！ge=0
}

# FastAPI 自動回傳 422，並說明每個欄位的錯誤：
{
    "detail": [
        {"loc": ["body", "name"], "msg": "min_length=2", ...},
        {"loc": ["body", "email"], "msg": "not a valid email address", ...},
        {"loc": ["body", "age"], "msg": "greater than or equal to 0", ...}
    ]
}
```

---

## Depends() 依賴注入

> 跟 [[Spring Boot]] 的 `@Autowired` 概念相同，讓函式可以宣告「我需要什麼」，FastAPI 幫你準備好。

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer

security = HTTPBearer()

# 依賴函式：驗證 JWT Token
def get_current_user(token: str = Depends(security)):
    try:
        payload = jwt.decode(token.credentials, SECRET_KEY)
        user_id = payload.get("sub")
        return user_id
    except:
        raise HTTPException(status_code=401, detail="Invalid token")

# 依賴函式：取得資料庫連線
def get_db():
    db = SessionLocal()
    try:
        yield db        # yield 確保用完後會關閉
    finally:
        db.close()

# 在路由中使用依賴注入
@app.get("/me")
async def get_my_profile(
    current_user: int = Depends(get_current_user),  # 注入！
    db: Session = Depends(get_db)                    # 注入！
):
    user = db.query(User).filter(User.id == current_user).first()
    return user
```

**依賴注入的好處：**
- 可複用：多個路由共用同一個驗證邏輯
- 可測試：測試時可以替換 Depends 的實作
- 自動清理：用 `yield` 確保資源釋放

---

## Uvicorn vs Gunicorn

> 這是 FastAPI 的「伺服器」層。

```
你的 FastAPI 應用
       ↓
   Uvicorn（ASGI Server）  ← 真正處理 HTTP 連線的引擎
       ↓
   （可選）Gunicorn         ← 多進程管理器，管理多個 Uvicorn Worker
```

| | Uvicorn | Gunicorn + Uvicorn Worker |
|--|---------|--------------------------|
| 進程數 | 單一進程 | 多進程（充分利用多核 CPU） |
| 適合 | 開發、容器化（Docker/K8s 自己管 replicas） | 傳統伺服器部署 |
| 啟動方式 | `uvicorn main:app` | `gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker` |

```bash
# 開發環境
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# 生產環境（多核心）
gunicorn main:app \
    --workers 4 \
    --worker-class uvicorn.workers.UvicornWorker \
    --bind 0.0.0.0:8000
```

---

## Middleware

> 每個請求進來和回應出去時都會經過的「關卡」。

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

# 自訂 Middleware
@app.middleware("http")
async def add_process_time(request: Request, call_next):
    start = time.time()
    response = await call_next(request)  # 繼續處理
    process_time = time.time() - start
    response.headers["X-Process-Time"] = str(process_time)
    return response

# 內建 Middleware：CORS（跨域）
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 允許的前端來源
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Exception Handler

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

# 自訂例外類別
class ItemNotFoundException(Exception):
    def __init__(self, item_id: int):
        self.item_id = item_id

# 全域例外處理器
@app.exception_handler(ItemNotFoundException)
async def item_not_found_handler(request: Request, exc: ItemNotFoundException):
    return JSONResponse(
        status_code=404,
        content={"error": f"Item {exc.item_id} not found"}
    )

# 使用
@app.get("/items/{item_id}")
async def get_item(item_id: int):
    item = await db.get(item_id)
    if not item:
        raise ItemNotFoundException(item_id=item_id)  # 拋出自訂例外
    return item
```

---

## 完整 CRUD 範例

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel
from typing import List, Optional

app = FastAPI(title="User API", version="1.0.0")

# Schemas
class UserCreate(BaseModel):
    name: str
    email: str

class UserUpdate(BaseModel):
    name: Optional[str] = None
    email: Optional[str] = None

class UserResponse(BaseModel):
    id: int
    name: str
    email: str

# 模擬資料庫
fake_db: dict[int, dict] = {}
counter = 0

@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(body: UserCreate):
    global counter
    counter += 1
    user = {"id": counter, **body.model_dump()}
    fake_db[counter] = user
    return user

@app.get("/users", response_model=List[UserResponse])
async def list_users():
    return list(fake_db.values())

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    return fake_db[user_id]

@app.patch("/users/{user_id}", response_model=UserResponse)
async def update_user(user_id: int, body: UserUpdate):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    update_data = body.model_dump(exclude_unset=True)  # 只更新有提供的欄位
    fake_db[user_id].update(update_data)
    return fake_db[user_id]

@app.delete("/users/{user_id}", status_code=204)
async def delete_user(user_id: int):
    if user_id not in fake_db:
        raise HTTPException(status_code=404, detail="User not found")
    del fake_db[user_id]
```

---

## 與 Spring Boot 比較

> 兩者的核心概念高度對應，只是語言和語法不同。見 [[Spring Boot]]

| 概念 | FastAPI（Python） | Spring Boot（Java） |
|------|-----------------|-------------------|
| 路由定義 | `@app.get("/path")` | `@GetMapping("/path")` |
| 依賴注入 | `Depends(func)` | `@Autowired` / Constructor Injection |
| 資料驗證 | Pydantic `BaseModel` | Bean Validation（`@Valid`、`@NotNull`） |
| 例外處理 | `@app.exception_handler` | `@RestControllerAdvice` |
| 中介層 | `@app.middleware("http")` | `Filter` / `Interceptor` |
| 設定管理 | `.env` / Pydantic Settings | `application.yml` |
| 自動文件 | 內建 `/docs` | SpringDoc / Swagger UI |
| 非同步 | 原生 `async/await` | WebFlux（需另外引入） |

---

## 面試快速複習

- [ ] FastAPI 為什麼快？（ASGI + 非同步 I/O）
- [ ] `async def` 和 `def` 各適合什麼情況
- [ ] Pydantic 的作用是什麼？（型別驗證 + 序列化）
- [ ] `Depends()` 的使用情境（資料庫連線、JWT 驗證、共用邏輯）
- [ ] Uvicorn 和 Gunicorn 各自的角色
- [ ] 如何實作全域例外處理？
