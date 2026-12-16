<template>
  <div class="social-page">
    <div class="social-container">
      <!-- 个人信息头 -->
      <div class="profile-card">
        <div class="profile-avatar">
          <img :src="siteInfo.avatar" :alt="siteInfo.name + '的头像'" @error="onAvatarError">
        </div>
        <h1 class="profile-name">{{ SITE.name }}</h1>
        <p class="profile-quote">{{ SITE.desc }}</p>
      </div>

      <!-- QQ 群卡片 -->
      <div class="group-card">
        <div class="group-badge">
          <IconQQ />
          <span>QQ 群</span>
        </div>
        <h2 class="group-name">友晴</h2>
        <p class="group-slogan">欢迎加入</p>

        <div class="qr-wrap">
          <img
            v-if="!qrFailed"
            :src="qrUrl"
            alt="友晴 QQ 群二维码"
            @error="onQrError"
          >
          <div class="qr-placeholder" v-else>
            <svg viewBox="0 0 1024 1024" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
              <path d="M322.4 480H221.6C134.7 480 64 409.3 64 322.4V221.6C64 134.7 134.7 64 221.6 64h100.9C409.3 64 480 134.7 480 221.6v100.9c0 86.8-70.7 157.5-157.6 157.5zM221.6 128c-51.6 0-93.6 42-93.6 93.6v100.9c0 51.6 42 93.6 93.6 93.6h100.9c51.6 0 93.6-42 93.6-93.6V221.6c0-51.6-42-93.6-93.6-93.6H221.6zM802.4 480H701.6C614.7 480 544 409.3 544 322.4V221.6C544 134.7 614.7 64 701.6 64h100.9C889.3 64 960 134.7 960 221.6v100.9c0 86.8-70.7 157.5-157.6 157.5zM701.6 128c-51.6 0-93.6 42-93.6 93.6v100.9c0 51.6 42 93.6 93.6 93.6h100.9c51.6 0 93.6-42 93.6-93.6V221.6c0-51.6-42-93.6-93.6-93.6H701.6zM322.4 960H221.6C134.7 960 64 889.3 64 802.4V701.6C64 614.7 134.7 544 221.6 544h100.9c86.9 0 157.6 70.7 157.6 157.6v100.9C480 889.3 409.3 960 322.4 960zM221.6 608c-51.6 0-93.6 42-93.6 93.6v100.9c0 51.6 42 93.6 93.6 93.6h100.9c51.6 0 93.6-42 93.6-93.6V701.6c0 51.6-42-93.6-93.6-93.6H221.6zM926 608H576c-17.7 0-32-14.3-32-32s14.3-32 32-32h350c17.7 0 32 14.3 32 32s-14.3 32-32 32zM606 959.5c-17.7 0-32-14.3-32-32v-230c0-17.7 14.3-32 32-32s32 14.3 32 32v230c0 17.7-14.3 32-32 32zM751 919.5c-17.7 0-32-14.3-32-32v-190c0-17.7 14.3-32 32-32s32 14.3 32 32v190c0 17.7-14.3 32-32 32zM896 940c-17.7 0-32-14.3-32-32V698c0-17.7 14.3-32 32-32s32 14.3 32 32v210c0 17.7-14.3 32-32 32z"/>
            </svg>
            <span>二维码待上传</span>
          </div>
        </div>

        <div class="number-row">
          <div class="big-capsule">
            <span class="group-number-text">{{ groupNumber }}</span>
            <button class="copy-ghost" @click="copyGroupNumber" aria-label="复制群号">
              <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <path d="M16 1H4c-1.1 0-2 .9-2 2v14h2V3h12V1zm3 4H8c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h11c1.1 0 2-.9 2-2V7c0-1.1-.9-2-2-2zm0 16H8V7h11v14z"/>
              </svg>
              {{ copied ? '已复制' : '复制' }}
            </button>
          </div>
        </div>
        <p class="group-tip">长按二维码识别，或复制群号到 QQ 搜索添加</p>
      </div>

      <!-- 邮箱备用 -->
      <a class="email-card" :href="`mailto:${SITE.email}`">
        <div class="email-icon">
          <IconEmail />
        </div>
        <div class="email-info">
          <div class="email-label">邮箱联系</div>
          <div class="email-addr">{{ SITE.email }}</div>
        </div>
        <span class="email-action">发邮件</span>
      </a>
    </div>

    <div class="copy-toast" :class="{ show: toastVisible }" role="status" aria-live="polite">
      {{ toastText }}
    </div>
  </div>
</template>

<script setup>
import { ref, onUnmounted } from 'vue'
import IconQQ from '../components/icons/IconQQ.vue'
import IconEmail from '../components/icons/IconEmail.vue'
import { storageUrl } from '../lib/supabase.js'

// 与项目其他页面保持一致的站点信息（描述取 AboutView 的签名）
const SITE = {
  name: '晴宙',
  desc: '慢慢来，持续做，让技术落地',
  email: 'ineffabl@outlook.com'
}
const groupNumber = '852637274'
const siteInfo = {
  name: SITE.name,
  avatar: `${storageUrl}/avatar/avatar.jpg`
}
// Storage 基础地址已含 /images，这里指向联系页实际使用的 QQ 群二维码
const qrUrl = `${storageUrl}/avatar/contact/qqgroup/qqgroup.jpg`

const qrFailed = ref(false)
const copied = ref(false)
const toastVisible = ref(false)
const toastText = ref('')
let toastTimer = null
let copiedTimer = null

const showToast = (message) => {
  toastText.value = message
  toastVisible.value = true
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastVisible.value = false
  }, 2000)
}

const copyGroupNumber = async () => {
  try {
    await navigator.clipboard.writeText(groupNumber)
  } catch (e) {
    const ta = document.createElement('textarea')
    ta.value = groupNumber
    document.body.appendChild(ta)
    ta.select()
    document.execCommand('copy')
    document.body.removeChild(ta)
  }
  copied.value = true
  if (copiedTimer) clearTimeout(copiedTimer)
  copiedTimer = setTimeout(() => {
    copied.value = false
  }, 2000)
  showToast('已复制群号：' + groupNumber)
}

const onAvatarError = (e) => {
  e.target.style.visibility = 'hidden'
}

const onQrError = () => {
  qrFailed.value = true
}

onUnmounted(() => {
  if (toastTimer) clearTimeout(toastTimer)
  if (copiedTimer) clearTimeout(copiedTimer)
})
</script>

<style scoped>
.social-page {
  padding: calc(var(--header-height, 70px) + 40px) 15px 60px;
}

.social-container {
  max-width: 560px;
  margin: 0 auto;
}

/* 个人信息头 */
.profile-card {
  text-align: center;
  padding: 30px 20px 24px;
  margin-bottom: 24px;
}

.profile-avatar {
  width: 140px;
  height: 140px;
  margin: 0 auto 14px;
  border-radius: 50%;
  overflow: hidden;
  border: 4px solid #7f96d0;
  box-shadow: 0 0 0 6px rgba(127, 150, 208, 0.22), 0 8px 24px var(--shadow-md);
  background: var(--bg-secondary);
}

.profile-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.profile-name {
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 0 0 6px;
}

.profile-quote {
  font-size: 0.9rem;
  color: var(--text-secondary);
  margin: 0;
}

/* QQ 群卡片 */
.group-card {
  text-align: center;
  margin-bottom: 24px;
}

.group-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.78rem;
  padding: 5px 14px;
  border-radius: 20px;
  background: rgba(var(--qq-rgb), 0.1);
  color: var(--qq-border);
  border: 1px solid rgba(var(--qq-rgb), 0.25);
  margin-bottom: 18px;
}

.group-badge :deep(svg) {
  width: 14px;
  height: 14px;
}

.group-name {
  font-size: 1.7rem;
  font-weight: 700;
  color: var(--text-primary);
  margin: 0 0 6px;
}

.group-slogan {
  font-size: 0.92rem;
  color: var(--text-secondary);
  margin: 0 0 24px;
}

.qr-wrap {
  width: 240px;
  height: 240px;
  margin: 0 auto 24px;
  border-radius: 40px;
  overflow: hidden;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  display: grid;
  place-items: center;
}

.qr-wrap img {
  grid-area: 1 / 1;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.qr-placeholder {
  grid-area: 1 / 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
  color: var(--text-muted);
  text-align: center;
}

.qr-placeholder svg {
  width: 92px;
  height: 92px;
  fill: currentColor;
  color: var(--accent);
  opacity: 0.45;
}

.qr-placeholder span {
  font-size: 0.8rem;
  letter-spacing: 0.5px;
}

.number-row {
  display: flex;
  align-items: center;
  justify-content: center;
}

.big-capsule {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 6px 8px 6px 20px;
  border-radius: 999px;
  background: rgba(var(--accent-rgb), 0.08);
  border: 1px solid rgba(var(--accent-rgb), 0.22);
}

.group-number-text {
  font-size: 0.98rem;
  font-weight: 600;
  color: var(--accent);
  letter-spacing: 1.5px;
}

.copy-ghost {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 6px 14px;
  border-radius: 999px;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  font-size: 0.85rem;
  cursor: pointer;
  transition: color 0.2s ease, background 0.2s ease;
}

.copy-ghost:hover {
  color: var(--accent);
  background: rgba(var(--accent-rgb), 0.12);
}

.copy-ghost svg {
  width: 14px;
  height: 14px;
  fill: currentColor;
}

.copy-ghost:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.group-tip {
  font-size: 0.78rem;
  color: var(--text-muted);
  margin-top: 16px;
}

/* 邮箱备用 */
.email-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  background: transparent;
  border: 1px solid var(--border-color);
  border-radius: 16px;
  text-decoration: none;
  color: inherit;
  cursor: pointer;
  transition: border-color 0.2s ease;
}

.email-card:hover {
  border-color: var(--email-border);
}

.email-card:active {
  transform: scale(1.02);
}

.email-card:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.email-icon {
  width: 34px;
  height: 34px;
  flex-shrink: 0;
  border-radius: 9px;
  display: grid;
  place-items: center;
  color: var(--email-border);
  background: rgba(var(--email-rgb), 0.08);
}

.email-icon :deep(svg) {
  width: 1.15rem;
  height: 1.15rem;
}

.email-info {
  flex: 1;
  min-width: 0;
}

.email-label {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.email-addr {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-secondary);
}

.email-action {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  font-size: 0.75rem;
  color: var(--text-muted);
  transition: color 0.2s ease;
}

.email-action::after {
  content: '›';
  margin-left: 3px;
  font-size: 0.95rem;
  line-height: 1;
}

.email-card:hover .email-action {
  color: var(--email-border);
}

/* 复制提示：放到导航栏下方，避开 fixed header */
.copy-toast {
  position: fixed;
  top: calc(var(--header-height, 70px) + 16px);
  left: 50%;
  transform: translateX(-50%) translateY(-14px);
  background: var(--bg-card);
  color: var(--text-primary);
  padding: 9px 18px;
  border: 1px solid var(--border-color);
  border-radius: 999px;
  font-size: 0.85rem;
  z-index: 100000;
  box-shadow: var(--shadow-md);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.25s ease, transform 0.25s ease, visibility 0.25s;
  max-width: calc(100% - 140px);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.copy-toast.show {
  opacity: 1;
  visibility: visible;
  transform: translateX(-50%) translateY(0);
}

@media (max-width: 768px) {
  .profile-avatar { width: 126px; height: 126px; }
}

@media (max-width: 480px) {
  .profile-avatar { width: 101px; height: 101px; }
  .qr-wrap { width: 200px; height: 200px; }
  .group-name { font-size: 1.4rem; }
}

@media (max-width: 360px) {
  .profile-avatar { width: 79px; height: 79px; }
}
</style>
