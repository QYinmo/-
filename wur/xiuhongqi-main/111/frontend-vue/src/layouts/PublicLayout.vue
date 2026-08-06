<script setup>
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { useAuthStore } from '@/stores/auth'

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()
const mobileNavVisible = ref(false)
const menuItems = [
  { path: '/', label: '首页' }, { path: '/video-contest', label: '视频大赛' },
  { path: '/emb-contest', label: '绣红旗大赛' }, { path: '/red-culture', label: '红旗文化' },
  { path: '/public-welfare', label: '公益纪实' }, { path: '/skill-teaching', label: '技艺教学' },
  { path: '/interaction', label: '互动交流' }, { path: '/contact', label: '联系我们' },
]
const activePath = computed(() => route.path)
const username = computed(() => authStore.user?.display_name || authStore.user?.username || '平台访客')
const showAdminEntry = computed(() => ['admin', 'moderator'].includes(authStore.user?.role))
function isActive(path) { return path === '/' ? activePath.value === '/' : activePath.value.startsWith(path) }
function navigateTo(path) { mobileNavVisible.value = false; router.push(path) }
function handleLogout() { authStore.logout(); mobileNavVisible.value = false; ElMessage.success('已退出登录'); router.push('/') }
</script>

<template>
  <div class="app-shell">
    <header class="shell-header">
      <div class="header-inner">
        <div class="brand" @click="navigateTo('/')"><span class="brand-seal">绣</span><div><strong>绣红旗</strong><small>红色文化与非遗展示平台</small></div></div>
        <nav class="shell-nav" aria-label="主导航">
          <button v-for="item in menuItems" :key="item.path" :class="{ active:isActive(item.path) }" @click="navigateTo(item.path)">{{ item.label }}</button>
        </nav>
        <div class="header-actions">
          <button v-if="showAdminEntry" @click="navigateTo('/admin')">后台</button>
          <button v-if="authStore.isLoggedIn" @click="navigateTo('/user')">{{ username }}</button>
          <button v-if="authStore.isLoggedIn" @click="handleLogout">退出</button>
          <button v-else class="login" @click="navigateTo('/login')">♙ 登录 / 注册</button>
        </div>
        <button class="mobile-toggle" aria-label="打开菜单" @click="mobileNavVisible=true"><span></span><span></span><span></span></button>
      </div>
    </header>

    <main class="shell-main"><router-view /></main>

    <footer class="shell-footer">
      <div class="footer-inner">
        <div class="footer-brand"><span class="brand-seal">绣</span><div><strong>绣红旗</strong><p>绣红旗红色文化与非遗展示平台</p><small>让红色文化与非遗技艺在新时代绽放光彩。</small></div></div>
        <div class="footer-links"><h3>快速导航</h3><div><button v-for="item in menuItems.slice(0,7)" :key="item.path" @click="navigateTo(item.path)">{{ item.label }}</button></div></div>
        <div class="footer-support"><h3>帮助支持</h3><button @click="navigateTo('/contact')">平台指南</button><button @click="navigateTo('/contact')">常见问题</button><button @click="navigateTo('/contact')">联系我们</button></div>
      </div>
      <p class="copyright">© 2025 绣红旗红色文化与非遗展示平台　版权所有　@ 旗芯数智（陕西）科技有限公司</p>
    </footer>

    <el-drawer v-model="mobileNavVisible" direction="rtl" :with-header="false" class="shell-mobile-drawer">
      <div class="drawer-brand"><span class="brand-seal">绣</span><strong>绣红旗</strong></div>
      <nav class="drawer-nav"><button v-for="item in menuItems" :key="item.path" :class="{ active:isActive(item.path) }" @click="navigateTo(item.path)">{{ item.label }}</button></nav>
      <div class="drawer-actions"><button v-if="showAdminEntry" @click="navigateTo('/admin')">进入后台</button><button v-if="authStore.isLoggedIn" @click="navigateTo('/user')">用户中心</button><button v-if="authStore.isLoggedIn" @click="handleLogout">退出登录</button><button v-else @click="navigateTo('/login')">登录 / 注册</button></div>
    </el-drawer>
  </div>
</template>

<style scoped lang="scss">
.app-shell{min-height:100vh;background:#f7f0e5}.shell-header{height:72px;position:relative;z-index:20;color:#fbe6b2;background:linear-gradient(90deg,#4b0303,#790907 48%,#430202);box-shadow:0 3px 14px rgba(45,0,0,.3)}
.header-inner,.footer-inner{width:min(1400px,calc(100% - 48px));height:100%;margin:auto;display:flex;align-items:center}.brand{display:flex;align-items:center;gap:11px;cursor:pointer;flex:0 0 auto}.brand-seal{display:grid;place-items:center;width:39px;height:39px;border:1px solid #d29b45;border-radius:50%;color:#f2c76f;font:700 20px serif}.brand strong{display:block;color:#f3cc7c;font:700 27px "STKaiti","KaiTi",serif;letter-spacing:.14em}.brand small{display:block;margin-top:2px;color:#e5c896;font-size:10px;letter-spacing:.14em}
.shell-nav{height:100%;margin-left:auto;display:flex;align-items:stretch}.shell-nav button,.header-actions button{position:relative;border:0;background:none;color:#f1d9ad;cursor:pointer;white-space:nowrap}.shell-nav button{padding:0 17px;font-size:14px}.shell-nav button::after{content:"";position:absolute;left:30%;right:30%;bottom:11px;height:2px;background:#e3b85e;transform:scaleX(0);transition:.2s}.shell-nav button:hover,.shell-nav button.active{color:#ffe296}.shell-nav button.active::after{transform:scaleX(1)}
.header-actions{display:flex;gap:7px;margin-left:15px}.header-actions button{padding:9px 12px;border:1px solid rgba(222,177,86,.5);border-radius:5px}.header-actions .login{background:linear-gradient(135deg,#f5d18a,#dfaa54);color:#68120d;font-weight:700}.mobile-toggle{display:none;margin-left:auto;border:0;background:none}.mobile-toggle span{display:block;width:25px;height:2px;margin:5px;background:#f5d18a}
.shell-main{min-height:60vh}.shell-footer{color:#f0d09a;background:linear-gradient(90deg,#510403,#7a0d08 50%,#4a0303);position:relative;overflow:hidden}.shell-footer::after{content:"";position:absolute;right:-30px;bottom:22px;width:370px;height:100px;opacity:.2;background:url('@/assets/home-hero-red-gold-v2.webp') 75% 67%/700px auto no-repeat}.footer-inner{height:auto;min-height:145px;gap:70px;padding:26px 0;position:relative;z-index:1}.footer-brand{display:flex;gap:15px;min-width:355px}.footer-brand .brand-seal{width:52px;height:52px}.footer-brand strong{font:700 32px "STKaiti","KaiTi",serif}.footer-brand p{margin:4px 0;font-size:14px}.footer-brand small{color:#c9a474}.footer-links{flex:1}.footer-inner h3{margin:0 0 12px;color:#f1c36d;font-size:15px}.footer-links>div{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.footer-inner button{padding:0;border:0;text-align:left;background:none;color:#ddbd8c;cursor:pointer}.footer-support{display:flex;min-width:110px;flex-direction:column;gap:8px}.copyright{position:relative;z-index:1;margin:0;padding:11px;text-align:center;border-top:1px solid rgba(225,177,84,.2);font-size:12px;color:#c9a475}
.drawer-brand{display:flex;align-items:center;gap:12px;color:#86150f;font:700 26px serif}.drawer-nav{display:flex;flex-direction:column;gap:5px;margin-top:25px}.drawer-nav button,.drawer-actions button{padding:13px 15px;border:0;border-radius:6px;background:#f8eee1;color:#64241c;text-align:left}.drawer-nav button.active{color:#fff4d9;background:#921a14}.drawer-actions{display:flex;flex-direction:column;gap:8px;margin-top:25px}
@media(max-width:1180px){.shell-nav button{padding:0 10px}.brand small{display:none}.header-actions button:not(.login){display:none}}
@media(max-width:900px){.shell-nav,.header-actions{display:none}.mobile-toggle{display:block}.header-inner{width:calc(100% - 28px)}.shell-header{height:62px}.footer-inner{width:calc(100% - 32px);flex-wrap:wrap;gap:25px}.footer-brand{min-width:100%}.footer-links{min-width:65%}}
@media(max-width:560px){.footer-links>div{grid-template-columns:repeat(2,1fr)}.footer-links,.footer-support{min-width:100%}.brand strong{font-size:23px}.copyright{padding:11px 20px;line-height:1.6}}
</style>
