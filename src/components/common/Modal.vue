<template>
  <div 
    class="modal-overlay" 
    :class="{ active: visible }"
    @click.self="$emit('close')"
  >
    <div class="modal-content">
      <button class="modal-close-btn" @click="$emit('close')">×</button>
      <h2 class="modal-title">网站重要公告</h2>
      <div class="notice-scroll">
        <p class="notice-lead">【更新公告】2026.12.14 自 5 月重新部署以来的第一次优化，主要改动按重要程度排列：</p>
        <ul class="notice-ul">
          <li><span class="important">手机端侧边栏导航重构</span> —— 手机上翻页、跳转更顺手，受益的是每一个移动访客；</li>
          <li><span class="important">修复首页作品卡片点击无响应</span> —— 之前点了没反应，现在能正常打开作品了；</li>
          <li>友链新增一键复制本站信息 —— 加友链不用再手敲站名和地址，方便同行互换；</li>
          <li>公告改为导航栏胶囊入口 —— 取代原来的置顶横条，不再遮挡内容。</li>
        </ul>
        <p class="notice-lead">此外还修复了此前遗留的其他一些问题，后续继续完善，欢迎反馈！</p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  visible: {
    type: Boolean,
    default: false
  }
})

defineEmits(['close'])
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 99999;
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s ease;
}

.modal-overlay.active {
  opacity: 1;
  visibility: visible;
}

.modal-content {
  background-color: white;
  border-radius: 20px;
  padding: 40px 25px 25px;
  max-width: 550px;
  width: 95%;
  max-height: 85vh;
  position: relative;
  display: flex;
  flex-direction: column;
}

.modal-title {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 20px;
  text-align: center;
  color: var(--accent);
  line-height: 1.2;
  width: 100%;
}

.notice-scroll {
  flex: 1;
  overflow-y: auto;
  padding-right: 5px;
}

.notice-ul {
  list-style: disc;
  padding-left: 20px;
  margin: 0;
}

.notice-lead {
  font-size: 15px;
  line-height: 1.7;
  color: #555;
  margin: 0 0 10px;
}
.notice-lead:last-child {
  margin-top: 10px;
  margin-bottom: 0;
}
.notice-ul li {
  font-size: 15px;
  line-height: 1.7;
  color: #555;
  margin-bottom: 10px;
  text-indent: 0;
}

.important {
  background-color: var(--notice-color);
  color: #000;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  display: inline-block;
}

.modal-close-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: 2px solid #999;
  border-radius: 50%;
  font-size: 20px;
  font-weight: 300;
  color: #999;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 10;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  font-family: Arial, sans-serif;
}

.modal-close-btn:hover {
  color: var(--notice-color);
  border-color: var(--notice-color);
}

.notice-scroll::-webkit-scrollbar {
  width: 6px;
}

.notice-scroll::-webkit-scrollbar-thumb {
  background-color: #e0e0e0;
  border-radius: 3px;
}

.notice-scroll::-webkit-scrollbar-thumb:hover {
  background-color: var(--notice-color);
}
</style>
