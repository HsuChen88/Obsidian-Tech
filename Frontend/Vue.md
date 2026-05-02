# Vue

> 相關筆記：[[Javascript]] | [[Typescript]] | [[CORS]] | [[React]] | [[SEO]] | [[Performance]] | [[UIUX]]

---

## 一句話理解 Vue

> Vue 是一個**漸進式前端框架**——你可以只在一個頁面的小角落用它，也可以用它蓋整個應用程式。核心是**資料驅動視圖**：資料改了，畫面自動更新。

```
傳統做法（命令式）：
  資料變了 → 你手動找到 DOM → 你手動更新 DOM

Vue 的做法（宣告式）：
  資料變了 → Vue 自動更新 DOM

你只需要管資料，不用管 DOM！
```

---

## Vue 3 的核心概念

### Composition API vs Options API

```vue
<!-- Options API（Vue 2 風格，按「選項分類」） -->
<script>
export default {
  data() {
    return { count: 0, name: "" };
  },
  computed: {
    doubled() { return this.count * 2; }
  },
  methods: {
    increment() { this.count++; }
  },
  mounted() {
    console.log("元件掛載完成");
  }
}
</script>
```

```vue
<!-- Composition API（Vue 3 推薦，按「功能分類」） -->
<script setup>
import { ref, computed, onMounted } from 'vue'

const count = ref(0)
const name = ref("")
const doubled = computed(() => count.value * 2)

function increment() {
  count.value++
}

onMounted(() => {
  console.log("元件掛載完成")
})
</script>
```

> **`<script setup>` 是 Vue 3 推薦寫法**：更簡潔、TypeScript 支援更好、效能更佳。

---

## 響應式系統：ref vs reactive

```vue
<script setup>
import { ref, reactive, computed } from 'vue'

// ref：包裝任何值（基本型別必須用 ref）
const count = ref(0)
const message = ref("Hello")

// 在 JS 中存取要加 .value
console.log(count.value)  // 0
count.value++             // 1

// 在 template 中不用加 .value（Vue 自動解包）
// <p>{{ count }}</p>  ← 直接用

// reactive：包裝物件（存取不需要 .value）
const user = reactive({
  name: "Shawn",
  age: 30,
  address: { city: "台北" }
})

user.age++          // 直接改，不需要 .value
user.address.city   // 深層響應式也有效！

// 計算屬性（有快取！只有相依資料變才重新計算）
const fullInfo = computed(() => `${user.name}, ${user.age} 歲`)
</script>
```

### ref vs reactive 選哪個？

| | `ref` | `reactive` |
|-|-------|-----------|
| 適用對象 | 任何值（推薦） | 物件、陣列 |
| 存取方式 | JS 需要 `.value` | 直接存取 |
| 解構 | 安全（用 `toRefs`） | 解構後失去響應性！ |
| 重新賦值 | ✅ `count.value = 0` | ❌ 不能整個換掉 |

> **實務建議：** 統一用 `ref`，遇到複雜物件才用 `reactive`。

---

## Template 語法

```vue
<template>
  <!-- 插值 -->
  <p>{{ message }}</p>
  <p>{{ user.name.toUpperCase() }}</p>  <!-- 可以用 JS 表達式 -->

  <!-- v-bind：綁定屬性（縮寫 :） -->
  <img :src="imageUrl" :alt="imageAlt" />
  <button :disabled="isLoading">送出</button>
  <div :class="{ active: isActive, error: hasError }">...</div>
  <div :style="{ color: textColor, fontSize: fontSize + 'px' }">...</div>

  <!-- v-if / v-else-if / v-else：條件渲染（真正的 DOM 增刪） -->
  <div v-if="status === 'loading'">載入中...</div>
  <div v-else-if="status === 'error'">發生錯誤</div>
  <div v-else>{{ data }}</div>

  <!-- v-show：CSS display 切換（元素保留在 DOM） -->
  <div v-show="isVisible">頻繁切換用 v-show</div>

  <!-- v-for：列表渲染（務必加 :key！） -->
  <ul>
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </ul>

  <!-- v-on：事件監聽（縮寫 @） -->
  <button @click="handleClick">點我</button>
  <button @click.prevent="submit">表單送出</button>  <!-- 修飾符 -->
  <input @keyup.enter="search" />

  <!-- v-model：雙向綁定（表單專用） -->
  <input v-model="username" placeholder="請輸入名稱" />
  <input type="checkbox" v-model="isChecked" />
  <select v-model="selectedOption">
    <option value="a">選項 A</option>
    <option value="b">選項 B</option>
  </select>
</template>
```

### v-if vs v-show

| | `v-if` | `v-show` |
|-|--------|---------|
| 原理 | 真正增刪 DOM | CSS `display: none` |
| 初始成本 | 低（false 不渲染） | 高（一定渲染） |
| 切換成本 | 高（重新渲染） | 低（只改 CSS） |
| 適用 | 條件很少切換 | 頻繁顯示/隱藏 |

---

## Props & Emits（父子溝通）

```vue
<!-- 父元件 -->
<template>
  <UserCard
    :user="currentUser"
    :show-avatar="true"
    @update-user="handleUpdate"
    @delete="handleDelete"
  />
</template>
```

```vue
<!-- 子元件 UserCard.vue -->
<script setup>
// defineProps：接收父元件傳來的資料
const props = defineProps({
  user: {
    type: Object,
    required: true
  },
  showAvatar: {
    type: Boolean,
    default: true
  }
})

// defineEmits：宣告可以向父元件發送的事件
const emit = defineEmits(['update-user', 'delete'])

function handleEdit() {
  emit('update-user', { ...props.user, name: "新名字" })
}

function handleDelete() {
  emit('delete', props.user.id)
}
</script>

<template>
  <div>
    <img v-if="showAvatar" :src="user.avatar" />
    <p>{{ user.name }}</p>
    <button @click="handleEdit">編輯</button>
    <button @click="handleDelete">刪除</button>
  </div>
</template>
```

> **資料流原則：** 資料往下傳（props），事件往上發（emits）。**不要在子元件直接改 props！**

---

## Composables（組合式函式）

> 白話：把可重用的「邏輯＋狀態」抽成函式，就像 React 的 Custom Hooks。

```typescript
// composables/useFetch.ts
import { ref } from 'vue'

export function useFetch<T>(url: string) {
  const data = ref<T | null>(null)
  const loading = ref(false)
  const error = ref<string | null>(null)

  async function fetchData() {
    loading.value = true
    error.value = null
    try {
      const res = await fetch(url)
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      data.value = await res.json()
    } catch (e) {
      error.value = (e as Error).message
    } finally {
      loading.value = false
    }
  }

  fetchData() // 建立時自動執行

  return { data, loading, error, refetch: fetchData }
}
```

```vue
<!-- 在元件中使用 -->
<script setup>
import { useFetch } from '@/composables/useFetch'

const { data: users, loading, error } = useFetch('/api/users')
</script>

<template>
  <div v-if="loading">載入中...</div>
  <div v-else-if="error">{{ error }}</div>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

---

## 生命週期

```
元件建立  →  掛載到 DOM  →  資料更新  →  卸載
```

```vue
<script setup>
import { onMounted, onUpdated, onUnmounted, onBeforeUnmount } from 'vue'

// 最常用：元件掛載到 DOM 後執行（可以操作 DOM、呼叫 API）
onMounted(() => {
  console.log("元件已掛載")
  fetchData()
})

// 元件資料更新後執行
onUpdated(() => {
  console.log("DOM 已更新")
})

// 元件卸載前執行（清理副作用！）
onBeforeUnmount(() => {
  clearInterval(timer)
  window.removeEventListener('resize', handler)
})

onUnmounted(() => {
  console.log("元件已卸載")
})
</script>
```

---

## Watch（監聽資料變化）

```vue
<script setup>
import { ref, watch, watchEffect } from 'vue'

const keyword = ref("")
const userId = ref(1)

// watch：明確監聽特定資料
watch(keyword, (newVal, oldVal) => {
  console.log(`搜尋詞變了：${oldVal} → ${newVal}`)
  search(newVal)
}, {
  immediate: true,  // 建立時立刻執行一次
  deep: true        // 深層監聽物件內部變化
})

// 監聽多個來源
watch([keyword, userId], ([newKeyword, newId]) => {
  fetchData(newKeyword, newId)
})

// watchEffect：自動追蹤用到的響應式資料（不用明確指定）
watchEffect(() => {
  // 用到 keyword 和 userId，所以它們任一改變就重新執行
  fetchData(keyword.value, userId.value)
})
</script>
```

---

## Pinia（狀態管理）

> Pinia 是 Vue 3 官方推薦的狀態管理工具，取代 Vuex。

```typescript
// stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // state
  const currentUser = ref(null)
  const isLoggedIn = computed(() => currentUser.value !== null)

  // actions
  async function login(credentials) {
    const user = await api.login(credentials)
    currentUser.value = user
  }

  function logout() {
    currentUser.value = null
  }

  return { currentUser, isLoggedIn, login, logout }
})
```

```vue
<!-- 在元件中使用 -->
<script setup>
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
</script>

<template>
  <div v-if="userStore.isLoggedIn">
    歡迎，{{ userStore.currentUser.name }}
    <button @click="userStore.logout()">登出</button>
  </div>
</template>
```

---

## Vue Router（路由）

```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: () => import('@/views/Home.vue') },
    { path: '/users', component: () => import('@/views/Users.vue') },
    { path: '/users/:id', component: () => import('@/views/UserDetail.vue') },
    { path: '/:pathMatch(.*)*', component: () => import('@/views/NotFound.vue') }
  ]
})

// 導航守衛（路由攔截）
router.beforeEach((to, from) => {
  const isLoggedIn = useUserStore().isLoggedIn
  if (to.meta.requiresAuth && !isLoggedIn) {
    return '/login'
  }
})
```

```vue
<!-- 在元件中使用路由 -->
<script setup>
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

const userId = route.params.id      // 取得路由參數
const keyword = route.query.q      // 取得 query string

function goToUser(id) {
  router.push(`/users/${id}`)
  // 或 router.push({ name: 'user-detail', params: { id } })
}
</script>
```

---

## 與 React 比較

| | Vue 3 | React |
|-|-------|-------|
| 學習曲線 | 較平緩（模板語法直觀） | 較陡（需理解 JSX、Hooks） |
| 模板語法 | `<template>` HTML 模板 | JSX（JS 中寫 HTML） |
| 狀態管理 | Pinia（官方推薦） | Redux / Zustand / Jotai |
| 雙向綁定 | `v-model`（內建） | 需要手動處理 onChange |
| 響應式 | 自動追蹤（ref/reactive） | 需明確呼叫 setState |
| 生態系 | 較小但集中 | 較大但分散 |
| 適合場景 | 快速開發、中小型專案 | 大型複雜應用、生態豐富 |

---

## 面試快速複習

- [ ] Vue 3 Composition API 與 Options API 的差異？為什麼推薦前者？
- [ ] `ref` 和 `reactive` 的差異？什麼時候用哪個？
- [ ] `v-if` 和 `v-show` 的差異？
- [ ] Props 和 Emits 的資料流方向？
- [ ] 什麼是 Composable？和 mixin 有什麼差異？
- [ ] `computed` 和 `watch` 各什麼時候用？
- [ ] Pinia 解決了什麼問題？
