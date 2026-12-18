<template>
  <div class="about-page">
    <div class="wrap">
      <header class="hero">
        <div class="avatar-section">
          <img :src="avatar" alt="晴宙的头像" class="custom-avatar" @error="onAvatarError">
        </div>
        <h1>关于晴宙博客</h1>
        <p>慢慢来，持续做，让技术落地。</p>
      </header>

      <p class="intro">
        最开始只是兴趣，随手记一点东西。后来看得多了，想弄明白的也跟着变多，就慢慢往里钻。
        现在这里主要写前端、ESP 硬件和 AI 这几块；博客用 Vue 搭，脚本写 Python，硬件玩 ESP，
        整个过程都有 AI 搭把手。
      </p>

      <section class="panel">
        <div class="figures">
          <div class="fig"><b><em>{{ days }}</em><i>天</i></b><span>建站至今</span></div>
          <div class="fig"><b>3<i>篇</i></b><span>文章</span></div>
          <div class="fig"><b>3<i>个</i></b><span>资源</span></div>
        </div>

        <div class="sub">
          <div class="group">
            <span class="label">技术栈</span>
            <div class="chips">
              <span>Vue</span>
              <span>HTML / CSS / JS</span>
              <span>Python</span>
              <span>ESP8266 / 32</span>
            </div>
          </div>
        </div>

        <p class="fine">2026/05/17 上线新版 · 最近更新 2026/12/17</p>
      </section>

      <footer class="foot">
        <a :href="emailLink">邮箱</a>
        <a :href="github" target="_blank" rel="noopener">GitHub</a>
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { storageUrl } from '../lib/supabase.js'

const avatar = `${storageUrl}/avatar/avatar.jpg`
const email = 'ineffabl@outlook.com'
const emailLink = `mailto:${email}`
const github = 'https://github.com/heterolith/qingzhou.git'

const days = ref(215)
onMounted(() => {
  const start = new Date(2026, 4, 17)
  const now = new Date()
  const a = new Date(start.getFullYear(), start.getMonth(), start.getDate())
  const b = new Date(now.getFullYear(), now.getMonth(), now.getDate())
  const n = Math.round((b - a) / 86400000)
  if (n >= 0) days.value = n
})

const onAvatarError = (e) => {
  e.target.style.backgroundColor = '#cccccc'
}
</script>

<style scoped>
.about-page {
  --p-bg: var(--bg-primary);
  --p-surface: var(--bg-card);
  --p-text: var(--text-primary);
  --p-muted: var(--text-muted);
  --p-line: var(--border-color);
  --p-hair: var(--border-color);
  --p-tint: var(--bg-secondary);
  --p-accent: var(--accent);
  --p-accent-soft: rgba(var(--accent-rgb), 0.14);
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
.about-page *, .about-page *::before, .about-page *::after { box-sizing: border-box; }
.about-page h1, .about-page h2, .about-page b { font-family: var(--p-font); font-weight: 400; }
.about-page p { margin: 0; }
.about-page a { color: inherit; text-decoration: none; }
.about-page ::selection { background: var(--p-accent-soft); }

.wrap { max-width: 760px; margin: 0 auto; padding: 0 28px 22vh; }

.hero { padding: 32px 0 30px; text-align: center; }
.avatar-section { margin-bottom: 18px; }
.avatar-section img {
  width: 140px; height: 140px; border-radius: 50%; object-fit: cover;
  border: 5px solid #7f96d0; box-shadow: 0 5px 20px rgba(127, 150, 208, 0.22);
  display: inline-block; vertical-align: middle;
}
.avatar-section img.custom-avatar { background-color: #cccccc; }
.hero h1 { font-size: clamp(31px, 4.2vw, 42px); letter-spacing: .06em; -webkit-text-stroke: .3px var(--p-text); }
.hero p { margin: 14px auto 0; color: var(--p-muted); font-size: 15px; letter-spacing: .04em; }

.intro { max-width: 620px; margin: 0 auto 38px; text-align: center; color: var(--p-muted); font-size: 15px; line-height: 2; }

.panel { background: var(--p-tint); border: 0; border-radius: 24px; padding: 10px; text-align: center; }
.sub { background: var(--p-surface); border: 1px solid var(--p-hair); border-radius: 15px; padding: 22px 18px 20px; }
.sub + .sub { margin-top: 10px; }
.figures + .sub { margin-top: 10px; }
.figures { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.fig { text-align: center; padding: 22px 8px 18px; background: var(--p-surface); border: 1px solid var(--p-hair); border-radius: 15px; }
.fig b { display: block; font-size: 31px; line-height: 1.25; font-variant-numeric: tabular-nums; }
.fig b em { font-style: normal; }
.fig b i { font-style: normal; font-size: 14px; color: var(--p-muted); margin-left: 3px; }
.fig span { display: block; margin-top: 3px; font-size: 11.5px; letter-spacing: .12em; color: var(--p-muted); }
.group + .group { margin-top: 22px; }
.label { display: block; font-size: 11.5px; letter-spacing: .2em; color: var(--p-muted); margin-bottom: 11px; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }
.chips span { font-size: 12.5px; line-height: 1.8; color: var(--p-text); border: 1px solid var(--p-line); border-radius: 999px; padding: 2px 13px; }
.fine { margin: 0; padding: 14px 6px 10px; font-size: 11.5px; letter-spacing: .06em; color: var(--p-muted); }

.foot { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 56px; }
.foot a {
  display: inline-flex; align-items: center; justify-content: center; height: 42px; padding: 0 28px;
  border-radius: 999px; border: 1px solid var(--p-line); background: var(--p-surface);
  font-size: 13.5px; letter-spacing: .06em; color: var(--p-muted);
  transition: border-color .25s ease, color .25s ease, transform .2s ease;
}
.foot a:hover { border-color: var(--p-accent); color: var(--p-accent); transform: scale(1.04); }
.foot a:active { transform: scale(1.02); }

@media (max-width: 768px) { .avatar-section img { width: 126px; height: 126px; } }
@media (max-width: 560px) {
  .wrap { padding: 0 20px 20vh; }
  .hero { padding: 24px 0 26px; }
  .panel { padding: 8px; }
  .sub { padding: 18px 14px 16px; }
  .fig { padding: 18px 6px 15px; }
  .fig b { font-size: 26px; }
  .fig b i { font-size: 12px; }
  .fig span { font-size: 10.5px; letter-spacing: .06em; }
  .figures { gap: 8px; }
  .intro { font-size: 14.5px; }
}
@media (max-width: 480px) { .avatar-section img { width: 101px; height: 101px; } }
@media (max-width: 360px) { .avatar-section img { width: 79px; height: 79px; } }
</style>
