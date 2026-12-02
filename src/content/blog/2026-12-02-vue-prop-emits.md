---
title: 'Vue 3 的 props、emit 與元件 v-model'
description: 'props 與 emits 我覺得是 vue 裡面最讓人困惑的部分，這次稍微整理一下筆記，讓自己有個實作時的依據。'
pubDate: '2026-12-02'
heroImage: '../../assets/2026-12-02-props-emit.jpg'
tags: ['vue','props','emit']
---



## 1. props 和 emit 各自做什麼？

| 寫法 | 方向 | 用途 |
| --- | --- | --- |
| `props` | 父元件 → 子元件 | 把資料或狀態傳給子元件 |
| `emit` | 子元件 → 父元件 | 發出事件，可以一起傳送資料 |

在 Vue 3 的 `<script setup>` 裡，子元件用 `defineProps()` 宣告會接收的資料，用 `defineEmits()` 宣告會發出的事件。範本裡可以用 `$emit('事件名稱', 資料)` 發出事件。如果要在 `<script setup>` 裡發出事件，可以寫成 `const emit = defineEmits(['search'])`，再呼叫 `emit('search', keyword)`。

例如地圖頁可以用 `:park-name="parkName"` 把園區名稱傳給搜尋面板，再用 `@search="handleSearch"` 監聽搜尋事件。搜尋面板發出 `$emit('search', '台南')` 時，父元件就會執行 `handleSearch('台南')`。

子元件收到的 prop 綁定是唯讀的。需要改變父元件的狀態時，子元件可以發出事件，由父元件更新資料。更新後的值會再經由 prop 傳給子元件。

### 完整範例：搜尋園區

將 `App.vue` 與 `SearchPanel.vue` 放在 Vue 3 專案的 `src` 資料夾。父元件提供目前選取的園區，也保存搜尋結果。子元件顯示目前選取的園區，並在送出表單時把關鍵字傳給父元件。

#### 父元件 `App.vue`

```vue
<script setup>
import { ref } from 'vue'
import SearchPanel from './SearchPanel.vue'

const parkName = ref('臺中產業園區')
const parks = ['臺中產業園區', '台南科技工業區', '高雄臨海產業園區']
const results = ref(parks)

function handleSearch(keyword) {
  results.value = parks.filter((park) => park.includes(keyword))
}
</script>

<template>
  <SearchPanel
    :park-name="parkName"
    @search="handleSearch"
  />

  <h2>搜尋結果</h2>
  <ul v-if="results.length">
    <li v-for="park in results" :key="park">{{ park }}</li>
  </ul>
  <p v-else>找不到符合的園區。</p>
</template>
```

#### 子元件 `SearchPanel.vue`

```vue
<script setup>
import { ref } from 'vue'

defineProps({
  parkName: String
})

const emit = defineEmits(['search'])
const keyword = ref('')

function submitSearch() {
  emit('search', keyword.value.trim())
}
</script>

<template>
  <p>目前選取：{{ parkName }}</p>

  <form @submit.prevent="submitSearch">
    <label>
      園區關鍵字
      <input v-model="keyword" type="text" />
    </label>
    <button type="submit">搜尋</button>
  </form>
</template>
```

1. `:park-name="parkName"` 把「臺中產業園區」從父元件傳給子元件。
2. 輸入「台南」並送出表單時，子元件會執行 `emit('search', '台南')`。
3. 父元件透過 `@search="handleSearch"` 收到事件，執行 `handleSearch('台南')`。搜尋結果只會列出「台南科技工業區」。`keyword` 只是父元件的**參數名稱**，可以改成 `searchText` 或其他名字。實際收到的值取決於 `SearchPanel.vue` 裡 `emit('search', ...)` 的第二個引數。`:park-name="parkName"` 則是父元件傳給子元件的 prop，資料流向剛好相反。

`search` 是自訂事件名稱。子元件的 `emit('search', ...)` 和父元件的 `@search` 要用相同的名稱。實際篩選清單的是父元件的 `handleSearch()`。

## 2. `update` 是哪裡來的？是固定用字嗎？

搭配**元件的 `v-model`** 時，`update:` 是 Vue 約定的固定前綴，冒號後面接對應的 prop 名稱。

| 父元件的寫法                           | 子元件的 prop                                 | 子元件發出的事件            |
| -------------------------------- | ----------------------------------------- | ------------------- |
| `v-model="name"`                 | `modelValue`                               | `update:modelValue` |
| `v-model:first-name="firstName"` | `firstName`                               | `update:firstName`  |
| `v-model:last-name="lastName"`   | `lastName`                                | `update:lastName`   |

一般自訂事件可以自行命名。例如子元件發出 `changeFirstName`，父元件可以用 `@change-first-name` 接收，再自行更新資料。

## 3. 姓名輸入框範例

### 父元件 `App.vue`

```vue
<script setup>
import { ref } from 'vue'
import NameInput from './NameInput.vue'

const firstName = ref('小明')
const lastName = ref('王')
</script>

<template>
  <NameInput
    v-model:first-name="firstName"
    v-model:last-name="lastName"
  />
  <p>姓名：{{ lastName }}{{ firstName }}</p>
</template>
```

### 子元件 `NameInput.vue`

```vue
<script setup>
defineProps({
  firstName: String,
  lastName: String
})

defineEmits(['update:firstName', 'update:lastName'])
</script>

<template>
  <label>
    名字
    <input
      type="text"
      :value="firstName"
      @input="$emit('update:firstName', $event.target.value)"
    />
  </label>

  <label>
    姓氏
    <input
      type="text"
      :value="lastName"
      @input="$emit('update:lastName', $event.target.value)"
    />
  </label>
</template>
```

拿名字欄位來看，父元件的 `v-model:first-name="firstName"` 相當於把資料綁定和事件監聽寫開。

```vue
<NameInput
  :first-name="firstName"
  @update:first-name="firstName = $event"
/>
```

1. 父元件透過 `:first-name` 傳入目前的名字，子元件用 `:value` 顯示在輸入框。
2. 使用者打字時，瀏覽器觸發 `input` 事件。這時子元件的 `$event.target.value` 是輸入框目前的文字。
3. 子元件發出 `update:firstName` 並附上文字。父元件在 `@update:first-name` 收到的 `$event` 就是這段文字，接著更新自己的 `firstName`。

範本寫法 `first-name` 對應 JavaScript 裡的 `firstName`。父元件也可以用 `@update:first-name` 接收子元件發出的 `update:firstName`。

## 4. 除了輸入框，還有哪些使用情境？

| 情境 | 父元件用 props 傳入 | 子元件用 emit 通知 |
| --- | --- | --- |
| 圖層切換 | 圖層名稱、目前是否顯示 | 使用者點了切換 `toggle` |
| Marker 點選 | 設備資料、目前是否選取 | 選取了哪個設備 `select` |
| 分頁 | 目前頁碼、總頁數 | 想切到哪一頁 `page-change` |
| 確認視窗 | 視窗是否開啟、提示文字 | 按了確認 `confirm` 或取消 `cancel` |
| 設備清單 | 要顯示的設備資料 | 想查看哪筆設備 `view-detail` |

## 5. 圖台範例：切換管線圖層

### 父元件 `MapPage.vue`

```vue
<script setup>
import { ref } from 'vue'
import LayerToggle from './LayerToggle.vue'

const showPipelines = ref(true)

function togglePipelines() {
  showPipelines.value = !showPipelines.value
}
</script>

<template>
  <LayerToggle
    label="管線圖層"
    :visible="showPipelines"
    @toggle="togglePipelines"
  />
</template>
```

### 子元件 `LayerToggle.vue`

```vue
<script setup>
defineProps({
  label: String,
  visible: Boolean
})

defineEmits(['toggle'])
</script>

<template>
  <button type="button" @click="$emit('toggle')">
    {{ visible ? '隱藏' : '顯示' }}{{ label }}
  </button>
</template>
```

點擊「隱藏管線圖層」時，子元件發出 `toggle`，父元件把 `showPipelines` 改成 `false`。子元件收到新的 `visible`，按鈕文字就變成「顯示管線圖層」。串接 Leaflet 時，地圖頁也可以用同一份 `showPipelines` 控制圖層顯示。

如果改用 `v-model:visible="showPipelines"`，子元件就宣告 `update:visible`，按鈕改成 `@click="$emit('update:visible', !visible)"`。事件會附上新的布林值，讓父元件的 `v-model` 更新 `showPipelines`。