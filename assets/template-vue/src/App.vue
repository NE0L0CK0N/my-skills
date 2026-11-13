<template>
  <div class="dash-app">
    <header class="dash-header">
      <img class="dash-header__wave" :src="navWave" alt="" />
      <div class="dash-header__title" :class="titleClass">{{ title }}</div>
      <nav class="dash-header__nav">
        <div
          v-for="item in nav"
          :key="item"
          class="dash-nav__item"
          :class="{ 'is-active': item === activeNav }"
        >
          <img
            class="dash-nav__band"
            :class="item === activeNav ? 'dash-nav__band--active' : 'dash-nav__band--hover'"
            :src="item === activeNav ? bandActive : bandHover"
            alt=""
          />
          <span>{{ item }}</span>
        </div>
      </nav>
    </header>

    <!-- 页面标签组：首页固定在 (28, 114)，标签间隔 16px -->
    <div class="dash-tabs">
      <div
        v-for="tab in pageTabs"
        :key="tab.id"
        class="dash-tab"
        :class="{ 'is-active': tab.id === activeTab }"
        :title="tab.label"
        @click="activeTab = tab.id"
      >
        <span class="dash-tab__icon" :style="{ '--tab-icon': `url('${tabIcons[tab.icon] || tabIcons['globe-alt']}')` }" />
        <span v-if="!tab.iconOnly" class="dash-tab__text">{{ tab.label }}</span>
        <span v-if="!tab.iconOnly" class="dash-tab__close" @click.stop="closeTab(tab.id)" />
      </div>
    </div>

    <div class="dash-toolbar">
      <div class="dash-toolbar__right">
        <span class="dash-clock">{{ clock }}</span>
        <span class="dash-toolbar__divider"></span>
        <span class="dash-toolbar__user"><span class="dash-avatar"><span class="dash-avatar__letter">{{ avatarText }}</span></span>{{ userName }}</span>
      </div>
    </div>

    <main class="dash-main">
      <slot />
    </main>
  </div>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref, computed } from 'vue'
import navWave from './assets/icons/nav-wave.svg'
import bandActive from './assets/icons/menu-band-active.svg'
import bandHover from './assets/icons/menu-band-hover.svg'

// Heroicons Solid 图标以静态资源方式引用，通过 CSS mask 跟随文字颜色（不引图标组件库）
const iconModules = import.meta.glob('./assets/icons/heroicons/*.svg', { eager: true, query: '?url', import: 'default' })
const tabIcons = Object.fromEntries(
  Object.entries(iconModules).map(([p, url]) => [p.split('/').pop().replace('.svg', ''), url])
)

const props = defineProps({
  title: { type: String, default: '许继系统电网监控系统' },
  nav: { type: Array, default: () => ['运行总览', '源荷预测', '日前优化', '互联互供'] },
  activeNav: { type: String, default: '运行总览' },
  pageName: { type: String, default: '' },
  userName: { type: String, default: '用户名' },
  avatarText: { type: String, default: 'XJ' }
})

// 视口宽度（标题区宽度随视口变化，用于判断分散对齐字距是否超阈值）
const viewportW = ref(window.innerWidth)
const updateViewport = () => { viewportW.value = window.innerWidth }

// 标题档位：≥14 字降 36px；分散对齐字距 > 14px 时锁死 14px 并居中
const titleClass = computed(() => {
  const n = props.title.length
  const fs = n >= 14 ? 36 : 40
  const w = 0.29 * viewportW.value - 48 // 标题区宽度 = 29% 视口 - 左缘 48px
  const gap = n > 1 ? (w - n * fs) / (n - 1) : 0 // 分散对齐后的字间空白
  return {
    'is-long': n >= 14,
    'is-locked': gap > 14
  }
})

// 页面标签：首页固定 home 且为纯图标标签（无文字、无关闭按钮）；其余按页面含义取 Heroicons Solid 图标，无对应含义时回退 globe-alt
const pageTabs = ref([
  { id: 'home', label: '首页', icon: 'home', iconOnly: true },
  { id: 'overview', label: '运行总览', icon: 'presentation-chart-line' },
  { id: 'forecast', label: '源荷预测', icon: 'bolt' },
  { id: 'interconnect', label: '互联互供', icon: 'globe-alt' }
])
const activeTab = ref('home')

const closeTab = (id) => {
  const i = pageTabs.value.findIndex((t) => t.id === id)
  // 首页为纯图标标签，不可关闭
  if (i < 0 || pageTabs.value[i].iconOnly) return
  pageTabs.value.splice(i, 1)
  if (activeTab.value === id) {
    activeTab.value = pageTabs.value.length ? pageTabs.value[Math.max(0, i - 1)].id : ''
  }
}

const clock = ref('')
let timer = null

const tick = () => {
  const d = new Date()
  const p = (n) => String(n).padStart(2, '0')
  clock.value = `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}`
}

onMounted(() => {
  tick()
  timer = setInterval(tick, 1000)
  window.addEventListener('resize', updateViewport)
})
onBeforeUnmount(() => {
  clearInterval(timer)
  window.removeEventListener('resize', updateViewport)
})
</script>

<style>
.dash-app {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100vh;
  min-width: 1440px;
  overflow: hidden;
}
.dash-header {
  position: relative;
  height: 96px;
  flex: 0 0 96px;
  display: flex;
  align-items: center;
  padding: 0 32px;
  /* 不设 overflow: hidden —— 光带与菜单光晕需向下溢出呈现 */
}
.dash-header__wave {
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 200px;
  pointer-events: none;
  z-index: 0;
}
/* 标题区 0–29%，左缘至少 48px；系统名称按名称长短分散对齐，均匀铺满区域。
   行高 32px + 纵向整体居中：折行时行距收紧、首行自动抬高，文字保持在头部高度内、位于光带光晕之上；
   text-wrap: balance 使折行时上下行字量均衡，不出现末行只有两三个字的情况 */
.dash-header__title {
  position: absolute;
  left: 48px;
  top: 0;
  width: calc(29% - 48px);
  height: 96px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  line-height: 32px;
  text-align: justify;
  text-align-last: justify;
  text-wrap: balance;
  z-index: 1;
  font-family: var(--dash-font-display);
  font-weight: 700;
  font-size: 40px;
  color: #fff;
  white-space: normal;
}
/* 系统名 ≥14 字时降为 36px，避免撑出标题区（按字数动态挂载 is-long） */
.dash-header__title.is-long {
  font-size: 36px;
}
/* 字距锁死：标题过短（分散对齐字距将超 14px）时，字距固定 14px 并在区域内居中；
   Chrome/Edge 不在末字符后附加字距（CSS 规范），无需补偿，勿加 text-indent
   （实测 text-indent 会引入 indent/2 的额外偏移） */
.dash-header__title.is-locked {
  text-align: center;
  text-align-last: center;
  letter-spacing: 14px;
}
/* nav-wave.svg 斜线分割带位于视口 30%–40%：菜单区 40% 起，右缘至少 48px，space-evenly 均匀分布 */
.dash-header__nav {
  position: absolute;
  left: 40%;
  right: 48px;
  top: 0;
  bottom: 0;
  display: flex;
  justify-content: space-evenly;
  align-items: stretch;
  z-index: 1;
}
.dash-nav__item {
  position: relative;
  height: 96px;
  padding-top: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--dash-font-display);
  font-weight: 700;
  font-size: 28px;
  color: var(--dash-text-3);
  cursor: pointer;
  transition: color .2s;
}
.dash-nav__item:hover { color: var(--dash-text-1); }
.dash-nav__item.is-active { color: #fff; }
.dash-nav__band {
  position: absolute;
  top: 44px;
  left: 50%;
  transform: translateX(-50%);
  width: 189px;
  height: 68px;
  pointer-events: none;
  opacity: 0;
  transition: opacity .2s;
}
.dash-nav__item.is-active .dash-nav__band--active { opacity: 1; }
.dash-nav__item:not(.is-active):hover .dash-nav__band--hover { opacity: 1; }
.dash-toolbar {
  position: relative;
  z-index: 1;
  height: 56px;
  flex: 0 0 56px;
  display: flex;
  align-items: center;
  padding: 0 48px 0 32px;
  gap: 16px;
}
.dash-chip {
  display: inline-flex;
  align-items: center;
  height: 32px;
  padding: 0 14px;
  border: 1px solid var(--dash-panel-border-hover);
  border-radius: 16px;
  color: var(--dash-text-1);
  font-size: 14px;
  background: rgba(104, 160, 248, .08);
}
/* 右上角信息组（时间 + 用户）与页面标签垂直居中对齐：
   页面标签 Y 114–154（中心 134），工具条 Y 96–152（中心 124），故整体下移 10px */
.dash-toolbar__right {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 24px;
  font-size: 14px;
  color: var(--dash-text-3);
  transform: translateY(10px);
}
/* 右上角时间：20px、白色，按秒刷新（tablular-nums 由 body 继承，避免秒位跳动） */
.dash-clock {
  font-size: 18px;
  color: #FFFFFF;
}
.dash-toolbar__user {
  display: flex;
  align-items: center;
  gap: 16px;
  font-size: 18px;
  color: #FFFFFF;
}
.dash-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  flex: 0 0 32px;
  background: url('../assets/icons/avatar-base.svg') center / contain no-repeat;
}
/* 头像首字母：16px 粗体白色，居中于底图（上移 1px 补偿思源黑体度量偏下） */
.dash-avatar__letter {
  font-size: 16px;
  font-weight: 700;
  font-style: normal;
  line-height: 1;
  color: #FFFFFF;
  transform: translateY(-1px);
}
/* 分隔线：位于头像与时间之间，组内 gap 24px 使其距头像、时间各 24px；
   高 20px、宽 2px，纯白 70% 不透明度 */
.dash-toolbar__divider {
  width: 2px;
  height: 20px;
  flex: 0 0 2px;
  background: #FFFFFF;
  opacity: .7;
}
.dash-main {
  position: relative;
  z-index: 1;
  flex: 1 1 auto;
  min-height: 0;
  /* 编组自适应界面：距上缘 184px（头部 96 + 工具条 56 + 本内边距 32），左右/下 28px */
  padding: 32px 28px 28px;
  display: grid;
  grid-template-columns: 7fr 3fr;
  gap: 16px;
}
</style>
