<script setup>
import { reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import { loginApi, registerApi } from '@/api/auth'
import { useAuthStore } from '@/stores/auth'
import loginHero from '@/assets/page-login-hero.webp'

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()
const loading = ref(false)
const mode = ref('login')

const form = reactive({
  username: '',
  password: '',
  phone: '',
})

async function submit() {
  loading.value = true

  try {
    if (mode.value === 'login') {
      const result = await loginApi({
        username: form.username,
        password: form.password,
      })

      authStore.setAuth(result.data)
      ElMessage.success('登录成功')
      router.push(route.query.redirect || '/')
      return
    }

    await registerApi({
      username: form.username,
      password: form.password,
      phone: form.phone,
    })

    ElMessage.success('注册成功，请登录')
    mode.value = 'login'
    form.password = ''
  } catch (error) {
    ElMessage.error(error.message)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="login-shell">
    <div class="login-visual" :style="{ '--login-image': `url(${loginHero})` }">
      <div class="login-visual__copy">
        <span>数字文化家园</span>
        <h1>一针一线续写红色记忆</h1>
        <p>连接非遗技艺、公益行动与文化交流，记录每一次真诚的参与。</p>
      </div>
    </div>

    <el-card shadow="never" class="login-card">
      <div class="login-brand">绣红旗</div>
      <span class="login-kicker">{{ mode === 'login' ? 'WELCOME BACK' : 'JOIN US' }}</span>
      <h2 class="page-title">{{ mode === 'login' ? '欢迎回来' : '创建账号' }}</h2>
      <p class="page-desc">{{ mode === 'login' ? '登录后继续参与投稿、活动与文化交流。' : '加入平台，开启你的红色文化与非遗之旅。' }}</p>

      <el-form label-position="top" @submit.prevent="submit">
      <el-form-item label="用户名">
        <el-input v-model="form.username" placeholder="请输入用户名" />
      </el-form-item>

      <el-form-item label="密码">
        <el-input v-model="form.password" type="password" show-password placeholder="请输入密码" />
      </el-form-item>

      <el-form-item v-if="mode === 'register'" label="手机号">
        <el-input v-model="form.phone" placeholder="请输入手机号" />
      </el-form-item>

      <div class="login-actions">
        <el-button type="danger" :loading="loading" @click="submit">
          {{ mode === 'login' ? '立即登录' : '立即注册' }}
        </el-button>
        <el-button text @click="mode = mode === 'login' ? 'register' : 'login'">
          {{ mode === 'login' ? '没有账号，去注册' : '已有账号，去登录' }}
        </el-button>
      </div>
      </el-form>
    </el-card>
  </section>
</template>

<style scoped lang="scss">
.login-shell { min-height: 650px; display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(380px, .85fr); overflow: hidden; border: 1px solid rgba(186, 139, 66, .4); border-radius: 24px; background: #fffaf0; box-shadow: 0 22px 60px rgba(80, 5, 5, .16); }
.login-visual { position: relative; min-height: 650px; background: linear-gradient(90deg, rgba(55,0,0,.08), rgba(55,0,0,.2)), var(--login-image) center / cover; }
.login-visual::after { content: ''; position: absolute; inset: 0; background: linear-gradient(0deg, rgba(49,0,0,.86), transparent 56%); }
.login-visual__copy { position: absolute; z-index: 1; left: clamp(28px, 6vw, 72px); right: 40px; bottom: 54px; color: #fff5d7; }
.login-visual__copy span,.login-kicker { color: #d9ad62; font-size: 12px; letter-spacing: .22em; }
.login-visual__copy h1 { max-width: 560px; margin: 14px 0; font-family: 'STKaiti','KaiTi',serif; font-size: clamp(34px,4vw,58px); line-height: 1.22; }
.login-visual__copy p { max-width: 580px; margin: 0; color: rgba(255,245,215,.83); line-height: 1.9; }
.login-card { display: flex; align-items: center; border: 0; border-radius: 0; background: radial-gradient(circle at 100% 0,rgba(201,159,85,.13),transparent 32%),#fffaf0; }
.login-card :deep(.el-card__body) { width: min(430px, 100%); margin: auto; padding: 54px; }
.login-brand { margin-bottom: 40px; color: #8f0d0b; font-family: 'STKaiti','KaiTi',serif; font-size: 30px; font-weight: 700; letter-spacing: .15em; }
.page-title { margin: 10px 0 10px; color: #74100d; font-family: 'STKaiti','KaiTi',serif; font-size: 36px; }
.page-desc { margin: 0 0 30px; color: #766454; line-height: 1.8; }
.login-card :deep(.el-input__wrapper) { min-height: 46px; border-radius: 10px; box-shadow: 0 0 0 1px #dec9a9 inset; background: rgba(255,255,255,.72); }
.login-actions { display: flex; align-items: center; gap: 8px; margin-top: 10px; }
.login-actions :deep(.el-button:first-child) { min-width: 138px; height: 44px; border-color: #9f1813; background: linear-gradient(135deg,#aa211b,#750805); }
@media (max-width: 900px) { .login-shell { grid-template-columns: 1fr; } .login-visual { min-height: 300px; } .login-visual__copy { bottom: 30px; } .login-card :deep(.el-card__body) { padding: 40px 28px; } .login-brand { margin-bottom: 26px; } }
@media (max-width: 560px) { .login-shell { border-radius: 16px; } .login-visual { min-height: 240px; } .login-visual__copy p { display: none; } .login-visual__copy h1 { font-size: 30px; } .login-actions { align-items: stretch; flex-direction: column; } .login-actions :deep(.el-button) { width: 100%; margin: 0; } }
</style>
