# TypeScript

> 相關筆記：[[Javascript]] | [[OOP]] | [[Software Engineering]]

---

## 一句話理解 TypeScript

> TypeScript 是 JavaScript 的「超集合」——它就是 JavaScript，但加上了**型別系統**。寫完後編譯回 JavaScript 再執行。

```
你寫 TypeScript (.ts)
        ↓ tsc 編譯
  JavaScript (.js)
        ↓ 瀏覽器 / Node.js 執行
```

---

## 為什麼需要 TypeScript？

```javascript
// JavaScript：執行期才發現問題
function greet(user) {
    return "Hello, " + user.name.toUpperCase();
}

greet(null); // TypeError: Cannot read property 'name' of null
// 在生產環境才爆！

// TypeScript：編譯期就發現問題
function greet(user: { name: string }) {
    return "Hello, " + user.name.toUpperCase();
}

greet(null); // 編譯錯誤！Argument of type 'null' is not assignable
// 在你打字的當下就紅線警告！
```

**TypeScript 的優點：**
- 編譯期型別檢查（早發現早治療）
- IDE 自動補全更精準
- 重構更安全
- 程式碼即文件（看型別就知道傳什麼）

---

## 基本型別

```typescript
// 基本型別
let name: string = "Shawn";
let age: number = 30;         // 整數和浮點數都是 number
let isActive: boolean = true;
let nothing: null = null;
let notDefined: undefined = undefined;

// 陣列
let scores: number[] = [90, 85, 78];
let names: Array<string> = ["Alice", "Bob"]; // 泛型寫法

// Tuple（固定長度和型別的陣列）
let point: [number, number] = [10, 20];
let entry: [string, number] = ["age", 30];

// any（逃生門，盡量避免）
let anything: any = "可以是任何東西";
anything = 123; // 不報錯，但失去型別保護

// unknown（比 any 安全的替代）
let value: unknown = fetchData();
if (typeof value === "string") {
    value.toUpperCase(); // 需要先確認型別才能用
}

// never（不可能到達的狀態）
function throwError(msg: string): never {
    throw new Error(msg); // 永遠不會正常返回
}
```

---

## Interface vs Type

> 兩者都能定義物件的形狀，但有細微差異。

```typescript
// Interface：適合定義物件結構和類別契約
interface User {
    id: number;
    name: string;
    email?: string;  // ? 表示選填
    readonly createdAt: Date; // readonly：建立後不可修改
}

// Type Alias：更靈活，可以定義聯合型別、交叉型別等
type Status = "active" | "inactive" | "pending"; // 聯合型別
type ID = number | string;

// Interface 可以擴展（extends）
interface Admin extends User {
    role: string;
    permissions: string[];
}

// Type 用交叉型別（&）達到類似效果
type AdminType = User & {
    role: string;
    permissions: string[];
};
```

**Interface vs Type 對照：**

| | `interface` | `type` |
|--|------------|--------|
| 物件結構 | ✅ | ✅ |
| 繼承/擴展 | `extends`（可多個） | `&` 交叉型別 |
| 聯合型別 | ❌ | ✅ |
| 重複宣告合併 | ✅（自動合併） | ❌（報錯） |
| 建議使用 | 類別、公開 API | 聯合型別、工具型別 |

> **實務原則：** 物件和類別用 `interface`，需要聯合或特殊型別用 `type`。

---

## 函式型別

```typescript
// 參數型別 + 回傳型別
function add(a: number, b: number): number {
    return a + b;
}

// 選填參數（? 放在參數名後）
function greet(name: string, title?: string): string {
    return title ? `${title} ${name}` : name;
}

// 預設值
function createUser(name: string, role: string = "user"): User {
    return { name, role };
}

// 箭頭函式型別
const multiply = (a: number, b: number): number => a * b;

// 函式作為型別
type Comparator = (a: number, b: number) => number;
const compare: Comparator = (a, b) => a - b;

// 重載（Overload）：同一個函式，不同參數組合
function format(value: string): string;
function format(value: number): string;
function format(value: string | number): string {
    return String(value);
}
```

---

## 泛型（Generics）

> 白話：讓函式或類別「不綁死」特定型別，使用時再指定。

```typescript
// 沒有泛型的問題
function getFirst(arr: number[]): number { return arr[0]; }
// 如果要用字串陣列就要再寫一個？

// 用泛型（T 是佔位符，代表「任意型別」）
function getFirst<T>(arr: T[]): T {
    return arr[0];
}

getFirst<number>([1, 2, 3]);   // 回傳 number
getFirst<string>(["a", "b"]);  // 回傳 string
getFirst([true, false]);       // 型別推斷，自動知道是 boolean

// 帶約束的泛型
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const user = { name: "Shawn", age: 30 };
getProperty(user, "name"); // ✅ "Shawn"
getProperty(user, "xxx");  // ❌ 編譯錯誤！"xxx" 不是 user 的 key

// 泛型介面
interface ApiResponse<T> {
    data: T;
    status: number;
    message: string;
}

const userResponse: ApiResponse<User> = {
    data: { id: 1, name: "Shawn" },
    status: 200,
    message: "OK"
};
```

---

## 聯合型別 & 交叉型別

```typescript
// 聯合型別（Union）：是 A 或 B
type StringOrNumber = string | number;
let value: StringOrNumber = "hello";
value = 42; // 都可以

// 實用的聯合型別
type Direction = "north" | "south" | "east" | "west";
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE" | "PATCH";

// 用在函式參數
function processInput(input: string | number) {
    if (typeof input === "string") {
        return input.toUpperCase(); // TypeScript 知道這裡是 string
    }
    return input.toFixed(2); // 這裡是 number
}

// 交叉型別（Intersection）：同時是 A 和 B
type Employee = Person & { employeeId: string; department: string };
```

---

## 工具型別（Utility Types）

> TypeScript 內建的型別轉換工具，超好用！

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

// Partial<T>：所有屬性變選填（常用於更新操作）
type UserUpdate = Partial<User>;
// 等同於：{ id?: number; name?: string; email?: string; password?: string; }

// Required<T>：所有屬性變必填
type StrictUser = Required<User>;

// Readonly<T>：所有屬性變唯讀
type ImmutableUser = Readonly<User>;

// Pick<T, K>：只取部分屬性
type UserPublic = Pick<User, "id" | "name" | "email">;
// 等同於：{ id: number; name: string; email: string; }（不含 password）

// Omit<T, K>：排除部分屬性
type UserWithoutPassword = Omit<User, "password">;
// 等同於：{ id: number; name: string; email: string; }

// Record<K, V>：建立 Key-Value 結構
type ScoreMap = Record<string, number>;
const scores: ScoreMap = { Alice: 95, Bob: 87 };

// ReturnType<T>：取得函式的回傳型別
function getUser() { return { id: 1, name: "Shawn" }; }
type UserReturnType = ReturnType<typeof getUser>; // { id: number; name: string }
```

---

## Enum（列舉）

```typescript
// 數字 Enum（預設從 0 開始）
enum Direction {
    North,  // 0
    South,  // 1
    East,   // 2
    West    // 3
}

// 字串 Enum（推薦！更易讀、debug 友善）
enum Status {
    Active   = "ACTIVE",
    Inactive = "INACTIVE",
    Pending  = "PENDING"
}

function updateStatus(status: Status) {
    console.log(status); // "ACTIVE" 而不是 0
}
updateStatus(Status.Active);
updateStatus("ACTIVE"); // ❌ 錯誤！必須用 enum 值

// 替代方案：const 物件（更輕量）
const STATUS = {
    Active: "ACTIVE",
    Inactive: "INACTIVE",
} as const;

type StatusType = typeof STATUS[keyof typeof STATUS]; // "ACTIVE" | "INACTIVE"
```

---

## 類別（Class）與 TypeScript

```typescript
class UserService {
    // 存取修飾詞：public / private / protected / readonly
    private readonly users: Map<number, User> = new Map();
    private nextId = 1;

    // 建構子簡寫：直接在參數加修飾詞，自動建立屬性
    constructor(
        private readonly db: Database,
        private readonly logger: Logger
    ) {}

    async findById(id: number): Promise<User | null> {
        return this.users.get(id) ?? null;
    }

    async create(data: Omit<User, "id">): Promise<User> {
        const user: User = { id: this.nextId++, ...data };
        this.users.set(user.id, user);
        this.logger.info(`User created: ${user.id}`);
        return user;
    }
}

// 實作介面
interface Serializable {
    toJSON(): string;
}

class Product implements Serializable {
    constructor(public name: string, public price: number) {}

    toJSON(): string {
        return JSON.stringify({ name: this.name, price: this.price });
    }
}
```

---

## Type Guard（型別守衛）

```typescript
// typeof 守衛
function process(value: string | number) {
    if (typeof value === "string") {
        return value.trim(); // TypeScript 確定是 string
    }
    return value.toFixed(2); // TypeScript 確定是 number
}

// instanceof 守衛
function handleError(error: Error | string) {
    if (error instanceof Error) {
        console.log(error.message); // Error 物件
    } else {
        console.log(error); // string
    }
}

// 自訂型別守衛
interface Cat { meow(): void; }
interface Dog { bark(): void; }

function isCat(animal: Cat | Dog): animal is Cat {
    return "meow" in animal; // 回傳 boolean，但告訴 TS 是什麼型別
}

function makeSound(animal: Cat | Dog) {
    if (isCat(animal)) {
        animal.meow(); // TypeScript 確定是 Cat
    } else {
        animal.bark(); // TypeScript 確定是 Dog
    }
}
```

---

## tsconfig.json 重要設定

```json
{
    "compilerOptions": {
        "target": "ES2020",        // 編譯成哪個版本的 JS
        "module": "CommonJS",      // 模組系統
        "strict": true,            // 開啟所有嚴格模式（強烈建議）
        "noImplicitAny": true,     // 不允許隱式 any
        "strictNullChecks": true,  // null/undefined 要明確處理
        "outDir": "./dist",        // 輸出目錄
        "rootDir": "./src",        // 原始碼目錄
        "paths": {                 // 路徑別名（避免 ../../../）
            "@/*": ["./src/*"]
        }
    }
}
```

---

## 與 JavaScript 比較

| 特性 | TypeScript | JavaScript |
|------|-----------|-----------|
| 型別系統 | 靜態型別（編譯期） | 動態型別（執行期） |
| 錯誤發現 | 編譯期 | 執行期 |
| IDE 支援 | 極佳（自動補全精準） | 普通 |
| 學習曲線 | 較陡（需學型別系統） | 平緩 |
| 執行方式 | 編譯成 JS 再執行 | 直接執行 |
| 適合 | 中大型專案、團隊協作 | 小型腳本、快速原型 |

---

## 面試快速複習

- [ ] TypeScript 和 JavaScript 的關係
- [ ] `interface` vs `type` 的差異與使用時機
- [ ] 什麼是泛型？舉一個實際應用
- [ ] `Partial`、`Pick`、`Omit` 的用途
- [ ] `any` vs `unknown` 的差異
- [ ] 什麼是 Type Guard？
