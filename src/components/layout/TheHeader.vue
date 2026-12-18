<template>
  <header class="header" :class="{ scrolled: isScrolled }">
    <router-link to="/" class="logo">
      晴宙<span class="logo-dot"></span>
    </router-link>

    <!-- 导航栏居中胶囊公告：绝对定位，不占据 flex 空间 -->
    <AnnouncementBar class="header-notice" @open-modal="$emit('open-notice')" />
    
    <!-- 桌面端导航：切换按钮在导航选项左侧 -->
    <nav class="nav-links">
      <div class="nav-item theme-btn">
        <IconTheme :preference="themePreference" @toggle="handleThemeToggle" />
      </div>
      <a 
        v-for="link in navLinks" 
        :key="link.name"
        href="javascript:void(0)"
        class="nav-item nav-link"
        :class="{ active: isActiveLink(link) }"
        @click="handleNavClick(link)"
      >
        <IconHome v-if="link.icon === 'home'" />
        <IconArticle v-else-if="link.icon === 'article'" />
        <IconResource v-else-if="link.icon === 'resource'" />
        <IconLink v-else-if="link.icon === 'link'" />
        <span>{{ link.name }}</span>
      </a>

      <!-- 更多：下拉收纳 关于 / 轨迹 / 联系 -->
      <div class="more-wrap" ref="moreWrap">
        <button
          type="button"
          class="nav-item nav-link more-trigger"
          :class="{ active: isMoreActive, open: moreOpen }"
          :aria-expanded="moreOpen ? 'true' : 'false'"
          aria-haspopup="true"
          @click.stop="toggleMore"
        >
          <IconMore />
          <span>更多</span>
          <svg class="chev" viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9l6 6 6-6" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </button>

        <Transition name="dropdown">
          <div class="more-menu" v-show="moreOpen" role="menu">
            <a
              v-for="link in moreLinks"
              :key="link.name"
              href="javascript:void(0)"
              class="more-item"
              :class="{ active: route.path === link.path }"
              role="menuitem"
              @click="handleNavClick(link)"
            >
              <IconAbout v-if="link.icon === 'about'" />
              <IconTimeline v-else-if="link.icon === 'timeline'" />
              <IconContact v-else-if="link.icon === 'contact'" />
              <span>{{ link.name }}</span>
            </a>
          </div>
        </Transition>
      </div>
    </nav>
    
    <!-- 移动端：切换按钮在左，汉堡菜单在右 -->
    <div class="mobile-actions">
      <IconTheme :preference="themePreference" @toggle="handleThemeToggle" />
      <div class="mobile-toggle" @click="$emit('toggle-sidebar')">
        <IconHamburger :is-active="isSidebarOpen" />
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import IconHamburger from '../icons/IconHamburger.vue'
import IconTheme from '../icons/IconTheme.vue'
import IconHome from '../icons/IconHome.vue'
import IconArticle from '../icons/IconArticle.vue'
import IconResource from '../icons/IconResource.vue'
import IconAbout from '../icons/IconAbout.vue'
import IconContact from '../icons/IconContact.vue'
import IconLink from '../icons/IconLink.vue'
import IconMore from '../icons/IconMore.vue'
import IconTimeline from '../icons/IconTimeline.vue'
import AnnouncementBar from '../common/AnnouncementBar.vue'
import { getThemeState, toggleTheme } from '../../utils/theme.js'

const route = useRoute()
const router = useRouter()

// 主题状态
const themePreference = ref('auto')

// 一级导航（4 项）
const navLinks = [
  { name: '首页', path: '/', icon: 'home' },
  { name: '文章', path: '/works', icon: 'article' },
  { name: '资源', path: '/resources', icon: 'resource' },
  { name: '友链', path: '/friends', icon: 'link' }
]

// 更多下拉（二级）
const moreLinks = [
  { name: '关于', path: '/about', icon: 'about' },
  { name: '轨迹', path: '/timeline', icon: 'timeline' },
  { name: '联系', path: '/social', icon: 'contact' }
]
const morePaths = moreLinks.map(l => l.path)

// 下拉开合
const moreOpen = ref(false)
const moreWrap = ref(null)
const isMoreActive = computed(() => morePaths.includes(route.path))
const toggleMore = () => { moreOpen.value = !moreOpen.value }

// 点击外部 / Esc 关闭
const onDocClick = (e) => {
  if (moreWrap.value && !moreWrap.value.contains(e.target)) moreOpen.value = false
}
const onKeydown = (e) => {
  if (e.key === 'Escape') moreOpen.value = false
}

// 路由切换关闭下拉
watch(() => route.path, () => { moreOpen.value = false })

// 滚动状态
const isScrolled = ref(false)

// 侧边栏状态
defineProps({
  isSidebarOpen: {
    type: Boolean,
    default: false
  }
})

// 判断链接是否激活
const isActiveLink = (link) => {
  if (link.hash) {
    return false
  }
  return route.path === link.path
}

// 处理导航点击
const handleNavClick = (link) => {
  moreOpen.value = false
  if (link.hash) {
    if (route.path !== '/') {
      router.push('/')
      setTimeout(() => {
        scrollToSection(link.hash)
      }, 100)
    } else {
      scrollToSection(link.hash)
    }
  } else {
    if (route.path !== link.path) {
      router.push(link.path)
    }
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

// 滚动监听
const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

// 主题切换
const handleThemeToggle = () => {
  const state = toggleTheme()
  themePreference.value = state.preference
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  document.addEventListener('click', onDocClick)
  document.addEventListener('keydown', onKeydown)
  const state = getThemeState()
  themePreference.value = state.preference
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  document.removeEventListener('click', onDocClick)
  document.removeEventListener('keydown', onKeydown)
})

defineEmits(['toggle-sidebar', 'open-notice'])
</script>

<style scoped>
.header {
  position: fixed;
  top: calc(var(--notice-height) + 8px);
  left: clamp(12px, 3vw, 40px);
  right: clamp(12px, 3vw, 40px);
  height: calc(var(--header-height) - 8px);
  background: var(--header-bg);
  border: 1px solid var(--header-border);
  box-shadow: var(--shadow-md);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0 18px;
  border-radius: 999px;
  z-index: 999;
  transition: all var(--transition-normal);
}

.header.scrolled {
  background: var(--header-bg);
  box-shadow: var(--shadow-lg);
}

.logo {
  font-size: 1.45rem;
  font-weight: 600;
  letter-spacing: -1px;
  text-decoration: none;
  color: var(--primary);
  display: flex;
  align-items: center;
  flex-shrink: 0;
  position: relative;
  z-index: 1;
  white-space: nowrap;
  padding-left: 6px;
}

/* 胶囊公告：作为 flex 子项在 Logo 与导航间居中，收窄时自身收缩而非遮挡按钮 */
/* 用 :deep 穿透，因为 class 传给了子组件 AnnouncementBar 的根元素 */
:deep(.header-notice) {
  position: relative;
  margin-left: auto;
  margin-right: auto;
  flex: 0 1 250px;
  min-width: 0;
  width: auto;
  max-width: 250px;
  z-index: 0;
}

.logo-dot {
  width: 8px;
  height: 8px;
  background: var(--accent);
  border-radius: 50%;
  margin-left: 4px;
  margin-top: 4px;
  transition: var(--transition);
}

/* 导航链接容器 - 右侧：不套第二层胶囊，元素直接放在第一层大胶囊内 */
.nav-links {
  display: flex;
  align-items: center;
  gap: 1.1rem;
  position: relative;
  z-index: 1;
}

.nav-item {
  display: flex;
  align-items: center;
}

/* 主题切换：保持原来的裸图标，不加底色/圆底 */
.nav-item.theme-btn {
  display: flex;
  align-items: center;
  margin-right: 2px;
}

.nav-link {
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--text-secondary);
  position: relative;
  padding: 0.5rem 0;
  display: flex;
  align-items: center;
  gap: 6px;
  white-space: nowrap;
  background: none;
  border: none;
  cursor: pointer;
  font-family: inherit;
}

/* 图标统一尺寸，和文字对齐 */
.nav-link :deep(svg) {
  width: 17px;
  height: 17px;
  flex-shrink: 0;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--accent);
  border-radius: 2px;
  transition: width var(--transition-fast);
}

.nav-link:hover::after,
.nav-link.active::after,
.nav-link.open::after {
  width: 100%;
}

.nav-link.active {
  color: var(--accent);
}

/* —— 更多下拉 —— */
.more-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

/* 更多按钮右侧箭头：小巧，展开时旋转 180° */
.more-trigger .chev {
  width: 12px;
  height: 12px;
  margin-left: -2px;
  opacity: 0.7;
  transition: transform var(--transition-fast), opacity var(--transition-fast);
}
.more-trigger.open .chev {
  transform: rotate(180deg);
  opacity: 1;
}

/* 下拉动画：展开淡入，收起即时（避免快速连点时卡在半透明中间态） */
.dropdown-enter-active {
  transition: opacity 0.18s ease, transform 0.18s cubic-bezier(0.25, 0.9, 0.3, 1);
  transform-origin: top center;
}
.dropdown-enter-from {
  opacity: 0;
  transform: translateY(-8px) scale(0.96);
}
.dropdown-enter-to {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.more-menu {
  position: absolute;
  top: calc(100% + 18px);
  right: -24px;
  min-width: 116px;
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 8px;
  background: var(--header-bg);
  border: 1px solid var(--header-border);
  border-radius: 18px;
  box-shadow: var(--shadow-lg);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  z-index: 1000;
}

.more-item {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 9px 13px;
  border-radius: 12px;
  font-size: 0.84rem;
  font-weight: 500;
  color: var(--text-secondary);
  text-decoration: none;
  white-space: nowrap;
  transition: background-color var(--transition-fast), color var(--transition-fast), transform var(--transition-fast);
}

.more-item :deep(svg) {
  width: 15px;
  height: 15px;
  flex-shrink: 0;
}

.more-item:hover {
  background-color: var(--bg-secondary);
  color: var(--accent);
  transform: scale(1.02);
}

.more-item.active {
  color: var(--accent);
  background-color: var(--bg-secondary);
  font-weight: 600;
}

/* 移动端操作区 - 右侧 */
.mobile-actions {
  display: none;
  flex-direction: row;
  align-items: center;
  gap: 8px;
  position: relative;
  z-index: 1;
  flex-shrink: 0;
}

.mobile-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

@media (max-width: 768px) {
  .header {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr) auto;
    padding: 0 14px;
    gap: 8px;
  }

  /* 穿透到子组件根元素（scoped 无法直接命中子组件） */
  :deep(.header-notice) {
    margin: 0;
    width: 100%;
    max-width: none;
    min-width: 0;
    flex: 1 1 auto;
  }

  .nav-links {
    display: none;
  }

  .mobile-actions {
    display: flex;
    flex-direction: row;
    justify-self: end;
    flex-shrink: 0;
  }
}

@media (max-width: 520px) {
  .logo {
    font-size: 1.25rem;
  }
}
</style>
