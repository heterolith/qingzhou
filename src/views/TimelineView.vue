<template>
  <div class="timeline-page">
    <div class="wrap">
      <header class="hero">
        <h1>轨迹</h1>
        <p>从第一版上线到现在，本站走过的每一步。</p>
      </header>

      <div class="tl">
        <article
          v-for="it in data"
          :key="it.date + it.title"
          class="entry"
          :class="[it.type, { key: it.key, active: activeIndex === it.date + it.title || hoverIndex === it.date + it.title }]"
          @mouseenter="onEnter(it.date + it.title)"
          @mouseleave="onLeave"
          @click="toggle(it.date + it.title)"
        >
          <span class="badge" v-html="icon(it.type)"></span>
          <div class="card">
            <div class="meta-top">
              <span class="date">{{ it.date }}</span>
              <span class="kind" v-html="icon(it.type) + '<span>' + (it.label || label[it.type]) + '</span>'"></span>
            </div>
            <div class="chead">
              <h2>{{ it.title }}</h2>
              <div class="source" v-html="gridIcon + '<span>' + it.source + '</span>'"></div>
            </div>
            <p class="desc">{{ it.desc }}</p>
          </div>
        </article>
      </div>

      <footer class="foot">
        <a :href="`mailto:${email}`">邮箱</a>
        <a :href="github" target="_blank" rel="noopener">GitHub</a>
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const email = 'ineffabl@outlook.com'
const github = 'https://github.com/heterolith'

const activeIndex = ref('')
const hoverIndex = ref('')

// 仅在支持悬停的设备上启用，避免触屏误触发后效果粘连
const canHover = typeof window !== 'undefined' && window.matchMedia('(hover: hover) and (pointer: fine)').matches
const onEnter = (id) => { if (canHover) hoverIndex.value = id }
const onLeave = () => { if (canHover) hoverIndex.value = '' }

const S = 'fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"'
const ICON = {
  origin: `<svg viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="4.68"/></svg>`,
  major: `<svg viewBox="0 0 24 24" ${S}><circle class="ring" cx="12" cy="12" r="9"/><path d="M12 16.2V8.1"/><path d="M8.6 11.5 12 8.1l3.4 3.4"/><path class="brk" d="M1.24 7.65A11.6 11.6 0 0 0 1.24 16.35"/><path class="brk" d="M22.76 7.65A11.6 11.6 0 0 1 22.76 16.35"/><path class="brk2" d="M-0.24 7.06A13.2 13.2 0 0 0 -0.24 16.94"/><path class="brk2" d="M24.24 7.06A13.2 13.2 0 0 1 24.24 16.94"/></svg>`,
  added: `<svg viewBox="0 0 24 24" ${S}><circle class="ring" cx="12" cy="12" r="9"/><path d="M8.2 12h7.6"/><path d="M12 8.2v7.6"/></svg>`,
  update: `<svg viewBox="0 0 24 24" ${S}><circle class="ring" cx="12" cy="12" r="9"/><g transform="translate(12 12) scale(0.6) translate(-12 -12)" stroke-width="2.92"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/><path d="M8 16H3v5"/></g></svg>`,
  study: `<svg viewBox="0 0 24 24" fill="none"><circle class="ring" cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.75"/><g transform="translate(12 12) scale(0.0148) translate(-512 -512)" fill="currentColor"><path d="M512 611.88c-27.16 0-54.28-6.04-79.04-18.12l-333.2-162.56C75.24 419.24 60 395 60 368s15.24-51.24 39.76-63.2l333.2-162.56c49.48-24.16 108.6-24.16 158.08 0l333.2 162.56c24.52 11.96 39.76 36.2 39.76 63.2s-15.24 51.24-39.76 63.2l-333.2 162.56c-24.76 12.08-51.88 18.12-79.04 18.12zM134.4 368l330.12 161.08c29.72 14.52 65.2 14.52 94.96 0L889.6 368l-330.12-161.08c-29.72-14.52-65.2-14.52-94.96 0L134.4 368z"/><path d="M512 899.88c-25 0-50-5.44-72.8-16.36l-128-61.32C254.96 795.24 220 740.8 220 680.08V480a36 36 0 0 1 72 0v200.08c0 32.76 19.28 62.32 50.32 77.2l128 61.32c26.12 12.52 57.28 12.52 83.4 0l128-61.32c31.04-14.88 50.32-44.44 50.32-77.2V480a36 36 0 0 1 72 0v200.08c0 60.72-34.96 115.2-91.2 142.12l-128 61.32c-22.8 10.92-47.8 16.36-72.8 16.36zM928 740a36 36 0 0 1-36-36V368a36 36 0 0 1 72 0v336a36 36 0 0 1-36 36z"/></g></svg>`,
  search: `<svg viewBox="0 0 24 24" ${S}><circle class="ring" cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="4.8"/><path d="M15.4 15.4 17.4 17.4"/></svg>`,
  polish: `<svg viewBox="0 0 24 24" ${S}><circle class="ring" cx="12" cy="12" r="9"/><path d="M8.3 12.3l2.4 2.4 4.9-5.1"/></svg>`
}
const label = { origin: '起点', major: '版本大更新', added: '新增', update: '更新', polish: '优化', study: '学习', search: '找方向' }
const gridIcon = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="4" width="18" height="16" rx="3"/><path d="M3 9h18M9 9v11"/></svg>`

const data = [
  { date: '2026.12', type: 'polish', label: '更新', key: true, title: '首次更新', source: '本站·v2', desc: '新增友链、本站信息一键复制，手机端侧边栏重写，首页布局重排，顺手修掉一批小问题。' },
  { date: '2026.05', type: 'major', key: true, title: '全新版本正式上线', source: '本站·v2', desc: '5 月 17 日部署，推倒重来，也是第一次把 GitHub、Cloudflare、Supabase 接成一条线。' },
  { date: '2026.04', type: 'study', title: '11 个月，啃完地基', source: '自学', desc: '前端、数据库、部署，一样一样单独跑通，但还没连起来。' },
  { date: '2025', type: 'study', title: '研究各个平台', source: '选型', desc: '横向比了静态托管、CDN、数据库，最后定在 GitHub + Cloudflare + Supabase。' },
  { date: '2024', type: 'search', title: '一整年，在找「标准」', source: '参照', desc: '只看不动手：域名怎么取，一个像样的网站该长什么样。' },
  { date: '2023', type: 'origin', key: true, title: '第一次上线', source: '本站·v1', desc: '平台包办一切，我只管往里写内容。' }
]

const icon = (t) => ICON[t] || ICON.update
const toggle = (id) => {
  activeIndex.value = activeIndex.value === id ? '' : id
}
</script>

<style scoped>
.timeline-page {
  --p-bg: var(--bg-primary);
  --p-surface: var(--bg-card);
  --p-text: var(--text-primary);
  --p-muted: var(--text-muted);
  --p-line: var(--border-color);
  --p-tint: var(--bg-secondary);
  --p-accent: var(--accent);
  --p-font: "Kaiti SC", "STKaiti", "KaiTi", "楷体", serif;
  box-sizing: border-box;
  min-height: 100vh;
  padding-top: calc(var(--header-height, 70px) + 30px);
  background: var(--p-bg);
  color: var(--p-text);
  font-family: var(--p-font);
  font-size: 15.5px;
  line-height: 1.85;
  -webkit-font-smoothing: antialiased;
}
.timeline-page *, .timeline-page *::before, .timeline-page *::after { box-sizing: border-box; }
.timeline-page h1, .timeline-page h2, .timeline-page b { font-family: var(--p-font); font-weight: 400; }
.timeline-page p { margin: 0; }
.timeline-page a { color: inherit; text-decoration: none; }

.wrap { max-width: 760px; margin: 0 auto; padding: 0 28px 22vh; }

.hero { padding: 32px 0 30px; text-align: center; }
.hero h1 { font-size: clamp(31px, 4.2vw, 42px); letter-spacing: .06em; -webkit-text-stroke: .3px var(--p-text); }
.hero p { margin: 14px auto 0; color: var(--p-muted); font-size: 15px; letter-spacing: .04em; }

/* —— 轨迹时间线 —— */
.tl {
  --t-card: var(--bg-card);
  --t-line: var(--border-color);
  --t-text: var(--text-primary);
  --t-sub: var(--text-muted);
  --t-pill: var(--bg-secondary);
  --t-ico: var(--text-secondary);
  --pad: 20px; --badge-left: 21px; --shift: 6px; --badge: 36px; --gap: 9px;
  --ring: calc(1.75 / 24 * var(--badge) * 1.3333);
  max-width: 660px; margin: 0 auto; padding: 0 var(--pad); position: relative;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
}

.entry { position: relative; padding-left: calc(var(--badge-left) + var(--badge) + var(--gap)); padding-bottom: 26px; cursor: pointer; -webkit-user-select: none; user-select: none; outline: none; -webkit-tap-highlight-color: transparent; }
.entry:last-child { padding-bottom: 0; }
.entry { --d: var(--badge); --inset: 0px; }
.entry:not(:first-child):not(:last-child) { --d: calc(var(--badge) * 0.8); --inset: calc(var(--badge) * 0.1); }
.entry:not(:first-child):not(:last-child) .badge { transform: scale(.8); }

.entry::after {
  content: ""; position: absolute;
  left: calc(var(--badge-left) - var(--shift) + var(--badge) / 2);
  transform: translateX(-50%);
  top: calc(14px + var(--inset) + var(--d) + 10px);
  bottom: calc(-4px - var(--inset));
  width: calc(1.75 / 24 * var(--badge) * 0.727);
  border-radius: 999px; background: var(--t-line);
}
.entry:last-child::after { display: none; }

.badge {
  position: absolute; left: calc(var(--badge-left) - var(--shift)); top: 14px;
  width: var(--badge); height: var(--badge); border-radius: 50%;
  background: var(--t-pill); border: 0; display: flex; align-items: center; justify-content: center;
  color: var(--t-ico); z-index: 2; transform-origin: center; transition: transform .22s ease;
}
.badge :deep(svg) { width: 100%; height: 100%; display: block; transform: scale(1.3333); overflow: visible; }
.badge :deep(svg) .brk { transition: opacity .18s ease; stroke-width: 1.6; stroke: var(--t-ico); }
.badge :deep(svg) .brk2 { stroke-width: 1.6; stroke: var(--t-ico); opacity: 0; transform: scale(.9); transform-origin: 12px 12px; transition: opacity .22s ease, transform .26s cubic-bezier(.25,.9,.3,1), stroke .22s ease; }
.entry.active :deep(.badge svg .brk2) { opacity: 1; transform: scale(1); stroke: var(--t-text); }
.entry.origin .badge { background: transparent; }
.entry.active :deep(.badge svg .brk) { opacity: 0; }
.entry:not(:first-child):not(:last-child) :deep(.badge svg .ring) { stroke: var(--t-sub); }
.entry:not(:first-child):not(:last-child).active :deep(.badge svg .ring) { opacity: 0; }
.badge :deep(svg) .ringf { fill: var(--t-sub); }
.entry.active :deep(.badge svg .ringf) { opacity: 0; }

.entry:first-child .badge::before,
.entry:last-child .badge::before {
  content: ""; position: absolute; pointer-events: none;
  inset: calc(-1.5 * var(--ring) - 3px); border-radius: 50%;
  border: var(--ring) solid var(--t-sub); transition: border-color .22s ease;
}
.entry:first-child .badge, .entry:last-child .badge { transform: scale(.8); }
.entry:first-child.active .badge::before, .entry:last-child.active .badge::before { border-color: var(--t-text); }
.entry:first-child::after { top: calc(14px + var(--badge) / 2 + 0.8 * (var(--badge) / 2 + 1.5 * var(--ring) + 3px) - 0.5px); }
.entry:nth-last-child(2)::after { bottom: calc(-0.5px - 14px - var(--badge) / 2 + 0.8 * (var(--badge) / 2 + 1.5 * var(--ring) + 3px)); }
.entry:not(:first-child):not(:last-child).active .badge::after { content: ""; position: absolute; border-radius: 50%; inset: calc(var(--ring) * -0.5); border: var(--ring) solid var(--t-text); }
.entry.active .badge { transform: scale(.96); }
.entry:not(:first-child):not(:last-child).active .badge { transform: scale(.89); }
.entry:first-child.active .badge, .entry:last-child.active .badge { transform: scale(.864); }

.card { background: var(--t-card); border: 1px solid var(--t-line); border-radius: 22px; padding: 22px 24px 24px; transition: border-color .18s ease, box-shadow .18s ease, transform .2s ease; }
.card:hover { transform: scale(1.01); }
.entry.active .card { border-color: var(--t-text); box-shadow: inset 0 0 0 1px var(--t-text); }

.meta-top { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.date { background: var(--t-pill); color: var(--t-text); font-size: 13px; font-weight: 500; padding: 5px 14px; border-radius: 999px; font-variant-numeric: tabular-nums; }
.kind { display: inline-flex; align-items: center; gap: 6px; background: var(--t-pill); color: var(--t-text); font-size: 13px; padding: 5px 13px 5px 14px; border-radius: 999px; }
.kind :deep(svg) { width: 16px; height: 16px; display: block; color: var(--t-ico); overflow: visible; }
.kind :deep(svg) .brk { stroke-width: 1.5; transition: opacity .18s ease; }
.kind :deep(svg) .brk2 { stroke-width: 1.5; stroke: var(--t-ico); opacity: 0; transform: scale(.9); transform-origin: 12px 12px; transition: opacity .22s ease, transform .26s cubic-bezier(.25,.9,.3,1), stroke .22s ease; }
.entry.active :deep(.kind svg .brk) { opacity: 0; }
.entry.active :deep(.kind svg .brk2) { opacity: 1; transform: scale(1); stroke: var(--t-ico); }
.kind.star { padding-left: 12px; }

.chead { display: flex; align-items: baseline; justify-content: space-between; gap: 14px; margin: 16px 0 9px; }
.card h2 { margin: 0; font-size: 19px; font-weight: 700; line-height: 1.5; color: var(--t-text); font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif; }
.source { display: flex; align-items: center; gap: 7px; font-size: 12.5px; color: var(--t-sub); flex: 0 0 auto; white-space: nowrap; }
.source :deep(svg) { width: 13px; height: 13px; display: block; opacity: .75; }
.card p.desc { margin-top: 12px; font-size: 14px; line-height: 1.95; color: var(--t-ico); font-weight: 300; }

.foot { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 56px; }
.foot a {
  display: inline-flex; align-items: center; justify-content: center; height: 42px; padding: 0 28px;
  border-radius: 999px; border: 1px solid var(--p-line); background: var(--p-surface);
  font-size: 13.5px; letter-spacing: .06em; color: var(--p-muted);
  transition: border-color .25s ease, color .25s ease, transform .2s ease;
}
.foot a:hover { border-color: var(--p-accent); color: var(--p-accent); transform: scale(1.04); }
.foot a:active { transform: scale(1.02); }

@media (max-width: 520px) {
  .tl { --pad: 18px; --badge-left: 17px; --shift: 5px; --badge: 32px; --gap: 9px; }
  .card { padding: 18px 18px 20px; border-radius: 20px; }
  .card h2 { font-size: 17px; }
}
@media (max-width: 560px) {
  .wrap { padding: 0 20px 20vh; }
  .hero { padding: 24px 0 26px; }
}
</style>
