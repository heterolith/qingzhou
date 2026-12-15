<template>
  <div v-if="visible" class="notice-pill" role="status" aria-live="polite" @click="$emit('open-modal')">
    <span class="pulse" aria-hidden="true"></span>
    <div class="marquee">
      <div class="marquee__track">
        <div class="marquee__seg">
          <span>本站内容为AI创作</span><i>|</i><span>2026年5月17日已全新升级</span><i>·</i><span>文章 / 资源 / 友链 全面改版</span><i>·</i>
        </div>
        <div class="marquee__seg" aria-hidden="true">
          <span>本站内容为AI创作</span><i>|</i><span>2026年5月17日已全新升级</span><i>·</i><span>文章 / 资源 / 友链 全面改版</span><i>·</i>
        </div>
      </div>
    </div>
    <button class="pill-detail" type="button" @click.stop="$emit('open-modal')">详情</button>
    <button class="pill-close" type="button" aria-label="关闭公告" @click.stop="visible = false">×</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['open-modal'])
const visible = ref(true)
</script>

<style scoped>
.notice-pill{
  display:flex;align-items:center;gap:7px;
  height:30px;padding:0 5px 0 11px;
  border-radius:999px;
  background:var(--notice-bg, rgba(18,18,18,.95));
  color:#fff;font-size:12px;line-height:1;
  box-shadow:inset 0 0 0 1px rgba(255,255,255,.08);
  cursor:pointer;
}
.notice-pill:hover{filter:brightness(1.22)}
.pulse{
  flex:none;width:7px;height:7px;border-radius:50%;
  background:var(--notice-color, #76ff7a);
  box-shadow:0 0 0 0 rgba(118,255,122,.6);
  animation:pulse 2.4s infinite;
}
@keyframes pulse{
  0%{box-shadow:0 0 0 0 rgba(118,255,122,.55)}
  70%{box-shadow:0 0 0 8px rgba(118,255,122,0)}
  100%{box-shadow:0 0 0 0 rgba(118,255,122,0)}
}
.marquee{
  flex:1;min-width:0;overflow:hidden;
  mask-image:linear-gradient(90deg,transparent,#000 10px,#000 calc(100% - 10px),transparent);
  -webkit-mask-image:linear-gradient(90deg,transparent,#000 10px,#000 calc(100% - 10px),transparent);
}
.marquee__track{display:flex;width:max-content;animation:scroll 18s linear infinite}
.marquee:hover .marquee__track{animation-play-state:paused}
.marquee__seg{flex:none;display:flex;align-items:center;white-space:nowrap;padding-right:40px}
.marquee__seg span{color:rgba(255,255,255,.92)}
.marquee__seg i{font-style:normal;color:var(--notice-color, #76ff7a);margin:0 10px}
@keyframes scroll{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.pill-detail{
  flex:none;border:1px solid #52C41A;color:#fff;background:transparent;
  border-radius:999px;padding:3px 10px;font-size:11px;line-height:1.2;cursor:pointer;
  font-family:inherit;transition:background .2s ease;
}
.pill-detail:hover{background:rgba(82,196,26,.2)}
.pill-close{
  flex:none;width:20px;height:20px;border:0;border-radius:50%;
  background:rgba(255,255,255,.12);color:rgba(255,255,255,.8);
  display:flex;align-items:center;justify-content:center;cursor:pointer;
  font-size:12px;line-height:1;
}
.pill-close:hover{background:rgba(255,255,255,.24);color:#fff}
/* 手机窄屏隐藏详情按钮：整条胶囊可点，点任意处打开详情 */
@media (max-width: 520px){
  .pill-detail{display:none}
}
</style>
