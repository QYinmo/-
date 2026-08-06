<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { getHomeAnnouncementsApi, getHomeOverviewApi } from '@/api/home'
import { getSystemHealthApi } from '@/api/system'
import heroBackground from '@/assets/home-hero-red-gold-v2.webp'
import { useAuthStore } from '@/stores/auth'

const router = useRouter()
const authStore = useAuthStore()
const healthLoading = ref(false)
const backendHealthy = ref(false)
const backendTimestamp = ref('')
const overviewLoading = ref(false)
const overview = ref({ users: 0, culture: 0, welfare: 0, courses: 0, topics: 0 })
const latestUpdates = ref([])
const announcements = ref([])
const announcementDialogVisible = ref(false)
const selectedAnnouncement = ref(null)

const quickEntrances = [
  { icon: '★', title: '绣红旗大赛', desc: '传承非遗技艺，绣出信仰之美，参与赛事，展示绣艺风采', path: '/emb-contest', button: '进入大赛' },
  { icon: '▶', title: '视频大赛', desc: '用镜头记录红色故事，展现时代精神与文化力量', path: '/video-contest', button: '进入赛事' },
  { icon: '旗', title: '红旗文化', desc: '探寻红旗历史脉络，感悟红色文化底蕴', path: '/red-culture', button: '进入板块' },
  { icon: '爱', title: '公益纪实', desc: '记录公益足迹，传递爱与希望', path: '/public-welfare', button: '进入板块' },
  { icon: '艺', title: '技艺教学', desc: '非遗技艺在线教学，传承匠心，学以致用', path: '/skill-teaching', button: '进入板块' },
  { icon: '言', title: '互动交流', desc: '分享心得，交流经验，共建温暖文化社区', path: '/interaction', button: '进入板块' },
]

const statCards = computed(() => [
  { icon: '众', label: '注册用户', value: overview.value.users, hint: '凝聚热爱，汇聚力量', path: '/user' },
  { icon: '书', label: '文化内容', value: overview.value.culture, hint: '红色故事，非遗技艺', path: '/red-culture' },
  { icon: '心', label: '公益项目', value: overview.value.welfare, hint: '践行公益，传递温暖', path: '/public-welfare' },
  { icon: '学', label: '教学课程', value: overview.value.courses, hint: '非遗技艺，系统学习', path: '/skill-teaching' },
  { icon: '言', label: '社区话题', value: overview.value.topics, hint: '互动交流，思想共鸣', path: '/interaction' },
])

const values = [
  { icon: '城', title: '文化展示', desc: '深度挖掘红色文化与非遗技艺的时代价值，以数字化方式展现丰富内容。' },
  { icon: '奖', title: '活动运营', desc: '策划并运营各类主题赛事与文化活动，激发全民参与热情。' },
  { icon: '心', title: '公益连接', desc: '联动社会力量，开展公益项目，传递爱心与温暖。' },
]

function formatCategory(category) {
  return { culture: '红旗文化', welfare: '公益纪实', course: '技艺教学', topic: '互动交流' }[category] || '平台动态'
}
function getCategoryPath(category) {
  return { culture: '/red-culture', welfare: '/public-welfare', course: '/skill-teaching', topic: '/interaction' }[category] || '/'
}
function formatDate(value) {
  if (!value) return '暂无时间'
  return new Date(value).toLocaleDateString('zh-CN', { year: 'numeric', month: '2-digit', day: '2-digit' })
}
function navigateTo(path) { router.push(path) }
function openAnnouncement(item) { selectedAnnouncement.value = item; announcementDialogVisible.value = true }

async function loadSystemHealth() {
  healthLoading.value = true
  try {
    const result = await getSystemHealthApi()
    backendHealthy.value = result.status === 'healthy'
    backendTimestamp.value = result.timestamp || ''
  } catch {
    backendHealthy.value = false
    backendTimestamp.value = ''
  } finally { healthLoading.value = false }
}

async function loadData() {
  overviewLoading.value = true
  try {
    const [overviewResult, announcementsResult] = await Promise.all([getHomeOverviewApi(), getHomeAnnouncementsApi()])
    overview.value = overviewResult.data.overview
    latestUpdates.value = overviewResult.data.latest || []
    announcements.value = (announcementsResult.data || []).slice(0, 5)
  } catch {
    latestUpdates.value = []
    announcements.value = []
  } finally { overviewLoading.value = false }
}

let scrollObserver
function setupScrollReveal() {
  scrollObserver = new IntersectionObserver((entries) => entries.forEach((entry) => {
    if (entry.isIntersecting) { entry.target.classList.add('is-visible'); scrollObserver.unobserve(entry.target) }
  }), { threshold: 0.08 })
  document.querySelectorAll('.home-page > section').forEach((el) => scrollObserver.observe(el))
}

onMounted(() => { loadSystemHealth(); loadData(); setupScrollReveal() })
onBeforeUnmount(() => scrollObserver?.disconnect())
</script>

<template>
  <div class="home-page">
    <section class="hero">
      <img class="hero__background" :src="heroBackground" alt="" aria-hidden="true">
      <div class="hero__content">
        <p class="hero__eyebrow">传承红色基因 · 弘扬非遗技艺</p>
        <h1>让红色文化与非遗技艺，<br>在数字平台中被看见、被传播、被参与</h1>
        <p class="hero__desc">绣红旗红色文化与非遗展示平台，致力于红色文化传承、非物质文化遗产保护与传播，融合公益行动、赛事活动与数字化参与，连接历史与未来。</p>
        <div class="hero__actions">
          <button class="gold-button" @click="navigateTo('/emb-contest')">了解绣红旗大赛 <span>→</span></button>
          <button class="outline-button" @click="navigateTo('/red-culture')">走进红旗文化 <span>→</span></button>
        </div>
      </div>
    </section>

    <section class="stats-wrap">
      <el-skeleton :loading="overviewLoading" animated>
        <template #template><div class="stats-grid"><el-skeleton-item v-for="n in 5" :key="n" variant="rect" /></div></template>
        <div class="stats-grid">
          <article v-for="item in statCards" :key="item.label" class="stat" @click="navigateTo(item.path)">
            <span class="round-icon">{{ item.icon }}</span><div><strong>{{ Number(item.value || 0).toLocaleString() }}<small>+</small></strong><b>{{ item.label }}</b><p>{{ item.hint }}</p></div>
          </article>
        </div>
      </el-skeleton>
      <div class="platform-status">
        <span><i :class="{ online: backendHealthy }"></i>{{ healthLoading ? '正在连接平台服务' : backendHealthy ? '平台服务运行正常' : '平台服务持续更新中' }}</span>
        <span v-if="backendTimestamp">最近同步：{{ formatDate(backendTimestamp) }}</span>
        <button v-if="authStore.isLoggedIn" @click="navigateTo('/user')">欢迎回来，{{ authStore.user?.display_name || authStore.user?.username || '平台用户' }}　→</button>
        <button v-else @click="navigateTo('/login')">登录后参与投稿、留言与活动报名　→</button>
      </div>
    </section>

    <section class="content-section modules-section">
      <div class="ornate-title"><span></span><h2>核心功能板块</h2><span></span></div>
      <div class="module-grid">
        <article v-for="(item, index) in quickEntrances" :key="item.title" class="module-card" :class="`module-card--${index + 1}`" @click="navigateTo(item.path)">
          <span class="module-card__icon">{{ item.icon }}</span><h3>{{ item.title }}</h3><p>{{ item.desc }}</p><button>{{ item.button }}　→</button>
        </article>
      </div>
    </section>

    <section class="content-section info-grid">
      <article class="paper-panel">
        <header><h2><span>◆</span> 平台公告</h2><span class="panel-caption">平台通知</span></header>
        <div v-if="announcements.length" class="notice-list">
          <button v-for="item in announcements" :key="item.id" @click="openAnnouncement(item)"><span>{{ item.title }}</span><time>{{ formatDate(item.created_at) }}</time></button>
        </div>
        <el-empty v-else description="当前还没有公告内容" />
      </article>
      <article class="paper-panel">
        <header><h2><span>◆</span> 近期更新内容</h2><button @click="navigateTo('/red-culture')">更多更新 →</button></header>
        <div v-if="latestUpdates.length" class="update-list">
          <button v-for="item in latestUpdates.slice(0, 4)" :key="`${item.category}-${item.id}`" @click="navigateTo(getCategoryPath(item.category))">
            <span class="update-thumb">{{ formatCategory(item.category).slice(0, 1) }}</span><span><b>{{ item.title }}</b><small>{{ formatCategory(item.category) }} · 点击查看详情</small></span><time>{{ formatDate(item.created_at) }}</time>
          </button>
        </div>
        <el-empty v-else description="暂无最新动态" />
      </article>
    </section>

    <section class="content-section values-section">
      <div class="ornate-title"><span></span><h2>平台价值与表达方向</h2><span></span></div>
      <div class="values-grid">
        <article v-for="item in values" :key="item.title"><span class="value-icon">{{ item.icon }}</span><div><h3>{{ item.title }}</h3><p>{{ item.desc }}</p></div></article>
      </div>
    </section>

    <el-dialog v-model="announcementDialogVisible" :title="selectedAnnouncement?.title || '公告详情'" width="520px">
      <div v-if="selectedAnnouncement" class="announcement-detail"><time>{{ formatDate(selectedAnnouncement.created_at) }}</time><p>{{ selectedAnnouncement.content }}</p></div>
    </el-dialog>
  </div>
</template>

<style scoped lang="scss">
.home-page { color:#3e261e; background:#f7f0e5; }
.home-page > section:not(.hero) { opacity:0; transform:translateY(18px); transition:.6s ease; }
.home-page > section.is-visible { opacity:1; transform:none; }
.hero { min-height:460px; display:flex; align-items:center; position:relative; overflow:hidden; background:#7d0d09; }
.hero__background { position:absolute; inset:0; width:100%; height:100%; max-width:none; object-fit:cover; object-position:center; z-index:0; }
.hero::before { content:""; position:absolute; inset:0; z-index:1; background:linear-gradient(90deg,rgba(255,241,207,.74) 0%,rgba(255,238,198,.45) 42%,rgba(93,5,3,.05) 67%,rgba(66,2,2,.16) 100%); }
.hero::after { content:""; position:absolute; z-index:1; inset:auto 0 0; height:70px; background:linear-gradient(transparent,rgba(77,5,3,.28)); }
.hero__content { width:min(1260px,calc(100% - 64px)); margin:auto; padding:64px 0 86px; position:relative; z-index:2; }
.hero__eyebrow { color:#9a271e; font-weight:700; letter-spacing:.18em; }
.hero h1 { max-width:750px; margin:12px 0 20px; font:700 clamp(34px,4vw,57px)/1.38 "STKaiti","KaiTi",serif; color:#9d1c18; text-shadow:0 2px rgba(255,248,221,.5); }
.hero__desc { max-width:680px; margin:0; color:#684a3b; line-height:2; font-size:16px; }
.hero__actions { display:flex; gap:22px; margin-top:30px; }
.hero__actions button,.module-card button { border-radius:4px; padding:13px 25px; font-weight:700; cursor:pointer; transition:.2s; }
.gold-button { color:#fff8df; border:1px solid #a72018; background:linear-gradient(135deg,#b32118,#7d0e0b); box-shadow:0 8px 24px rgba(127,14,10,.25); }
.outline-button { color:#8d2119; border:1px solid #c7884f; background:rgba(255,246,224,.84); }
.hero__actions button:hover { transform:translateY(-2px); }
.stats-wrap { width:min(1320px,calc(100% - 64px)); margin:-38px auto 0; padding:17px 24px; position:relative; z-index:2; border:1px solid #ddbd8a; border-radius:12px; background:#fffaf1; box-shadow:0 9px 28px rgba(76,32,17,.13); }
.stats-grid { display:grid; grid-template-columns:repeat(5,1fr); }
.stat { min-width:0; display:flex; align-items:center; justify-content:center; gap:15px; padding:3px 20px; cursor:pointer; border-right:1px solid #e6d5bc; }
.stat:last-child { border:0; }.round-icon,.value-icon { display:grid; place-items:center; flex:0 0 50px; height:50px; border-radius:50%; color:#f8d994; background:#9d1513; border:2px solid #d4a959; font:700 19px serif; }
.stat strong { display:block; color:#a61c18; font:700 25px serif; }.stat strong small{font-size:14px}.stat b{display:block;font-size:14px;margin-top:2px}.stat p{margin:3px 0 0;color:#8e7969;font-size:12px;white-space:nowrap}
.platform-status{display:flex;align-items:center;justify-content:flex-end;gap:18px;margin:13px 4px -2px;padding-top:10px;border-top:1px solid #ead8bd;color:#856e5d;font-size:12px}.platform-status span:first-child{margin-right:auto}.platform-status i{display:inline-block;width:7px;height:7px;margin-right:7px;border-radius:50%;background:#b49676}.platform-status i.online{background:#3e8d50;box-shadow:0 0 0 3px rgba(62,141,80,.12)}.platform-status button{padding:0;border:0;background:none;color:#97221b;cursor:pointer}.panel-caption{color:#a5846b;font-size:12px}
.content-section { width:min(1320px,calc(100% - 64px)); margin:0 auto; padding-top:34px; }
.ornate-title { display:flex; align-items:center; justify-content:center; gap:22px; margin-bottom:24px; }.ornate-title span{width:100px;height:1px;background:linear-gradient(90deg,transparent,#c49253)}.ornate-title span:last-child{transform:scaleX(-1)}.ornate-title h2{margin:0;color:#941c18;font:700 28px "STKaiti","KaiTi",serif;letter-spacing:.12em}
.module-grid { display:grid; grid-template-columns:repeat(6,1fr); gap:14px; }
.module-card { min-height:280px; padding:23px 18px; display:flex; flex-direction:column; align-items:center; text-align:center; overflow:hidden; position:relative; color:#fff2d8; border:1px solid #b5743b; border-radius:8px; background:linear-gradient(150deg,rgba(99,7,4,.78),rgba(143,18,11,.93)),url('@/assets/home-hero-red-gold-v2.webp') center/900px auto; box-shadow:0 8px 18px rgba(69,25,15,.16); cursor:pointer; transition:.25s; }
.module-card:nth-child(even){background-position:70% center}.module-card--3{background:linear-gradient(150deg,#a45f26,#7e260d)}.module-card--5,.module-card--6{color:#6b3b24;background:linear-gradient(150deg,#fff9ea,#eee0c8)}.module-card:hover{transform:translateY(-5px);box-shadow:0 14px 28px rgba(69,25,15,.23)}
.module-card__icon { display:grid;place-items:center;width:60px;height:60px;border-radius:50%;border:2px solid #e7bd67;color:#f6d081;font:700 24px serif;background:rgba(67,5,3,.55)}.module-card--5 .module-card__icon,.module-card--6 .module-card__icon{color:#ad772d;background:#fff8e8}.module-card h3{margin:15px 0 10px;font:700 25px "STKaiti","KaiTi",serif}.module-card p{margin:0;line-height:1.75;font-size:13px;opacity:.9}.module-card button{margin-top:auto;padding:8px 19px;color:inherit;border:1px solid #d5a45c;background:rgba(255,242,205,.13)}
.info-grid { display:grid; grid-template-columns:.9fr 1.1fr; gap:20px; }.paper-panel{padding:18px 22px;border:1px solid #dfc59f;border-radius:9px;background:rgba(255,252,245,.9);box-shadow:0 5px 18px rgba(79,42,25,.07)}.paper-panel header{display:flex;align-items:center;justify-content:space-between;padding-bottom:12px;border-bottom:1px solid #ead8bd}.paper-panel h2{margin:0;color:#8e211b;font:700 22px serif}.paper-panel h2 span{font-size:13px}.paper-panel header button{border:0;background:none;color:#9c6140;cursor:pointer}
.notice-list button,.update-list button{width:100%;display:flex;align-items:center;gap:12px;padding:11px 4px;border:0;border-bottom:1px dashed #eadac5;background:none;text-align:left;cursor:pointer;color:#4f382c}.notice-list button::before{content:"";width:6px;height:6px;border-radius:50%;background:#a51e17;box-shadow:0 0 0 3px #f0dfca}.notice-list span,.update-list button>span:nth-child(2){flex:1;min-width:0}.notice-list time,.update-list time{color:#9b8878;font-size:12px}.update-thumb{display:grid;place-items:center;width:62px;height:42px;border-radius:5px;color:#f6d287;font-weight:700;background:linear-gradient(135deg,#a91d17,#6f0d09)}.update-list b,.update-list small{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.update-list small{margin-top:5px;color:#9c8877}
.values-section{padding-bottom:36px}.values-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.values-grid article{display:flex;align-items:center;gap:18px;padding:20px;border:1px solid #dec29b;border-radius:8px;background:#fffaf1}.values-grid h3{margin:0 0 8px;color:#69251f;font:700 22px serif}.values-grid p{margin:0;color:#786353;line-height:1.7;font-size:13px}.announcement-detail time{color:#9b806d}.announcement-detail p{white-space:pre-wrap;line-height:1.9}
@media(max-width:1100px){.module-grid{grid-template-columns:repeat(3,1fr)}.stats-grid{grid-template-columns:repeat(3,1fr)}.stat{border-bottom:1px solid #e6d5bc}.stat:nth-child(3){border-right:0}}
@media(max-width:767px){.hero{min-height:570px}.hero__background{object-position:62% center}.hero::before{background:linear-gradient(90deg,rgba(255,241,212,.88),rgba(255,238,207,.67),rgba(91,5,3,.14))}.hero__content{width:calc(100% - 36px);padding:54px 0 86px}.hero h1{font-size:34px}.hero__desc{font-size:14px}.hero__actions{flex-direction:column;align-items:stretch}.stats-wrap,.content-section{width:calc(100% - 24px)}.stats-grid{grid-template-columns:1fr}.stat{justify-content:flex-start;border-right:0;padding:12px}.platform-status{align-items:flex-start;flex-direction:column;gap:7px}.platform-status span:first-child{margin-right:0}.module-grid{grid-template-columns:repeat(2,1fr)}.module-card{min-height:250px}.info-grid,.values-grid{grid-template-columns:1fr}.paper-panel{padding:16px}.update-list time{display:none}}
@media(max-width:460px){.module-grid{grid-template-columns:1fr}.module-card{min-height:230px}.ornate-title h2{font-size:23px;white-space:nowrap}.ornate-title span{width:36px}.hero h1 br{display:none}}
</style>
