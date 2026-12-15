<template>
  <div class="friends-page">
    <div class="friends-container">
      <div class="container">

        <!-- ========== 顶部：本站信息 + 申请入口 ========== -->
        <div class="topbar">
          <div class="drawer" ref="drawerEl" :data-open="isOpen ? 'true' : 'false'">
            <button class="drawer__trigger" id="drawerTrigger" type="button"
                    :aria-expanded="isOpen ? 'true' : 'false'" aria-controls="drawerPanel"
                    @click="toggleDrawer">
              <span class="drawer__title">本站信息</span>
              <svg class="drawer__chevron" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                   stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M6 9l6 6 6-6"></path>
              </svg>
            </button>

            <div class="drawer__panel" id="drawerPanel" ref="panelEl" role="region" aria-label="本站友链信息"
                 :style="{ maxHeight: panelHeight + 'px' }">
              <div class="drawer__inner">
                <ul class="rows">
                  <li class="row">
                    <span class="row__label">名称</span>
                    <span class="row__value">{{ SITE.name }}</span>
                    <button class="copy-btn" type="button" :data-copied="copyState('name') === 'ok' ? 'true' : 'false'" @click="doCopy('name', SITE.name)">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                      <span>{{ copyLabel('name') }}</span>
                    </button>
                  </li>

                  <li class="row">
                    <span class="row__label">描述</span>
                    <span class="row__value">{{ SITE.desc }}</span>
                    <button class="copy-btn" type="button" :data-copied="copyState('desc') === 'ok' ? 'true' : 'false'" @click="doCopy('desc', SITE.desc)">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                      <span>{{ copyLabel('desc') }}</span>
                    </button>
                  </li>

                  <li class="row">
                    <span class="row__label">地址</span>
                    <span class="row__value">{{ SITE.url }}</span>
                    <button class="copy-btn" type="button" :data-copied="copyState('url') === 'ok' ? 'true' : 'false'" @click="doCopy('url', SITE.url)">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                      <span>{{ copyLabel('url') }}</span>
                    </button>
                  </li>

                  <li class="row">
                    <span class="row__label">头像</span>
                    <span class="row__value row__value--mono">{{ SITE.avatar }}</span>
                    <button class="copy-btn" type="button" :data-copied="copyState('avatar') === 'ok' ? 'true' : 'false'" @click="doCopy('avatar', SITE.avatar)">
                      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                      <span>{{ copyLabel('avatar') }}</span>
                    </button>
                  </li>
                </ul>

                <button class="copy-all" id="copyAll" type="button" :data-copied="copyState('all') === 'ok' ? 'true' : 'false'" @click="doCopy('all', ALL)">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                  <span>{{ copyLabel('all', '复制全部信息') }}</span>
                </button>
              </div>
            </div>
          </div>
          <a class="apply-link" href="#apply">申请友链</a>
        </div>

        <!-- ========== 友链列表（数据来自 Supabase，替换模板的彩色占位块） ========== -->
        <div v-if="friends.length > 0" class="friends-wrap">
          <a
            v-for="friend in friends"
            :key="friend.id"
            :href="friend.url"
            target="_blank"
            rel="noopener noreferrer"
            class="friend-item"
          >
            <img class="friend-avatar" :src="friend.avatar" :alt="friend.name" @error="onAvatarError">
            <div class="friend-info">
              <div class="friend-name">{{ friend.name }}</div>
              <div class="friend-desc">{{ friend.desc }}</div>
            </div>
          </a>
        </div>

        <div v-else class="empty-state">
          <p>暂无友链，敬请期待~</p>
        </div>

        <!-- ========== 申请友链 ========== -->
        <section class="apply" id="apply">
          <h3 class="apply__title">申请友链</h3>

          <ol class="steps">
            <li class="step">
              <span class="step__num">1</span>
              <h4 class="step__title">添加本站友链</h4>
              <p class="step__text">先在你的友链页加上本站信息，上方展开即可逐项复制。</p>
            </li>

            <li class="step">
              <span class="step__num">2</span>
              <h4 class="step__title">联系我提交</h4>
              <p class="step__text">复制下面的模板，填好自己的信息，通过下方「联系我」发送给站长即可。</p>

              <div class="tpl">
                <p class="tpl__line">站点名称：你的站点名称</p>
                <p class="tpl__line">站点描述：你的站点描述</p>
                <p class="tpl__line">站点链接：https://你的站点链接</p>
                <p class="tpl__line">头像链接：https://你的头像链接</p>
                <button class="copy-btn tpl__copy" type="button" :data-copied="copyState('tpl') === 'ok' ? 'true' : 'false'" @click="doCopy('tpl', TPL)">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"></rect><path d="M5 15V5a2 2 0 0 1 2-2h10"></path></svg>
                  <span>{{ copyLabel('tpl') }}</span>
                </button>
              </div>
            </li>

            <li class="step">
              <span class="step__num">3</span>
              <h4 class="step__title">等待审核</h4>
              <p class="step__text">确认信息无误后，会尽快把您的站点加到友链里。</p>
            </li>
          </ol>

          <div class="contact">
            <p class="contact__label">联系方式</p>
            <router-link class="contact-btn" to="/social">
              联系我
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"></path><path d="M13 6l6 6-6 6"></path></svg>
            </router-link>
          </div>

          <ul class="rules">
            <li><b>互换原则</b>：请先在你的友链页添加本站，确认后我会回加你的站点。</li>
            <li><b>链接维护</b>：长期无法访问或内容违规的友链会被移除。</li>
            <li><b>内容要求</b>：内容积极向上，不含违法违规内容。</li>
          </ul>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, nextTick, onMounted, onUnmounted } from 'vue'
import { useFriendsData } from '../utils/dataLoader.js'
import { storageUrl } from '../lib/supabase.js'

const { friends } = useFriendsData()

const SITE = {
  name: '晴宙',
  desc: '慢慢来，持续做，让技术落地',
  url: 'https://qingzhou.dpdns.org/',
  avatar: `${storageUrl}/avatar/avatar.jpg`
}
const ALL = `名称：${SITE.name}
描述：${SITE.desc}
地址：${SITE.url}
头像：${SITE.avatar}`
const TPL = `站点名称：你的站点名称
站点描述：你的站点描述
站点链接：https://你的站点链接
头像链接：https://你的头像链接`

// 头像加载失败占位
const onAvatarError = (e) => {
  e.target.src = 'data:image/svg+xml,' + encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 52 52"><rect fill="#e8edf2" width="52" height="52" rx="26"/><text x="26" y="32" text-anchor="middle" fill="#b8d4f0" font-size="20">?</text></svg>')
}

/* ---------- 抽屉 ---------- */
const drawerEl = ref(null)
const panelEl = ref(null)
const isOpen = ref(false)
const panelHeight = ref(0)

const panelMaxHeight = () => Math.min(panelEl.value?.scrollHeight || 0, window.innerHeight - 180)

async function setOpen(open) {
  isOpen.value = open
  if (open) {
    panelHeight.value = 0
    await nextTick()
    void panelEl.value?.offsetHeight
    panelHeight.value = panelMaxHeight()
  } else {
    panelHeight.value = 0
  }
}
const toggleDrawer = () => setOpen(!isOpen.value)

/* ---------- 复制 ---------- */
const copyStates = reactive({})
const copyTimers = {}
const copyState = (key) => copyStates[key] || ''
const copyLabel = (key, orig = '复制') => copyState(key) === 'ok' ? '已复制' : copyState(key) === 'fail' ? '复制失败' : orig

async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text)
    return true
  } catch (e) {
    const ta = document.createElement('textarea')
    ta.value = text
    ta.style.position = 'fixed'
    ta.style.opacity = '0'
    document.body.appendChild(ta)
    ta.select()
    const ok = document.execCommand('copy')
    document.body.removeChild(ta)
    return ok
  }
}
function flash(key, ok) {
  copyStates[key] = ok ? 'ok' : 'fail'
  clearTimeout(copyTimers[key])
  copyTimers[key] = setTimeout(() => { delete copyStates[key] }, 1600)
}
async function doCopy(key, text) {
  flash(key, await copyText(text))
}

/* ---------- 事件绑定（组件卸载时统一清理） ---------- */
let cleanups = []
const on = (target, type, fn, opts) => {
  target.addEventListener(type, fn, opts)
  cleanups.push(() => target.removeEventListener(type, fn, opts))
}

onMounted(() => {
  on(window, 'resize', () => { if (isOpen.value) panelHeight.value = panelMaxHeight() })

  let dragStartY = null
  on(panelEl.value, 'pointerdown', (e) => {
    if (!isOpen.value) return
    if (e.target.closest('button, a, input, textarea')) return
    dragStartY = e.clientY
  })
  on(panelEl.value, 'pointermove', (e) => {
    if (dragStartY === null) return
    if (dragStartY - e.clientY > 10) { dragStartY = null; setOpen(false) }
  })
  on(window, 'pointerup', () => { dragStartY = null })
  on(window, 'pointercancel', () => { dragStartY = null })

  let touchStartY = 0
  on(panelEl.value, 'touchstart', (e) => { touchStartY = e.touches[0].clientY }, { passive: true })
  on(panelEl.value, 'touchend', (e) => {
    if (!isOpen.value) return
    if (touchStartY - e.changedTouches[0].clientY > 10) setOpen(false)
  }, { passive: true })

  let anyTouchY = null
  on(document, 'touchstart', (e) => {
    if (!isOpen.value) return
    anyTouchY = e.touches[0].clientY
  }, { passive: true })
  on(document, 'touchmove', (e) => {
    if (anyTouchY === null) return
    if (anyTouchY - e.touches[0].clientY > 10) {
      anyTouchY = null
      if (e.cancelable) e.preventDefault()
      setOpen(false)
    }
  }, { passive: false })
  on(document, 'touchend', () => { anyTouchY = null }, { passive: true })
  on(document, 'touchcancel', () => { anyTouchY = null }, { passive: true })

  let anyMouseY = null
  on(document, 'pointerdown', (e) => {
    if (e.pointerType !== 'mouse' || !isOpen.value) return
    if (e.target.closest('button, a, input, textarea')) return
    anyMouseY = e.clientY
  })
  on(document, 'pointermove', (e) => {
    if (anyMouseY === null) return
    if (anyMouseY - e.clientY > 10) { anyMouseY = null; setOpen(false) }
  })
  on(window, 'pointerup', () => { anyMouseY = null })

  on(document, 'wheel', (e) => {
    if (isOpen.value && e.deltaY > 40) setOpen(false)
  }, { passive: true })

  on(document, 'keydown', (e) => { if (e.key === 'Escape') setOpen(false) })
  on(document, 'click', (e) => {
    if (isOpen.value && drawerEl.value && !drawerEl.value.contains(e.target)) setOpen(false)
  })
})

onUnmounted(() => {
  cleanups.forEach((f) => f())
  cleanups = []
  Object.values(copyTimers).forEach(clearTimeout)
})
</script>

<style scoped>
/* 全部引用原项目全局变量：亮/暗自动跟随 html.dark，与全站配色一致 */
.friends-page{
  --radius: 20px;
  --card-bg: var(--bg-card, #ffffff);
  --card-border: var(--border-color, #e0e0e0);
  --title-color: var(--text-primary, #1a1a1a);
  --text-color: var(--text-secondary, #666666);
  --hairline: var(--border-color, #e0e0e0);
  --hover: var(--card-gray, #f8f8f8);
  --ghost-border: var(--border-color, #e0e0e0);
  --accent-bg: var(--accent, #5e81f4);
  --accent-text: #ffffff;
  --success-color: var(--wechat-border, #52C41A);
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
}
*{ box-sizing: border-box; }

.friends-container{
  min-height: 100vh;
  padding: calc(var(--header-height, 70px) + 40px) 15px 60px;
}
.container{ max-width: 1200px; margin: 0 auto; }

/* ========== 顶部：本站信息 + 申请入口 ========== */
.topbar{
  max-width: 760px;
  margin: 0 auto;
  display: flex;
  align-items: stretch;
  gap: 12px;
}
.apply-link{
  flex: none;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 18px;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: var(--radius);
  color: var(--title-color);
  font-size: 13px;
  font-weight: 500;
  text-decoration: none;
  white-space: nowrap;
  transition: background .15s ease;
}
.apply-link:hover{ background: var(--hover); }

.drawer{
  position: relative;
  z-index: 2;
  flex: 1 1 auto;
  min-width: 0;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: var(--radius);
}
.drawer[data-open="true"]{
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0;
}
.drawer__trigger{
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  padding: 18px 24px;
  border: 0;
  border-radius: var(--radius);
  background: transparent;
  font-family: inherit;
  text-align: left;
  cursor: pointer;
  transition: background .15s ease;
}
.drawer__trigger:hover{ background: var(--hover); }
.drawer[data-open="true"] .drawer__trigger{
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0;
}
.drawer__title{
  flex: 1 1 auto;
  font-size: 15px;
  font-weight: 600;
  color: var(--title-color);
  letter-spacing: .2px;
}
.drawer__chevron{
  flex: none;
  width: 18px;
  height: 18px;
  color: var(--text-color);
  transition: transform .28s cubic-bezier(.4,0,.2,1);
}
.drawer[data-open="true"] .drawer__chevron{ transform: rotate(180deg); }

.drawer__panel{
  position: absolute;
  top: 100%;
  left: -1px;
  right: -1px;
  z-index: 3;
  max-height: 0;
  overflow: hidden;
  touch-action: none;
  overscroll-behavior: contain;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-top: 0;
  border-radius: 0 0 var(--radius) var(--radius);
  opacity: 0;
  pointer-events: none;
  transition: max-height .32s cubic-bezier(.4,0,.2,1), opacity .2s ease;
}
.drawer[data-open="true"] .drawer__panel{ opacity: 1; pointer-events: auto; }
.drawer__inner{ overflow: hidden; border-top: 1px solid var(--hairline); }

.rows{ list-style: none; margin: 0; padding: 4px 24px 0; }
.row{
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 0;
  border-bottom: 1px solid var(--hairline);
}
.row__label{
  flex: none;
  width: 52px;
  font-size: 12px;
  font-weight: 500;
  color: var(--text-color);
}
.row__value{
  flex: 1 1 auto;
  min-width: 0;
  font-size: 14px;
  line-height: 1.45;
  color: var(--title-color);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.row__value--mono{
  font-size: 12.5px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  color: var(--text-color);
  white-space: normal;
  word-break: break-all;
}
.copy-btn{
  flex: none;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 30px;
  padding: 0 12px;
  border: 1px solid var(--ghost-border);
  border-radius: 999px;
  background: transparent;
  font-family: inherit;
  font-size: 12px;
  color: var(--text-color);
  cursor: pointer;
  transition: background .15s ease, color .15s ease, border-color .15s ease;
}
.copy-btn:hover{ background: var(--hover); color: var(--title-color); }
.copy-btn:active{ transform: scale(.97); }
.copy-btn svg{ width: 12px; height: 12px; opacity: .7; }
.copy-btn[data-copied="true"]{
  color: var(--success-color);
  border-color: var(--success-color);
  background: rgba(82,196,26,.08);
}
.copy-all{
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: calc(100% - 48px);
  height: 44px;
  margin: 16px 24px 22px;
  border: 0;
  border-radius: 999px;
  background: var(--accent-bg);
  color: var(--accent-text);
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: opacity .15s ease, transform .15s ease, background .15s ease;
}
.copy-all:hover{ opacity: .88; }
.copy-all:active{ transform: scale(.99); }
.copy-all[data-copied="true"]{ background: var(--success-color); }
.copy-all svg{ width: 15px; height: 15px; }

/* ========== 友链列表 ========== */
.friends-wrap{
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(225px, 1fr));
  gap: 24px;
  margin-top: 24px;
}
.friend-item{
  width: 100%;
  max-width: 260px;
  height: 90px;
  margin: 0 auto;
  background: var(--card-bg);
  padding: 15px;
  border-radius: 40px;
  border: 1px solid var(--card-border);
  box-sizing: border-box;
  display: flex;
  align-items: center;
  gap: 15px;
  text-decoration: none;
  transition: transform .2s ease, box-shadow .2s ease;
}
.friend-item:hover{ transform: translateY(-2px); box-shadow: var(--shadow-sm, 0 2px 8px rgba(0,0,0,.08)); }
.friend-avatar{
  width: 52px;
  height: 52px;
  border-radius: 50%;
  flex-shrink: 0;
  background: #e8edf2;
  border: 2px solid #b8d4f0;
  margin-left: 2px;
}
.friend-info{ flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 5px; overflow: hidden; }
.friend-name{ font-size: 14px; color: var(--title-color); font-weight: 500; }
.friend-desc{
  width: 100%;
  font-size: 12px;
  color: var(--text-color);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  display: block;
}
.empty-state{ text-align: center; padding: 60px 0; color: var(--text-color); font-size: 14px; }

/* ========== 申请友链 ========== */
.apply{
  max-width: 760px;
  margin: 24px auto 0;
  scroll-margin-top: calc(var(--header-height, 70px) + 16px);
  padding: 26px 28px 22px;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: var(--radius);
}
.apply__title{
  margin: 0 0 22px;
  font-size: 15px;
  font-weight: 600;
  color: var(--title-color);
  letter-spacing: .2px;
}
.steps{ list-style: none; margin: 0; padding: 0; }
.step{ position: relative; padding: 0 0 24px 52px; }
.step:last-child{ padding-bottom: 0; }
.step:not(:last-child)::before{
  content: "";
  position: absolute;
  left: 14px;
  top: 40px;
  bottom: 6px;
  width: 1px;
  background: var(--hairline);
}
.step__num{
  position: absolute;
  left: 0;
  top: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: var(--accent-bg);
  color: var(--accent-text);
  font-size: 13px;
  font-weight: 600;
}
.step__title{ margin: 3px 0 6px; font-size: 14px; font-weight: 600; color: var(--title-color); }
.step__text{ margin: 0; font-size: 13px; line-height: 1.65; color: var(--text-color); }
.tpl{
  position: relative;
  margin-top: 12px;
  padding: 13px 86px 13px 16px;
  background: var(--hover);
  border-radius: 14px;
}
.tpl__line{ margin: 0; font-size: 13px; line-height: 1.9; color: var(--text-color); }
.tpl__copy{ position: absolute; top: 10px; right: 10px; }
.contact{ margin-top: 22px; }
.contact__label{
  margin: 0 0 10px;
  font-size: 13px;
  font-weight: 500;
  text-align: center;
  color: var(--title-color);
}
.contact-btn{
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  height: 46px;
  border-radius: 999px;
  background: var(--accent-bg);
  color: var(--accent-text);
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  transition: opacity .15s ease;
}
.contact-btn:hover{ opacity: .88; }
.contact-btn svg{ width: 15px; height: 15px; }
.rules{
  list-style: none;
  margin: 20px 0 0;
  padding: 16px 0 0;
  border-top: 1px solid var(--hairline);
}
.rules li{
  position: relative;
  padding-left: 14px;
  font-size: 12.5px;
  line-height: 1.7;
  color: var(--text-color);
}
.rules li + li{ margin-top: 7px; }
.rules li::before{
  content: "";
  position: absolute;
  left: 0;
  top: 8px;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--text-color);
  opacity: .45;
}
.rules b{ font-weight: 600; color: var(--title-color); }

/* ========== 响应式 ========== */
@media (max-width: 560px){
  .topbar{ gap: 10px; }
  .apply-link{ padding: 0 14px; font-size: 12.5px; }
  .apply{ padding: 22px 20px 18px; }
  .step{ padding-left: 44px; }
  .step:not(:last-child)::before{ left: 12px; }
  .step__num{ width: 26px; height: 26px; font-size: 12px; }
  .tpl{ padding: 12px 16px 12px 14px; }
  .tpl__copy{ position: static; margin-top: 10px; }
  .drawer__trigger{ padding: 16px 18px; }
  .drawer__title{ font-size: 14px; }
  .rows{ padding: 2px 18px 0; }
  .row{ gap: 10px; padding: 13px 0; }
  .row__label{ width: 44px; }
  .row__value{ font-size: 13.5px; }
  .row__value--mono{
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .copy-btn{ padding: 0 10px; }
  .copy-all{ width: calc(100% - 36px); margin: 14px 18px 18px; }
}
</style>
