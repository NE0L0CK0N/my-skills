# Vue 工程模板用法

## 依赖

```bash
npm i vue element-plus echarts
```

## 引入顺序

`theme.css` **必须**在 Element Plus 样式之后引入，否则变量会被默认值覆盖：

```js
// main.js
import 'element-plus/dist/index.css'
import './styles/theme.css'   // 必须在其后
```

## 结构

- `src/App.vue` —— 页面骨架（顶栏 96px + 工具条 56px + 内容区），已内置导航光带与系统导航光带 SVG
- `src/styles/theme.css` —— 唯一的变量覆盖入口（含面板标题圆环定位）
- `src/assets/icons/` —— 项目定制 SVG，新增资源先登记到 `references/components.md` 第 11 节

## 定制 SVG 引用

```js
import navWave from './assets/icons/nav-wave.svg'       // 系统导航光带 (0,0)
import bandActive from './assets/icons/menu-band-active.svg'  // 菜单选中光带
import bandHover from './assets/icons/menu-band-hover.svg'    // 菜单悬浮光带
```

面板标题圆环不需要手动引用——`.dash-panel__dot` 已通过 `theme.css` 的 `background: url(...)` 指向 `panel-ring.svg`，按 `<i class="dash-panel__dot" />` 使用即可（定位 (7,12) 已内置）。

指标底座用 `<div class="dash-metric__base" :style="{ '--metric-icon': iconUrl }"><span class="dash-metric__glyph"></span></div>`，60×60，底座由 `theme.css` 指向 `metric-base-shell.svg`；中心图标按指标语义取 Heroicons Solid，经 CSS mask 叠加并保持 75% 比例。仅用于重要指标。

## 页面写法

```vue
<template>
  <AppShell page-name="并网经济运行">
    <section class="dash-col dash-col--left">
      <div class="dash-panel">
        <div class="dash-panel__header">
          <i class="dash-panel__dot" />
          <span class="dash-panel__title">预测曲线</span>
          <div class="dash-panel__extra">
            <span class="dash-legend"><i class="dash-legend__swatch" style="background: var(--chart-2)" />发电预测</span>
          </div>
        </div>
        <div class="dash-panel__body">
          <div ref="chartRef" class="chart" />
        </div>
      </div>
    </section>
  </AppShell>
</template>
```

## 注意

- 图表容器必须有确定高度（父级 flex + `min-height: 0`），否则 ECharts 不出图
- ECharts tooltip 必须 `appendToBody: true` + `confine: false` + `className: 'dash-chart-tooltip'`，序列 `itemStyle.color` 取 `var(--chart-n)`，与右上角图例同源（见 `components.md` 第 10 节）
- 不要在每个组件里重复定义颜色，统一取 `var(--chart-n)`
- 新增的面板骨架样式写进 `theme.css`，不要散落在组件 `<style scoped>` 中
