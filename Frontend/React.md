# React

> 相關筆記：[[Javascript]] | [[Typescript]] | [[CORS]] | [[Vue]] | [[SEO]] | [[Performance]] | [[UIUX]]

---

## 一句話理解 React

> React 是一個用來建立**使用者介面的函式庫**——它讓你把 UI 拆成一個個**元件（Component）**，每個元件就是一個「依據資料自動更新畫面的函式」。

```
傳統做法：
  你 → 直接操作 DOM → 畫面更新

React 做法：
  你 → 更新狀態（State）→ React 計算差異 → 更新最少量的 DOM

你只描述「資料是什麼，畫面長怎樣」，React 負責處理 DOM！
```

---

## JSX：在 JS 裡寫 HTML

```jsx
// JSX 看起來像 HTML，但其實是 JS
function Greeting({ name }) {
  return (
    <div className="greeting">  {/* class 要寫成 className */}
      <h1>Hello, {name}!</h1>   {/* {} 裡放 JS 表達式 */}
      <p>今天是 {new Date().toLocaleDateString()}</p>
    </div>
  )
}

// JSX 會被編譯成這樣（你不需要手寫，但要理解）：
// React.createElement('div', { className: 'greeting' },
//   React.createElement('h1', null, 'Hello, ', name, '!'),
//   ...
// )
```

**JSX 規則：**

```jsx
// ❌ 不行：必須有一個根元素
return (
  <h1>標題</h1>
  <p>段落</p>
)

// ✅ 用 Fragment 包起來（不產生多餘 DOM）
return (
  <>
    <h1>標題</h1>
    <p>段落</p>
  </>
)

// ❌ 不行：HTML 屬性用 camelCase
<div class="box" onclick={handler}>

// ✅
<div className="box" onClick={handler}>
```

---

## useState：元件的本地狀態

```jsx
import { useState } from 'react'

function Counter() {
  // [目前的值, 更新函式] = useState(初始值)
  const [count, setCount] = useState(0)
  const [user, setUser] = useState({ name: "", age: 0 })

  function increment() {
    setCount(count + 1)
    // 如果新值依賴舊值，用函式形式（避免 stale closure）
    setCount(prev => prev + 1)
  }

  function updateName(name) {
    // 更新物件：記得展開舊的，只改需要的
    setUser(prev => ({ ...prev, name }))
  }

  return (
    <div>
      <p>計數：{count}</p>
      <button onClick={increment}>+1</button>
    </div>
  )
}
```

> **重要：** React 的 state 是**不可變的（Immutable）**。不要直接修改，要產生新的值再呼叫 setter。

```jsx
// ❌ 直接修改（不會觸發重新渲染！）
const [items, setItems] = useState([1, 2, 3])
items.push(4)

// ✅ 產生新陣列
setItems([...items, 4])
setItems(prev => [...prev, 4])

// ❌ 直接修改物件
user.name = "Shawn"

// ✅ 展開複製再修改
setUser({ ...user, name: "Shawn" })
```

---

## useEffect：處理副作用

> 副作用 = 與 React 渲染無關的操作：API 呼叫、訂閱事件、操作 DOM、計時器...

```jsx
import { useState, useEffect } from 'react'

function UserProfile({ userId }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  // 依賴陣列（第二個參數）控制執行時機
  useEffect(() => {
    // 每次 userId 改變就重新執行
    let cancelled = false

    async function fetchUser() {
      setLoading(true)
      const data = await fetch(`/api/users/${userId}`).then(r => r.json())
      if (!cancelled) {
        setUser(data)
        setLoading(false)
      }
    }

    fetchUser()

    // 清理函式：元件卸載或下次 effect 執行前呼叫
    return () => {
      cancelled = true  // 防止已卸載元件更新 state
    }
  }, [userId])  // ← 依賴陣列：只有 userId 變才重新執行

  if (loading) return <p>載入中...</p>
  return <p>{user?.name}</p>
}
```

### 依賴陣列的三種寫法

```jsx
useEffect(() => { ... })           // 沒有陣列：每次渲染都執行（幾乎不用）
useEffect(() => { ... }, [])       // 空陣列：只在掛載時執行一次
useEffect(() => { ... }, [id])     // 有值：id 改變時執行
```

---

## useMemo & useCallback：效能優化

```jsx
import { useMemo, useCallback } from 'react'

function ProductList({ products, filters }) {
  // useMemo：快取計算結果（只有 products 或 filters 變才重新計算）
  const filteredProducts = useMemo(() => {
    return products
      .filter(p => p.price >= filters.minPrice)
      .sort((a, b) => a.price - b.price)
  }, [products, filters])

  // useCallback：快取函式（避免子元件不必要的重新渲染）
  const handleDelete = useCallback((id) => {
    deleteProduct(id)
  }, [])  // 函式不依賴任何狀態，永遠是同一個函式

  return (
    <ul>
      {filteredProducts.map(p => (
        <ProductItem key={p.id} product={p} onDelete={handleDelete} />
      ))}
    </ul>
  )
}
```

> **什麼時候才需要？** 不要過早優化！只有在：① 計算很耗時、② 子元件用了 `React.memo` 才需要這些 Hook。

---

## useRef：不觸發重新渲染的「盒子」

```jsx
import { useRef, useEffect } from 'react'

function VideoPlayer() {
  // 用途一：存取 DOM 元素
  const videoRef = useRef(null)

  function play() {
    videoRef.current.play()  // 直接操作 DOM
  }

  // 用途二：儲存不影響畫面的值（改變不觸發重新渲染）
  const timerRef = useRef(null)
  const renderCount = useRef(0)

  useEffect(() => {
    renderCount.current++  // 記錄渲染次數，但不觸發重新渲染
    timerRef.current = setInterval(() => { ... }, 1000)

    return () => clearInterval(timerRef.current)
  })

  return <video ref={videoRef} src="/video.mp4" />
}
```

---

## Custom Hooks：可重用的邏輯

> 白話：把元件邏輯抽成函式，讓多個元件共享。命名必須以 `use` 開頭。

```typescript
// hooks/useFetch.ts
import { useState, useEffect } from 'react'

export function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    let cancelled = false
    setLoading(true)

    fetch(url)
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        return res.json()
      })
      .then(json => { if (!cancelled) setData(json) })
      .catch(err => { if (!cancelled) setError(err.message) })
      .finally(() => { if (!cancelled) setLoading(false) })

    return () => { cancelled = true }
  }, [url])

  return { data, loading, error }
}

// 在元件中使用
function UserList() {
  const { data: users, loading, error } = useFetch<User[]>('/api/users')

  if (loading) return <p>載入中...</p>
  if (error) return <p>錯誤：{error}</p>
  return <ul>{users?.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}
```

---

## 條件渲染 & 列表渲染

```jsx
function Dashboard({ user, items }) {
  return (
    <div>
      {/* 條件渲染：三元運算子 */}
      {user ? <p>歡迎，{user.name}</p> : <p>請先登入</p>}

      {/* 短路求值：只在條件成立時顯示 */}
      {user?.isAdmin && <AdminPanel />}

      {/* 多條件：立即執行函式 */}
      {(() => {
        if (status === 'loading') return <Spinner />
        if (status === 'error') return <ErrorMessage />
        return <Content />
      })()}

      {/* 列表渲染：map + key */}
      <ul>
        {items.map(item => (
          <li key={item.id}>  {/* key 必填！幫助 React 識別元素 */}
            {item.name}
          </li>
        ))}
      </ul>

      {/* 空清單處理 */}
      {items.length === 0
        ? <p>沒有資料</p>
        : <ul>{items.map(...)}</ul>
      }
    </div>
  )
}
```

---

## Props & 元件通訊

```tsx
// TypeScript 定義 Props 型別
interface ButtonProps {
  label: string
  variant?: 'primary' | 'secondary' | 'danger'
  disabled?: boolean
  onClick: () => void
  children?: React.ReactNode  // 允許傳入子元素
}

function Button({ label, variant = 'primary', disabled = false, onClick, children }: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant}`}
      disabled={disabled}
      onClick={onClick}
    >
      {children || label}
    </button>
  )
}

// 使用
<Button label="送出" variant="primary" onClick={() => console.log("clicked")} />
<Button onClick={handleDelete} variant="danger">
  <TrashIcon /> 刪除  {/* children */}
</Button>
```

### 狀態提升（Lifting State Up）

```jsx
// 兩個元件需要共享狀態 → 把 state 移到它們的共同父元件

function Parent() {
  const [selected, setSelected] = useState(null)  // state 在父元件

  return (
    <>
      <ItemList onSelect={setSelected} />           {/* 往下傳 setter */}
      <ItemDetail item={selected} />                {/* 往下傳 state */}
    </>
  )
}
```

---

## Context：跨層傳遞資料

> 解決「Props drilling」—— 不需要一層層傳 props 了。

```tsx
// context/ThemeContext.tsx
import { createContext, useContext, useState } from 'react'

const ThemeContext = createContext<{
  theme: 'light' | 'dark'
  toggle: () => void
} | null>(null)

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light')

  function toggle() {
    setTheme(prev => prev === 'light' ? 'dark' : 'light')
  }

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const ctx = useContext(ThemeContext)
  if (!ctx) throw new Error('useTheme 必須在 ThemeProvider 內使用')
  return ctx
}

// 在任何子元件中使用，不用層層傳 props
function ThemeButton() {
  const { theme, toggle } = useTheme()
  return <button onClick={toggle}>切換到 {theme === 'light' ? '深色' : '淺色'}</button>
}
```

---

## useReducer：複雜狀態管理

> 當狀態邏輯複雜（多個相關狀態、狀態更新有多種動作），用 `useReducer` 比多個 `useState` 更清晰。

```tsx
type State = { count: number; step: number }
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'set-step'; payload: number }
  | { type: 'reset' }

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment': return { ...state, count: state.count + state.step }
    case 'decrement': return { ...state, count: state.count - state.step }
    case 'set-step':  return { ...state, step: action.payload }
    case 'reset':     return { count: 0, step: 1 }
    default: return state
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0, step: 1 })

  return (
    <div>
      <p>計數：{state.count}（步長：{state.step}）</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>重置</button>
    </div>
  )
}
```

---

## React 渲染機制

```
React 渲染流程：

1. Trigger（觸發）
   - 初次渲染
   - state 或 props 改變

2. Render（計算）
   - React 呼叫元件函式
   - 建立 Virtual DOM（記憶體中的 DOM 樹）

3. Commit（提交）
   - 比較新舊 Virtual DOM（Diffing）
   - 只更新真正有變化的 DOM 節點（Reconciliation）
```

```jsx
// 為什麼 key 很重要？

// ❌ 沒有 key：React 不知道哪個元素是新的
{items.map(item => <Item data={item} />)}

// ✅ 有 key：React 可以識別每個元素的身份
{items.map(item => <Item key={item.id} data={item} />)}

// ❌ 不要用 index 當 key（列表有排序/增刪時會出錯）
{items.map((item, index) => <Item key={index} data={item} />)}
```

---

## 與 Vue 比較

| | React | Vue 3 |
|-|-------|-------|
| 定位 | UI 函式庫（需自選配套） | 漸進式框架（內建更多） |
| 語法 | JSX（JS 中寫 HTML） | 模板語法（HTML 中加指令） |
| 狀態管理 | useState + Context / Redux / Zustand | ref / reactive + Pinia |
| 雙向綁定 | 無（需手動 onChange） | v-model（內建） |
| 路由 | React Router（第三方） | Vue Router（官方） |
| 學習曲線 | 較陡 | 較平緩 |
| 企業採用 | 極廣（Facebook 背書） | 廣（特別在亞洲） |
| 靈活度 | 高（自由組合） | 中（約定多一些） |

---

## 面試快速複習

- [ ] 為什麼 React 要求 state 不可變？（重新渲染機制）
- [ ] `useEffect` 依賴陣列的作用？三種情況分別何時執行？
- [ ] `useMemo` 和 `useCallback` 的差異？何時使用？
- [ ] `useRef` 的兩種用途？為什麼改 ref 不觸發重新渲染？
- [ ] 解釋 Virtual DOM 和 Reconciliation
- [ ] 什麼是 Custom Hook？規則是什麼？
- [ ] `useState` vs `useReducer`，各適合什麼場景？
- [ ] Context 解決什麼問題？有什麼限制？
