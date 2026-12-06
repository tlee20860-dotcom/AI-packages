> 體系版本：SV15
> 生成時間：2026-12-06 22:20:52 (HKT)

# 專案全程式碼包：AI-WA-FS


<!-- === FILE START: ./functions/api/supabase/[[path]].js === -->

## 📄 ./functions/api/supabase/[[path]].js

~~~js
export async function onRequest(context) {
  const { request } = context;
  const url = new URL(request.url);

  // 1. 處理跨域預檢請求 (CORS)
  if (request.method === 'OPTIONS') {
    return new Response(null, {
      status: 204,
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Methods': 'GET, POST, PUT, PATCH, DELETE, OPTIONS',
        'Access-Control-Allow-Headers': '*',
        'Access-Control-Max-Age': '86400',
      }
    });
  }

  // 2. 替換為你全新的 Supabase 網址
  const targetPath = url.pathname.replace('/api/supabase', '');
  const targetUrl = `https://ynfnheiefruwykbthqzd.supabase.co${targetPath}${url.search}`;

  // 3. 嚴格過濾 Header，避免 530 崩潰
  const newHeaders = new Headers();
  const allowed = ['apikey', 'authorization', 'content-type', 'accept', 'prefer', 'x-client-info'];
  allowed.forEach(h => {
    const val = request.headers.get(h);
    if (val) newHeaders.set(h, val);
  });

  // 4. 安全讀取 Body
  let body = null;
  if (!['GET', 'HEAD'].includes(request.method)) {
    body = await request.arrayBuffer();
  }

  try {
    // 5. 發送給 Supabase
    const response = await fetch(targetUrl, {
      method: request.method,
      headers: newHeaders,
      body: body
    });

    // 6. 重建 Response Header
    const resHeaders = new Headers(response.headers);
    resHeaders.delete('content-encoding');
    resHeaders.delete('content-length');
    resHeaders.set('Access-Control-Allow-Origin', '*');
    resHeaders.set('Access-Control-Allow-Headers', '*');

    return new Response(response.body, {
      status: response.status,
      statusText: response.statusText,
      headers: resHeaders
    });
    
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 500,
      headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }
    });
  }
}

/* ═══ EOF ═══
F: AI-WA-FS/functions/api/supabase/[[path]].js
V: 1793806000
W: ai-wa-fs-001
═══ */~~~

<!-- === FILE END: ./functions/api/supabase/[[path]].js === -->

<!-- === FILE START: ./index.html === -->

## 📄 ./index.html

~~~html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>家庭入帳 V3</title>
  
  <!-- PWA 設定 -->
  <link rel="manifest" href="/manifest.webmanifest">
  <meta name="theme-color" content="#1e293b">
  
  <!-- iOS 專用 Meta (加到主畫面必備) -->
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="入帳 V3">
  <link rel="apple-touch-icon" href="/1000125065.png">
  
  <!-- 字型載入 -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
<!-- ═══ EOF ═══
F: AI-WA-FS/index.html
V: 1793973300
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./index.html === -->

<!-- === FILE START: ./meta.json === -->

## 📄 ./meta.json

~~~json
{
  "domain": "W",
  "pkg_no": "93",
  "code": "FS",
  "display": "家庭入帳V3",
  "_EOF": {
    "F": "AI-WA-FS/meta.json",
    "V": 1793804067,
    "W": "ai-wa-fs-001"
  }
}~~~

<!-- === FILE END: ./meta.json === -->

<!-- === FILE START: ./package.json === -->

## 📄 ./package.json

~~~json
{
  "name": "ai-wa-fs",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.39.0",
    "element-plus": "^2.4.4",
    "exceljs": "^4.4.0",
    "file-saver": "^2.0.5",
    "lucide-vue-next": "^0.294.0",
    "pinia": "^2.1.7",
    "vue": "^3.3.10",
    "vue-router": "^4.2.5"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^4.5.0",
    "vite": "^5.0.5",
    "vite-plugin-pwa": "^0.17.4"
  },
  "_EOF": {
    "F": "AI-WA-FS/package.json",
    "V": 1793969000,
    "W": "ai-wa-fs-002"
  }
}~~~

<!-- === FILE END: ./package.json === -->

<!-- === FILE START: ./src/App.vue === -->

## 📄 ./src/App.vue

~~~vue
<template>
  <router-view v-if="$route.path === '/login'" />
  
  <el-container v-else class="app-layout">
    <!-- 🚨 手機端遮罩 -->
    <div v-if="isMobile && isMobileOpen" class="sidebar-mask" @click="isMobileOpen = false"></div>

    <!-- 側邊選單 -->
    <el-aside 
      :class="{ 
        'sidebar': true, 
        'is-collapsed': isCollapse && !isMobile,
        'is-mobile-hidden': isMobile && !isMobileOpen 
      }" 
      class="transition-all"
    >
      <div class="logo">
        <div class="logo-icon">
          <el-icon><Money /></el-icon>
        </div>
        <h2 v-if="!isCollapse || isMobile">家庭入帳 V3</h2>
      </div>
      
      <el-menu
        :default-active="$route.path"
        router
        background-color="transparent"
        text-color="#64748B"
        active-text-color="#6366F1"
        :collapse="isCollapse && !isMobile"
        @select="onMenuSelect"
        class="custom-menu"
      >
        <el-menu-item index="/">
          <el-icon><HomeFilled /></el-icon>
          <template #title>年度總覽</template>
        </el-menu-item>
        <el-menu-item index="/cashflow">
          <el-icon><Money /></el-icon>
          <template #title>月度總覽</template>
        </el-menu-item>
        <el-menu-item index="/member-report">
          <el-icon><User /></el-icon>
          <template #title>成員收支</template>
        </el-menu-item>
        <el-menu-item index="/settlement">
          <el-icon><Tickets /></el-icon>
          <template #title>待辦與紀錄中心</template>
        </el-menu-item>
        <el-menu-item index="/insurance">
          <el-icon><Umbrella /></el-icon>
          <template #title>保險供款</template>
        </el-menu-item>
        <el-menu-item index="/fund">
          <el-icon><TrendCharts /></el-icon>
          <template #title>基金投資</template>
        </el-menu-item>
        <el-menu-item index="/annual-report">
          <el-icon><Document /></el-icon>
          <template #title>年度報表</template>
        </el-menu-item>
        <el-menu-item index="/settings">
          <el-icon><Setting /></el-icon>
          <template #title>系統設定</template>
        </el-menu-item>
      </el-menu>
    </el-aside>

    <!-- 主內容區 -->
    <el-container class="main-wrapper">
      <el-header class="header">
        <el-button class="menu-toggle" text @click="toggleMenu">
          <el-icon :size="20"><Menu /></el-icon>
        </el-button>
        <div class="header-title">歡迎回來</div>
        <el-button type="danger" plain size="small" class="logout-btn" @click="handleLogout">登出</el-button>
      </el-header>
      
      <el-main class="main-content">
        <router-view />
      </el-main>
    </el-container>
  </el-container>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { supabase } from '@/config/supabase'
import { HomeFilled, Money, Umbrella, Menu, TrendCharts, Document, Setting, Tickets, User } from '@element-plus/icons-vue'

const isCollapse = ref(false)
const isMobile = ref(false)
const isMobileOpen = ref(false)

const checkScreenSize = () => {
  isMobile.value = window.innerWidth < 768
  if (!isMobile.value) {
    isMobileOpen.value = false
  }
}

const toggleMenu = () => {
  if (isMobile.value) {
    isMobileOpen.value = !isMobileOpen.value
  } else {
    isCollapse.value = !isCollapse.value
  }
}

const onMenuSelect = () => {
  if (isMobile.value) {
    isMobileOpen.value = false
  }
}

const handleLogout = async () => {
  await supabase.auth.signOut()
  window.location.href = '/login'
}

onMounted(() => {
  checkScreenSize()
  window.addEventListener('resize', checkScreenSize)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkScreenSize)
})
</script>

<style>
body { margin: 0; padding: 0; font-family: 'Noto Sans TC', sans-serif; background-color: #F4F7FB; }

/* 佈局基礎 */
.app-layout { display: flex; height: 100vh; overflow: hidden; width: 100vw; }
.main-wrapper { flex: 1; width: 0; overflow: hidden; display: flex; flex-direction: column; }

/* 側邊欄基礎樣式 - 白底 */
.sidebar { 
  background-color: #ffffff; 
  border-right: 1px solid rgba(0,0,0,0.04);
  z-index: 1000;
  width: 240px;
  display: flex;
  flex-direction: column;
}
.sidebar.is-collapsed {
  width: 64px;
}

/* Logo 區域 */
.logo { 
  height: 64px; 
  display: flex; 
  align-items: center; 
  padding: 0 20px; 
  gap: 12px;
  overflow: hidden; 
}
.logo-icon {
  width: 32px; height: 32px;
  background: linear-gradient(135deg, #6366F1, #06B6D4);
  border-radius: 8px;
  display: flex; justify-content: center; align-items: center;
  color: white; flex-shrink: 0;
}
.logo h2 { margin: 0; font-size: 18px; color: #1e293b; white-space: nowrap; font-weight: 700; }

/* 選單樣式覆寫 */
.custom-menu { border-right: none; padding: 10px; }
.el-menu-item {
  border-radius: 10px;
  margin-bottom: 4px;
  height: 44px;
  line-height: 44px;
  font-weight: 500;
}
.el-menu-item:hover {
  background-color: #F8FAFC !important;
}
.el-menu-item.is-active {
  background-color: #EEF2FF !important;
  font-weight: 700;
}
.el-menu-item.is-active .el-icon {
  color: #6366F1;
}

/* 頂部導覽列 - 毛玻璃效果 */
.header { 
  background-color: rgba(255, 255, 255, 0.8); 
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  display: flex; 
  align-items: center; 
  border-bottom: 1px solid rgba(0,0,0,0.04); 
  padding: 0 20px; 
  height: 64px; 
  flex-shrink: 0; 
  z-index: 999;
}
.header-title { font-weight: 700; color: #1e293b; margin-left: 10px; flex: 1; font-size: 16px; }
.menu-toggle { margin-right: 10px; color: #64748b; padding: 8px; border-radius: 8px; }
.menu-toggle:hover { background-color: #F1F5F9; }

.logout-btn { border-radius: 8px; border: none; background-color: #FEF2F2; color: #EF4444; }
.logout-btn:hover { background-color: #FEE2E2; }

/* 內容區 */
.main-content { 
  background-color: #F4F7FB; 
  padding: 24px; 
  overflow-y: auto; 
  overflow-x: hidden; 
  flex: 1; 
}

/* 過渡動畫 */
.transition-all { transition: width 0.3s, transform 0.3s; }

/* 🚨 手機端專用樣式 */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    top: 0;
    left: 0;
    height: 100vh;
    box-shadow: 4px 0 24px rgba(0,0,0,0.1);
  }
  .sidebar.is-mobile-hidden {
    transform: translateX(-100%);
    width: 240px;
  }
  .sidebar-mask {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(15, 23, 42, 0.4);
    backdrop-filter: blur(4px);
    z-index: 999;
  }
  .main-content {
    padding: 16px;
  }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/App.vue
V: 1794001000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/App.vue === -->

<!-- === FILE START: ./src/config/supabase.js === -->

## 📄 ./src/config/supabase.js

~~~js
import { createClient } from '@supabase/supabase-js'

// 🚀 使用代理路徑，避開電信商封鎖
const supabaseUrl = window.location.origin + '/api/supabase'

// 👇 這是你剛才提供的新 Key
const supabaseKey = 'sb_publishable_n31bORorOl534GTFooKJ4w_mcQQcRxt'

export const supabase = createClient(supabaseUrl, supabaseKey)

/* ═══ EOF ═══
F: AI-WA-FS/src/config/supabase.js
V: 1793806000
W: ai-wa-fs-001
═══ */~~~

<!-- === FILE END: ./src/config/supabase.js === -->

<!-- === FILE START: ./src/main.js === -->

## 📄 ./src/main.js

~~~js
import { createApp } from 'vue'
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
import zhTw from 'element-plus/es/locale/lang/zh-tw'
import App from './App.vue'
import router from './router'
import './style.css'

// 🆕 引入 PWA 註冊函式
import { registerSW } from 'virtual:pwa-register'

const app = createApp(App)

app.use(ElementPlus, { locale: zhTw })
app.use(router)

app.mount('#app')

// 🆕 註冊 Service Worker 並設定自動更新
const updateSW = registerSW({
  onNeedRefresh() {
    if (confirm('發現新版本，是否立即更新？')) {
      updateSW(true)
    }
  },
  onOfflineReady() {
    console.log('✅ App 已可離線使用')
  },
})

/* ═══ EOF ═══
F: AI-WA-FS/src/main.js
V: 1793810900
W: ai-wa-fs-001
═══ */~~~

<!-- === FILE END: ./src/main.js === -->

<!-- === FILE START: ./src/router/index.js === -->

## 📄 ./src/router/index.js

~~~js
import { createRouter, createWebHistory } from 'vue-router'
import { supabase } from '@/config/supabase'

const routes = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/LoginView.vue'),
    meta: { requiresAuth: false }
  },
  {
    path: '/',
    name: 'Dashboard',
    component: () => import('@/views/DashboardView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/cashflow',
    name: 'Cashflow',
    component: () => import('@/views/CashflowView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/member-report',
    name: 'MemberReport',
    component: () => import('@/views/MemberReportView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/settlement',
    name: 'Settlement',
    component: () => import('@/views/SettlementView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/insurance',
    name: 'Insurance',
    component: () => import('@/views/InsuranceView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/fund',
    name: 'Fund',
    component: () => import('@/views/FundView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/annual-report',
    name: 'AnnualReport',
    component: () => import('@/views/AnnualReportView.vue'),
    meta: { requiresAuth: true }
  },
  {
    path: '/settings',
    name: 'Settings',
    component: () => import('@/views/SettingsView.vue'),
    meta: { requiresAuth: true }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

router.beforeEach(async (to, from, next) => {
  // 使用 Supabase Auth 取得 Session
  const { data: { session } } = await supabase.auth.getSession()
  const requiresAuth = to.matched.some(record => record.meta.requiresAuth)
  
  if (requiresAuth && !session) {
    // 需要權限但未登入，跳轉至登入頁
    next('/login')
  } else if (to.path === '/login' && session) {
    // 已登入且嘗試去登入頁，跳轉回首頁
    next('/')
  } else {
    next()
  }
})

export default router

/* ═══ EOF ═══
F: AI-WA-FS/src/router/index.js
V: 1794000000
W: ai-wa-fs-002
═══ */~~~

<!-- === FILE END: ./src/router/index.js === -->

<!-- === FILE START: ./src/style.css === -->

## 📄 ./src/style.css

~~~css
:root {
  /* 覆寫 Element Plus 主色調為 92 專案的靛藍色 */
  --el-color-primary: #6366F1;
  --el-color-primary-light-3: #818CF8;
  --el-color-primary-light-5: #A5B4FC;
  --el-color-primary-light-7: #C7D2FE;
  --el-color-primary-light-8: #E0E7FF;
  --el-color-primary-light-9: #EEF2FF;
  --el-color-primary-dark-2: #4F46E5;

  --bg-color: #F4F7FB;
  --text-main: #1e293b;
  --text-secondary: #64748b;
  
  /* 柔和陰影 */
  --card-shadow: 0 4px 20px -2px rgba(0, 0, 0, 0.05);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: var(--bg-color);
  color: var(--text-main);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* 覆寫卡片樣式：大圓角、無邊框、柔和陰影、懸停上浮 */
.el-card {
  border-radius: 20px !important;
  border: 1px solid rgba(0, 0, 0, 0.03) !important;
  box-shadow: var(--card-shadow) !important;
  background-color: #ffffff;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.el-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08) !important;
}
.el-card__header {
  border-bottom: 1px solid #f1f5f9 !important;
  padding: 18px 24px !important;
}
.el-card__body {
  padding: 24px !important;
}

/* 優化表格樣式 */
.el-table {
  --el-table-border-color: #f1f5f9;
  --el-table-header-bg-color: #F8FAFC;
  border-radius: 12px;
  overflow: hidden;
}
.el-table th.el-table__cell {
  font-weight: 600;
  color: #475569;
  padding: 14px 0;
}
.el-table td.el-table__cell {
  padding: 12px 0;
}

/* 優化對話框與彈窗 */
.el-dialog {
  border-radius: 20px !important;
  overflow: hidden;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25) !important;
}
.el-dialog__header {
  margin-right: 0;
  padding: 20px 24px;
  border-bottom: 1px solid #f1f5f9;
}
.el-dialog__title {
  font-weight: 700 !important;
  color: var(--text-main) !important;
}
.el-dialog__body {
  padding: 24px !important;
}

/* 重寫標籤樣式：無邊框、淡背景 */
.el-tag {
  border: none !important;
  border-radius: 6px !important;
  padding: 0 10px !important;
  font-weight: 500;
  background-color: #F1F5F9;
  color: #475569;
}
.el-tag--primary {
  background-color: var(--el-color-primary-light-9);
  color: var(--el-color-primary);
}
.el-tag--success {
  background-color: #ECFDF5;
  color: #10B981;
}
.el-tag--warning {
  background-color: #FFFBEB;
  color: #F59E0B;
}
.el-tag--danger {
  background-color: #FEF2F2;
  color: #EF4444;
}
.el-tag--info {
  background-color: #F8FAFC;
  color: #64748B;
}

/* 按鈕圓角與過渡 */
.el-button {
  border-radius: 10px !important;
  font-weight: 500;
  transition: all 0.2s ease;
}
.el-button:active {
  transform: scale(0.98);
}

/* 輸入框與下拉選單圓角 */
.el-input__wrapper, .el-select__wrapper, .el-textarea__inner {
  border-radius: 10px !important;
  box-shadow: 0 0 0 1px #E2E8F0 inset !important;
  background-color: #F8FAFC !important;
}
.el-input__wrapper.is-focus, .el-select__wrapper.is-focused {
  box-shadow: 0 0 0 2px var(--el-color-primary-light-7) inset !important;
  background-color: #FFFFFF !important;
}

/* 優化進度條 */
.el-progress-bar__outer {
  background-color: #F1F5F9 !important;
  border-radius: 10px;
}
.el-progress-bar__inner {
  border-radius: 10px;
}

/* 全局滾動條美化 */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-thumb {
  background: #CBD5E1;
  border-radius: 4px;
}
::-webkit-scrollbar-track {
  background: transparent;
}

/* 確保手機端版面不會破版 */
#app {
  width: 100%;
  max-width: 100vw;
  overflow-x: hidden;
}

/* ═══ EOF ═══
F: AI-WA-FS/src/style.css
V: 1793971000
W: ai-wa-fs-002
═══ */~~~

<!-- === FILE END: ./src/style.css === -->

<!-- === FILE START: ./src/views/AnnualReportView.vue === -->

## 📄 ./src/views/AnnualReportView.vue

~~~vue
<template>
  <div class="annual-container">
    <div class="page-header">
      <div class="header-left">
        <h2>年度報表</h2>
        <el-date-picker 
          v-model="selectedYear" 
          type="year" 
          placeholder="選擇年份" 
          value-format="YYYY" 
          @change="fetchData" 
          class="year-picker"
        />
      </div>
      <div class="header-actions">
        <el-radio-group v-model="viewMode" class="view-toggle" @change="fetchData">
          <el-radio-button label="year">全年</el-radio-button>
          <el-radio-button label="month">單月</el-radio-button>
        </el-radio-group>
        <el-select v-if="viewMode === 'month'" v-model="selectedMonth" class="month-picker" @change="fetchData">
          <el-option v-for="m in 12" :key="m" :label="`${m} 月`" :value="String(m).padStart(2, '0')" />
        </el-select>
        <el-button type="success" plain icon="Download" @click="exportExcel" :loading="exporting" :disabled="monthlyData.length === 0">
          匯出明細
        </el-button>
      </div>
    </div>

    <!-- 月度/單月明細表格 -->
    <el-card shadow="never" class="table-card" v-loading="loading">
      <div class="table-wrapper">
        <el-table :data="monthlyData" style="width: 100%; min-width: 600px;" stripe show-summary :summary-method="getSummaries">
          <el-table-column prop="month" label="月份" width="100">
            <template #default="scope">
              <strong>{{ scope.row.month }} 月</strong>
            </template>
          </el-table-column>
          <el-table-column prop="income" label="總收入" align="right">
            <template #default="scope">
              <span class="text-green">HK$ {{ scope.row.income.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="expense" label="一般支出" align="right">
            <template #default="scope">
              <span class="text-red">HK$ {{ scope.row.expense.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="insurance" label="保險供款" align="right">
            <template #default="scope">
              <span class="text-orange">HK$ {{ scope.row.insurance.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="balance" label="當月淨收支" align="right">
            <template #default="scope">
              <span :class="scope.row.balance >= 0 ? 'text-green' : 'text-red'" class="font-bold">
                {{ scope.row.balance >= 0 ? '+' : '' }} HK$ {{ scope.row.balance.toLocaleString() }}
              </span>
            </template>
          </el-table-column>
          <el-table-column prop="actualBalance" label="實際銀行結餘" align="right">
            <template #default="scope">
              <span v-if="scope.row.actualBalance !== null" class="font-bold font-monospace">
                HK$ {{ scope.row.actualBalance.toLocaleString() }}
              </span>
              <span v-else class="text-muted">-</span>
            </template>
          </el-table-column>
        </el-table>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage } from 'element-plus'
import { Download } from '@element-plus/icons-vue'
import ExcelJS from 'exceljs'
import { saveAs } from 'file-saver'

const currentYear = new Date().getFullYear().toString()
const selectedYear = ref(currentYear)
const viewMode = ref('year') // 'year' | 'month'
const selectedMonth = ref(String(new Date().getMonth() + 1).padStart(2, '0'))

const loading = ref(false)
const exporting = ref(false)

const monthlyData = ref([])
const rawIncomes = ref([])
const rawExpenses = ref([])
const rawInsurancePayments = ref([])
const rawBalances = ref([])
const policies = ref([])

// 動態標題：顯示年份或年月
const viewTitle = computed(() => {
  return viewMode.value === 'year' 
    ? `${selectedYear.value} 年` 
    : `${selectedYear.value} 年 ${parseInt(selectedMonth.value)} 月`
})

// 保留這些變數是為了下方表格的「底部總計列」
const totalIncome = computed(() => monthlyData.value.reduce((sum, item) => sum + item.income, 0))
const totalExpense = computed(() => monthlyData.value.reduce((sum, item) => sum + item.expense, 0))
const totalInsurance = computed(() => monthlyData.value.reduce((sum, item) => sum + item.insurance, 0))
const netBalance = computed(() => totalIncome.value - totalExpense.value - totalInsurance.value)

const fetchData = async () => {
  loading.value = true
  
  try {
    const prefix = viewMode.value === 'year' 
      ? `${selectedYear.value}-%` 
      : `${selectedYear.value}-${selectedMonth.value}%`

    const [incRes, expRes, insRes, polRes, balRes] = await Promise.all([
      supabase.from('incomes').select('*').like('year_month', prefix),
      supabase.from('expenses').select('*').like('year_month', prefix).eq('status', '已處理'),
      supabase.from('insurance_payments').select('*').like('year_month', prefix).eq('status', '已轉'),
      supabase.from('insurance_policies').select('*'),
      supabase.from('monthly_balances').select('*').like('year_month', prefix)
    ])

    if (incRes.error) throw incRes.error
    if (expRes.error) throw expRes.error
    if (insRes.error) throw insRes.error

    rawIncomes.value = incRes.data || []
    rawExpenses.value = expRes.data || []
    rawInsurancePayments.value = insRes.data || []
    policies.value = polRes.data || []
    rawBalances.value = balRes.data || []

    const policyMap = {}
    policies.value.forEach(p => { policyMap[p.id] = Number(p.monthly_average) })

    let tempData = []
    if (viewMode.value === 'year') {
      tempData = Array.from({ length: 12 }, (_, i) => ({
        month: i + 1, income: 0, expense: 0, insurance: 0, balance: 0, actualBalance: null
      }))
    } else {
      const m = parseInt(selectedMonth.value)
      tempData = [{ month: m, income: 0, expense: 0, insurance: 0, balance: 0, actualBalance: null }]
    }

    const getMonthIndex = (ym) => {
      const m = parseInt(ym.split('-')[1])
      return viewMode.value === 'year' ? m - 1 : 0
    }

    rawIncomes.value.forEach(item => {
      const idx = getMonthIndex(item.year_month)
      if (tempData[idx]) tempData[idx].income += Number(item.amount)
    })

    rawExpenses.value.forEach(item => {
      const idx = getMonthIndex(item.year_month)
      if (tempData[idx]) tempData[idx].expense += Number(item.amount)
    })

    rawInsurancePayments.value.forEach(item => {
      const idx = getMonthIndex(item.year_month)
      const amount = policyMap[item.policy_id] || 0
      if (tempData[idx]) tempData[idx].insurance += amount
    })

    rawBalances.value.forEach(item => {
      const idx = getMonthIndex(item.year_month)
      if (tempData[idx]) tempData[idx].actualBalance = Number(item.actual_balance)
    })

    tempData.forEach(item => {
      item.balance = item.income - item.expense - item.insurance
    })

    monthlyData.value = tempData

  } catch (error) {
    ElMessage.error('載入報表失敗：' + error.message)
  } finally {
    loading.value = false
  }
}

const getSummaries = (param) => {
  const { columns } = param
  const sums = []
  columns.forEach((column, index) => {
    if (index === 0) {
      sums[index] = viewTitle.value + '總計'
      return
    }
    if (column.property === 'income') sums[index] = `HK$ ${totalIncome.value.toLocaleString()}`
    else if (column.property === 'expense') sums[index] = `HK$ ${totalExpense.value.toLocaleString()}`
    else if (column.property === 'insurance') sums[index] = `HK$ ${totalInsurance.value.toLocaleString()}`
    else if (column.property === 'balance') sums[index] = `HK$ ${netBalance.value.toLocaleString()}`
    else sums[index] = ''
  })
  return sums
}

// 重寫 Excel 匯出：13 個分頁，且拆分收入/支出小計
const exportExcel = async () => {
  if (monthlyData.value.length === 0) return ElMessage.warning('無資料可匯出')
  exporting.value = true

  try {
    const workbook = new ExcelJS.Workbook()
    const policyMap = {}
    policies.value.forEach(p => { policyMap[p.id] = p })

    // 收集所有明細資料，並補齊標準欄位
    const allItems = []

    rawIncomes.value.forEach(i => {
      allItems.push({
        year_month: i.year_month,
        type: '收入',
        payer: i.member_name || '未指定',
        name: i.name,
        category: '收入',
        amount: Number(i.amount),
        status: '已入帳'
      })
    })

    rawExpenses.value.forEach(e => {
      allItems.push({
        year_month: e.year_month,
        type: '支出',
        payer: e.payer_name || '未指定',
        name: e.name,
        category: e.category_name || '未分類',
        amount: Number(e.amount),
        status: e.status
      })
    })

    rawInsurancePayments.value.forEach(ip => {
      const p = policyMap[ip.policy_id]
      if (p) {
        allItems.push({
          year_month: ip.year_month,
          type: '保險',
          payer: p.holder_name || '家庭共用',
          name: `保險供款：${p.name}`,
          category: '保險',
          amount: Number(p.monthly_average),
          status: '已轉'
        })
      }
    })

    // 輔助函式：生成單一工作表
    const buildWorksheet = (ws, items, title) => {
      ws.columns = [
        { header: '月份', key: 'year_month', width: 12 },
        { header: '類型', key: 'type', width: 10 },
        { header: '對象', key: 'payer', width: 15 },
        { header: '項目名稱', key: 'name', width: 30 },
        { header: '類別', key: 'category', width: 15 },
        { header: '金額', key: 'amount', width: 15, style: { numFmt: '#,##0.00' } },
        { header: '狀態', key: 'status', width: 12 }
      ]

      const headerRow = ws.getRow(1)
      headerRow.font = { bold: true }
      headerRow.alignment = { vertical: 'middle', horizontal: 'center' }
      headerRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFE0E0E0' } }

      if (items.length === 0) {
        ws.addRow({ year_month: '本月無收支紀錄', type: '', payer: '', name: '', category: '', amount: '', status: '' })
        ws.mergeCells('A2:G2')
        ws.getCell('A2').alignment = { horizontal: 'center', vertical: 'middle' }
        ws.getCell('A2').font = { color: { argb: 'FF999999' }, italic: true }
        return
      }

      const grouped = {}
      items.forEach(item => {
        if (!grouped[item.payer]) grouped[item.payer] = []
        grouped[item.payer].push(item)
      })

      let currentRow = 2
      let grandIncome = 0
      let grandExpense = 0

      for (const [payer, groupItems] of Object.entries(grouped)) {
        let subtotalIncome = 0
        let subtotalExpense = 0

        groupItems.forEach(item => {
          const row = ws.addRow(item)
          row.getCell('amount').alignment = { horizontal: 'right' }
          
          if (item.type === '收入') {
            subtotalIncome += item.amount
          } else {
            subtotalExpense += item.amount
          }
          currentRow++
        })

        grandIncome += subtotalIncome
        grandExpense += subtotalExpense

        // 🆕 寫入「收入小計」
        if (subtotalIncome > 0) {
          const incSubtotalRow = ws.addRow({
            year_month: '', type: '', payer: '', name: `${payer} 收入小計`, category: '', amount: subtotalIncome, status: ''
          })
          ws.mergeCells(`A${currentRow}:D${currentRow}`)
          incSubtotalRow.getCell(4).alignment = { horizontal: 'right' }
          incSubtotalRow.getCell(6).alignment = { horizontal: 'right' }
          incSubtotalRow.font = { bold: true, color: { argb: 'FF10B981' } } // 綠色
          incSubtotalRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFECFDF5' } }
          currentRow++
        }

        // 🆕 寫入「支出小計」
        if (subtotalExpense > 0) {
          const expSubtotalRow = ws.addRow({
            year_month: '', type: '', payer: '', name: `${payer} 支出小計`, category: '', amount: subtotalExpense, status: ''
          })
          ws.mergeCells(`A${currentRow}:D${currentRow}`)
          expSubtotalRow.getCell(4).alignment = { horizontal: 'right' }
          expSubtotalRow.getCell(6).alignment = { horizontal: 'right' }
          expSubtotalRow.font = { bold: true, color: { argb: 'FFEF4444' } } // 紅色
          expSubtotalRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFFEF2F2' } }
          currentRow++
        }
      }

      // 🆕 寫入全局總計
      const totalIncomeRow = ws.addRow({
        year_month: '', type: '', payer: '', name: `${title}總收入`, category: '', amount: grandIncome, status: ''
      })
      ws.mergeCells(`A${currentRow}:D${currentRow}`)
      totalIncomeRow.getCell(4).alignment = { horizontal: 'right' }
      totalIncomeRow.getCell(6).alignment = { horizontal: 'right' }
      totalIncomeRow.font = { bold: true, color: { argb: 'FF10B981' } }
      totalIncomeRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFD1FAE5' } }
      currentRow++

      const totalExpenseRow = ws.addRow({
        year_month: '', type: '', payer: '', name: `${title}總支出`, category: '', amount: grandExpense, status: ''
      })
      ws.mergeCells(`A${currentRow}:D${currentRow}`)
      totalExpenseRow.getCell(4).alignment = { horizontal: 'right' }
      totalExpenseRow.getCell(6).alignment = { horizontal: 'right' }
      totalExpenseRow.font = { bold: true, color: { argb: 'FFEF4444' } }
      totalExpenseRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFFEE2E2' } }
      currentRow++

      const netRow = ws.addRow({
        year_month: '', type: '', payer: '', name: `${title}淨收支`, category: '', amount: grandIncome - grandExpense, status: ''
      })
      ws.mergeCells(`A${currentRow}:D${currentRow}`)
      netRow.getCell(4).alignment = { horizontal: 'right' }
      netRow.getCell(6).alignment = { horizontal: 'right' }
      netRow.font = { bold: true, color: { argb: 'FF6366F1' } }
      netRow.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFEEF2FF' } }

      ws.eachRow((row) => {
        row.eachCell((cell) => {
          cell.border = { top: { style: 'thin', color: { argb: 'FFDDDDDD' } }, left: { style: 'thin', color: { argb: 'FFDDDDDD' } }, bottom: { style: 'thin', color: { argb: 'FFDDDDDD' } }, right: { style: 'thin', color: { argb: 'FFDDDDDD' } } }
        })
      })
    }

    // 1. 生成「整年」分頁
    const wsYear = workbook.addWorksheet('整年')
    buildWorksheet(wsYear, allItems, '整年')

    // 2. 生成「1月」到「12月」分頁
    for (let m = 1; m <= 12; m++) {
      const monthStr = String(m).padStart(2, '0')
      const targetYM = `${selectedYear.value}-${monthStr}`
      const monthItems = allItems.filter(item => item.year_month === targetYM)
      
      const wsMonth = workbook.addWorksheet(`${m}月`)
      buildWorksheet(wsMonth, monthItems, `${m}月`)
    }

    // 導出檔案
    const buffer = await workbook.xlsx.writeBuffer()
    const blob = new Blob([buffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' })
    saveAs(blob, `收支明細_${selectedYear.value}.xlsx`)

    ElMessage.success('✅ 報表匯出成功（包含整年與 12 個月分頁）')
  } catch (err) {
    console.error(err)
    ElMessage.error('匯出失敗：' + err.message)
  } finally {
    exporting.value = false
  }
}

onMounted(() => fetchData())
</script>

<style scoped>
.annual-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; flex-wrap: wrap; gap: 12px; }
.header-left { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.header-left h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }
.year-picker { width: 120px; }
.header-actions { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; }
.month-picker { width: 100px; }

.table-card { border-radius: 20px; border: none; overflow: hidden; }
.table-wrapper { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; }
:deep(.el-table__footer-wrapper tbody td) {
  font-weight: bold;
  background-color: #F8FAFC;
  color: #1e293b;
}

.text-green { color: #10b981; }
.text-red { color: #ef4444; }
.text-orange { color: #f59e0b; }
.text-muted { color: #94a3b8; }
.font-bold { font-weight: 700; }
.font-monospace { font-family: monospace; font-size: 14px; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: flex-start; }
  .header-actions { width: 100%; justify-content: space-between; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/AnnualReportView.vue
V: 1794006000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/AnnualReportView.vue === -->

<!-- === FILE START: ./src/views/CashflowView.vue === -->

## 📄 ./src/views/CashflowView.vue

~~~vue
<template>
  <div class="cashflow-container">
    <div class="page-header">
      <div class="header-left">
        <h2>月度總覽</h2>
        <el-date-picker 
          v-model="selectedMonth" 
          type="month" 
          placeholder="選擇月份" 
          value-format="YYYY-MM" 
          @change="fetchData" 
          class="month-picker"
        />
      </div>
    </div>

    <div v-loading="loading" class="dashboard-grid">
      <!-- 1. 本月總收入 -->
      <el-card shadow="never" class="stat-card income-card">
        <div class="stat-icon"><el-icon><TrendCharts /></el-icon></div>
        <div class="stat-info">
          <div class="stat-label">{{ currentMonthLabel }}總收入</div>
          <div class="stat-value text-green">HK$ {{ totalIncome.toLocaleString() }}</div>
        </div>
      </el-card>

      <!-- 2. 普通支出 (可點擊) -->
      <el-card shadow="never" class="stat-card expense-card clickable" @click="openCategoryDialog">
        <div class="stat-icon"><el-icon><Bottom /></el-icon></div>
        <div class="stat-info">
          <div class="stat-label">{{ currentMonthLabel }}普通支出 <span class="click-hint">(點擊看分類)</span></div>
          <div class="stat-value text-red">HK$ {{ processedExpense.toLocaleString() }}</div>
          <div class="stat-sub">
            待處理：<span class="text-orange">HK$ {{ pendingExpense.toLocaleString() }}</span>
          </div>
        </div>
      </el-card>

      <!-- 3. 保險支出 -->
      <el-card shadow="never" class="stat-card insurance-card">
        <div class="stat-icon"><el-icon><Umbrella /></el-icon></div>
        <div class="stat-info">
          <div class="stat-label">{{ currentMonthLabel }}保險供款</div>
          <div class="stat-value text-orange">HK$ {{ processedInsurance.toLocaleString() }}</div>
          <div class="stat-sub">
            待轉帳：<span class="text-muted">HK$ {{ pendingInsurance.toLocaleString() }}</span>
          </div>
        </div>
      </el-card>

      <!-- 4. 本月實際總支出 -->
      <el-card shadow="never" class="stat-card total-card">
        <div class="stat-icon"><el-icon><Wallet /></el-icon></div>
        <div class="stat-info">
          <div class="stat-label">{{ currentMonthLabel }}實際總支出</div>
          <div class="stat-value text-primary">HK$ {{ totalProcessed.toLocaleString() }}</div>
          <div class="stat-sub">
            (普通支出 + 保險供款)
          </div>
        </div>
      </el-card>
    </div>

    <!-- 支出分類明細彈窗 -->
    <el-dialog 
      v-model="categoryDialogVisible" 
      :title="`${currentMonthLabel} 支出分類明細`" 
      width="90%" 
      max-width="600px"
    >
      <div v-if="categoryStats.length === 0" class="empty-dialog">
        <el-empty description="該月份沒有支出紀錄" :image-size="60" />
      </div>
      <div v-else class="table-wrapper">
        <el-table :data="categoryStats" style="width: 100%; min-width: 500px;" stripe size="small">
          <el-table-column prop="category" label="支出分類" min-width="150" />
          <el-table-column prop="processed" label="已處理" align="right">
            <template #default="scope">
              <span class="text-red font-bold">HK$ {{ scope.row.processed.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="pending" label="未處理" align="right">
            <template #default="scope">
              <span class="text-orange">HK$ {{ scope.row.pending.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="total" label="該分類總計" align="right">
            <template #default="scope">
              <span class="font-bold">HK$ {{ scope.row.total.toLocaleString() }}</span>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <template #footer>
        <el-button type="primary" @click="categoryDialogVisible = false">關閉</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage } from 'element-plus'
import { TrendCharts, Bottom, Wallet, Umbrella } from '@element-plus/icons-vue'

const loading = ref(false)
const selectedMonth = ref(new Date().toISOString().slice(0, 7))

// 動態月份標籤
const currentMonthLabel = computed(() => {
  if (!selectedMonth.value) return ''
  const [year, month] = selectedMonth.value.split('-')
  return `${year} 年 ${parseInt(month)} 月`
})

// 數據狀態
const totalIncome = ref(0)
const processedExpense = ref(0)
const pendingExpense = ref(0)
const processedInsurance = ref(0)
const pendingInsurance = ref(0)

// 原始資料 (用於分類統計)
const rawExpenses = ref([])

// 彈窗狀態
const categoryDialogVisible = ref(false)

// 計算實際總支出 (已處理 + 已轉)
const totalProcessed = computed(() => processedExpense.value + processedInsurance.value)

// 分類統計
const categoryStats = computed(() => {
  const grouped = {}
  rawExpenses.value.forEach(exp => {
    const cat = exp.category_name || '未分類'
    if (!grouped[cat]) {
      grouped[cat] = { category: cat, processed: 0, pending: 0, total: 0 }
    }
    const amount = Number(exp.amount)
    if (exp.status === '已處理') {
      grouped[cat].processed += amount
    } else {
      grouped[cat].pending += amount
    }
    grouped[cat].total += amount
  })
  
  // 轉為陣列並按總金額大到小排序
  return Object.values(grouped).sort((a, b) => b.total - a.total)
})

const openCategoryDialog = () => {
  categoryDialogVisible.value = true
}

const fetchData = async () => {
  if (!selectedMonth.value) return
  loading.value = true

  try {
    const [incRes, expRes, insPayRes, polRes] = await Promise.all([
      supabase.from('incomes').select('amount').eq('year_month', selectedMonth.value),
      supabase.from('expenses').select('amount, status, category_name').eq('year_month', selectedMonth.value),
      supabase.from('insurance_payments').select('policy_id, status').eq('year_month', selectedMonth.value),
      supabase.from('insurance_policies').select('id, monthly_average')
    ])

    if (incRes.error) throw incRes.error
    if (expRes.error) throw expRes.error
    if (insPayRes.error) throw insPayRes.error
    if (polRes.error) throw polRes.error

    // 1. 計算收入
    totalIncome.value = (incRes.data || []).reduce((sum, item) => sum + Number(item.amount), 0)

    // 2. 計算普通支出
    processedExpense.value = 0
    pendingExpense.value = 0
    rawExpenses.value = expRes.data || []
    
    rawExpenses.value.forEach(item => {
      const amount = Number(item.amount)
      if (item.status === '已處理') {
        processedExpense.value += amount
      } else {
        pendingExpense.value += amount
      }
    })

    // 3. 計算保險支出
    const policyMap = {}
    if (polRes.data) {
      polRes.data.forEach(p => { policyMap[p.id] = Number(p.monthly_average) })
    }

    processedInsurance.value = 0
    pendingInsurance.value = 0
    if (insPayRes.data) {
      insPayRes.data.forEach(item => {
        const amount = policyMap[item.policy_id] || 0
        if (item.status === '已轉') {
          processedInsurance.value += amount
        } else {
          pendingInsurance.value += amount
        }
      })
    }

  } catch (error) {
    console.error(error)
    ElMessage.error('載入月度總覽失敗')
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<style scoped>
.cashflow-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.header-left { display: flex; align-items: center; flex-wrap: wrap; gap: 16px; }
.header-left h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }
.month-picker { width: 140px; }

/* 網格佈局 */
.dashboard-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}
@media (min-width: 768px) { .dashboard-grid { grid-template-columns: 1fr 1fr; } }
@media (min-width: 1024px) { .dashboard-grid { grid-template-columns: 1fr 1fr 1fr 1fr; } }

/* 統計卡片 */
.stat-card { 
  border-radius: 20px; 
  border: none; 
  background: #ffffff; 
  height: 100%;
  box-shadow: 0 4px 20px -2px rgba(0,0,0,0.05);
  transition: transform 0.2s, box-shadow 0.2s;
}
.stat-card.clickable {
  cursor: pointer;
}
.stat-card.clickable:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px -5px rgba(0,0,0,0.08) !important;
}
.stat-card :deep(.el-card__body) {
  display: flex;
  align-items: flex-start;
  padding: 24px;
  height: 100%;
}
.stat-icon { 
  width: 48px; height: 48px; 
  border-radius: 14px; 
  display: flex; justify-content: center; align-items: center; 
  font-size: 24px; margin-right: 16px; 
  flex-shrink: 0; 
}

/* 各卡片專屬樣式 */
.income-card .stat-icon { background: #ecfdf5; color: #10b981; }
.expense-card .stat-icon { background: #fef2f2; color: #ef4444; }
.insurance-card .stat-icon { background: #fffbeb; color: #f59e0b; }
.total-card .stat-icon { background: #EEF2FF; color: #6366F1; }

.stat-info { display: flex; flex-direction: column; width: 100%; }
.stat-label { font-size: 14px; color: #64748b; margin-bottom: 8px; font-weight: 500; }
.click-hint { font-size: 12px; color: #94a3b8; }
.stat-value { font-size: 24px; font-weight: 700; font-family: monospace; line-height: 1.2; margin-bottom: 8px; }
.stat-sub { font-size: 13px; color: #94a3b8; margin-top: auto; }

.text-green { color: #10b981; }
.text-red { color: #ef4444; }
.text-orange { color: #f59e0b; }
.text-primary { color: #6366F1; }
.text-muted { color: #94a3b8; }
.font-bold { font-weight: 700; }

/* 彈窗與表格 */
.table-wrapper { width: 100%; overflow-x: auto; }
.empty-dialog { padding: 20px 0; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: flex-start; gap: 12px; }
  .header-left { width: 100%; justify-content: space-between; }
  .stat-value { font-size: 22px; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/CashflowView.vue
V: 1794009000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/CashflowView.vue === -->

<!-- === FILE START: ./src/views/DashboardView.vue === -->

## 📄 ./src/views/DashboardView.vue

~~~vue
<template>
  <div class="dashboard-container" v-loading="loading">
    <div class="page-header">
      <h2>年度總覽</h2>
      <el-button type="primary" icon="DataLine" class="report-btn" @click="$router.push('/annual-report')">
        查看年度報表
      </el-button>
    </div>

    <!-- 家庭總餘額大卡 -->
    <el-row class="mb-20">
      <el-col :span="24">
        <el-card shadow="never" class="total-balance-card">
          <div class="card-icon">
            <el-icon><Money /></el-icon>
          </div>
          <div class="card-content">
            <div class="asset-header">
              <div class="asset-label">家庭總餘額</div>
            </div>
            <div class="asset-value" :class="totalBalance < 0 ? 'text-red' : ''">
              HK$ {{ totalBalance.toLocaleString() }}
            </div>
            <div class="asset-sub" v-if="latestBalanceRecord">
              <el-tag size="small" type="success" effect="dark" class="mr-2">基準：{{ latestBalanceRecord.year_month }} 月初</el-tag>
              {{ latestBalanceRecord.year_month }} 基準餘額 + 後續收支推算
            </div>
            <div class="asset-sub text-orange" v-else>
              ⚠️ 尚未設定對帳基準。請至「待辦與紀錄中心」輸入月初實際結餘。
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 年度統計卡片 -->
    <el-row :gutter="20" class="mb-20">
      <el-col :xs="24" :sm="8" class="mb-mobile">
        <el-card shadow="never" class="stat-card income-card">
          <div class="stat-icon"><el-icon><TrendCharts /></el-icon></div>
          <div class="stat-info">
            <div class="stat-label">{{ currentYear }} 家庭總收入</div>
            <div class="stat-value text-green">HK$ {{ currentYearIncome.toLocaleString() }}</div>
            <div class="stat-sub">家用轉入 + 額外收入</div>
          </div>
        </el-card>
      </el-col>
      
      <!-- 🆕 年度總支出 (可點擊) -->
      <el-col :xs="24" :sm="8" class="mb-mobile">
        <el-card shadow="never" class="stat-card expense-card clickable" @click="openYearlyExpenseDialog">
          <div class="stat-icon"><el-icon><Bottom /></el-icon></div>
          <div class="stat-info">
            <div class="stat-label">{{ currentYear }} 年度總支出 <span class="click-hint">(點擊看分類)</span></div>
            <div class="stat-value text-red">HK$ {{ currentYearExpense.toLocaleString() }}</div>
            <div class="stat-sub">{{ activeMonthsCount }} 個月有紀錄</div>
          </div>
        </el-card>
      </el-col>

      <el-col :xs="24" :sm="8">
        <el-card shadow="never" class="stat-card balance-card">
          <div class="stat-icon"><el-icon><Wallet /></el-icon></div>
          <div class="stat-info">
            <div class="stat-label">{{ currentYear }} 年度淨餘額</div>
            <div class="stat-value" :class="currentYearNet >= 0 ? 'text-green' : 'text-red'">
              {{ currentYearNet >= 0 ? '+' : '' }} HK$ {{ currentYearNet.toLocaleString() }}
            </div>
            <div class="stat-sub">收支平衡</div>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 年度總覽表格 -->
    <h3 class="section-title">年度總覽（前後 2 年）</h3>
    <el-card shadow="never" class="table-card">
      <div class="table-toolbar">
        <span class="total-count">共 {{ annualData.length }} 筆</span>
      </div>
      <div class="table-wrapper">
        <el-table :data="annualData" style="width: 100%; min-width: 500px;" stripe default-expand-all>
          <el-table-column prop="year" label="年度" width="140" sortable>
            <template #default="scope">
              <span class="font-bold text-slate-700">{{ scope.row.year }} 年</span>
              <el-tag v-if="scope.row.year === currentYear" size="small" type="primary" class="ml-2" effect="light">今年</el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="income" label="家庭收入" align="right" sortable>
            <template #default="scope">
              <span class="text-green font-bold">HK$ {{ scope.row.income.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="expense" label="總支出" align="right" sortable>
            <template #default="scope">
              <span class="text-red font-bold">HK$ {{ scope.row.expense.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="net" label="淨餘額" align="right" sortable>
            <template #default="scope">
              <span :class="scope.row.net >= 0 ? 'text-green' : 'text-red'" class="font-bold">
                {{ scope.row.net >= 0 ? '+' : '' }} HK$ {{ scope.row.net.toLocaleString() }}
              </span>
            </template>
          </el-table-column>
        </el-table>
      </div>
    </el-card>

    <!-- 🆕 年度支出分類明細彈窗 -->
    <el-dialog 
      v-model="categoryDialogVisible" 
      :title="`${currentYear} 年 支出分類明細`" 
      width="90%" 
      max-width="600px"
    >
      <div v-if="categoryStats.length === 0" class="empty-dialog">
        <el-empty description="本年度沒有支出紀錄" :image-size="60" />
      </div>
      <div v-else class="table-wrapper">
        <el-table :data="categoryStats" style="width: 100%; min-width: 500px;" stripe size="small">
          <el-table-column prop="category" label="支出分類" min-width="150" />
          <el-table-column prop="processed" label="已處理" align="right">
            <template #default="scope">
              <span class="text-red font-bold">HK$ {{ scope.row.processed.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="pending" label="未處理" align="right">
            <template #default="scope">
              <span class="text-orange">HK$ {{ scope.row.pending.toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column prop="total" label="該分類總計" align="right">
            <template #default="scope">
              <span class="font-bold">HK$ {{ scope.row.total.toLocaleString() }}</span>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <template #footer>
        <el-button type="primary" @click="categoryDialogVisible = false">關閉</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage } from 'element-plus'
import { TrendCharts, Bottom, Wallet, DataLine, Money } from '@element-plus/icons-vue'

const loading = ref(false)

// 狀態
const latestBalanceRecord = ref(null)
const allTimeIncome = ref(0)
const allTimeExpense = ref(0)
const annualData = ref([])
const activeMonthsCount = ref(0)

// 🆕 用於分類統計的原始資料 (只存當前年度的所有支出)
const rawExpenses = ref([])
const categoryDialogVisible = ref(false)

const currentYear = new Date().getFullYear()

// 家庭總餘額推算
const totalBalance = computed(() => {
  if (latestBalanceRecord.value) {
    const baseAmount = Number(latestBalanceRecord.value.actual_balance)
    return baseAmount + allTimeIncome.value - allTimeExpense.value
  } else {
    return allTimeIncome.value - allTimeExpense.value
  }
})

// 取得當前年度資料
const currentYearData = computed(() => {
  return annualData.value.find(d => d.year === currentYear) || { income: 0, expense: 0, net: 0 }
})

const currentYearIncome = computed(() => currentYearData.value.income)
const currentYearExpense = computed(() => currentYearData.value.expense)
const currentYearNet = computed(() => currentYearData.value.net)

// 🆕 分類統計 (計算已處理、未處理與總計)
const categoryStats = computed(() => {
  const grouped = {}
  rawExpenses.value.forEach(exp => {
    const cat = exp.category_name || '未分類'
    if (!grouped[cat]) {
      grouped[cat] = { category: cat, processed: 0, pending: 0, total: 0 }
    }
    const amount = Number(exp.amount)
    if (exp.status === '已處理') {
      grouped[cat].processed += amount
    } else {
      grouped[cat].pending += amount
    }
    grouped[cat].total += amount
  })
  
  // 轉為陣列並按總金額大到小排序
  return Object.values(grouped).sort((a, b) => b.total - a.total)
})

const openYearlyExpenseDialog = () => {
  categoryDialogVisible.value = true
}

const fetchDashboardData = async () => {
  loading.value = true
  
  try {
    const familyId = '00000000-0000-0000-0000-000000000001'

    // 1. 抓取最新一筆對帳紀錄
    const { data: balData } = await supabase
      .from('monthly_balances')
      .select('year_month, actual_balance')
      .eq('family_id', familyId)
      .order('year_month', { ascending: false })
      .limit(1)
      .maybeSingle()
    
    latestBalanceRecord.value = balData
    const baseYM = balData ? balData.year_month : '0000-00'

    // 2. 抓取所有收支紀錄
    // 為了分類統計，這裡抓取「全部」的支出，不再只限已處理
    const [incRes, expRes, insRes, polRes] = await Promise.all([
      supabase.from('incomes').select('year_month, amount'),
      supabase.from('expenses').select('year_month, amount, status, category_name'),
      supabase.from('insurance_payments').select('year_month, policy_id').eq('status', '已轉'),
      supabase.from('insurance_policies').select('id, monthly_average')
    ])

    if (incRes.error) throw incRes.error
    if (expRes.error) throw expRes.error

    const policyMap = {}
    if (polRes.data) {
      polRes.data.forEach(p => { policyMap[p.id] = Number(p.monthly_average) })
    }

    // 初始化前後 2 年的資料結構
    const tempYears = {}
    for (let i = -2; i <= 2; i++) {
      const y = currentYear + i
      tempYears[y] = { year: y, income: 0, expense: 0, net: 0 }
    }

    // 重設「基準點之後」的收支累計與當前年度支出
    allTimeIncome.value = 0
    allTimeExpense.value = 0
    rawExpenses.value = []

    // 3. 計算收入
    if (incRes.data) {
      incRes.data.forEach(item => {
        if (!item.year_month) return
        const amount = Number(item.amount)
        
        if (item.year_month >= baseYM) {
          allTimeIncome.value += amount
        }
        
        const y = parseInt(item.year_month.split('-')[0])
        if (tempYears[y]) {
          tempYears[y].income += amount
        }
      })
    }

    // 4. 計算一般支出
    const monthsWithData = new Set()
    if (expRes.data) {
      expRes.data.forEach(item => {
        if (!item.year_month) return
        const amount = Number(item.amount)
        const y = parseInt(item.year_month.split('-')[0])

        // 收集當前年度的所有支出，用於彈窗分類統計
        if (y === currentYear) {
          rawExpenses.value.push(item)
        }

        // 年度總支出與餘額推算，只算已處理
        if (item.status === '已處理') {
          if (item.year_month >= baseYM) {
            allTimeExpense.value += amount
          }
          
          if (tempYears[y]) {
            tempYears[y].expense += amount
            if (y === currentYear) monthsWithData.add(item.year_month)
          }
        }
      })
    }

    // 5. 計算保險支出 (已轉)
    if (insRes.data) {
      insRes.data.forEach(item => {
        if (!item.year_month) return
        const amount = policyMap[item.policy_id] || 0
        
        if (item.year_month >= baseYM) {
          allTimeExpense.value += amount
        }
        
        const y = parseInt(item.year_month.split('-')[0])
        if (tempYears[y]) {
          tempYears[y].expense += amount
          if (y === currentYear) monthsWithData.add(item.year_month)
        }
      })
    }

    // 6. 計算年度淨額並轉為陣列
    const resultArray = []
    for (let i = -2; i <= 2; i++) {
      const y = currentYear + i
      tempYears[y].net = tempYears[y].income - tempYears[y].expense
      resultArray.push(tempYears[y])
    }

    activeMonthsCount.value = monthsWithData.size
    annualData.value = resultArray

  } catch (error) {
    console.error(error)
    ElMessage.error('載入總覽資料失敗')
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchDashboardData()
})
</script>

<style scoped>
.dashboard-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }
.report-btn { border-radius: 10px; }

.mb-20 { margin-bottom: 24px; }
.mb-mobile { margin-bottom: 16px; }

/* 總餘額大卡 */
.total-balance-card {
  border-radius: 20px;
  border: none;
  background: linear-gradient(135deg, #1e293b 0%, #334155 100%);
  color: white;
}
.total-balance-card :deep(.el-card__body) {
  display: flex;
  align-items: flex-start;
  padding: 30px;
}
.card-icon {
  width: 64px; height: 64px;
  border-radius: 16px;
  background: rgba(255,255,255,0.1);
  display: flex; justify-content: center; align-items: center;
  font-size: 32px; margin-right: 24px;
  color: #38bdf8; flex-shrink: 0;
}
.card-content { flex: 1; }
.asset-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
.asset-label { font-size: 15px; color: #94a3b8; }
.asset-value { font-size: 36px; font-weight: bold; font-family: monospace; margin-bottom: 6px; }
.asset-value.text-red { color: #f87171; }
.asset-sub { font-size: 13px; color: #64748b; display: flex; align-items: center; flex-wrap: wrap; gap: 8px; }
.asset-sub.text-orange { color: #fb923c; }

/* 統計卡片 */
.stat-card { border-radius: 20px; border: none; position: relative; overflow: hidden; height: 100%; box-shadow: 0 4px 20px -2px rgba(0,0,0,0.05); transition: transform 0.2s, box-shadow 0.2s; }
.stat-card.clickable { cursor: pointer; }
.stat-card.clickable:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px -5px rgba(0,0,0,0.08) !important;
}
.stat-card :deep(.el-card__body) { display: flex; align-items: center; padding: 24px; height: 100%; }
.stat-icon { width: 56px; height: 56px; border-radius: 16px; display: flex; justify-content: center; align-items: center; font-size: 28px; margin-right: 20px; flex-shrink: 0; }
.stat-info { display: flex; flex-direction: column; }
.stat-label { font-size: 14px; color: #64748b; margin-bottom: 6px; }
.click-hint { font-size: 12px; color: #94a3b8; }
.stat-value { font-size: 24px; font-weight: bold; white-space: nowrap; margin-bottom: 6px; }
.stat-sub { font-size: 12px; color: #94a3b8; }

.income-card .stat-icon { background: #ecfdf5; color: #10b981; }
.expense-card .stat-icon { background: #fef2f2; color: #ef4444; }
.balance-card .stat-icon { background: #EEF2FF; color: #6366F1; }

.text-green { color: #10b981; }
.text-red { color: #ef4444; }
.text-orange { color: #f59e0b; }
.text-slate-700 { color: #334155; }
.font-bold { font-weight: 600; }

/* 年度表格 */
.section-title { margin: 0 0 16px 0; color: #1e293b; font-size: 18px; font-weight: 700; }
.table-card { border-radius: 20px; border: none; overflow: hidden; }
.table-toolbar { display: flex; justify-content: space-between; align-items: center; padding: 16px 24px; background: #F8FAFC; border-bottom: 1px solid #e2e8f0; }
.total-count { font-size: 14px; color: #64748b; }
.table-wrapper { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; }

.empty-dialog { padding: 20px 0; }

.ml-2 { margin-left: 8px; }
.mr-2 { margin-right: 8px; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: flex-start; gap: 12px; }
  .report-btn { width: 100%; }
  .asset-value { font-size: 28px; }
  .stat-value { font-size: 20px; }
  .stat-icon { width: 48px; height: 48px; font-size: 24px; margin-right: 16px; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/DashboardView.vue
V: 1794010000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/DashboardView.vue === -->

<!-- === FILE START: ./src/views/FundView.vue === -->

## 📄 ./src/views/FundView.vue

~~~vue
<template>
  <div class="fund-container">
    <div class="page-header">
      <h2>基金投資表</h2>
      <div class="header-actions">
        <el-button @click="openFundDialog()">+ 新增基金</el-button>
        <el-button type="primary" @click="openSnapshotDialog()">+ 輸入快照</el-button>
      </div>
    </div>

    <!-- 總計卡片 -->
    <el-row :gutter="20" class="mb-20">
      <el-col :xs="12" :sm="8">
        <el-card shadow="never" class="stat-card">
          <div class="stat-label">總投入成本</div>
          <div class="stat-value">HK$ {{ totalCost.toLocaleString() }}</div>
        </el-card>
      </el-col>
      <el-col :xs="12" :sm="8">
        <el-card shadow="never" class="stat-card">
          <div class="stat-label">當前總現值</div>
          <div class="stat-value text-blue">HK$ {{ totalValue.toLocaleString() }}</div>
        </el-card>
      </el-col>
      <el-col :xs="24" :sm="8">
        <el-card shadow="never" class="stat-card">
          <div class="stat-label">總帳面盈虧</div>
          <div class="stat-value" :class="totalPnl >= 0 ? 'text-green' : 'text-red'">
            {{ totalPnl >= 0 ? '+' : '' }} HK$ {{ totalPnl.toLocaleString() }}
          </div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 基金列表 -->
    <div v-if="loading" style="text-align: center; padding: 40px;">
      <el-icon class="is-loading" :size="30"><Loading /></el-icon>
    </div>
    <el-empty v-else-if="funds.length === 0" description="尚無基金，請點擊右上角新增。" />

    <div v-else class="fund-grid">
      <el-card v-for="fund in funds" :key="fund.id" class="fund-card" shadow="hover">
        <div class="card-header">
          <div>
            <h3>{{ fund.name }}</h3>
            <div class="linked-policy" v-if="fund.policy_id">
              <el-tag size="small" type="warning">關聯保單：{{ getPolicyName(fund.policy_id) }} ({{ fund.allocation_pct }}%)</el-tag>
            </div>
            <div class="linked-policy" v-else>
              <el-tag size="small" type="info">獨立基金</el-tag>
            </div>
          </div>
          <div class="header-actions-btn">
            <el-button type="primary" text size="small" @click="openFundDialog(fund)">編輯</el-button>
            <el-button type="danger" text size="small" @click="deleteFund(fund.id)">刪除</el-button>
          </div>
        </div>
        
        <div class="card-body">
          <div class="info-row">
            <span class="label">推算投入成本</span>
            <span class="value">HK$ {{ getFundCost(fund).toLocaleString() }}</span>
          </div>
          <div class="info-row" v-if="fund.withdrawn_amount > 0">
            <span class="label text-orange">已提取/轉出金額</span>
            <span class="value text-orange">HK$ {{ Number(fund.withdrawn_amount).toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span class="label">當前現值</span>
            <span class="value text-blue">HK$ {{ getLatestValue(fund).toLocaleString() }}</span>
          </div>
          
          <div class="pnl-box" :class="getPnl(fund) >= 0 ? 'pnl-positive' : 'pnl-negative'">
            <span>真實盈虧</span>
            <strong>{{ getPnl(fund) >= 0 ? '+' : '' }} HK$ {{ getPnl(fund).toLocaleString() }}</strong>
          </div>
          
          <div class="latest-info" v-if="getLatestSnapshot(fund)">
            最新快照：{{ getLatestSnapshot(fund).year_month }} 
            ({{ getLatestSnapshot(fund).units }} 單位)
          </div>
        </div>

        <!-- 操作按鈕區 -->
        <div class="card-actions">
          <el-button type="primary" link size="small" @click="openHistoryDialog(fund)">查看歷史快照</el-button>
          <el-button type="warning" size="small" plain @click="openWithdrawDialog(fund)">記錄提款/轉出</el-button>
        </div>
      </el-card>
    </div>

    <!-- 新增/編輯基金彈窗 -->
    <el-dialog v-model="fundDialogVisible" :title="isEditFund ? '編輯基金' : '新增基金'" width="90%" max-width="450px">
      <el-form :model="fundForm" label-position="top">
        <el-form-item label="基金名稱" required>
          <el-input v-model="fundForm.name" placeholder="例如：駿利亨德森遠見基金" />
        </el-form-item>
        
        <el-form-item label="是否為基金保險的關聯基金？">
          <el-switch v-model="isLinkedToPolicy" active-text="關聯保單" inactive-text="獨立基金" />
        </el-form-item>

        <template v-if="isLinkedToPolicy">
          <el-form-item label="選擇關聯保單" required>
            <el-select v-model="fundForm.policy_id" style="width: 100%" placeholder="請選擇基金保險保單">
              <el-option v-for="p in fundPolicies" :key="p.id" :label="p.name" :value="p.id" />
            </el-select>
          </el-form-item>
          <el-form-item label="分配比例 (%)" required>
            <el-input-number v-model="fundForm.allocation_pct" :min="0" :max="100" style="width: 100%" />
          </el-form-item>
        </template>

        <template v-else>
          <el-form-item label="手動輸入成本 (HKD)" required>
            <el-input-number v-model="fundForm.manual_cost" :min="0" style="width: 100%" />
          </el-form-item>
        </template>
      </el-form>
      <template #footer>
        <el-button @click="fundDialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="submitFund">儲存</el-button>
      </template>
    </el-dialog>

    <!-- 輸入快照彈窗 -->
    <el-dialog v-model="snapshotDialogVisible" title="輸入基金快照" width="90%" max-width="450px">
      <el-form :model="snapshotForm" label-position="top">
        <el-form-item label="選擇基金" required>
          <el-select v-model="snapshotForm.fund_id" style="width: 100%">
            <el-option v-for="f in funds" :key="f.id" :label="f.name" :value="f.id" />
          </el-select>
        </el-form-item>
        <el-form-item label="日期" required>
          <el-date-picker v-model="snapshotForm.year_month" type="date" value-format="YYYY-MM-DD" style="width: 100%" />
        </el-form-item>
        
        <el-row :gutter="10">
          <el-col :span="12">
            <el-form-item label="單位數" required>
              <el-input-number v-model="snapshotForm.units" :precision="4" :step="0.0001" style="width: 100%" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="基金價格 (USD)" required>
              <el-input-number v-model="snapshotForm.nav" :precision="4" :step="0.01" style="width: 100%" />
            </el-form-item>
          </el-col>
        </el-row>
        
        <el-form-item label="保單貨幣價值 (HKD)" required>
          <el-input-number v-model="snapshotForm.total_value_hkd" :precision="2" :step="1" style="width: 100%" placeholder="請輸入 App 顯示的 HKD 現值" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="snapshotDialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="submitSnapshot">儲存快照</el-button>
      </template>
    </el-dialog>

    <!-- 記錄提款彈窗 -->
    <el-dialog v-model="withdrawDialogVisible" title="記錄提款/轉出" width="90%" max-width="400px">
      <el-form label-position="top">
        <div class="preview-box" style="margin-bottom: 15px; background: #fffbeb; color: #d97706;">
          <span>將從「{{ currentFund?.name }}」扣除這筆金額。此操作不會影響你原本的投入成本，但會計入真實盈虧。</span>
        </div>
        <el-form-item label="提款/轉出金額 (HKD)" required>
          <el-input-number v-model="withdrawAmount" :min="1" style="width: 100%" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="withdrawDialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="submitWithdraw">確認記錄</el-button>
      </template>
    </el-dialog>

    <!-- 歷史快照彈窗 -->
    <el-dialog v-model="historyDialogVisible" :title="`歷史快照 - ${currentFund?.name}`" width="90%" max-width="600px">
      <div class="table-wrapper">
        <el-table :data="currentFundSnaps" style="width: 100%; min-width: 500px;" stripe>
          <el-table-column prop="year_month" label="日期" width="120" />
          <el-table-column prop="units" label="單位數" width="100" align="right" />
          <el-table-column prop="nav" label="價格 (USD)" width="100" align="right" />
          <el-table-column prop="total_value_hkd" label="總值 (HKD)" align="right">
            <template #default="scope">
              <span class="font-bold text-blue">HK$ {{ Number(scope.row.total_value_hkd).toLocaleString() }}</span>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="80" align="center">
            <template #default="scope">
              <el-button type="danger" link size="small" @click="deleteSnapshot(scope.row.id)">刪除</el-button>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <el-empty v-if="currentFundSnaps.length === 0" description="尚無快照紀錄" :image-size="60" />
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Loading } from '@element-plus/icons-vue'

const funds = ref([])
const snapshots = ref([])
const policies = ref([])
const loading = ref(false)
const submitting = ref(false)

// 彈窗狀態
const fundDialogVisible = ref(false)
const snapshotDialogVisible = ref(false)
const withdrawDialogVisible = ref(false)
const historyDialogVisible = ref(false)

// 表單狀態
const isEditFund = ref(false)
const isLinkedToPolicy = ref(false)
const fundForm = ref({ id: null, name: '', policy_id: '', allocation_pct: 0, manual_cost: 0 })
const snapshotForm = ref({ fund_id: '', year_month: new Date().toISOString().slice(0, 10), units: 0, nav: 0, total_value_hkd: 0 })

// 提款狀態
const currentFund = ref(null)
const withdrawAmount = ref(0)

// 歷史快照狀態
const currentFundSnaps = ref([])

const fundPolicies = computed(() => policies.value.filter(p => p.type === 'fund_insurance'))

const getPolicyName = (policyId) => {
  const p = policies.value.find(x => x.id === policyId)
  return p ? p.name : '未知保單'
}

const getFundCost = (fund) => {
  if (!fund.policy_id) return Number(fund.manual_cost) || 0
  const policy = policies.value.find(p => p.id === fund.policy_id)
  if (!policy) return Number(fund.manual_cost) || 0

  const start = new Date(policy.start_date)
  const now = new Date()
  const diffMonths = (now.getFullYear() - start.getFullYear()) * 12 + (now.getMonth() - start.getMonth())
  const paidMonths = Math.max(0, diffMonths + 1)

  const totalPolicyCost = Number(policy.monthly_average) * paidMonths
  const fundCost = totalPolicyCost * (Number(fund.allocation_pct) / 100)
  return Math.round(fundCost)
}

const getPnl = (fund) => {
  const currentVal = getLatestValue(fund)
  const withdrawn = Number(fund.withdrawn_amount) || 0
  const cost = getFundCost(fund)
  return (currentVal + withdrawn) - cost
}

const totalCost = computed(() => funds.value.reduce((sum, f) => sum + getFundCost(f), 0))
const totalValue = computed(() => funds.value.reduce((sum, f) => sum + getLatestValue(f), 0))
const totalPnl = computed(() => totalValue.value - totalCost.value)

const getLatestSnapshot = (fund) => {
  const fSnaps = snapshots.value.filter(s => s.fund_id === fund.id)
  if (fSnaps.length === 0) return null
  return fSnaps.sort((a, b) => b.year_month.localeCompare(a.year_month))[0]
}

const getLatestValue = (fund) => {
  const latest = getLatestSnapshot(fund)
  return latest ? Number(latest.total_value_hkd) : 0
}

const fetchData = async () => {
  loading.value = true
  const [fundRes, snapRes, polRes] = await Promise.all([
    supabase.from('funds').select('*').order('created_at', { ascending: false }),
    supabase.from('fund_snapshots').select('*'),
    supabase.from('insurance_policies').select('*').order('created_at', { ascending: false })
  ])
  if (!fundRes.error) funds.value = fundRes.data || []
  if (!snapRes.error) snapshots.value = snapRes.data || []
  if (!polRes.error) policies.value = polRes.data || []
  loading.value = false
}

const openHistoryDialog = (fund) => {
  currentFund.value = fund
  currentFundSnaps.value = snapshots.value
    .filter(s => s.fund_id === fund.id)
    .sort((a, b) => b.year_month.localeCompare(a.year_month))
  historyDialogVisible.value = true
}

const deleteSnapshot = async (id) => {
  try {
    await ElMessageBox.confirm('確定要刪除這筆快照嗎？這將會影響該月的盈虧計算。', '警告', { type: 'warning' })
    const { error } = await supabase.from('fund_snapshots').delete().eq('id', id)
    if (error) throw error
    ElMessage.success('已刪除')
    fetchData()
    currentFundSnaps.value = currentFundSnaps.value.filter(s => s.id !== id)
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('刪除失敗')
  }
}

const openWithdrawDialog = (fund) => {
  currentFund.value = fund
  withdrawAmount.value = 0
  withdrawDialogVisible.value = true
}

const submitWithdraw = async () => {
  if (withdrawAmount.value <= 0) return ElMessage.warning('請輸入大於 0 的金額')
  submitting.value = true
  
  const newWithdrawn = (Number(currentFund.value.withdrawn_amount) || 0) + withdrawAmount.value
  
  const { error } = await supabase.from('funds')
    .update({ withdrawn_amount: newWithdrawn })
    .eq('id', currentFund.value.id)

  submitting.value = false
  if (error) ElMessage.error('記錄失敗：' + error.message)
  else {
    ElMessage.success('✅ 已記錄提款')
    withdrawDialogVisible.value = false
    fetchData()
  }
}

const openFundDialog = (fund = null) => {
  if (fund) {
    isEditFund.value = true
    isLinkedToPolicy.value = !!fund.policy_id
    fundForm.value = {
      id: fund.id,
      name: fund.name,
      policy_id: fund.policy_id || '',
      allocation_pct: Number(fund.allocation_pct) || 0,
      manual_cost: Number(fund.manual_cost) || 0
    }
  } else {
    isEditFund.value = false
    isLinkedToPolicy.value = false
    fundForm.value = { id: null, name: '', policy_id: '', allocation_pct: 0, manual_cost: 0 }
  }
  fundDialogVisible.value = true
}

const submitFund = async () => {
  if (!fundForm.value.name) return ElMessage.warning('請輸入名稱')
  
  let payload = {
    name: fundForm.value.name,
    policy_id: null,
    allocation_pct: 0,
    manual_cost: 0
  }

  if (isLinkedToPolicy.value) {
    if (!fundForm.value.policy_id || fundForm.value.allocation_pct <= 0) return ElMessage.warning('請選擇保單並填寫比例')
    payload.policy_id = fundForm.value.policy_id
    payload.allocation_pct = fundForm.value.allocation_pct
  } else {
    if (fundForm.value.manual_cost <= 0) return ElMessage.warning('請輸入投入成本')
    payload.manual_cost = fundForm.value.manual_cost
  }

  submitting.value = true
  
  let error
  if (isEditFund.value) {
    const res = await supabase.from('funds').update(payload).eq('id', fundForm.value.id)
    error = res.error
  } else {
    const res = await supabase.from('funds').insert([{
      ...payload,
      family_id: '00000000-0000-0000-0000-000000000001'
    }])
    error = res.error
  }

  submitting.value = false
  
  if (error) {
    ElMessage.error('失敗：' + error.message)
  } else {
    ElMessage.success(isEditFund.value ? '✅ 基金已更新' : '✅ 基金已新增')
    fundDialogVisible.value = false
    fetchData()
  }
}

const openSnapshotDialog = () => {
  if (funds.value.length === 0) return ElMessage.warning('請先新增基金主檔')
  snapshotForm.value = {
    fund_id: funds.value[0].id,
    year_month: new Date().toISOString().slice(0, 10),
    units: 0, nav: 0, total_value_hkd: 0
  }
  snapshotDialogVisible.value = true
}

const submitSnapshot = async () => {
  if (!snapshotForm.value.fund_id || !snapshotForm.value.year_month) return ElMessage.warning('請填寫完整')
  if (snapshotForm.value.total_value_hkd <= 0) return ElMessage.warning('請輸入保單貨幣價值 (HKD)')
  
  submitting.value = true
  const { error } = await supabase.from('fund_snapshots').insert([{
    fund_id: snapshotForm.value.fund_id,
    year_month: snapshotForm.value.year_month,
    units: snapshotForm.value.units,
    nav: snapshotForm.value.nav,
    exchange_rate: 1, // 保留欄位但不參與計算，預設給 1
    total_value_hkd: snapshotForm.value.total_value_hkd
  }])
  submitting.value = false
  if (error) ElMessage.error('失敗：' + error.message)
  else {
    ElMessage.success('✅ 快照已儲存')
    snapshotDialogVisible.value = false
    fetchData()
  }
}

const deleteFund = async (id) => {
  try {
    await ElMessageBox.confirm('刪除基金將一併刪除所有快照，確定嗎？', '警告', { type: 'warning' })
    const { error } = await supabase.from('funds').delete().eq('id', id)
    if (error) throw error
    ElMessage.success('已刪除')
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('刪除失敗')
  }
}

onMounted(() => fetchData())
</script>

<style scoped>
.fund-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; flex-wrap: wrap; gap: 10px; }
.page-header h2 { margin: 0; color: #1e293b; }
.header-actions { display: flex; gap: 10px; }

.mb-20 { margin-bottom: 20px; }
.stat-card { border-radius: 8px; background: #f8fafc; }
.stat-label { font-size: 13px; color: #64748b; margin-bottom: 5px; }
.stat-value { font-size: 20px; font-weight: bold; }
.text-red { color: #ef4444; }
.text-green { color: #10b981; }
.text-blue { color: #3b82f6; }
.text-orange { color: #f59e0b; }
.font-bold { font-weight: 600; }

.fund-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 16px; }
.fund-card { border-radius: 12px; border: none; box-shadow: 0 2px 12px 0 rgba(0,0,0,0.05); }
.card-header { display: flex; justify-content: space-between; align-items: flex-start; border-bottom: 1px solid #f1f5f9; padding-bottom: 10px; margin-bottom: 15px; }
.card-header h3 { margin: 0 0 5px 0; font-size: 16px; color: #0f172a; }
.header-actions-btn { display: flex; align-items: center; }
.linked-policy { font-size: 12px; }

.card-body { display: flex; flex-direction: column; gap: 8px; }
.info-row { display: flex; justify-content: space-between; font-size: 14px; }
.label { color: #64748b; }
.value { font-weight: 600; }

.pnl-box { display: flex; justify-content: space-between; padding: 10px; border-radius: 6px; font-weight: bold; margin-top: 5px; }
.pnl-positive { background: #ecfdf5; color: #10b981; }
.pnl-negative { background: #fef2f2; color: #ef4444; }

.latest-info { font-size: 12px; color: #94a3b8; margin-top: 5px; text-align: right; }
.preview-box { background: #eff6ff; color: #1d4ed8; padding: 10px 15px; border-radius: 6px; display: flex; align-items: center; gap: 8px; font-size: 13px; }

.card-actions { display: flex; justify-content: space-between; margin-top: 10px; border-top: 1px dashed #e2e8f0; padding-top: 10px; }

.table-wrapper { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; }

@media (max-width: 768px) {
  .header-actions { width: 100%; justify-content: flex-end; margin-top: 10px; }
  .fund-grid { display: flex; flex-wrap: nowrap; overflow-x: auto; padding-bottom: 12px; gap: 12px; }
  .fund-card { flex: 0 0 85%; min-width: 280px; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/FundView.vue
V: 1793991000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/FundView.vue === -->

<!-- === FILE START: ./src/views/InsuranceView.vue === -->

## 📄 ./src/views/InsuranceView.vue

~~~vue
<template>
  <div class="insurance-container">
    <div class="page-header">
      <h2>保險供款表</h2>
      <el-button type="primary" @click="openAddDialog">+ 新增保單</el-button>
    </div>

    <!-- 本月總供款額統計 -->
    <el-row :gutter="20" class="mb-24">
      <el-col :span="24">
        <el-card shadow="never" class="stat-card">
          <div class="stat-content">
            <div class="stat-icon"><el-icon><Money /></el-icon></div>
            <div class="stat-info">
              <div class="stat-label">本月保單總供款額 ({{ currentYearMonth }})</div>
              <div class="stat-value text-blue">HK$ {{ monthlyTotal.toLocaleString() }}</div>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>

    <div v-if="loading" style="text-align: center; padding: 40px;">
      <el-icon class="is-loading" :size="30"><Loading /></el-icon>
    </div>
    
    <el-empty v-else-if="policies.length === 0" description="目前尚無保單資料，請點擊右上角新增。" />

    <div v-else>
      <!-- 供款中保單 -->
      <h3 class="section-title" v-if="activePolicies.length > 0">供款中保單</h3>
      <div class="policy-grid">
        <el-card v-for="p in activePolicies" :key="p.id" class="policy-card" shadow="hover">
          <div class="card-header">
            <div class="title-area">
              <h3>{{ p.name }}</h3>
              <span class="company">{{ p.company || '未填寫公司' }}</span>
            </div>
            <div class="header-right">
              <el-tag :type="p.type === 'fund_insurance' ? 'warning' : 'primary'" size="small" style="margin-right: 8px;">
                {{ p.type === 'fund_insurance' ? '基金保險' : '普通保險' }}
              </el-tag>
              <el-dropdown trigger="click" @command="(cmd) => handleCommand(cmd, p)">
                <el-button text size="small"><el-icon><MoreFilled /></el-icon></el-button>
                <template #dropdown>
                  <el-dropdown-menu>
                    <el-dropdown-item command="edit">編輯保單</el-dropdown-item>
                    <el-dropdown-item command="delete" style="color: #ef4444;">刪除保單</el-dropdown-item>
                  </el-dropdown-menu>
                </template>
              </el-dropdown>
            </div>
          </div>

          <div class="card-body">
            <div class="info-row">
              <span class="label">持有人</span>
              <span class="value">{{ p.holder_name || '家庭共用' }}</span>
            </div>
            <div class="info-row">
              <span class="label">本期月均</span>
              <span class="value text-blue">HK$ {{ p.monthly_average.toLocaleString() }}</span>
            </div>
            <div class="info-row">
              <span class="label">繳費方式</span>
              <span class="value">{{ p.payment_freq }} (HK$ {{ p.premium_amount.toLocaleString() }})</span>
            </div>
            
            <div class="progress-area">
              <div class="info-row" style="margin-bottom: 6px;">
                <span class="label">供款進度</span>
                <span class="value">{{ getProgress(p).text }}</span>
              </div>
              <el-progress 
                :percentage="getProgress(p).pct" 
                :show-text="false" 
                :stroke-width="8"
                color="#6366F1"
              />
            </div>
          </div>
        </el-card>
      </div>

      <!-- 已供滿保單 -->
      <div v-if="completedPolicies.length > 0" class="completed-section">
        <h3 class="section-title mt-24">✅ 已供滿保單</h3>
        <div class="policy-grid">
          <el-card v-for="p in completedPolicies" :key="p.id" class="policy-card completed-card" shadow="never">
            <div class="card-header">
              <div class="title-area">
                <h3>{{ p.name }} <el-tag type="success" size="small" effect="dark" class="ml-2">已供滿</el-tag></h3>
                <span class="company">{{ p.company || '未填寫公司' }}</span>
              </div>
              <div class="header-right">
                <el-tag :type="p.type === 'fund_insurance' ? 'warning' : 'primary'" size="small" style="margin-right: 8px;">
                  {{ p.type === 'fund_insurance' ? '基金保險' : '普通保險' }}
                </el-tag>
                <el-dropdown trigger="click" @command="(cmd) => handleCommand(cmd, p)">
                  <el-button text size="small"><el-icon><MoreFilled /></el-icon></el-button>
                  <template #dropdown>
                    <el-dropdown-menu>
                      <el-dropdown-item command="edit">編輯保單</el-dropdown-item>
                      <el-dropdown-item command="delete" style="color: #ef4444;">刪除保單</el-dropdown-item>
                    </el-dropdown-menu>
                  </template>
                </el-dropdown>
              </div>
            </div>

            <div class="card-body text-muted">
              <div class="info-row">
                <span class="label">持有人</span>
                <span class="value">{{ p.holder_name || '家庭共用' }}</span>
              </div>
              <div class="info-row">
                <span class="label">原月均</span>
                <span class="value">HK$ {{ p.monthly_average.toLocaleString() }}</span>
              </div>
              <div class="info-row">
                <span class="label">總期數</span>
                <span class="value">{{ p.total_years * 12 }} 期</span>
              </div>
              
              <div class="progress-area">
                <div class="info-row" style="margin-bottom: 6px;">
                  <span class="label">供款進度</span>
                  <span class="value">{{ getProgress(p).text }}</span>
                </div>
                <el-progress 
                  :percentage="100" 
                  :show-text="false" 
                  :stroke-width="8"
                  color="#10B981"
                />
              </div>
            </div>
          </el-card>
        </div>
      </div>
    </div>

    <!-- 新增/編輯保單彈窗 -->
    <el-dialog v-model="dialogVisible" :title="isEdit ? '編輯保單' : '新增保單'" width="90%" max-width="500px" :close-on-click-modal="false">
      <el-form :model="form" label-position="top">
        <el-form-item label="保單名稱" required>
          <el-input v-model="form.name" placeholder="例如：宏利儲蓄保險" />
        </el-form-item>
        <el-form-item label="保險公司">
          <el-input v-model="form.company" placeholder="例如：宏利" />
        </el-form-item>
        
        <el-row :gutter="12">
          <el-col :span="12">
            <el-form-item label="持有人" required>
              <el-select v-model="form.holder_name" style="width: 100%" placeholder="請選擇">
                <el-option v-for="m in members" :key="m.id" :label="m.name" :value="m.name" />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="保單類型" required>
              <el-radio-group v-model="form.type">
                <el-radio label="normal">普通保險</el-radio>
                <el-radio label="fund_insurance">基金保險</el-radio>
              </el-radio-group>
            </el-form-item>
          </el-col>
        </el-row>

        <el-row :gutter="12">
          <el-col :span="12">
            <el-form-item label="開始日期" required>
              <el-date-picker v-model="form.start_date" type="date" style="width: 100%" value-format="YYYY-MM-DD" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="供款年期 (年)" required>
              <el-input-number v-model="form.total_years" :min="1" style="width: 100%" />
            </el-form-item>
          </el-col>
        </el-row>
        
        <el-row :gutter="12">
          <el-col :span="12">
            <el-form-item label="繳費頻率" required>
              <el-select v-model="form.payment_freq" style="width: 100%">
                <el-option label="月繳" value="月繳" />
                <el-option label="年繳" value="年繳" />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item :label="`繳費金額 (${form.payment_freq})`" required>
              <el-input-number v-model="form.premium_amount" :min="0" style="width: 100%" />
            </el-form-item>
          </el-col>
        </el-row>
        
        <div v-if="form.premium_amount > 0" class="preview-box">
          <el-icon><InfoFilled /></el-icon>
          <span>系統將自動平攤：每月約 <strong>HK$ {{ computedMonthlyAverage.toLocaleString() }}</strong></span>
        </div>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" :loading="submitting" @click="submitForm">確認儲存</el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Loading, InfoFilled, MoreFilled, Money } from '@element-plus/icons-vue'

const policies = ref([])
const payments = ref([]) 
const members = ref([])
const loading = ref(true)
const dialogVisible = ref(false)
const submitting = ref(false)
const isEdit = ref(false)

const currentYearMonth = computed(() => {
  const d = new Date()
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`
})

// 本月總供款額 (排除已供滿保單)
const monthlyTotal = computed(() => {
  return activePolicies.value.reduce((sum, p) => sum + Number(p.monthly_average), 0)
})

// 計算進度：已轉筆數 / 總期數
const getProgress = (p) => {
  const policyPayments = payments.value.filter(pay => pay.policy_id === p.id)
  const paidCount = policyPayments.filter(pay => pay.status === '已轉').length
  const totalPeriods = p.total_years * 12
  const pct = totalPeriods > 0 ? Math.min(100, Math.round((paidCount / totalPeriods) * 100)) : 0
  return {
    text: `${paidCount} / ${totalPeriods} 期 (${pct}%)`,
    pct: pct
  }
}

// 🆕 分類保單：供款中 / 已供滿
const activePolicies = computed(() => {
  return policies.value.filter(p => {
    const progress = getProgress(p)
    return progress.pct < 100
  })
})

const completedPolicies = computed(() => {
  return policies.value.filter(p => {
    const progress = getProgress(p)
    return progress.pct >= 100
  })
})

const form = ref({ id: null, name: '', company: '', holder_name: '', start_date: '', total_years: 10, payment_freq: '月繳', premium_amount: 0, type: 'normal' })
const computedMonthlyAverage = computed(() => form.value.payment_freq === '年繳' ? Math.round((form.value.premium_amount || 0) / 12) : (form.value.premium_amount || 0))

const fetchData = async () => {
  loading.value = true
  const [policiesRes, paymentsRes, membersRes] = await Promise.all([
    supabase.from('insurance_policies').select('*').order('created_at', { ascending: false }),
    supabase.from('insurance_payments').select('*'),
    supabase.from('members').select('*').order('created_at', { ascending: true })
  ])

  if (policiesRes.error) ElMessage.error('載入保單失敗')
  else policies.value = policiesRes.data || []

  if (paymentsRes.error) ElMessage.error('載入狀態失敗')
  else payments.value = paymentsRes.data || []

  if (!membersRes.error && membersRes.data) {
    members.value = membersRes.data
  }

  loading.value = false
}

const openAddDialog = () => {
  isEdit.value = false
  const defaultHolder = members.value.length > 0 ? members.value[0].name : ''
  form.value = { id: null, name: '', company: '', holder_name: defaultHolder, start_date: new Date().toISOString().split('T')[0], total_years: 10, payment_freq: '月繳', premium_amount: 0, type: 'normal' }
  dialogVisible.value = true
}

const handleCommand = (command, policy) => {
  if (command === 'edit') {
    isEdit.value = true
    form.value = { ...policy }
    dialogVisible.value = true
  } else if (command === 'delete') {
    deletePolicy(policy.id, policy.name)
  }
}

const deletePolicy = async (id, name) => {
  try {
    await ElMessageBox.confirm(`刪除保單「${name}」將會一併刪除其所有繳費紀錄，確定嗎？`, '警告', { type: 'warning', confirmButtonText: '確定刪除', cancelButtonText: '取消' })
    const { error } = await supabase.from('insurance_policies').delete().eq('id', id)
    if (error) throw error
    ElMessage.success('保單已刪除')
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('刪除失敗：' + (err.message || '未知錯誤'))
  }
}

// 自動比對並補齊歷史繳費紀錄 (加入總期數上限)
const syncInsurancePayments = async (policy) => {
  if (!policy || !policy.start_date) return
  
  try {
    const start = new Date(policy.start_date)
    const now = new Date()
    
    // 收集需要的年月
    const requiredMonths = []
    let current = new Date(start.getFullYear(), start.getMonth(), 1)
    const end = new Date(now.getFullYear(), now.getMonth(), 1)
    const maxPeriods = policy.total_years * 12
    
    while (current <= end) {
      if (requiredMonths.length >= maxPeriods) break // 🆕 達到總期數即停止生成
      
      const yyyy = current.getFullYear()
      const mm = String(current.getMonth() + 1).padStart(2, '0')
      requiredMonths.push(`${yyyy}-${mm}`)
      current.setMonth(current.getMonth() + 1)
    }

    if (requiredMonths.length === 0) return

    // 查詢現有紀錄
    const { data: existingData, error: fetchErr } = await supabase
      .from('insurance_payments')
      .select('year_month')
      .eq('policy_id', policy.id)

    if (fetchErr) throw fetchErr

    const existingMonths = new Set((existingData || []).map(d => d.year_month))
    
    // 比對缺失的月份
    const missingMonths = requiredMonths.filter(m => !existingMonths.has(m))

    if (missingMonths.length > 0) {
      const toInsert = missingMonths.map(ym => ({
        policy_id: policy.id,
        year_month: ym,
        status: '未轉'
      }))
      
      const { error: insErr } = await supabase.from('insurance_payments').insert(toInsert)
      if (insErr) throw insErr
    }
  } catch (err) {
    console.error('同步歷史繳費紀錄失敗', err)
  }
}

const submitForm = async () => {
  if (!form.value.name || !form.value.start_date || form.value.premium_amount <= 0) return ElMessage.warning('請填寫完整資訊')
  if (!form.value.holder_name) return ElMessage.warning('請選擇持有人')
  
  submitting.value = true
  
  const payload = {
    name: form.value.name, 
    company: form.value.company, 
    holder_name: form.value.holder_name,
    start_date: form.value.start_date,
    total_years: form.value.total_years, 
    payment_freq: form.value.payment_freq,
    premium_amount: form.value.premium_amount, 
    monthly_average: computedMonthlyAverage.value,
    type: form.value.type
  }

  if (isEdit.value) {
    // 更新
    const { error } = await supabase.from('insurance_policies').update(payload).eq('id', form.value.id)
    if (error) {
      ElMessage.error('更新失敗：' + error.message)
    } else {
      await syncInsurancePayments({ id: form.value.id, start_date: form.value.start_date, total_years: form.value.total_years })
      ElMessage.success('✅ 保單已更新')
      dialogVisible.value = false
      fetchData()
    }
  } else {
    // 新增保單
    const familyId = '00000000-0000-0000-0000-000000000001'
    const { data: newPolicy, error } = await supabase.from('insurance_policies').insert([{
      family_id: familyId,
      ...payload
    }]).select().single()

    if (error) {
      ElMessage.error('新增失敗：' + error.message)
    } else {
      await syncInsurancePayments(newPolicy)
      ElMessage.success('✅ 保單已新增，並已生成歷史待辦')
      dialogVisible.value = false
      fetchData()
    }
  }
  submitting.value = false
}

onMounted(() => fetchData())
</script>

<style scoped>
.insurance-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-header h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }

.mb-24 { margin-bottom: 24px; }
.mt-24 { margin-top: 32px; margin-bottom: 16px; }
.section-title { color: #1e293b; font-size: 18px; font-weight: 700; margin-bottom: 16px; }

/* 統計卡片 */
.stat-card { border-radius: 20px; border: none; background: #ffffff; }
.stat-content { display: flex; align-items: center; padding: 8px; }
.stat-icon { width: 56px; height: 56px; border-radius: 16px; background: #EFF6FF; color: #3B82F6; display: flex; justify-content: center; align-items: center; font-size: 28px; margin-right: 20px; }
.stat-label { font-size: 14px; color: #64748b; margin-bottom: 4px; }
.stat-value { font-size: 24px; font-weight: bold; }
.text-blue { color: #3B82F6; }

/* 保單列表網格 */
.policy-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 20px; }
.policy-card { border-radius: 20px; border: 1px solid rgba(0,0,0,0.03); box-shadow: 0 4px 20px -2px rgba(0,0,0,0.05); }
.policy-card.completed-card { background-color: #F8FAFC; box-shadow: none; opacity: 0.8; }

.card-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 16px; border-bottom: 1px solid #f1f5f9; padding-bottom: 12px; }
.header-right { display: flex; align-items: center; }
.title-area h3 { margin: 0 0 6px 0; color: #1e293b; font-size: 18px; font-weight: 700; }
.company { font-size: 13px; color: #64748b; }
.card-body { display: flex; flex-direction: column; gap: 10px; }
.card-body.text-muted .label, .card-body.text-muted .value { color: #94a3b8; }
.info-row { display: flex; justify-content: space-between; font-size: 14px; }
.label { color: #64748b; }
.value { font-weight: 600; color: #334155; }
.progress-area { margin-top: 12px; background: #ffffff; padding: 12px 16px; border-radius: 12px; border: 1px solid #f1f5f9; }
.completed-card .progress-area { background: #F1F5F9; border: none; }
.preview-box { background: #EEF2FF; color: #6366F1; padding: 12px 16px; border-radius: 12px; display: flex; align-items: center; gap: 8px; font-size: 14px; margin-top: 12px; }

.ml-2 { margin-left: 8px; }
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/InsuranceView.vue
V: 1794003000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/InsuranceView.vue === -->

<!-- === FILE START: ./src/views/LoginView.vue === -->

## 📄 ./src/views/LoginView.vue

~~~vue
<template>
  <div class="login-container">
    <!-- 背景裝飾 -->
    <div class="bg-circle circle-1"></div>
    <div class="bg-circle circle-2"></div>

    <el-card class="login-card">
      <div class="login-header">
        <div class="logo-icon">
          <el-icon><Wallet /></el-icon>
        </div>
        <h2>家庭入帳 V3</h2>
        <p>專屬家庭財務與資產管理</p>
      </div>
      
      <el-form @submit.prevent="handleLogin" class="login-form">
        <el-form-item>
          <el-input 
            v-model="account" 
            placeholder="請輸入帳號 (例如: admin)" 
            size="large" 
            prefix-icon="User"
            class="custom-input"
          />
        </el-form-item>
        <el-form-item>
          <el-input 
            v-model="password" 
            type="password" 
            placeholder="請輸入密碼" 
            size="large" 
            show-password 
            prefix-icon="Lock"
            class="custom-input"
            @keyup.enter="handleLogin"
          />
        </el-form-item>
        
        <el-button 
          type="primary" 
          native-type="submit" 
          :loading="loading" 
          class="login-btn" 
          size="large"
        >
          登入系統
        </el-button>
      </el-form>

      <!-- 錯誤訊息顯示 -->
      <transition name="el-fade-in">
        <div v-if="errorMsg" class="error-box">
          <el-icon><WarningFilled /></el-icon>
          <span>{{ errorMsg }}</span>
        </div>
      </transition>

    </el-card>
    
    <div class="footer-text">
      Powered by Vue 3 & Supabase
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage } from 'element-plus'
import { Wallet, WarningFilled } from '@element-plus/icons-vue'

const account = ref('')
const password = ref('')
const loading = ref(false)
const errorMsg = ref('')

const handleLogin = async () => {
  if (!account.value || !password.value) {
    ElMessage.warning('請輸入帳號與密碼')
    return
  }

  loading.value = true
  errorMsg.value = ''
  
  try {
    const cleanAccount = account.value.trim()
    // 若無 @，自動補齊虛擬 Email 後綴
    const virtualEmail = cleanAccount.includes('@') ? cleanAccount : `${cleanAccount}@fs-app.com`

    const { data, error } = await supabase.auth.signInWithPassword({
      email: virtualEmail,
      password: password.value,
    })

    if (error) throw error
    
    ElMessage.success('登入成功！')
    // 使用 reload 強制刷新頁面，確保路由守衛重新讀取 session
    window.location.reload()
    
  } catch (error) {
    console.error(error)
    errorMsg.value = error.message === 'Invalid login credentials' 
      ? '帳號或密碼錯誤，請重新輸入' 
      : '登入失敗：' + error.message
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  position: relative;
  overflow: hidden;
  font-family: 'Noto Sans TC', sans-serif;
}

/* 背景光暈裝飾 */
.bg-circle {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  z-index: 0;
}
.circle-1 {
  width: 300px;
  height: 300px;
  background: rgba(59, 130, 246, 0.4);
  top: -10%;
  left: -10%;
}
.circle-2 {
  width: 400px;
  height: 400px;
  background: rgba(16, 185, 129, 0.2);
  bottom: -20%;
  right: -20%;
}

.login-card {
  width: 100%;
  max-width: 380px;
  padding: 30px 20px;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(30, 41, 59, 0.7);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  z-index: 1;
}

.login-header {
  text-align: center;
  margin-bottom: 30px;
}
.logo-icon {
  width: 60px;
  height: 60px;
  margin: 0 auto 15px;
  background: linear-gradient(135deg, #3b82f6, #06b6d4);
  border-radius: 16px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 32px;
  color: white;
  box-shadow: 0 8px 16px rgba(59, 130, 246, 0.3);
}
.login-header h2 {
  margin: 0 0 8px 0;
  color: #f8fafc;
  font-size: 24px;
  font-weight: 700;
  letter-spacing: 1px;
}
.login-header p {
  margin: 0;
  color: #94a3b8;
  font-size: 13px;
}

.login-form :deep(.el-input__wrapper) {
  background: rgba(15, 23, 42, 0.6);
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.1) inset;
  border-radius: 8px;
}
.login-form :deep(.el-input__inner) {
  color: #e2e8f0;
}
.login-form :deep(.el-input__prefix) {
  color: #64748b;
}

.login-btn {
  width: 100%;
  margin-top: 10px;
  height: 44px;
  font-size: 16px;
  font-weight: 600;
  border-radius: 8px;
  background: linear-gradient(90deg, #3b82f6, #06b6d4);
  border: none;
  transition: transform 0.2s, box-shadow 0.2s;
}
.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(59, 130, 246, 0.4);
}

.error-box {
  margin-top: 20px;
  padding: 10px;
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.2);
  border-radius: 8px;
  color: #fca5a5;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 8px;
  justify-content: center;
}

.footer-text {
  position: absolute;
  bottom: 20px;
  color: #475569;
  font-size: 12px;
  z-index: 1;
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/LoginView.vue
V: 1793999000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/LoginView.vue === -->

<!-- === FILE START: ./src/views/MemberReportView.vue === -->

## 📄 ./src/views/MemberReportView.vue

~~~vue
<template>
  <div class="member-report-container">
    <div class="page-header">
      <div class="header-left">
        <h2>成員收支明細</h2>
        <el-date-picker 
          v-model="selectedMonth" 
          type="month" 
          placeholder="選擇月份" 
          value-format="YYYY-MM" 
          @change="fetchData" 
          class="month-picker"
        />
      </div>
    </div>

    <div v-if="loading" style="text-align: center; padding: 40px;">
      <el-icon class="is-loading" :size="30"><Loading /></el-icon>
    </div>

    <el-empty v-else-if="members.length === 0" description="尚無家庭成員，請先至系統設定新增。" />

    <div v-else class="member-grid">
      <el-card v-for="member in memberStats" :key="member.name" shadow="hover" class="member-card">
        <div class="card-header">
          <h3 class="member-name" @click="openExpenseDialog(member.name)">
            {{ member.name }}
            <span class="click-hint">點擊看支出分類</span>
          </h3>
        </div>
        
        <div class="card-body">
          <div class="info-row">
            <span class="label">家用轉入</span>
            <span class="value text-green">HK$ {{ member.householdIncome.toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span class="label">個人收入</span>
            <span class="value text-green">HK$ {{ member.personalIncome.toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span class="label">一般支出</span>
            <span class="value text-red">HK$ {{ member.expense.toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span class="label">保險平攤</span>
            <span class="value text-orange">HK$ {{ member.insurance.toLocaleString() }}</span>
          </div>
          
          <div class="divider"></div>
          
          <div class="info-row net-row">
            <span class="label font-bold">淨結餘</span>
            <span class="value font-bold" :class="member.net >= 0 ? 'text-green' : 'text-red'">
              {{ member.net >= 0 ? '+' : '' }} HK$ {{ member.net.toLocaleString() }}
            </span>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 支出分類明細彈窗 -->
    <el-dialog 
      v-model="expenseDialogVisible" 
      :title="`${currentMemberName} 的支出分類 (${selectedMonth})`" 
      width="90%" 
      max-width="500px"
    >
      <div v-if="currentMemberExpenses.length === 0" class="empty-dialog">
        <el-empty description="該成員本月沒有一般支出紀錄" :image-size="60" />
      </div>
      <div v-else class="table-wrapper">
        <el-table :data="currentMemberExpenses" style="width: 100%;" stripe size="small">
          <el-table-column prop="category" label="支出類別" min-width="150" />
          <el-table-column prop="amount" label="總金額" align="right">
            <template #default="scope">
              <span class="text-red font-bold">HK$ {{ scope.row.amount.toLocaleString() }}</span>
            </template>
          </el-table-column>
        </el-table>
        
        <!-- 彈窗底部加總 -->
        <div class="dialog-footer-summary">
          <span>一般支出總計：</span>
          <span class="text-red font-bold" style="font-size: 18px;">HK$ {{ dialogTotalExpense.toLocaleString() }}</span>
        </div>
      </div>
      <template #footer>
        <el-button type="primary" @click="expenseDialogVisible = false">關閉</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage } from 'element-plus'
import { Loading } from '@element-plus/icons-vue'

const loading = ref(false)
const selectedMonth = ref(new Date().toISOString().slice(0, 7))

// 原始資料
const members = ref([])
const rawIncomes = ref([])
const rawExpenses = ref([])
const policies = ref([])

// 彈窗狀態
const expenseDialogVisible = ref(false)
const currentMemberName = ref('')
const currentMemberExpenses = ref([])
const dialogTotalExpense = ref(0)

// 計算每位成員的統計
const memberStats = computed(() => {
  if (members.value.length === 0) return []

  return members.value.map(member => {
    const mName = member.name

    // 1. 收入 (區分家用與個人)
    let householdIncome = 0
    let personalIncome = 0
    
    rawIncomes.value.forEach(inc => {
      if (inc.member_name === mName) {
        const amount = Number(inc.amount)
        if (inc.name && inc.name.includes('家用')) {
          householdIncome += amount
        } else {
          personalIncome += amount
        }
      }
    })

    // 2. 一般支出 (已處理)
    let expense = 0
    rawExpenses.value.forEach(exp => {
      if (exp.payer_name === mName) {
        expense += Number(exp.amount)
      }
    })

    // 3. 保險平攤 (名下保單的月均總和)
    let insurance = 0
    policies.value.forEach(p => {
      if (p.holder_name === mName) {
        insurance += Number(p.monthly_average)
      }
    })

    // 4. 淨結餘
    const net = (householdIncome + personalIncome) - (expense + insurance)

    return {
      name: mName,
      householdIncome,
      personalIncome,
      expense,
      insurance,
      net
    }
  })
})

const fetchData = async () => {
  if (!selectedMonth.value) return
  loading.value = true

  try {
    const mRes = await supabase.from('members').select('*').order('created_at', { ascending: true })
    if (mRes.data) members.value = mRes.data

    const incRes = await supabase.from('incomes').select('*').eq('year_month', selectedMonth.value)
    if (incRes.data) rawIncomes.value = incRes.data

    const expRes = await supabase.from('expenses').select('*').eq('year_month', selectedMonth.value).eq('status', '已處理')
    if (expRes.data) rawExpenses.value = expRes.data

    const polRes = await supabase.from('insurance_policies').select('*')
    if (polRes.data) policies.value = polRes.data

  } catch (error) {
    console.error(error)
    ElMessage.error('載入成員收支資料失敗')
  } finally {
    loading.value = false
  }
}

// 開啟支出分類彈窗
const openExpenseDialog = (memberName) => {
  currentMemberName.value = memberName
  
  const memberExpenses = rawExpenses.value.filter(exp => exp.payer_name === memberName)
  
  // 按分類分組加總
  const grouped = {}
  memberExpenses.forEach(exp => {
    const cat = exp.category_name || '未分類'
    if (!grouped[cat]) grouped[cat] = 0
    grouped[cat] += Number(exp.amount)
  })

  // 轉為陣列並計算總計
  let total = 0
  currentMemberExpenses.value = Object.entries(grouped).map(([category, amount]) => {
    total += amount
    return { category, amount }
  }).sort((a, b) => b.amount - a.amount) // 按金額大到小排序

  dialogTotalExpense.value = total
  expenseDialogVisible.value = true
}

onMounted(() => {
  fetchData()
})
</script>

<style scoped>
.member-report-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; flex-wrap: wrap; gap: 12px; }
.header-left { display: flex; align-items: center; flex-wrap: wrap; gap: 16px; }
.header-left h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }
.month-picker { width: 140px; }

/* 網格佈局 */
.member-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}
@media (min-width: 768px) {
  .member-grid { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 1024px) {
  .member-grid { grid-template-columns: repeat(3, 1fr); }
}

/* 卡片樣式 */
.member-card { 
  border-radius: 20px; 
  border: none; 
  background: #ffffff; 
  box-shadow: 0 4px 20px -2px rgba(0,0,0,0.05);
  transition: transform 0.2s, box-shadow 0.2s;
}
.member-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px -5px rgba(0,0,0,0.08) !important;
}
.member-card :deep(.el-card__body) {
  padding: 24px;
}
.card-header {
  margin-bottom: 16px;
}
.member-name {
  margin: 0;
  font-size: 20px;
  font-weight: 700;
  color: #6366F1;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  transition: color 0.2s;
}
.member-name:hover {
  color: #4F46E5;
  text-decoration: underline;
}
.click-hint {
  font-size: 12px;
  font-weight: normal;
  color: #94a3b8;
  text-decoration: none !important;
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 15px;
}
.label {
  color: #64748b;
}
.value {
  font-family: monospace;
  font-size: 16px;
  font-weight: 600;
}

.divider {
  height: 1px;
  background-color: #f1f5f9;
  margin: 4px 0;
}

.net-row {
  margin-top: 4px;
}
.net-row .label {
  color: #1e293b;
}

.text-green { color: #10b981; }
.text-red { color: #ef4444; }
.text-orange { color: #f59e0b; }
.font-bold { font-weight: 700; }

/* 彈窗內表格 */
.table-wrapper { width: 100%; overflow-x: auto; }
.empty-dialog { padding: 20px 0; }
.dialog-footer-summary {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 12px 0 12px;
  margin-top: 12px;
  border-top: 1px dashed #e2e8f0;
  font-size: 15px;
  color: #334155;
}

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: flex-start; }
  .header-left { width: 100%; justify-content: space-between; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/MemberReportView.vue
V: 1794008000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/MemberReportView.vue === -->

<!-- === FILE START: ./src/views/SettingsView.vue === -->

## 📄 ./src/views/SettingsView.vue

~~~vue
<template>
  <div class="settings-container">
    <div class="page-header">
      <h2>系統設定</h2>
    </div>

    <el-tabs v-model="activeTab" class="settings-tabs">
      
      <!-- 家庭成員管理 -->
      <el-tab-pane label="家庭成員" name="members">
        <div class="tab-content">
          <div class="action-bar">
            <span class="hint">新增後，記帳時的下拉選單會自動更新。</span>
            <el-button type="primary" @click="openDialog('member')">+ 新增成員</el-button>
          </div>
          <el-table :data="members" style="width: 100%" stripe v-loading="loading">
            <el-table-column prop="name" label="成員名稱" min-width="120" />
            <el-table-column prop="role" label="角色/關係" width="150" />
            <el-table-column label="操作" width="150" align="center">
              <template #default="scope">
                <el-button type="primary" link size="small" @click="openDialog('member', scope.row)">編輯</el-button>
                <el-button type="danger" link size="small" @click="deleteItem('members', scope.row.id)">刪除</el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- 支出分類管理 -->
      <el-tab-pane label="支出分類" name="categories">
        <div class="tab-content">
          <div class="action-bar">
            <span class="hint">新增後，記帳時的分類選單會自動更新。</span>
            <el-button type="primary" @click="openDialog('category')">+ 新增分類</el-button>
          </div>
          <el-table :data="categories" style="width: 100%" stripe v-loading="loading">
            <el-table-column prop="name" label="分類名稱" min-width="120" />
            <el-table-column label="操作" width="150" align="center">
              <template #default="scope">
                <el-button type="primary" link size="small" @click="openDialog('category', scope.row)">編輯</el-button>
                <el-button type="danger" link size="small" @click="deleteItem('expense_categories', scope.row.id)">刪除</el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- 固定支出模板 -->
      <el-tab-pane label="固定支出" name="fixed">
        <div class="tab-content">
          <div class="action-bar">
            <span class="hint">設定後，每月初可在「待辦與紀錄中心」一鍵匯入這些項目。</span>
            <el-button type="primary" @click="openDialog('fixed')">+ 新增模板</el-button>
          </div>
          <el-table :data="fixedExpenses" style="width: 100%" stripe v-loading="loading">
            <el-table-column prop="name" label="項目名稱" min-width="120" />
            <el-table-column prop="amount" label="金額" width="100" align="right">
              <template #default="scope">
                <span class="text-red font-bold">HK$ {{ scope.row.amount.toLocaleString() }}</span>
              </template>
            </el-table-column>
            <el-table-column prop="payer_name" label="對象" width="100" />
            <el-table-column prop="category_name" label="分類" width="120" />
            <el-table-column label="操作" width="150" align="center">
              <template #default="scope">
                <el-button type="primary" link size="small" @click="openDialog('fixed', scope.row)">編輯</el-button>
                <el-button type="danger" link size="small" @click="deleteItem('fixed_expenses', scope.row.id)">刪除</el-button>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <!-- 資料管理（危險區域） -->
      <el-tab-pane label="資料管理" name="data">
        <div class="tab-content danger-zone">
          <h3 class="danger-title">⚠️ 危險區域 (Danger Zone)</h3>
          <p class="danger-desc">以下操作將會永久刪除資料庫中的紀錄，且無法復原。請謹慎操作。</p>

          <div class="danger-card">
            <div class="danger-info">
              <h4>清空所有記帳紀錄</h4>
              <p>刪除所有的收支流水、保險繳費狀態、基金快照與銀行對帳紀錄。保留成員與保單主檔。</p>
            </div>
            <el-button type="danger" plain @click="clearAllRecords" :loading="clearing">清空紀錄</el-button>
          </div>

          <div class="danger-card">
            <div class="danger-info">
              <h3>重置整個系統</h3>
              <p>刪除所有資料，包含成員、保單、基金、分類與所有流水。讓系統回到全新狀態。</p>
            </div>
            <el-button type="danger" @click="resetSystem" :loading="clearing">徹底重置</el-button>
          </div>

          <div class="info-card">
            <h4>資料狀態</h4>
            <ul class="data-stats">
              <li>家庭成員：{{ members.length }} 人</li>
              <li>支出分類：{{ categories.length }} 個</li>
              <li>固定支出模板：{{ fixedExpenses.length }} 個</li>
            </ul>
          </div>
        </div>
      </el-tab-pane>

    </el-tabs>

    <!-- 共用編輯彈窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="90%" max-width="400px">
      <el-form :model="form" label-position="top">
        <el-form-item :label="formType === 'member' ? '成員名稱' : (formType === 'category' ? '分類名稱' : '項目名稱')" required>
          <el-input v-model="form.name" />
        </el-form-item>
        
        <el-form-item v-if="formType === 'member'" label="角色/關係">
          <el-input v-model="form.role" placeholder="例如：家庭成員" />
        </el-form-item>

        <template v-if="formType === 'fixed'">
          <el-form-item label="金額 (HKD)" required>
            <el-input-number v-model="form.amount" :min="1" style="width: 100%" />
          </el-form-item>
          <el-form-item label="對象" required>
            <el-select v-model="form.payer_name" style="width: 100%">
              <el-option v-for="m in members" :key="m.id" :label="m.name" :value="m.name" />
            </el-select>
          </el-form-item>
          <el-form-item label="分類" required>
            <el-select v-model="form.category_name" style="width: 100%">
              <el-option v-for="c in categories" :key="c.id" :label="c.name" :value="c.name" />
            </el-select>
          </el-form-item>
        </template>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="submitForm">儲存</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage, ElMessageBox } from 'element-plus'

const activeTab = ref('members')
const members = ref([])
const categories = ref([])
const fixedExpenses = ref([])
const loading = ref(false)
const submitting = ref(false)
const clearing = ref(false)
const dialogVisible = ref(false)

const formType = ref('member')
const form = ref({ id: null, name: '', role: '', amount: 0, payer_name: '', category_name: '' })
const isEdit = ref(false)

const dialogTitle = computed(() => {
  const typeName = formType.value === 'member' ? '成員' : (formType.value === 'category' ? '分類' : '固定支出模板')
  return isEdit.value ? `編輯${typeName}` : `新增${typeName}`
})

const fetchData = async () => {
  loading.value = true
  const [mRes, cRes, fRes] = await Promise.all([
    supabase.from('members').select('*').order('created_at', { ascending: true }),
    supabase.from('expense_categories').select('*').order('created_at', { ascending: true }),
    supabase.from('fixed_expenses').select('*').order('created_at', { ascending: true })
  ])
  
  if (!mRes.error) members.value = mRes.data || []
  if (!cRes.error) categories.value = cRes.data || []
  if (!fRes.error) fixedExpenses.value = fRes.data || []
  
  loading.value = false
}

const openDialog = (type, row = null) => {
  formType.value = type
  if (row) {
    isEdit.value = true
    form.value = { 
      id: row.id, 
      name: row.name, 
      role: row.role || '', 
      amount: row.amount || 0,
      payer_name: row.payer_name || (members.value.length ? members.value[0].name : ''),
      category_name: row.category_name || (categories.value.length ? categories.value[0].name : '')
    }
  } else {
    isEdit.value = false
    form.value = { 
      id: null, 
      name: '', 
      role: '', 
      amount: 0,
      payer_name: members.value.length ? members.value[0].name : '',
      category_name: categories.value.length ? categories.value[0].name : ''
    }
  }
  dialogVisible.value = true
}

const submitForm = async () => {
  if (!form.value.name) return ElMessage.warning('請輸入名稱')
  submitting.value = true

  let table = ''
  let payload = { name: form.value.name }

  if (formType.value === 'member') {
    table = 'members'
    payload.role = form.value.role
  } else if (formType.value === 'category') {
    table = 'expense_categories'
  } else if (formType.value === 'fixed') {
    table = 'fixed_expenses'
    payload.amount = form.value.amount
    payload.payer_name = form.value.payer_name
    payload.category_name = form.value.category_name
  }

  if (isEdit.value) {
    const { error } = await supabase.from(table).update(payload).eq('id', form.value.id)
    if (error) ElMessage.error('更新失敗：' + error.message)
    else {
      ElMessage.success('✅ 已更新')
      dialogVisible.value = false
      fetchData()
    }
  } else {
    payload.family_id = '00000000-0000-0000-0000-000000000001'
    const { error } = await supabase.from(table).insert([payload])
    if (error) ElMessage.error('新增失敗：' + error.message)
    else {
      ElMessage.success('✅ 已新增')
      dialogVisible.value = false
      fetchData()
    }
  }
  submitting.value = false
}

const deleteItem = async (table, id) => {
  try {
    await ElMessageBox.confirm('刪除後無法復原，確定嗎？', '警告', { type: 'warning' })
    const { error } = await supabase.from(table).delete().eq('id', id)
    if (error) throw error
    ElMessage.success('已刪除')
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('刪除失敗')
  }
}

// 危險區域
const clearAllRecords = async () => {
  try {
    await ElMessageBox.confirm('這將清空所有收支、保險狀態與基金快照，但會保留你的成員與主檔設定。確定要繼續嗎？', '高風險操作', { type: 'error', confirmButtonText: '確定清空' })
    clearing.value = true
    const familyId = '00000000-0000-0000-0000-000000000001'

    await Promise.all([
      supabase.from('expenses').delete().eq('family_id', familyId),
      supabase.from('incomes').delete().eq('family_id', familyId),
      supabase.from('insurance_payments').delete().neq('id', '00000000-0000-0000-0000-000000000000'),
      supabase.from('fund_snapshots').delete().neq('id', '00000000-0000-0000-0000-000000000000'),
      supabase.from('monthly_balances').delete().eq('family_id', familyId)
    ])

    ElMessage.success('✅ 記帳紀錄已全部清空')
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('清空失敗')
  } finally {
    clearing.value = false
  }
}

const resetSystem = async () => {
  try {
    await ElMessageBox.confirm('【警告】這將刪除系統內「所有」的資料，包含成員、保單、基金與所有收支紀錄。系統將回到全新狀態。你確定嗎？', '徹底重置', { type: 'error', confirmButtonText: '我確定要重置' })
    clearing.value = true
    const familyId = '00000000-0000-0000-0000-000000000001'

    await Promise.all([
      supabase.from('expenses').delete().eq('family_id', familyId),
      supabase.from('incomes').delete().eq('family_id', familyId),
      supabase.from('insurance_payments').delete().neq('id', '00000000-0000-0000-0000-000000000000'),
      supabase.from('fund_snapshots').delete().neq('id', '00000000-0000-0000-0000-000000000000'),
      supabase.from('monthly_balances').delete().eq('family_id', familyId),
      supabase.from('fixed_expenses').delete().eq('family_id', familyId),
      supabase.from('funds').delete().eq('family_id', familyId),
      supabase.from('insurance_policies').delete().eq('family_id', familyId),
      supabase.from('expense_categories').delete().eq('family_id', familyId),
      supabase.from('members').delete().eq('family_id', familyId)
    ])

    ElMessage.success('✅ 系統已徹底重置')
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('重置失敗')
  } finally {
    clearing.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<style scoped>
.settings-container { width: 100%; }
.page-header { margin-bottom: 20px; }
.page-header h2 { margin: 0; color: #1e293b; }

.settings-tabs { background: white; padding: 20px; border-radius: 20px; box-shadow: 0 4px 20px -2px rgba(0,0,0,0.05); }
.tab-content { padding-top: 10px; }
.action-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
.hint { font-size: 13px; color: #64748b; }
.text-red { color: #ef4444; }
.font-bold { font-weight: 600; }

/* 危險區域樣式 */
.danger-zone { max-width: 800px; }
.danger-title { color: #ef4444; margin-bottom: 5px; }
.danger-desc { color: #64748b; font-size: 14px; margin-bottom: 20px; }

.danger-card { border: 1px solid #fca5a5; background: #fef2f2; padding: 20px; border-radius: 12px; margin-bottom: 20px; display: flex; justify-content: space-between; align-items: center; gap: 20px; }
.danger-info h4 { margin: 0 0 5px 0; color: #b91c1c; font-size: 16px; }
.danger-info p { margin: 0; color: #991b1b; font-size: 13px; }

.info-card { border: 1px solid #e2e8f0; background: #f8fafc; padding: 20px; border-radius: 12px; }
.info-card h4 { margin: 0 0 10px 0; color: #1e293b; font-size: 16px; }
.data-stats { margin: 0; padding-left: 20px; color: #475569; font-size: 14px; line-height: 1.8; }

@media (max-width: 768px) {
  .action-bar { flex-direction: column; align-items: flex-start; gap: 10px; }
  .danger-card { flex-direction: column; align-items: flex-start; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/SettingsView.vue
V: 1794002000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/SettingsView.vue === -->

<!-- === FILE START: ./src/views/SettlementView.vue === -->

## 📄 ./src/views/SettlementView.vue

~~~vue
<template>
  <div class="settlement-container">
    <div class="page-header">
      <h2>待辦與紀錄中心</h2>
      <div class="header-actions">
        <el-button type="primary" @click="openAddDialog('expense')">+ 新增支出</el-button>
        <el-button type="success" @click="openAddDialog('income')">+ 新增收入</el-button>
        <el-button type="warning" plain @click="openReconcileDialog()">+ 輸入月初結餘</el-button>
      </div>
    </div>

    <el-card shadow="never" class="main-card">
      <el-tabs v-model="activeTab" class="custom-tabs">
        
        <!-- 1. 收入紀錄 -->
        <el-tab-pane label="收入紀錄" name="income">
          <div class="tab-content">
            <div class="tool-bar">
              <el-select v-model="incomeSort" size="small" style="width: 160px">
                <el-option label="輸入時間 (新➜舊)" value="time_desc" />
                <el-option label="輸入時間 (舊➜新)" value="time_asc" />
                <el-option label="金額 (高➜低)" value="amount_desc" />
                <el-option label="金額 (低➜高)" value="amount_asc" />
              </el-select>
            </div>
            <div v-if="rawIncomes.length === 0" class="empty-state">
              <el-empty description="尚無任何收入紀錄" :image-size="80" />
            </div>
            <div v-else class="table-wrapper">
              <el-table :data="sortedIncomes" style="width: 100%; min-width: 600px;" stripe>
                <el-table-column prop="year_month" label="月份" width="100" sortable />
                <el-table-column prop="created_at" label="輸入日期" width="120">
                  <template #default="scope">
                    <span class="text-muted text-sm">{{ formatDate(scope.row.created_at) }}</span>
                  </template>
                </el-table-column>
                <el-table-column prop="member_name" label="對象" width="120" />
                <el-table-column prop="name" label="收入名稱" min-width="150" />
                <el-table-column prop="amount" label="金額" width="120" align="right">
                  <template #default="scope">
                    <span class="text-green font-bold">HK$ {{ Number(scope.row.amount).toLocaleString() }}</span>
                  </template>
                </el-table-column>
                <el-table-column label="操作" width="120" align="center">
                  <template #default="scope">
                    <el-button type="primary" link size="small" @click="editRecord('income', scope.row)">編輯</el-button>
                    <el-button type="danger" link size="small" @click="deleteRecord('incomes', scope.row.id)">刪除</el-button>
                  </template>
                </el-table-column>
              </el-table>
            </div>
          </div>
        </el-tab-pane>

        <!-- 2. 支出事項 -->
        <el-tab-pane label="支出事項" name="expense">
          <div class="tab-content">
            <div class="tool-bar">
              <el-select v-model="expenseSort" size="small" style="width: 160px; margin-right: 10px;">
                <el-option label="輸入時間 (新➜舊)" value="time_desc" />
                <el-option label="輸入時間 (舊➜新)" value="time_asc" />
                <el-option label="金額 (高➜低)" value="amount_desc" />
                <el-option label="金額 (低➜高)" value="amount_asc" />
              </el-select>
              <el-button type="warning" plain icon="MagicStick" :loading="importing" @click="importDialogVisible = true">
                一鍵匯入固定支出
              </el-button>
            </div>
            <div v-if="rawExpenses.length === 0" class="empty-state">
              <el-empty description="尚無任何支出紀錄" :image-size="80" />
            </div>
            <div v-else class="table-wrapper">
              <el-table :data="sortedExpenses" style="width: 100%; min-width: 700px;" stripe>
                <el-table-column prop="year_month" label="月份" width="100" sortable />
                <el-table-column prop="created_at" label="輸入日期" width="120">
                  <template #default="scope">
                    <span class="text-muted text-sm">{{ formatDate(scope.row.created_at) }}</span>
                  </template>
                </el-table-column>
                <el-table-column prop="payer_name" label="對象" width="100" />
                <el-table-column prop="name" label="項目名稱" min-width="150" />
                <el-table-column prop="category_name" label="類別" width="120">
                  <template #default="scope">
                    <el-tag size="small" type="info">{{ scope.row.category_name || '未分類' }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column prop="amount" label="金額" width="120" align="right">
                  <template #default="scope">
                    <span class="text-red font-bold">HK$ {{ Number(scope.row.amount).toLocaleString() }}</span>
                  </template>
                </el-table-column>
                <el-table-column prop="status" label="狀態" width="100" align="center">
                  <template #default="scope">
                    <el-tag :type="scope.row.status === '已處理' ? 'success' : 'info'" size="small">{{ scope.row.status || '未處理' }}</el-tag>
                  </template>
                </el-table-column>
                <el-table-column label="操作" width="140" align="center">
                  <template #default="scope">
                    <el-button type="primary" link size="small" @click="editRecord('expense', scope.row)">編輯</el-button>
                    <el-button type="danger" link size="small" @click="deleteRecord('expenses', scope.row.id)">刪除</el-button>
                  </template>
                </el-table-column>
              </el-table>
            </div>
          </div>
        </el-tab-pane>

        <!-- 3. 待辦事項 -->
        <el-tab-pane label="待辦事項" name="todo">
          <div class="tab-content">
            <div v-if="pendingGroups.length === 0" class="empty-state">
              <el-empty description="目前沒有待辦項目，太棒了！" :image-size="80" />
            </div>
            <div v-else>
              <div class="tool-bar" style="justify-content: space-between; align-items: center;">
                <el-checkbox v-model="checkAll" @change="handleCheckAll">全選</el-checkbox>
                <el-button type="success" :disabled="selectedItems.length === 0" @click="batchProcess" :loading="processing">
                  批量標記已辦 ({{ selectedItems.length }})
                </el-button>
              </div>

              <el-collapse v-model="activePendingCollapse">
                <el-collapse-item v-for="group in pendingGroups" :key="group.month" :name="group.month">
                  <template #title>
                    <div class="group-title">
                      <span class="month-text">{{ group.month }}</span>
                      <span class="month-total text-red">待處理總額: HK$ {{ group.total.toLocaleString() }}</span>
                    </div>
                  </template>
                  
                  <div class="table-wrapper">
                    <el-table :data="group.items" style="width: 100%; min-width: 500px;" stripe size="small">
                      <el-table-column width="50" align="center">
                        <template #default="scope">
                          <el-checkbox-group v-model="selectedItems">
                            <el-checkbox :label="scope.row.id"><span style="display:none">選</span></el-checkbox>
                          </el-checkbox-group>
                        </template>
                      </el-table-column>
                      <el-table-column prop="type" label="類型" width="80">
                        <template #default="scope">
                          <el-tag :type="scope.row.type === 'insurance' ? 'warning' : 'info'" size="small">
                            {{ scope.row.type === 'insurance' ? '保險' : '支出' }}
                          </el-tag>
                        </template>
                      </el-table-column>
                      <el-table-column prop="payer" label="對象" width="100" />
                      <el-table-column prop="name" label="項目名稱" min-width="150" />
                      <el-table-column prop="amount" label="金額" width="120" align="right">
                        <template #default="scope">
                          <span class="text-red font-bold">HK$ {{ scope.row.amount.toLocaleString() }}</span>
                        </template>
                      </el-table-column>
                      <el-table-column label="操作" width="80" align="center">
                        <template #default="scope">
                          <el-button type="success" plain size="small" @click="processSingle(scope.row)">完成</el-button>
                        </template>
                      </el-table-column>
                    </el-table>
                  </div>
                </el-collapse-item>
              </el-collapse>
            </div>
          </div>
        </el-tab-pane>

        <!-- 4. 已辦事項 -->
        <el-tab-pane label="已辦事項" name="done">
          <div class="tab-content">
            <div v-if="processedGroups.length === 0" class="empty-state">
              <el-empty description="尚無已辦事項" :image-size="80" />
            </div>
            <div v-else>
              <el-collapse v-model="activeDoneCollapse">
                <el-collapse-item v-for="group in processedGroups" :key="group.month" :name="group.month">
                  <template #title>
                    <div class="group-title">
                      <span class="month-text">{{ group.month }}</span>
                      <span class="month-total text-muted">總額: HK$ {{ group.total.toLocaleString() }}</span>
                    </div>
                  </template>
                  
                  <div class="table-wrapper">
                    <el-table :data="group.items" style="width: 100%; min-width: 500px;" stripe size="small">
                      <el-table-column prop="type" label="類型" width="80">
                        <template #default="scope">
                          <el-tag :type="scope.row.type === 'insurance' ? 'warning' : 'info'" size="small">
                            {{ scope.row.type === 'insurance' ? '保險' : '支出' }}
                          </el-tag>
                        </template>
                      </el-table-column>
                      <el-table-column prop="payer" label="對象" width="100" />
                      <el-table-column prop="name" label="項目名稱" min-width="150" />
                      <el-table-column prop="amount" label="金額" width="120" align="right">
                        <template #default="scope">
                          <span class="text-muted" style="text-decoration: line-through;">HK$ {{ scope.row.amount.toLocaleString() }}</span>
                        </template>
                      </el-table-column>
                      <el-table-column label="操作" width="80" align="center">
                        <template #default="scope">
                          <el-button type="danger" link size="small" @click="cancelProcess(scope.row)">退回</el-button>
                        </template>
                      </el-table-column>
                    </el-table>
                  </div>
                </el-collapse-item>
              </el-collapse>
            </div>
          </div>
        </el-tab-pane>

        <!-- 5. 每月對帳 -->
        <el-tab-pane label="每月對帳" name="reconcile">
          <div class="tab-content">
            <div class="reconcile-hint" style="margin-bottom: 20px;">
              請輸入每個月的「月初真實銀行結餘」。系統會自動推算該月月末結餘，並與下個月的月初結餘進行對比。<br>
              💡 提示：您可以直接點擊表格中的「月初實際結餘」欄位進行修改。
            </div>
            
            <div class="table-wrapper">
              <el-table :data="reconcileData" style="width: 100%; min-width: 800px;" stripe>
                <el-table-column prop="month" label="月份" width="100" />
                <el-table-column prop="income" label="本月收入" width="110" align="right">
                  <template #default="scope">
                    <span class="text-green">HK$ {{ scope.row.income.toLocaleString() }}</span>
                  </template>
                </el-table-column>
                <el-table-column prop="expense" label="本月支出" width="110" align="right">
                  <template #default="scope">
                    <span class="text-red">HK$ {{ scope.row.expense.toLocaleString() }}</span>
                  </template>
                </el-table-column>
                <el-table-column label="月初實際結餘 (基準)" width="160" align="right">
                  <template #default="scope">
                    <div 
                      class="editable-cell" 
                      @click="openReconcileDialog(scope.row.month)"
                      title="點擊修改"
                    >
                      <span v-if="scope.row.actualStart !== null" class="font-bold font-monospace text-blue">
                        HK$ {{ scope.row.actualStart.toLocaleString() }}
                      </span>
                      <span v-else class="text-muted">
                        + 點擊輸入
                      </span>
                    </div>
                  </template>
                </el-table-column>
                <el-table-column label="系統推算月末結餘" width="150" align="right">
                  <template #default="scope">
                    <span class="font-bold font-monospace">HK$ {{ scope.row.calculatedEnd.toLocaleString() }}</span>
                  </template>
                </el-table-column>
                <el-table-column label="對比下月差異" width="150" align="right">
                  <template #default="scope">
                    <div v-if="scope.row.diff !== null">
                      <el-tag v-if="Math.abs(scope.row.diff) < 1" type="success" effect="light">
                        🟢 相符
                      </el-tag>
                      <el-tag v-else type="danger" effect="light">
                        🔴 差異 {{ scope.row.diff > 0 ? '+' : '' }}{{ scope.row.diff.toLocaleString() }}
                      </el-tag>
                    </div>
                    <span v-else class="text-muted">-</span>
                  </template>
                </el-table-column>
              </el-table>
            </div>
          </div>
        </el-tab-pane>
      </el-tabs>
    </el-card>

    <!-- 新增/編輯收支彈窗 -->
    <el-dialog v-model="dialogVisible" :title="dialogTitle" width="90%" max-width="500px">
      <el-form :model="form" label-position="top">
        <el-form-item label="紀錄月份" required>
          <el-date-picker v-model="form.year_month" type="month" placeholder="選擇月份" value-format="YYYY-MM" style="width: 100%" />
        </el-form-item>
        <el-form-item label="項目名稱" required>
          <el-input v-model="form.name" :placeholder="dialogType === 'expense' ? '例如：買餸、交租' : '例如：薪金、家用轉入'" />
        </el-form-item>
        <el-form-item label="金額 (HKD)" required>
          <el-input-number v-model="form.amount" :min="1" style="width: 100%" />
        </el-form-item>
        
        <el-form-item label="對象" required>
          <el-select v-model="form.member_name" style="width: 100%">
            <el-option v-for="m in members" :key="m.id" :label="m.name" :value="m.name" />
          </el-select>
        </el-form-item>
        
        <el-form-item label="類別" v-if="dialogType === 'expense'">
          <el-select v-model="form.category_name" style="width: 100%" allow-create filterable default-first-option>
            <el-option v-for="c in categories" :key="c.id" :label="c.name" :value="c.name" />
          </el-select>
        </el-form-item>
        
        <el-form-item label="狀態" v-if="dialogType === 'expense'">
          <el-radio-group v-model="form.status">
            <el-radio label="未處理">未處理</el-radio>
            <el-radio label="已處理">已處理</el-radio>
          </el-radio-group>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submitting" @click="submitForm">確認儲存</el-button>
      </template>
    </el-dialog>

    <!-- 輸入對帳餘額彈窗 -->
    <el-dialog v-model="reconcileDialogVisible" title="輸入月初實際結餘" width="90%" max-width="400px">
      <el-form :model="reconcileForm" label-position="top">
        <el-form-item label="選擇月份" required>
          <el-date-picker v-model="reconcileForm.year_month" type="month" placeholder="選擇月份" value-format="YYYY-MM" style="width: 100%" @change="onReconcileMonthChange" />
        </el-form-item>
        <el-form-item label="月初真實結餘 (HKD)" required>
          <el-input-number v-model="reconcileForm.actual_balance" :min="0" style="width: 100%" placeholder="請輸入金額" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="reconcileDialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="submittingReconcile" @click="submitReconcile">確認儲存</el-button>
      </template>
    </el-dialog>

    <!-- 匯入固定支出彈窗 -->
    <el-dialog v-model="importDialogVisible" title="匯入固定支出" width="90%" max-width="400px">
      <el-form label-position="top">
        <div class="preview-box" style="margin-bottom: 15px; background: #fffbeb; color: #d97706;">
          將為指定月份匯入設定好的固定支出模板。
        </div>
        <el-form-item label="選擇要匯入的月份" required>
          <el-date-picker v-model="importMonth" type="month" placeholder="選擇月份" value-format="YYYY-MM" style="width: 100%" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="importDialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="importing" @click="executeImport">確認匯入</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from '@/config/supabase'
import { ElMessage, ElMessageBox } from 'element-plus'
import { MagicStick } from '@element-plus/icons-vue'

const activeTab = ref('todo')
const loading = ref(false)
const processing = ref(false)
const submitting = ref(false)
const importing = ref(false)

// 原始資料
const rawIncomes = ref([])
const rawExpenses = ref([])
const rawInsurancePayments = ref([])
const rawBalances = ref([])
const policies = ref([])
const members = ref([])
const categories = ref([])

// 排序狀態
const incomeSort = ref('time_desc')
const expenseSort = ref('time_desc')

// 勾選與折疊狀態
const selectedItems = ref([])
const checkAll = ref(false)
const activePendingCollapse = ref([])
const activeDoneCollapse = ref([])

// 新增/編輯收支彈窗狀態
const dialogVisible = ref(false)
const dialogType = ref('expense')
const isEdit = ref(false)
const form = ref({ id: null, year_month: '', name: '', amount: 1, member_name: '', category_name: '', status: '未處理' })

// 對帳彈窗狀態
const reconcileDialogVisible = ref(false)
const submittingReconcile = ref(false)
const reconcileForm = ref({ year_month: '', actual_balance: 0 })

// 匯入彈窗狀態
const importDialogVisible = ref(false)
const importMonth = ref(new Date().toISOString().slice(0, 7))

const dialogTitle = computed(() => {
  const typeName = dialogType.value === 'expense' ? '支出' : '收入'
  return isEdit.value ? `編輯${typeName}` : `新增${typeName}`
})

// 格式化輸入日期
const formatDate = (datetime) => {
  if (!datetime) return '-'
  return datetime.split('T')[0]
}

// 排序後的收入紀錄
const sortedIncomes = computed(() => {
  const list = [...rawIncomes.value]
  return list.sort((a, b) => {
    if (incomeSort.value === 'time_desc') return new Date(b.created_at) - new Date(a.created_at)
    if (incomeSort.value === 'time_asc') return new Date(a.created_at) - new Date(b.created_at)
    if (incomeSort.value === 'amount_desc') return Number(b.amount) - Number(a.amount)
    if (incomeSort.value === 'amount_asc') return Number(a.amount) - Number(b.amount)
    return 0
  })
})

// 排序後的支出紀錄
const sortedExpenses = computed(() => {
  const list = [...rawExpenses.value]
  return list.sort((a, b) => {
    if (expenseSort.value === 'time_desc') return new Date(b.created_at) - new Date(a.created_at)
    if (expenseSort.value === 'time_asc') return new Date(a.created_at) - new Date(b.created_at)
    if (expenseSort.value === 'amount_desc') return Number(b.amount) - Number(a.amount)
    if (expenseSort.value === 'amount_asc') return Number(a.amount) - Number(b.amount)
    return 0
  })
})

// 計算期數
const getPeriodNumber = (startDateStr, targetYearMonth) => {
  if (!startDateStr || !targetYearMonth) return ''
  const start = new Date(startDateStr)
  const startY = start.getFullYear()
  const startM = start.getMonth() + 1
  
  const [targetY, targetM] = targetYearMonth.split('-').map(Number)
  
  const diffMonths = (targetY - startY) * 12 + (targetM - startM) + 1
  return diffMonths > 0 ? diffMonths : 1
}

// 計算各保單已轉筆數，用於過濾已供滿
const policyPaidCounts = computed(() => {
  const counts = {}
  rawInsurancePayments.value.forEach(ip => {
    if (ip.status === '已轉') {
      counts[ip.policy_id] = (counts[ip.policy_id] || 0) + 1
    }
  })
  return counts
})

// 轉換為統一的待辦格式
const allPendingItems = computed(() => {
  const items = []
  
  // 1. 處理一般支出
  rawExpenses.value.forEach(e => {
    if (e.status !== '已處理') {
      items.push({
        id: `exp_${e.id}`, realId: e.id, type: 'expense',
        year_month: e.year_month, name: e.name, payer: e.payer_name || '未指定',
        category: e.category_name, amount: Number(e.amount), created_at: e.created_at
      })
    }
  })

  // 2. 處理保險
  const policyMap = {}
  policies.value.forEach(p => { policyMap[p.id] = p })
  
  rawInsurancePayments.value.forEach(ip => {
    if (ip.status !== '已轉') {
      const p = policyMap[ip.policy_id]
      if (p) {
        // 檢查是否已供滿
        const totalPeriods = p.total_years * 12
        const paidCount = policyPaidCounts.value[p.id] || 0
        
        // 如果已轉筆數 >= 總期數，代表已供滿，強制忽略此筆未轉紀錄
        if (paidCount >= totalPeriods) return

        const period = getPeriodNumber(p.start_date, ip.year_month)
        items.push({
          id: `ins_${ip.id}`, realId: ip.id, type: 'insurance',
          year_month: ip.year_month, name: `保險供款：${p.name} (第 ${period} 期)`, payer: p.holder_name || '家庭共用',
          category: '保險', amount: Number(p.monthly_average), created_at: ip.created_at
        })
      }
    }
  })
  
  return items.sort((a, b) => a.year_month.localeCompare(b.year_month))
})

// 轉換為統一的已辦格式
const allProcessedItems = computed(() => {
  const items = []
  rawExpenses.value.forEach(e => {
    if (e.status === '已處理') {
      items.push({
        id: `exp_${e.id}`, realId: e.id, type: 'expense',
        year_month: e.year_month, name: e.name, payer: e.payer_name || '未指定',
        amount: Number(e.amount)
      })
    }
  })

  const policyMap = {}
  policies.value.forEach(p => { policyMap[p.id] = p })
  rawInsurancePayments.value.forEach(ip => {
    if (ip.status === '已轉') {
      const p = policyMap[ip.policy_id]
      if (p) {
        const period = getPeriodNumber(p.start_date, ip.year_month)
        items.push({
          id: `ins_${ip.id}`, realId: ip.id, type: 'insurance',
          year_month: ip.year_month, name: `保險供款：${p.name} (第 ${period} 期)`, payer: p.holder_name || '家庭共用',
          amount: Number(p.monthly_average)
        })
      }
    }
  })
  return items.sort((a, b) => b.year_month.localeCompare(a.year_month))
})

const groupByMonth = (items) => {
  const groups = {}
  items.forEach(item => {
    const m = item.year_month || '未知月份'
    if (!groups[m]) groups[m] = { month: m, total: 0, items: [] }
    groups[m].items.push(item)
    groups[m].total += item.amount
  })
  return Object.values(groups)
}

const pendingGroups = computed(() => groupByMonth(allPendingItems.value).sort((a, b) => a.month.localeCompare(b.month)))
const processedGroups = computed(() => groupByMonth(allProcessedItems.value))

// 計算對帳資料 (月初餘額推算月末)
const reconcileData = computed(() => {
  const monthSet = new Set()
  rawIncomes.value.forEach(i => monthSet.add(i.year_month))
  rawExpenses.value.forEach(e => monthSet.add(e.year_month))
  rawInsurancePayments.value.forEach(ip => monthSet.add(ip.year_month))
  rawBalances.value.forEach(b => monthSet.add(b.year_month))
  
  const sortedMonths = Array.from(monthSet).filter(Boolean).sort()
  
  const result = []
  let lastCalculatedEnd = 0
  
  for (let i = 0; i < sortedMonths.length; i++) {
    const month = sortedMonths[i]
    
    const mInc = rawIncomes.value.filter(x => x.year_month === month).reduce((sum, x) => sum + Number(x.amount), 0)
    const mExp = rawExpenses.value.filter(x => x.year_month === month && x.status === '已處理').reduce((sum, x) => sum + Number(x.amount), 0)
    const policyMap = {}
    policies.value.forEach(p => { policyMap[p.id] = Number(p.monthly_average) })
    const mIns = rawInsurancePayments.value.filter(x => x.year_month === month && x.status === '已轉').reduce((sum, x) => sum + (policyMap[x.policy_id] || 0), 0)
    const totalExpense = mExp + mIns
    
    const balanceRecord = rawBalances.value.find(b => b.year_month === month)
    const actualStart = balanceRecord ? Number(balanceRecord.actual_balance) : null
    
    const baseStart = actualStart !== null ? actualStart : lastCalculatedEnd
    const calculatedEnd = baseStart + mInc - totalExpense
    
    const nextMonth = sortedMonths[i + 1]
    let nextActualStart = null
    if (nextMonth) {
      const nextRecord = rawBalances.value.find(b => b.year_month === nextMonth)
      if (nextRecord) nextActualStart = Number(nextRecord.actual_balance)
    }
    
    let diff = null
    if (nextActualStart !== null) {
      diff = nextActualStart - calculatedEnd
    }
    
    result.push({
      month,
      income: mInc,
      expense: totalExpense,
      actualStart,
      calculatedEnd,
      diff
    })
    
    lastCalculatedEnd = calculatedEnd
  }
  
  return result.reverse()
})

const openReconcileDialog = (month = '') => {
  const defaultMonth = month || new Date().toISOString().slice(0, 7)
  const existing = rawBalances.value.find(b => b.year_month === defaultMonth)
  
  reconcileForm.value = {
    year_month: defaultMonth,
    actual_balance: existing ? Number(existing.actual_balance) : 0
  }
  reconcileDialogVisible.value = true
}

const onReconcileMonthChange = (val) => {
  if (!val) return
  const existing = rawBalances.value.find(b => b.year_month === val)
  reconcileForm.value.actual_balance = existing ? Number(existing.actual_balance) : 0
}

const submitReconcile = async () => {
  if (!reconcileForm.value.year_month) return ElMessage.warning('請選擇月份')
  if (reconcileForm.value.actual_balance === null) return ElMessage.warning('請輸入金額')
  
  submittingReconcile.value = true
  try {
    const familyId = '00000000-0000-0000-0000-000000000001'
    const { error } = await supabase.from('monthly_balances').upsert({
      family_id: familyId,
      year_month: reconcileForm.value.year_month,
      actual_balance: reconcileForm.value.actual_balance
    }, { onConflict: 'family_id, year_month' })
    
    if (error) throw error
    ElMessage.success(`✅ ${reconcileForm.value.year_month} 月初結餘已更新`)
    reconcileDialogVisible.value = false
    fetchData()
  } catch (err) {
    ElMessage.error('儲存失敗：' + err.message)
  } finally {
    submittingReconcile.value = false
  }
}

// 🆕 自動補齊所有保單的歷史與當月繳費紀錄
const autoSyncInsurance = async () => {
  try {
    const [polRes, ipRes] = await Promise.all([
      supabase.from('insurance_policies').select('*'),
      supabase.from('insurance_payments').select('policy_id, year_month')
    ])
    
    if (polRes.error || !polRes.data) return

    const policiesList = polRes.data
    const existingPayments = ipRes.data || []
    
    // 建立一個 Set 來快速查找現有紀錄
    const existingSet = new Set(existingPayments.map(p => `${p.policy_id}_${p.year_month}`))
    
    const toInsert = []
    const now = new Date()
    const end = new Date(now.getFullYear(), now.getMonth(), 1)

    policiesList.forEach(p => {
      if (!p.start_date) return
      const start = new Date(p.start_date)
      let current = new Date(start.getFullYear(), start.getMonth(), 1)
      const maxPeriods = p.total_years * 12
      let count = 0

      while (current <= end && count < maxPeriods) {
        const yyyy = current.getFullYear()
        const mm = String(current.getMonth() + 1).padStart(2, '0')
        const ym = `${yyyy}-${mm}`
        
        if (!existingSet.has(`${p.id}_${ym}`)) {
          toInsert.push({
            policy_id: p.id,
            year_month: ym,
            status: '未轉'
          })
        }
        
        current.setMonth(current.getMonth() + 1)
        count++
      }
    })

    if (toInsert.length > 0) {
      const { error } = await supabase.from('insurance_payments').insert(toInsert)
      if (error) console.error('自動補齊保險待辦失敗', error)
      else console.log(`自動補齊了 ${toInsert.length} 筆保險待辦`)
    }
  } catch (err) {
    console.error('自動補齊保險邏輯錯誤', err)
  }
}

const fetchData = async () => {
  loading.value = true
  try {
    // 🆕 在抓取資料前，先自動補齊保險待辦
    await autoSyncInsurance()

    const [incRes, expRes, ipRes, polRes, mRes, cRes, balRes] = await Promise.all([
      supabase.from('incomes').select('*').order('year_month', { ascending: false }),
      supabase.from('expenses').select('*').order('year_month', { ascending: false }),
      supabase.from('insurance_payments').select('*'),
      supabase.from('insurance_policies').select('*'),
      supabase.from('members').select('*').order('created_at', { ascending: true }),
      supabase.from('expense_categories').select('*').order('created_at', { ascending: true }),
      supabase.from('monthly_balances').select('*')
    ])

    if (incRes.data) rawIncomes.value = incRes.data
    if (expRes.data) rawExpenses.value = expRes.data
    if (ipRes.data) rawInsurancePayments.value = ipRes.data
    if (polRes.data) policies.value = polRes.data
    if (mRes.data) members.value = mRes.data
    if (cRes.data) categories.value = cRes.data
    if (balRes.data) rawBalances.value = balRes.data
  } catch (error) {
    ElMessage.error('載入資料失敗')
  } finally {
    loading.value = false
  }
}

// 全選邏輯
const handleCheckAll = (val) => {
  if (val) {
    selectedItems.value = allPendingItems.value.map(i => i.id)
  } else {
    selectedItems.value = []
  }
}

// 批量處理
const batchProcess = async () => {
  if (selectedItems.value.length === 0) return
  try {
    await ElMessageBox.confirm(`確定要將選中的 ${selectedItems.value.length} 個項目標記為已辦嗎？`, '批量處理', { type: 'success' })
    processing.value = true
    const expenseIds = [], insuranceIds = []
    selectedItems.value.forEach(id => {
      if (id.startsWith('exp_')) expenseIds.push(id.replace('exp_', ''))
      if (id.startsWith('ins_')) insuranceIds.push(id.replace('ins_', ''))
    })

    const promises = []
    if (expenseIds.length > 0) promises.push(supabase.from('expenses').update({ status: '已處理' }).in('id', expenseIds))
    if (insuranceIds.length > 0) promises.push(supabase.from('insurance_payments').update({ status: '已轉' }).in('id', insuranceIds))

    await Promise.all(promises)
    ElMessage.success('✅ 已批量處理')
    selectedItems.value = []
    checkAll.value = false
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('處理失敗')
  } finally {
    processing.value = false
  }
}

// 單獨處理
const processSingle = async (item) => {
  try {
    processing.value = true
    if (item.type === 'expense') {
      await supabase.from('expenses').update({ status: '已處理' }).eq('id', item.realId)
    } else {
      await supabase.from('insurance_payments').update({ status: '已轉' }).eq('id', item.realId)
    }
    ElMessage.success('✅ 已完成')
    fetchData()
  } catch (err) {
    ElMessage.error('處理失敗')
  } finally {
    processing.value = false
  }
}

// 退回已辦
const cancelProcess = async (item) => {
  try {
    if (item.type === 'expense') {
      await supabase.from('expenses').update({ status: '未處理' }).eq('id', item.realId)
    } else {
      await supabase.from('insurance_payments').update({ status: '未轉' }).eq('id', item.realId)
    }
    ElMessage.success('已退回未辦')
    fetchData()
  } catch (err) {
    ElMessage.error('退回失敗')
  }
}

// 新增/編輯
const openAddDialog = (type) => {
  dialogType.value = type
  isEdit.value = false
  const defaultMember = members.value.length > 0 ? members.value[0].name : ''
  const defaultCategory = categories.value.length > 0 ? categories.value[0].name : ''
  form.value = { 
    id: null, 
    year_month: new Date().toISOString().slice(0, 7), 
    name: '', 
    amount: 1, 
    member_name: defaultMember, 
    category_name: defaultCategory, 
    status: '未處理' 
  }
  dialogVisible.value = true
}

const editRecord = (type, row) => {
  dialogType.value = type
  isEdit.value = true
  form.value = {
    id: row.id,
    year_month: row.year_month,
    name: row.name,
    amount: row.amount,
    member_name: type === 'expense' ? row.payer_name : row.member_name,
    category_name: row.category_name || '',
    status: row.status || '未處理'
  }
  dialogVisible.value = true
}

const deleteRecord = async (table, id) => {
  try {
    await ElMessageBox.confirm('確定要刪除這筆紀錄嗎？', '警告', { type: 'warning' })
    await supabase.from(table).delete().eq('id', id)
    ElMessage.success('已刪除')
    fetchData()
  } catch (err) {
    if (err !== 'cancel') ElMessage.error('刪除失敗')
  }
}

const submitForm = async () => {
  if (!form.value.name || form.value.amount <= 0 || !form.value.year_month) return ElMessage.warning('請填寫完整資訊')
  if (!form.value.member_name) return ElMessage.warning('請選擇對象')
  
  submitting.value = true
  const familyId = '00000000-0000-0000-0000-000000000001'

  if (dialogType.value === 'expense' && form.value.category_name) {
    const isNewCategory = !categories.value.some(c => c.name === form.value.category_name)
    if (isNewCategory) {
      await supabase.from('expense_categories').insert([{ family_id: familyId, name: form.value.category_name }])
    }
  }
  
  if (dialogType.value === 'expense') {
    const payload = {
      year_month: form.value.year_month, name: form.value.name, amount: form.value.amount,
      payer_name: form.value.member_name, category_name: form.value.category_name, status: form.value.status
    }
    if (isEdit.value) await supabase.from('expenses').update(payload).eq('id', form.value.id)
    else await supabase.from('expenses').insert([{ ...payload, family_id: familyId }])
    ElMessage.success(isEdit.value ? '✅ 支出已更新' : '✅ 支出已新增')
  } else {
    const payload = {
      year_month: form.value.year_month, name: form.value.name, amount: form.value.amount, member_name: form.value.member_name
    }
    if (isEdit.value) await supabase.from('incomes').update(payload).eq('id', form.value.id)
    else await supabase.from('incomes').insert([{ ...payload, family_id: familyId }])
    ElMessage.success(isEdit.value ? '✅ 收入已更新' : '✅ 收入已新增')
  }
  
  submitting.value = false
  dialogVisible.value = false
  fetchData()
}

// 匯入固定支出
const executeImport = async () => {
  if (!importMonth.value) return ElMessage.warning('請選擇月份')
  try {
    importing.value = true
    const familyId = '00000000-0000-0000-0000-000000000001'
    const [fixedRes, currentRes] = await Promise.all([
      supabase.from('fixed_expenses').select('*'),
      supabase.from('expenses').select('name').eq('year_month', importMonth.value)
    ])
    if (fixedRes.error) throw fixedRes.error
    if (!fixedRes.data || fixedRes.data.length === 0) return ElMessage.warning('尚未設定任何固定支出模板')

    const existingNames = currentRes.data.map(e => e.name)
    const toInsert = []
    fixedRes.data.forEach(tpl => {
      if (!existingNames.includes(tpl.name)) {
        toInsert.push({ family_id: familyId, year_month: importMonth.value, name: tpl.name, amount: tpl.amount, payer_name: tpl.payer_name, category_name: tpl.category_name, status: '未處理' })
      }
    })
    if (toInsert.length === 0) return ElMessage.info('該月份所有固定支出皆已匯入')

    await supabase.from('expenses').insert(toInsert)
    ElMessage.success(`✅ 成功匯入 ${toInsert.length} 筆固定支出至 ${importMonth.value}`)
    importDialogVisible.value = false
    fetchData()
  } catch (err) {
    ElMessage.error('匯入失敗：' + err.message)
  } finally {
    importing.value = false
  }
}

onMounted(() => fetchData())
</script>

<style scoped>
.settlement-container { width: 100%; }
.page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; flex-wrap: wrap; gap: 12px; }
.page-header h2 { margin: 0; color: #1e293b; font-size: 24px; font-weight: 700; }
.header-actions { display: flex; gap: 10px; flex-wrap: wrap; }

.main-card { border-radius: 20px; border: none; overflow: hidden; }
.tab-content { padding-top: 10px; }
.tool-bar { margin-bottom: 16px; display: flex; justify-content: flex-end; align-items: center; gap: 10px; }

/* 表格與折疊樣式 */
.table-wrapper { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.empty-state { padding: 40px 0; }

:deep(.el-collapse) { border: none; }
:deep(.el-collapse-item__header) {
  background-color: #F8FAFC;
  border-radius: 12px;
  padding: 0 16px;
  margin-bottom: 12px;
  border-bottom: none;
  font-size: 15px;
}
:deep(.el-collapse-item__wrap) { border-bottom: none; background-color: transparent; }
:deep(.el-collapse-item__content) { padding-bottom: 16px; }

.group-title { display: flex; justify-content: space-between; align-items: center; width: 100%; padding-right: 10px; }
.month-text { font-weight: 700; color: #334155; }
.month-total { font-size: 14px; font-family: monospace; font-weight: 600; }

.text-green { color: #10b981; }
.text-red { color: #ef4444; }
.text-blue { color: #3b82f6; }
.text-muted { color: #94a3b8; }
.font-bold { font-weight: 600; }
.text-sm { font-size: 13px; }

/* 對帳頁面專用 */
.reconcile-hint { background: #EEF2FF; color: #6366F1; padding: 12px 16px; border-radius: 10px; font-size: 14px; line-height: 1.6; }
.font-monospace { font-family: monospace; }
.editable-cell { cursor: pointer; padding: 4px 8px; border-radius: 6px; transition: background 0.2s; display: inline-block; }
.editable-cell:hover { background: #F1F5F9; }

@media (max-width: 768px) {
  .page-header { flex-direction: column; align-items: flex-start; }
  .header-actions { width: 100%; justify-content: space-between; }
  .header-actions .el-button { flex: 1; margin-left: 0 !important; }
  .header-actions .el-button + .el-button { margin-left: 8px !important; }
}
</style>

<!-- ═══ EOF ═══
F: AI-WA-FS/src/views/SettlementView.vue
V: 1794012000
W: ai-wa-fs-002
═══ -->~~~

<!-- === FILE END: ./src/views/SettlementView.vue === -->

<!-- === FILE START: ./vite.config.js === -->

## 📄 ./vite.config.js

~~~js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { VitePWA } from 'vite-plugin-pwa'
import path from 'path'

export default defineConfig({
  base: '/',
  plugins: [
    vue(),
    VitePWA({
      registerType: 'autoUpdate',
      includeAssets: ['favicon.ico', 'apple-touch-icon.png', 'masked-icon.svg'],
      manifest: {
        name: '家庭入帳 V3',
        short_name: '入帳 V3',
        description: '家庭財務與保險基金管理系統',
        theme_color: '#1e293b',
        background_color: '#f1f5f9',
        display: 'standalone',
        icons: [
          {
            src: '/1000125065.png',
            sizes: '512x512',
            type: 'image/png',
            purpose: 'any maskable'
          }
        ]
      }
    })
  ],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 3000,
    open: true
  }
})

/* ═══ EOF ═══
F: AI-WA-FS/vite.config.js
V: 1793973200
W: ai-wa-fs-002
═══ */~~~

<!-- === FILE END: ./vite.config.js === -->
