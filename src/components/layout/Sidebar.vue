<template>
  <!-- 遮罩层 -->
  <div
    class="sidebar-overlay"
    :class="{ active: visible }"
    @click="$emit('close')"
  ></div>

  <!-- 侧边栏 -->
  <nav class="sidebar-nav" :class="{ active: visible }">
    <!-- 顶部：左主题、右关闭，均为圆形按钮 -->
    <div class="sidebar-top">
      <div class="sidebar-theme-toggle">
        <IconTheme :preference="themePreference" @toggle="handleThemeToggle" />
      </div>
      <button class="sidebar-close" aria-label="关闭菜单" @click="$emit('close')">
        <span class="close-line close-line-1"></span>
        <span class="close-line close-line-2"></span>
      </button>
    </div>

    <!-- 头像 + 站点名 -->
    <div class="sidebar-profile">
      <a href="/" class="sidebar-avatar-link" aria-label="回到首页" @click.prevent="handleAvatarClick">
        <img :src="siteInfo.avatar" :alt="siteInfo.name + '的头像'" class="sidebar-avatar" @error="onAvatarError">
      </a>
      <h3 class="sidebar-name">{{ siteInfo.name }}</h3>
    </div>

    <!-- 菜单：胶囊按钮，左侧指示条，均分满高 -->
    <div class="sidebar-content">
      <ul class="sidebar-list">
        <li class="sidebar-item" v-for="item in navItems" :key="item.name">
          <a
            href="javascript:void(0)"
            class="sidebar-link"
            :class="{ active: isActiveLink(item) }"
            @click="handleNavClick(item)"
          >
            <span class="indicator"></span>
            <span class="icon-badge">
              <IconHome v-if="item.icon === 'home'" />
              <IconArticle v-else-if="item.icon === 'article'" />
              <IconResource v-else-if="item.icon === 'resource'" />
              <IconAbout v-else-if="item.icon === 'about'" />
              <IconContact v-else-if="item.icon === 'contact'" />
              <IconLink v-else-if="item.icon === 'link'" />
            </span>
            <span class="label">{{ item.name }}</span>
          </a>
        </li>
      </ul>
    </div>

  </nav>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import IconTheme from '../icons/IconTheme.vue'
import IconHome from '../icons/IconHome.vue'
import IconArticle from '../icons/IconArticle.vue'
import IconResource from '../icons/IconResource.vue'
import IconAbout from '../icons/IconAbout.vue'
import IconContact from '../icons/IconContact.vue'
import IconLink from '../icons/IconLink.vue'
import { getThemeState, toggleTheme } from '../../utils/theme.js'
import { storageUrl } from '../../lib/supabase.js'

const route = useRoute()
const router = useRouter()

// 主题状态（传给 IconTheme 的光/暗图标）
const themePreference = ref('light')

// 网站信息数据
const siteInfo = {
  name: '晴宙',
  avatar: `${storageUrl}/avatar/avatar.jpg`
}

// 导航菜单数据（沿用项目原顺序）
const navItems = [
  { name: '首页', path: '/', icon: 'home' },
  { name: '文章', path: '/works', icon: 'article' },
  { name: '资源', path: '/resources', icon: 'resource' },
  { name: '关于', path: '/about', icon: 'about' },
  { name: '联系', path: '/social', icon: 'contact' },
  { name: '友链', path: '/friends', icon: 'link' }
]

// 判断链接是否激活
const isActiveLink = (item) => {
  if (item.hash) {
    return false
  }
  return route.path === item.path
}

// 处理导航点击
const handleNavClick = (item) => {
  emit('close')

  if (item.hash) {
    if (route.path !== item.path) {
      router.push(item.path)
      setTimeout(() => {
        scrollToSection(item.hash)
      }, 100)
    } else {
      scrollToSection(item.hash)
    }
  } else {
    if (route.path !== item.path) {
      router.push(item.path)
    } else {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      })
    }
  }
}

// 点击头像：回首页并关闭侧边栏
const handleAvatarClick = () => {
  emit('close')
  if (route.path !== '/') {
    router.push('/')
  } else {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

// 滚动到指定区域
const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId)
  if (element) {
    const headerHeight = 110
    const targetPosition = element.offsetTop - headerHeight
    window.scrollTo({
      top: targetPosition,
      behavior: 'smooth'
    })
  }
}

// 头像加载失败处理
const onAvatarError = (e) => {
  e.target.style.backgroundColor = '#cccccc'
}

// 主题切换：toggleTheme 返回当前主题字符串
const handleThemeToggle = () => {
  const newTheme = toggleTheme()
  themePreference.value = newTheme
}

defineProps({
  visible: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['close'])

onMounted(() => {
  const state = getThemeState()
  themePreference.value = state.theme
})
</script>

<style scoped>
.sidebar-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.45);
  z-index: 9998;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s ease;
}

.sidebar-overlay.active {
  opacity: 1;
  visibility: visible;
}

.sidebar-nav {
  position: fixed;
  top: 0;
  right: 0;
  width: 320px;
  max-width: 86vw;
  height: 100vh;
  height: 100dvh;
  background-color: var(--bg-primary);
  z-index: 9999;
  transform: translateX(100%);
  transition: transform 0.32s cubic-bezier(0.165, 0.84, 0.44, 1), background-color 0.3s ease;
  box-shadow: -8px 0 30px rgba(0, 0, 0, 0.12);
  border-radius: var(--radius-lg) 0 0 var(--radius-lg);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.sidebar-nav.active {
  transform: translateX(0);
}

/* 顶部圆钮区 */
.sidebar-top {
  position: relative;
  flex: 0 0 auto;
  height: 64px;
  padding: 14px 18px 0;
}

.sidebar-theme-toggle {
  position: absolute;
  top: 14px;
  left: 18px;
  z-index: 10;
  border-radius: 50%;
}

.sidebar-close {
  position: absolute;
  top: 14px;
  right: 18px;
  z-index: 10;
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 50%;
  background: var(--bg-secondary);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s ease;
}

.sidebar-close:hover {
  background: var(--border-color);
}

.close-line {
  position: absolute;
  width: 18px;
  height: 2px;
  background: var(--text-primary);
  transition: background 0.2s ease;
}

.close-line-1 { transform: rotate(45deg); }
.close-line-2 { transform: rotate(-45deg); }
.sidebar-close:hover .close-line { background: var(--accent); }

/* 头像 + 站点名 */
.sidebar-profile {
  flex: 0 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 4px 20px 8px;
}

.sidebar-avatar-link {
  display: flex;
  border-radius: 50%;
}

.sidebar-avatar {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  border: 4px solid #7f96d0;
  box-shadow: 0 0 22px rgba(127, 150, 208, 0.22);
  object-fit: cover;
  transition: transform 0.3s ease;
}

.sidebar-avatar:hover {
  transform: scale(1.05);
}

@media (max-width: 768px) {
  .sidebar-avatar { width: 126px; height: 126px; }
}

@media (max-width: 480px) {
  .sidebar-avatar { width: 101px; height: 101px; }
}

@media (max-width: 360px) {
  .sidebar-avatar { width: 79px; height: 79px; }
}

.sidebar-name {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--primary);
}

/* 菜单区：均分满高 */
.sidebar-content {
  flex: 1;
  min-height: 0;
  padding: 12px 18px 6px;
  overflow-y: auto;
}

.sidebar-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
  height: 100%;
}

.sidebar-item {
  position: relative;
  flex: 1 1 0;
  min-height: 44px;
  display: flex;
}

.sidebar-item:not(:last-child)::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 15%;
  right: 15%;
  height: 1px;
  background: var(--border-color);
  opacity: 0.6;
}

.sidebar-link {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  padding: 0 18px;
  border-radius: 999px;
  text-decoration: none;
  color: var(--text-primary);
  font-size: 1.05rem;
  font-weight: 500;
  transition: background-color 0.25s ease, color 0.25s ease;
}

/* 左侧指示条：从上到下展开 */
.indicator {
  position: absolute;
  left: 2px;
  top: 8%;
  bottom: 8%;
  width: 4px;
  border-radius: 4px;
  background: var(--accent);
  transform: scaleY(0);
  transform-origin: top;
  transition: transform 0.3s ease;
}

.sidebar-link:hover,
.sidebar-link.active {
  background-color: var(--bg-secondary);
  color: var(--accent);
}

.sidebar-link.active {
  font-weight: 600;
}

.sidebar-link:hover .indicator,
.sidebar-link.active .indicator {
  transform: scaleY(1);
}

/* 图标：去掉圆形底 */
.icon-badge {
  flex: 0 0 20px;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-secondary);
  transition: color 0.25s ease;
}

.sidebar-link:hover .icon-badge,
.sidebar-link.active .icon-badge {
  color: var(--accent);
}

.icon-badge :deep(svg) {
  width: 16px;
  height: 16px;
}

.label {
  line-height: 1;
}

.sidebar-footer {
  flex: 0 0 auto;
  padding: 12px 20px 20px;
  border-top: 1px solid var(--border-color);
  text-align: center;
}

.sidebar-footer p {
  margin: 0;
  font-size: 0.8rem;
  color: var(--text-muted);
}
</style>
