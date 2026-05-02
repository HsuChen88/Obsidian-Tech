# JavaScript

> 相關筆記：[[Typescript]] | [[OOP]] | [[FastAPI]] | [[Software Engineering]]

---

## 一句話理解 JavaScript

> JavaScript 是瀏覽器的原生語言，也能跑在伺服器（Node.js）。它是**動態型別**、**單執行緒**、靠**事件迴圈**做非同步的語言。

---

## var / let / const 的差異

這是最常被問的基礎題，三個關鍵維度：**Scope、Hoisting、重新賦值**。

### Scope（作用範圍）

```javascript
// var → 函式作用域（function scope）
function example() {
    if (true) {
        var x = 10;
    }
    console.log(x); // 10 ← var 穿透了 if 的大括號！
}

// let / const → 區塊作用域（block scope）
function example2() {
    if (true) {
        let y = 20;
        const z = 30;
    }
    console.log(y); // ReferenceError！y 不存在這裡
}
```

### Hoisting（提升）

> 白話：JavaScript 在執行前，會先把宣告「搬到」作用域頂端。

```javascript
// var 的 hoisting：宣告被提升，但值不提升
console.log(name); // undefined（不報錯，因為宣告被提升了）
var name = "Shawn";
// 等同於：
// var name;         ← 提升到這裡
// console.log(name); // undefined
// name = "Shawn";

// let / const 的 hoisting：宣告被提升，但進入「暫時死區」
console.log(age); // ReferenceError！（在宣告前不可存取）
let age = 30;
```

**暫時死區（Temporal Dead Zone, TDZ）：** `let`/`const` 宣告到實際賦值之間的區域，存取會報錯。

### 重新賦值

```javascript
var a = 1;   a = 2;  // ✅ 可以
let b = 1;   b = 2;  // ✅ 可以
const c = 1; c = 2;  // ❌ TypeError！

// 注意：const 物件的屬性可以改
const user = { name: "Shawn" };
user.name = "Amy";  // ✅ 可以（改屬性不是改 binding）
user = {};          // ❌ 不行（改 binding）
```

### 對照表

| | `var` | `let` | `const` |
|--|-------|-------|---------|
| Scope | 函式 | 區塊 | 區塊 |
| Hoisting | 有（值為 undefined） | 有（TDZ，會報錯） | 有（TDZ，會報錯） |
| 重新賦值 | ✅ | ✅ | ❌ |
| 重新宣告 | ✅ | ❌ | ❌ |
| 建議使用 | 不建議 | 需要改值時 | 預設首選 |

> **實務原則：** 預設用 `const`，需要重新賦值再改 `let`，完全不要用 `var`。

---

## == vs ===

```javascript
// == 寬鬆比較（會做型別轉換）
0 == false   // true  ← false 被轉成 0
"" == false  // true
null == undefined // true
1 == "1"     // true  ← "1" 被轉成 1

// === 嚴格比較（型別也要一樣）
0 === false  // false
1 === "1"    // false
null === undefined // false

// 實務原則：永遠用 ===
```

---

## 非同步處理三部曲

### 第一代：Callback（回調函式）

```javascript
// 白話：「做完再呼叫我」
function fetchData(callback) {
    setTimeout(() => {
        const data = { name: "Shawn" };
        callback(data); // 做完後呼叫 callback
    }, 1000);
}

fetchData(function(data) {
    console.log(data); // { name: "Shawn" }
});

// Callback Hell（回調地獄）：巢狀太深，難以維護
getUser(id, function(user) {
    getOrders(user.id, function(orders) {
        getOrderDetail(orders[0].id, function(detail) {
            // 越來越深...
        });
    });
});
```

### 第二代：Promise

```javascript
// Promise 有三個狀態：pending → fulfilled 或 rejected
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id > 0) {
                resolve({ id, name: "Shawn" }); // 成功
            } else {
                reject(new Error("Invalid ID")); // 失敗
            }
        }, 1000);
    });
}

// 鏈式呼叫，解決回調地獄
fetchUser(1)
    .then(user => getOrders(user.id))  // 成功時
    .then(orders => console.log(orders))
    .catch(err => console.error(err)); // 任何一步失敗都會到這
```

### 第三代：async / await（現代推薦）

```javascript
// async/await 是 Promise 的語法糖，讓非同步程式看起來像同步
async function loadUserData(id) {
    try {
        const user = await fetchUser(id);    // 等待，但不阻塞
        const orders = await getOrders(user.id);
        const detail = await getOrderDetail(orders[0].id);
        return detail;
    } catch (err) {
        console.error("失敗：", err);
    }
}

// 平行執行（不要一個等一個！）
async function loadAll(id) {
    // ❌ 慢：一個等一個
    const user = await fetchUser(id);
    const settings = await fetchSettings(id);

    // ✅ 快：同時發出，等全部完成
    const [user, settings] = await Promise.all([
        fetchUser(id),
        fetchSettings(id)
    ]);
}
```

---

## Event Loop（事件迴圈）

> 這是理解 JavaScript 單執行緒卻能「非同步」的核心！

```
JavaScript 執行模型：

┌─────────────────┐
│   Call Stack    │ ← 同步程式碼在這裡執行（一次一個）
│  (執行堆疊)      │
└────────┬────────┘
         │ 空了就去撿任務
┌────────▼────────┐     ┌──────────────┐
│   Event Loop    │←────│  Task Queue  │ ← setTimeout、setInterval
│  (事件迴圈)      │     │ Microtask Q  │ ← Promise.then、async/await
└─────────────────┘     └──────────────┘
         ▲
         │ Web APIs 做完後把 callback 放到 Queue
┌────────┴────────┐
│    Web APIs     │ ← setTimeout、fetch、事件監聽...
└─────────────────┘
```

```javascript
console.log("1"); // 同步，直接執行

setTimeout(() => {
    console.log("2"); // 放到 Task Queue
}, 0);

Promise.resolve().then(() => {
    console.log("3"); // 放到 Microtask Queue（優先級更高！）
});

console.log("4"); // 同步，直接執行

// 輸出順序：1 → 4 → 3 → 2
// 原因：同步先跑完 → 清空 Microtask Queue → 執行 Task Queue
```

**重點：**
- JavaScript 是**單執行緒**（Call Stack 一次只跑一個）
- 非同步操作（setTimeout、fetch）交給 **Web APIs** 處理
- 完成後放到 **Queue**，等 Call Stack 空了再執行
- **Microtask（Promise）優先於 Task（setTimeout）**

---

## 閉包（Closure）

> 白話：函式「記住」了它被建立時的外部環境（即使外部函式已執行完畢）。

```javascript
function makeCounter() {
    let count = 0; // 這個變數被「包住」了

    return function() {
        count++;
        return count;
    };
}

const counter = makeCounter(); // makeCounter 執行完了，但 count 沒消失！
counter(); // 1
counter(); // 2
counter(); // 3

// 為什麼？因為回傳的函式「關閉」了對 count 的引用
```

**實際應用：**

```javascript
// 1. 資料私有化（模擬封裝）
function createAccount(initialBalance) {
    let balance = initialBalance; // 外部無法直接存取

    return {
        deposit: (amount) => { balance += amount; },
        withdraw: (amount) => { balance -= amount; },
        getBalance: () => balance
    };
}

const acc = createAccount(100);
acc.deposit(50);
acc.getBalance(); // 150
// balance 變數完全私有！

// 2. 函式工廠
function multiply(factor) {
    return (num) => num * factor; // 記住了 factor
}

const double = multiply(2);
const triple = multiply(3);
double(5); // 10
triple(5); // 15
```

---

## DOM 操作

```javascript
// 選取元素
const el = document.getElementById("myId");
const els = document.querySelectorAll(".myClass"); // NodeList

// 修改內容
el.textContent = "純文字";     // 安全（不解析 HTML）
el.innerHTML = "<b>粗體</b>";  // 可解析 HTML（注意 XSS！）

// 修改樣式
el.style.color = "red";
el.classList.add("active");
el.classList.remove("hidden");
el.classList.toggle("open");

// 事件監聽
el.addEventListener("click", (event) => {
    event.preventDefault();  // 阻止預設行為（如表單提交）
    event.stopPropagation(); // 阻止事件冒泡
    console.log("被點了！");
});

// 建立與插入元素
const div = document.createElement("div");
div.textContent = "新元素";
document.body.appendChild(div);
```

---

## Fetch API（發 HTTP 請求）

```javascript
// GET 請求
async function getUsers() {
    const response = await fetch("https://api.example.com/users");

    if (!response.ok) { // 注意：4xx/5xx 不會進 catch！
        throw new Error(`HTTP Error: ${response.status}`);
    }

    const data = await response.json(); // 解析 JSON
    return data;
}

// POST 請求
async function createUser(userData) {
    const response = await fetch("https://api.example.com/users", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Authorization": "Bearer " + token
        },
        body: JSON.stringify(userData) // 物件轉 JSON 字串
    });

    return response.json();
}
```

---

## 常用陣列方法

```javascript
const nums = [1, 2, 3, 4, 5];

// map：轉換每個元素，回傳新陣列
nums.map(n => n * 2);           // [2, 4, 6, 8, 10]

// filter：過濾，回傳符合條件的新陣列
nums.filter(n => n % 2 === 0);  // [2, 4]

// reduce：累加/累積
nums.reduce((acc, n) => acc + n, 0); // 15（總和）

// find：找第一個符合的元素
nums.find(n => n > 3);          // 4

// some / every
nums.some(n => n > 4);          // true（有一個符合）
nums.every(n => n > 0);         // true（全部符合）

// flat / flatMap
[[1, 2], [3, 4]].flat();        // [1, 2, 3, 4]

// 鏈式呼叫（非常常見）
const result = [1, 2, 3, 4, 5]
    .filter(n => n % 2 !== 0)   // [1, 3, 5]
    .map(n => n * 10)            // [10, 30, 50]
    .reduce((acc, n) => acc + n, 0); // 90
```

---

## 解構賦值 & 展開運算子

```javascript
// 陣列解構
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first=1, second=2, rest=[3,4,5]

// 物件解構
const { name, age, city = "台北" } = { name: "Shawn", age: 30 };
// name="Shawn", age=30, city="台北"（預設值）

// 重新命名
const { name: userName } = { name: "Shawn" };
// userName="Shawn"

// 展開運算子
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]（複製並添加）

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3, b: 99 }; // { a:1, b:99, c:3 }（後面的覆蓋前面）
```

---

## 與 Java / Python 比較

| 特性 | JavaScript | Java | Python |
|------|-----------|------|--------|
| 型別 | 動態弱型別 | 靜態強型別 | 動態強型別 |
| 執行緒 | 單執行緒 + 事件迴圈 | 多執行緒 | GIL 限制 |
| 非同步 | async/await / Promise | CompletableFuture | asyncio |
| OOP | 原型繼承（Prototype） | 類別繼承 | 類別繼承 |
| 強型別版本 | [[Typescript]] | — | 型別提示 |

---

## 面試快速複習

- [ ] `var` 為什麼不推薦用？（function scope + hoisting 問題）
- [ ] 說明 Event Loop 的運作流程
- [ ] Promise 和 async/await 的關係
- [ ] `Promise.all` 和 `Promise.allSettled` 的差別
- [ ] 什麼是閉包？舉一個實際應用
- [ ] `===` vs `==` 各舉一個會產生奇怪結果的例子
