# 组件规范

组件一律由 Element Plus 原语组合，本文件只规定**视觉参数与状态表现**，不规定交互行为。

## 1. 模块卡片 card

```html
<el-card shadow="never" class="dash-panel">
  <template #header>
    <span class="dash-panel__title">预测曲线</span>
  </template>
  ...
</el-card>
```

| 项 | 值 |
|---|---|
| 变量覆盖 | `--el-card-bg-color: transparent`、`--el-card-border-color: rgba(104,160,248,.16)`、`--el-card-border-radius: 8px`、`--el-card-padding: 24px` |
| 背景 | `--dash-panel-bg: rgba(5, 14, 26, .18)`（#050E1A、不透明度 18%）；**背景模糊特效 `backdrop-filter: blur(25px)`** |
| 外阴影 | `--dash-shadow-panel: 4px 4px 40px rgba(200, 210, 250, .01)`（#C8D2FA、1% 不透明度，X=4、Y=4、模糊=40） |
| 编组布局 | 卡片编组自适应界面：距界面上缘 178px、左右及下各 28px（`.dash-main` 内边距 `26px 28px 28px`，上 26px 补足 96+56=152 的头部+工具条）；卡片间距上下左右均 16px（`.dash-main` 与 `.dash-col` 的 `gap: 16px`） |
| body 与卡片边缘间距 | `.dash-panel__body { padding: 0 20px 16px }`——内容距卡片**上缘 60px**（标题区 60px + body 上内边距 0）、下 16px、左右 20px；**玻璃数据卡片除外**（变体 body `padding: 12px 0`，以变体节为准） |
| body 内指标网格间距 | `.dash-panel__body` 内的 `.dash-metrics` 网格间距（gap）为 **12px**（上下左右均 12px）；玻璃数据卡片除外（其 `.dash-metrics` 为 flex 等分横排，见变体节） |
| 标题图标 | 必须引用 `assets/icons/panel-ring.svg`（40×40 帧），绝对定位于面板左上角 `(7, 10)`（随标题区 60px 重新居中）；禁止用 CSS 画圆替代；**白色变体改用 `assets/icons/panel-ring-light.svg`**（见第 11 节与第 13 节） |
| 标题区高度 | 60px（由图标帧 10 + 40 + 10 推得）；标题区高 = body 内容距卡片上缘的距离（body `padding-top: 0`） |
| 标题 | 20px / 500 / `#FFFFFF`，左缘距面板 48px（紧跟图标帧之后），垂直居中于标题区并**视觉居中于左侧圆环图标**（`translateY(-1px)` 补偿思源黑体度量偏下，圆环几何中心 = 标题区中心 32px） |
| 标题右侧 | 图例或轻量操作，12px / `#8090A0`；曲线面板图例与其他操作**共存**时按第 10 节规则——图例绝对定位右上，其余元素在图例左侧依次排布 |

### 标题栏右侧统计标签 dash-stat-tag

模块卡片标题栏右上角的**统计类键值标签**（如「总计：3480 kW」），位于标题栏右侧、与标题同轴垂直居中；图标按钮等其他操作位于标签块右侧（间距 16px，不受标签影响）。

| 项 | 值 |
|---|---|
| 容器（色块） | 高 **32px**，宽随标签文本自适应，**圆角 8px**；文字距色块左右边缘 **16px**；填充 `#96C0FA` 8%（`rgba(150, 192, 250, .08)`）；**白色变体底色为 `rgba(74, 122, 184, .08)`**（统计标签单独取值，不随 `--el-fill-color` 变化，见第 13 节） |
| 文字字号 | 指标名称、数值、数值单位**均为 16px**，单行不换行 |
| 指标名称 | `#FFFFFF` 100%，与数值以「**：**」分隔（冒号属名称部分，随名称色） |
| 数值 | `#8CBCFF` 100%（数字字体 `--dash-font-numeric`） |
| 数值单位 | `#FFFFFF` 70%，紧随数值之后（间距 2px） |
| 多键值组 | 多个键值组**共用同一个色块容器**（不各组独立成块），组间间距 **12px** |

```html
<!-- 单键值组 -->
<div class="dash-panel__extra">
  <span class="dash-stat-tag">
    <span class="dash-stat-tag__item">
      <span class="dash-stat-tag__label">全站最高：</span><span class="dash-stat-tag__value">1374</span><span class="dash-stat-tag__unit">kW</span>
    </span>
  </span>
</div>
<!-- 多键值组：共用一个色块，组间 12px -->
<span class="dash-stat-tag">
  <span class="dash-stat-tag__item"><span class="dash-stat-tag__label">总计：</span><span class="dash-stat-tag__value">3480</span><span class="dash-stat-tag__unit">kW</span></span>
  <span class="dash-stat-tag__item"><span class="dash-stat-tag__label">峰值：</span><span class="dash-stat-tag__value">521</span><span class="dash-stat-tag__unit">kW</span></span>
</span>
```

```css
.dash-stat-tag { display: inline-flex; align-items: center; height: 32px; padding: 0 16px; border-radius: 8px; background: rgba(150, 192, 250, .08); gap: 12px; }
.dash-stat-tag__item { display: inline-flex; align-items: baseline; font-size: 16px; white-space: nowrap; }
.dash-stat-tag__label { color: #FFFFFF; }
.dash-stat-tag__value { color: #8CBCFF; font-family: var(--dash-font-numeric); }
.dash-stat-tag__unit { color: rgba(255, 255, 255, .7); margin-left: 2px; }
```

### 标题栏右上组件通用规则（统计标签、下拉、图标按钮、图例等）

模块卡片标题栏（60px 标题区）右侧的所有组件统一遵循：

| 项 | 值 |
|---|---|
| 距卡片右缘 | **一律 20px**——标题区右内边距取 20px（`.dash-panel__header { padding: 0 20px 0 24px }`，左侧仍 24px 供标题定位）；图例的绝对定位 `right: 20px` 与此一致 |
| Y 轴位置 | **一律与标题文字垂直居中对齐**——标题区内 `align-items: center`；图例因绝对定位改用 `top: 50%; transform: translateY(-50%)` 同轴 |
| 水平对齐 | 组件**统一靠右对齐**（`.dash-panel__extra { margin-left: auto }`） |
| 组件间距 | 默认 **24px**（`.dash-panel__extra { gap: 24px }`）；**按钮与按钮之间 12px**；**图例与图例之间 24px**（`.dash-panel__extra--legend`） |

实现要点：EP 自带 `.el-button + .el-button { margin-left: 12px }`，会与 flex `gap` 叠加成 36px，须以 `.dash-panel__extra .el-button + .el-button { margin-left: -12px }` 抵消（净 12px）。

状态：

| 状态 | 表现 |
|---|---|
| default | **描边已取消（`border: none`）**，阴影 `--dash-shadow-panel`（4px 4px 40px #C8D2FA@1%），背景模糊 `blur(25px)` |
| hover | 无描边变化（描边已取消），**不加位移、不加缩放** |
| selected | 描边主色 + 内阴影 `inset 0 0 0 1px rgba(104,160,248,.25)` |
| disabled | 整体 `opacity: .55`，不改变色相 |

### 图标按钮 dash-icon-btn

模块卡片标题栏右上角的单图标操作（导出、刷新、切换图表等），尺寸 **28×28px**、圆角 **8px**、无边框。

| 项 | 值 |
|---|---|
| 底座 | `#69A5FA` 100% |
| 图标 | Heroicons **Outline**（`24/outline`）静态 SVG；**24px 图标盒**、可视内容约 **20px**，`stroke-width: 2`（屏幕线宽 2px），`#FFFFFF` 100%；经 CSS `mask` 引入，`background-color: currentColor` 随状态变色，不为每种状态准备多份图标 |
| 悬浮 | 底座 `#8CBCFF`，图标仍 `#FFFFFF` 100% |
| 点击 / 按下 | 底座 `#4F85D1`，图标仍 `#FFFFFF` 100% |
| 禁用 | 底座 `#96C0FA` 15%（`rgba(150, 192, 250, .15)`），图标 `#FFFFFF` 35%（`rgba(255, 255, 255, .35)`） |
| 垂直对齐 | 按钮上下与模块卡片标题文字**垂直居中对齐**：由标题区 `.dash-panel__header { align-items: center }` 与按钮自身 flex 居中实现（按钮中心 Y = 标题区中心 30px）；标题的 `translateY(-1px)` 仅为字形光学补偿，按钮不再叠加偏移 |

```html
<el-button class="dash-icon-btn" title="导出">
  <span class="dash-icon-btn__icon" style="--btn-icon: url('icons/heroicons/outline/arrow-down-tray.svg')"></span>
</el-button>
```

```css
.dash-icon-btn {
  width: 28px; height: 28px; padding: 0;
  border: none; border-radius: 8px;
  background-color: var(--dash-icon-btn-bg); color: var(--el-text-color-primary);
  display: inline-flex; align-items: center; justify-content: center;
}
.dash-icon-btn__icon {
  width: 24px; height: 24px; flex: 0 0 24px;
  background-color: currentColor;
  -webkit-mask: var(--btn-icon) center / contain no-repeat;
  mask: var(--btn-icon) center / contain no-repeat;
}
.dash-icon-btn:hover,
.el-button.dash-icon-btn:hover { background-color: var(--dash-icon-btn-bg-hover); color: var(--el-text-color-primary); }
.dash-icon-btn:active,
.el-button.dash-icon-btn:active { background-color: var(--dash-icon-btn-bg-active); color: var(--el-text-color-primary); }
.dash-icon-btn.is-disabled,
.dash-icon-btn:disabled,
.el-button.dash-icon-btn.is-disabled,
.el-button.dash-icon-btn:disabled {
  background-color: var(--dash-icon-btn-bg-disabled);
  color: var(--dash-icon-btn-fg-disabled);
  cursor: not-allowed;
}
```

交互仍由 `el-button` 提供（点击、禁用、键盘可达性）；仅覆盖视觉，不自建交互。基于 `el-button` 时，禁用态必须用 `.el-button.dash-icon-btn.is-disabled` 提高特异性并写 `background-color` 长写法，否则 EP 的 `.el-button.is-disabled` 会盖住项目色；悬浮/点击也必须显式写 `color`，否则 EP 的 `.el-button:hover` / `.el-button:active` 会把 `currentColor` 改成主题蓝，使线性图标变蓝——图标仅在禁用态变为白 35%。已登记的按钮图标：`arrow-down-tray`（导出）、`chart-bar-square`（数据视图）、`arrow-trending-up`（切换图表）、`arrow-path`（刷新），见第 11 节。

### 变体：列表模块卡片 dash-panel--list（带选择卡片列表的模块卡片）

适用：以「选择器 + 可点选的卡片列表」为内容的模块卡片（如「实时故障信息」）。结构与标准面板一致（60px 标题区 + 圆环图标 + 标题栏右上组件），差异以下表为准。

| 项 | 值 |
|---|---|
| 卡片宽度 | **340px** |
| 卡片容器 | **完全透明**——无底色、无线框、无阴影：`background: transparent`、`backdrop-filter: none`、`box-shadow: none`、`border: 0`（四项须同时设置，仅设透明底色仍会留下毛玻璃/阴影痕迹；做法同 `dash-panel--map`） |
| 选择卡片 | 列表内可点选的卡片，宽 **300px**（= 340px − 左右内边距各 20px），圆角 8px，高度随内容自适应 |
| 选择卡片 default | 透明，无底色、无描边 |
| 选择卡片 hover | 主色 6% 底（`rgba(104,160,248,.06)`） |
| 选择卡片 selected | 主色 12% 底（`rgba(104,160,248,.12)`）；**不加左侧主色条、不加描边**（区别于第 9 节树/导航列表的选中态）。**选中态仅第一行文本采用主题色并加粗**：第一行指选择卡片的**第一个子元素**（主题色两档见 `design-tokens.md` §3），其内的文字取**字体主题色 `#8CBCFF`** 并**加粗**（`font-weight: 700`）；其余行的文字、图标等元素，以及标签（`dash-tag`）内的字体，均保持原样，不随选中态变化。白色变体第一行文字为 `#2F7DE1`（见第 13 节） |
| 选择器 | 位于列表上方，宽 **300px**（与选择卡片等宽），是第 5 节「默认宽 200px」的**特例**；下拉面板与文本框同宽，下拉选项宽 **292px**（与弹窗左右间距各 **4px**，同第 5 节菜单几何规格）；高度、描边、字号等其余规格不变 |
| 列表滚动 | 列表套 `<el-scrollbar>` 接管滚动（交互由组件内建，不自建；不加 `always`）；滚动条遵循第 4 节规范：**仅鼠标悬浮于列表时显现**，粗 6px、圆角 3px、滑块 `#96C0FA` 15%、悬浮/点击滑块 25%。**位置为特例**：滚动条**置于列表右侧（列表外面），与列表右缘间距 4px**，不叠在列表上——滚动容器比列表宽 10px（4px 间距 + 6px 滚动条），滚动条贴滚动容器右缘 |

```html
<section class="dash-panel dash-panel--list">
  <div class="dash-panel__header">
    <img class="dash-panel__ring" src="icons/panel-ring.svg" alt="" />
    <span class="dash-panel__title">实时故障信息</span>
    <div class="dash-panel__extra"><!-- 统计标签 / 操作 --></div>
  </div>
  <div class="dash-panel__body">
    <el-select suffix-icon="DashCaret" placeholder="全部处理状态"><!-- el-option… --></el-select>
    <el-scrollbar>
      <div class="dash-select-list">
        <div class="dash-select-card" :class="{ 'is-selected': selected }"><!-- 卡片内容 --></div>
      </div>
    </el-scrollbar>
  </div>
</section>
```

```css
.dash-panel.dash-panel--list {
  width: 340px;
  background: transparent; backdrop-filter: none; -webkit-backdrop-filter: none;
  box-shadow: none; border: 0;
}
.dash-panel.dash-panel--list .el-select { width: 300px; }          /* 提高特异性，盖过第 5 节的 .dash-panel .el-select { width: 200px } */
.dash-panel--list .el-select__popper.el-popper { width: 300px; }   /* 下拉面板与文本框同宽 */
.dash-panel--list .el-select__popper .el-select-dropdown__item { width: 292px; } /* 下拉选项与弹窗左右间距各 4px；提高特异性盖过 .el-select__popper .el-select-dropdown__item 的 192px */
.dash-select-card { --dash-select-card-text: #8CBCFF; width: 300px; border-radius: var(--dash-radius-md); cursor: pointer; }  /* 选中态第一行文字的主题色 */
.dash-panel--list .dash-panel__body { padding-right: 10px; }          /* 滚动容器比列表宽 10px（4px 间距 + 6px 滚动条）；卡片与选择器宽度不变 */
.dash-panel.dash-panel--list .el-scrollbar__bar.is-vertical { right: 0; } /* 滚动条置于列表右侧外面，与列表右缘间距 4px；提高特异性盖过 .dash-panel .el-scrollbar__bar.is-vertical 的 right: 4px */
.dash-select-card:hover { background: rgba(104, 160, 248, .06); }
/* 选中态：仅第一行（卡片的第一个子元素）内的文字取字体主题色并加粗（700）；:where 不计入特异性，整条为 (0,3,0)，可盖过第一行内单类名的文字颜色与字重 */
.dash-select-card.is-selected { background: rgba(104, 160, 248, .12); }
.dash-select-card.is-selected > :first-child,
.dash-select-card.is-selected > :first-child :where(*:not(.dash-tag):not(.dash-tag *)) { color: var(--dash-select-card-text); font-weight: 700; }
.dash-select-card.is-selected > :first-child :where(.dash-tag, .dash-tag *) { font-weight: 400; }  /* 字重会被标签继承，须显式还原为常规字重；标签颜色由自身规则决定，不受影响 */
/* 白色变体：统一为白色变体主题色，选中态规则无需改写 */
body.dash-light .dash-select-card { --dash-select-card-text: #2F7DE1; }
```

选中态颜色经 `.dash-select-card` 上的变量 `--dash-select-card-text` 下发，白色变体只需覆盖该变量（`#2F7DE1`），页面须实际写出这条覆盖规则。第一行须是选择卡片的第一个子元素，第二行及以后的内容排在其后；第一行内用内联 `style` 写死的颜色和字重不会被该规则覆盖。

选择卡片内部的排版（行数、行内元素、字号、内边距）、卡片之间的间距、选择器与列表之间的间距暂未登记，按页面内容排布，确定后再补充。模板实现见 `assets/template-html/index.html`（`.dash-panel--list` 样式块）。

### 变体：玻璃数据卡片 dash-metric-strip（单独显示数据指标的模块卡片）

适用：顶排单行展示数据指标的模块卡片——**无标题区、无圆环图标**，卡片直接承载 `.dash-metrics` 指标内容。视觉参数与标准面板不同时，以本节为准。

```css
.dash-metric-strip {
  position: relative;
  border-radius: 8px;
  background: var(--dash-metric-bg);
  backdrop-filter: blur(200px);
}
/* 描边：伪元素 + mask 排除法绘制 1px 渐变环
   （注意：不要用「透明 border + 双背景 padding-box/border-box」实现——该方案在 1px 边带上渲染不出可见描边，实测失效） */
.dash-metric-strip::before {
  content: ""; position: absolute; inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: var(--dash-metric-border);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
  pointer-events: none;
}
```

| 项 | 值 |
|---|---|
| 填充 | `--dash-metric-bg`：`#96C0FA` 左上→右下对角线性渐变 4%→8%（CSS 135deg） |
| 描边 | `--dash-metric-border`：1px `#96C0FA` 线性渐变——渐变线左上→右下、60° 倾斜并与图形居中（CSS 150deg），色标 0% 15% / 15% 10% / 50% 0% / 85% 10% / 100% 25%；线粗恒为 1px |
| 背景模糊 | `blur(200px)`（指标卡专用值，区别于标准面板的 25px） |
| `.dash-panel__body` | `padding: 12px 0`——上下 12px、左右 0px |
| `.dash-metrics` | 在 body 内**按卡片长度自适应分割相应数量**（等分：`flex: 1 1 auto` / `repeat(auto-fit, minmax(0, 1fr))`），放几个由可用长度决定，不固定列数 |
| 指标内容 | 在 `.dash-metrics` 内**靠左对齐**布置；指标内容与 `.dash-metric` 左边距 **32px** |
| 底座图标 | 指标内容**左侧**采用「底座资源 + 中心图标」组合（见本节开头通用规格）：底座引用 `assets/icons/metric-base-shell.svg`，**56×56**（玻璃数据卡片专用值，区别于指标条的 60×60），中心图标按语义取 Heroicons Solid；禁止 CSS 重绘 |
| 指标文字 | 仅两行，**不含第三行状态类信息**：名称 **18px** `#FFFFFF` 100%；数值 **28px** / 500 / `#8CBCFF` 100%，单位 16px `#FFFFFF` 70% 与数值同行内联（2px）；名称行与「数值+单位」行间距 **4px**；文字块**上下居中**于 56px 底座图标；名称/数值超出以省略号截断（文字块距 `.dash-metrics` 右缘 24px） |
| 编组左右间距 | 玻璃数据卡片与**左右相邻模块卡片的间距均为 36px**（编组间距 16px 基础上，卡片两侧 `margin: 0 20px`）；通栏玻璃卡左右无相邻卡片时该规则不适用，保持通栏。**白色变体首页**：玻璃卡固定 **884px** 并置于中列顶部，三列 `454px / 884px / 454px`、列间距 36px（见 `design-tokens.md` §12.5） |
| 指标过多 | 超出自适应容量时，改用 `el-carousel`（走马灯）分页轮播，每页容纳容量个指标 |
| 交接分割线 | 相邻 `.dash-metrics` 交接处：宽 1px、高 36px、`rgba(255, 255, 255, .35)`（`--dash-metric-divider`），垂直居中 |

## 2. 指标条 indicator

### 带底座指标图标（通用规格）

所有「带底座图标的指标」（指标条、玻璃数据卡片、指标类模块卡片模板一）统一由**底座资源 + 中心图标**组合实现，禁止用单个固定图标资源代替：

| 项 | 值 |
|---|---|
| 底座 | 引用 `assets/icons/metric-base-shell.svg`（60×60 纯底座：圆角 8px、`#69A5FA` 25% 填充），**禁止 CSS 重绘**；常见尺寸 60×60（指标条 / 模板一）、56×56（玻璃数据卡片）；白色变体改用 `metric-base-shell-light.svg`（见第 11 节） |
| 中心图标 | Heroicons **Solid**（面性）静态 SVG，按指标名称语义选择（告警 `bell`、设备 `cpu-chip`、统计 `chart-bar`、总览 `presentation-chart-line`、预测/功率 `bolt`、互济/网络 `globe-alt`、返回/回归 `home`）；经 CSS `mask` 引入，不用 `el-icon` |
| 图标—底座比例 | 中心图标视觉尺寸约为底座的 **75%**：60px 底座 → 45px 图标；用百分比（`inset: 12.5%` / `width: 75%; height: 75%`）实现，任意缩放时比例固定 |
| 图标填充 | 左上→右下线性渐变 `linear-gradient(135deg, #8CECFF 0%, #508EE5 100%)` |
| 图标外阴影 | `filter: drop-shadow(0 0 20px rgba(105, 165, 250, .35))`（#69A5FA 35%，模糊 20px） |
| 资产约束 | SVG 内部禁止 `<mask>` / `<filter>`；渐变与外阴影在 HTML/CSS 层实现，SVG 资源保持纯路径/纯色块 |
| 视觉校验 | Solid 资源在 **45px** 显示尺寸下必须肉眼呈现块面感；若某 Solid 图标主要由细线/镂空构成而仍像线性图标（如 `arrow-path`），必须直接替换为块面更明确的 Solid 图标（如 `home` / `bolt` / `bell`），不得改用 outline 资源或自行重绘 |

```html
<div class="dash-metric__base" style="--metric-icon: url('icons/heroicons/bell.svg')">
  <span class="dash-metric__glyph"></span>
</div>
```

```css
.dash-metric__base {
  position: relative;
  width: 60px; height: 60px; flex: 0 0 60px;
  background: url('icons/metric-base-shell.svg') center / contain no-repeat;
}
.dash-metric__glyph {
  position: absolute; inset: 12.5%;        /* 75% = 45/60，底座缩放时比例不变 */
  background: linear-gradient(135deg, #8CECFF 0%, #508EE5 100%);
  -webkit-mask: var(--metric-icon) center / contain no-repeat;
  mask: var(--metric-icon) center / contain no-repeat;
  filter: drop-shadow(0 0 20px rgba(105, 165, 250, .35));
}
```

```html
<div class="dash-metrics">
  <div class="dash-metric">
    <div class="dash-metric__icon"><i class="el-icon">…</i></div>
    <div>
      <div class="dash-metric__label">微网群自平衡率</div>
      <div class="dash-metric__value">97<span>%</span></div>
    </div>
  </div>
</div>
```

| 项 | 值 |
|---|---|
| 布局 | 4 列等宽，间距 12px（上下左右均 12px） |
| 图标底座 | 采用「底座资源 + 中心图标」组合（见本节开头通用规格）：底座引用 `assets/icons/metric-base-shell.svg`，60×60；中心图标按指标语义取 Heroicons Solid；禁止 CSS 重绘。**仅用于「重要指标」**，重要指标清单待补充 |
| 标签 | 12px `#8090A0` |
| 数值 | 20px / 500 / `#FFFFFF`，单位 12px 同基线 |
| 数值变化 | 上升用 `--el-color-danger`，下降用 `--el-color-success`（电力行业惯例：涨红跌绿），带 12px 箭头 |

### 变体：指标类模块卡片 · 模板一 dash-metric-card（带底部图层）

与玻璃数据卡片（`dash-metric-strip`）**不是同一组件**：玻璃数据卡片是独立模块卡片（80px 高、渐变描边、blur 200），模板一是**面板内**的指标单元（带 8px 圆角底部图层），用于面板 body 内 2×2 / 自适应网格布局。样例页为工作区 `home-template.html` 左列底部面板（Skill 模板 `assets/template-html/home.html`）。

**适用范围**：面板内**带大图标的指标类模块卡片**一律采用模板一的「底座资源 + 中心图标」组合（`metric-base-shell.svg` + Heroicons Solid 语义图标，禁止 CSS 自绘彩色圆形/方形图标容器）；**无底座图标**的指标单元一律采用模板二（矩形符号），指标名称前**不得再加任何其他图标**（底座图标、el-icon 等均不允许——符号与图标二选一）；指标需**标注发生时间**（如峰值负荷及其出现时间）时采用模板三。

```html
<div class="dash-metric-cards">
  <div class="dash-metric-card">
    <div class="dash-metric__base" style="--metric-icon: url('icons/heroicons/globe-alt.svg')"><span class="dash-metric__glyph"></span></div>
    <div class="dash-metric-card__text">
      <div class="dash-metric-card__label">自平衡率</div>
      <div class="dash-metric-card__value">97<span class="dash-metric-card__unit">%</span></div>
    </div>
  </div>
</div>
```

| 项 | 值 |
|---|---|
| 容器 `.dash-metric-cards` | `display: grid`，按面板 body 大小自适应等分（如 `repeat(2, minmax(0,1fr))`），间距 12px；单个单元高度控制在 **48–80px** |
| 底部图层 | 单元 `::before`，`inset: 0`（上下左右边距 0）、圆角 `8px`、填充 `rgba(150, 192, 250, .05)`（`#96C0FA` 5% 不透明度） |
| 带底座图标 | 采用「底座资源 + 中心图标」组合（见本节开头通用规格）：底座引用 `assets/icons/metric-base-shell.svg`，固定 **60×60px**；中心图标按语义取 Heroicons Solid、视觉约 45px；横排布置时与单元左边距 **16px**、与文字横向间距 12px；纵排布置时水平居中、与名称行间距 **20px**（纵向长方形容器）或 **16px**（近似 1:1 容器，见下方纵排变体） |
| 名称 | 16px `#FFFFFF` 100% |
| 数值 | 20px / 500 / `#8CBCFF` 100%（数字字体 `--dash-font-numeric`），**单位不与数值分行**：单位 16px `#FFFFFF` 70%，与数值同行内联、间距 2px |
| 文字行距 | 名称行与「数值+单位」行间距 **4px**；横排布置时文字块与图标垂直居中对齐 |

```css
.dash-metric-cards { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); grid-template-rows: repeat(2, minmax(48px, 80px)); gap: 12px; height: 100%; min-height: 0; }
.dash-metric-card {
  position: relative;
  display: flex; align-items: center; gap: 12px;
  padding-left: 16px; min-width: 0; min-height: 48px;
}
.dash-metric-card::before {
  content: ""; position: absolute; inset: 0;
  border-radius: 8px;
  background: rgba(150, 192, 250, .05);
  pointer-events: none;
}
.dash-metric-card > .dash-metric__base {
  position: relative;
  width: 60px; height: 60px; flex: 0 0 auto; align-self: center;
}
.dash-metric-card__text {
  position: relative; min-width: 0;
  display: flex; flex-direction: column; justify-content: center;
  row-gap: 4px; /* 名称行与「数值+单位」行间距 4px */
}
.dash-metric-card__label { font-size: 16px; line-height: 1; color: #FFFFFF; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.dash-metric-card__value { font-size: 20px; line-height: 1; font-weight: 500; color: #8CBCFF; font-family: var(--dash-font-numeric); white-space: nowrap; }
.dash-metric-card__unit { font-size: 16px; line-height: 1; color: rgba(255, 255, 255, .7); margin-left: 2px; }
```

### 变体：模板一 · 纵排布置（纵向长方形 / 近似 1:1 容器）

指标容器为**纵向长方形**或**纵横比近似 1:1** 时，底座图标、指标名称、「数值+单位」（仍同一行）优先采用**上下居中对齐的纵排布置**：图标在上、名称行与数值行依次在下，整组在单元内垂直居中、水平居中同轴；横排（横向长方形容器）仍用上方默认布置。

| 项 | 值 |
|---|---|
| 布置 | 图标（60×60px）在上，名称行、「数值+单位」行依次在下；整组垂直居中于单元 |
| 图标—名称间距 | **20px**（纵向长方形容器，`.dash-metric-card--stack`）／ **16px**（近似 1:1 容器，`.dash-metric-card--stack--sq`） |
| 名称—数值行距 | **8px**（仅纵排布置，覆盖基础的 4px） |
| 单元最小高度 | 约 128px（60 图标 + 20 间距 + 16 名称 + 8 行距 + 20 数值，留余量取 128px） |

```html
<div class="dash-metric-cards">
  <div class="dash-metric-card dash-metric-card--stack">  <!-- 纵向长方形；近似 1:1 追加 dash-metric-card--stack--sq -->
    <div class="dash-metric__base" style="--metric-icon: url('icons/heroicons/bell.svg')"><span class="dash-metric__glyph"></span></div>
    <div class="dash-metric-card__text">
      <div class="dash-metric-card__label">告警总数</div>
      <div class="dash-metric-card__value">4897<span class="dash-metric-card__unit">条</span></div>
    </div>
  </div>
</div>
```

```css
.dash-metric-card--stack { flex-direction: column; justify-content: center; padding-left: 0; gap: 0; }
.dash-metric-card--stack > .dash-metric__base { width: 60px; height: 60px; }
.dash-metric-card--stack .dash-metric-card__text { align-items: center; margin-top: 20px; row-gap: 8px; }  /* 纵向长方形：图标—名称 20px、名称—数值 8px */
.dash-metric-card--stack--sq .dash-metric-card__text { margin-top: 16px; }                    /* 近似 1:1：图标—名称 16px */
```

### 变体：指标类模块卡片 · 模板二（矩形符号 · 无底座图标）

底部图层、名称/数值/单位的字号颜色与数字字体均与模板一一致，差异如下：

| 项 | 值 |
|---|---|
| 容器 `.dash-metric-cards--v2` | 同模板一 grid 均分，但单格高度**最小 48px、最大值不限制**（`grid-template-rows: minmax(48px, auto)`） |
| 底座图标 | 无——以 6×6 矩形符号替代 |
| 矩形符号 | 6×6px、圆角 1px、`#69A5FA` 100%（`.dash-metric-card__bullet`），距单元左缘 **16px**，与名称文字间距 **12px**，与名称行上下居中对齐；名称前**不得再加其他图标** |
| 文字左边距 | 名称/数值/单位距单元左缘 **34px**（16px 符号左距 + 6px 符号宽 + 12px 文字间距） |
| 行距 | 名称行与「数值+单位」行间距随单元高度自适应 **0–8px**：文字块高度 `calc(100% - 24px)`，`row-gap: clamp(0px, calc((100% - 36px) / 2), 8px)` |
| 数值行内容 | 两种形态：① **状态标签**（`dash-tag`，首页样例未指明内容时默认仅主色/成功色，见 `layout-rules.md` 第 10 节）；② **数字类数值**——遵循模板一规则（20px/500 `#8CBCFF` 数字字体，单位 16px 白 70% 同行、间距 2px） |
| 面板 body 间距 | 模板二所在面板的 body 遵循标准规则（内容距卡片上缘 60px、下 16px、左右 20px），**不额外加 `padding-top`** |
| 名称截断 | 名称文字由 `__label-text` 内层元素承担省略号截断（符号在 flex 行内，不被 label 的 overflow 裁切） |

```html
<div class="dash-metric-cards dash-metric-cards--v2">
  <div class="dash-metric-card dash-metric-card--v2">
    <div class="dash-metric-card__text">
      <div class="dash-metric-card__label"><span class="dash-metric-card__bullet"></span><span class="dash-metric-card__label-text">自平衡率</span></div>
      <div class="dash-metric-card__value">97<span class="dash-metric-card__unit">%</span></div>
    </div>
  </div>
</div>
```

```css
.dash-metric-cards--v2 { grid-template-rows: minmax(48px, auto); }
.dash-metric-card--v2 { padding-left: 34px; }
.dash-metric-card--v2 .dash-metric-card__text { height: calc(100% - 24px); row-gap: clamp(0px, calc((100% - 36px) / 2), 8px); }
.dash-metric-card--v2 .dash-metric-card__label { display: flex; align-items: center; gap: 12px; overflow: visible; }
.dash-metric-card__bullet { flex: 0 0 auto; width: 6px; height: 6px; border-radius: 1px; background: #69A5FA; margin-left: -18px; }
.dash-metric-card__label-text { flex: 1 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```

### 变体：指标类模块卡片 · 模板三（矩形符号 · 名称行内数值 · 时间行）

底部图层、矩形符号（距容器左缘 16px、与文字间距 12px）、名称/数值/单位字号颜色与行距规则均与模板二一致，差异如下：

| 项 | 值 |
|---|---|
| 容器 `.dash-metric-cards--v3` | 同模板二 grid 均分（`grid-template-rows: minmax(48px, auto)`） |
| 名称行 | 矩形符号 + 指标名称 +「数值+单位」**同行**：数值/单位沿用模板一数值规格（20px/500 `#8CBCFF` 数字字体，单位 16px 白 70% 同行 2px）；数值 `margin-left: auto` **与容器靠右对齐、右边距 16px**（由 label 行 `padding-right: 16px` 提供），数值与名称 **Y 轴居中对齐**（label 行 `align-items: center`）。文字块须 `flex: 1 1 auto` 占满单元宽度、名称文字 `flex: 0 1 auto` 不抢占剩余空间，否则 `margin-left: auto` 不生效、数值无法贴右 |
| 时间行 | 第二行：**具体日期 + 具体时间**两个数值（各占一段、间距 8px），**12px `#FFFFFF` 35%**（`rgba(255, 255, 255, .35)`），**与容器靠右对齐、右边距 16px** |
| 行距 | 第一、二行间距遵循模板二规则：文字块高度 `calc(100% - 24px)`，`row-gap: clamp(0px, calc((100% - 36px) / 2), 8px)` |
| 名称截断 | 同模板二 `__label-text`；数值靠右固定、不参与截断 |

```html
<div class="dash-metric-cards dash-metric-cards--v3">
  <div class="dash-metric-card dash-metric-card--v3">
    <div class="dash-metric-card__text">
      <div class="dash-metric-card__label"><span class="dash-metric-card__bullet"></span><span class="dash-metric-card__label-text">#1变</span><span class="dash-metric-card__value">1374<span class="dash-metric-card__unit">kW</span></span></div>
      <div class="dash-metric-card__time"><span>2026-06-16</span><span>07:25:00</span></div>
    </div>
  </div>
</div>
```

```css
.dash-metric-cards--v3 { grid-template-rows: minmax(48px, auto); }
.dash-metric-card--v3 { padding-left: 34px; }
.dash-metric-card--v3 .dash-metric-card__text { flex: 1 1 auto; height: calc(100% - 24px); row-gap: clamp(0px, calc((100% - 36px) / 2), 8px); }
.dash-metric-card--v3 .dash-metric-card__label { display: flex; align-items: center; gap: 12px; overflow: visible; padding-right: 16px; }
.dash-metric-card--v3 .dash-metric-card__label-text { flex: 0 1 auto; }
.dash-metric-card--v3 .dash-metric-card__value { margin-left: auto; flex: 0 0 auto; }  /* 数值靠右（右边距 16px 由 label padding-right 提供）、与名称 Y 轴居中 */
.dash-metric-card--v3 .dash-metric-card__time { display: flex; justify-content: flex-end; gap: 8px; padding-right: 16px; font-size: 12px; line-height: 1; color: rgba(255, 255, 255, .35); }
```

## 3. 状态徽标 tag

统一使用 `el-tag`，`effect="plain"`，只改颜色。

| 语义 | 颜色（文字；底色为其 25%） | 场景 |
|---|---|---|
| 正常 / 达标 / 成功 / 已执行 | `#79F2D4` | 运行正常、达标、执行成功 |
| 待启动 / 未解锁 / 已结束 | 文字 `#FFFFFF` 90%（`rgba(255, 255, 255, .9)`）；底色 `rgba(255, 255, 255, .15)`（白 15%） | 中性态 |
| 警告 / 待处置 | `#F7BC63` | 待处理态 |
| 故障 / 越限 / 告警 | `#F26193` | 异常态 |
| 进行中 / 已启动 | `#8CBCFF` | 过程态 |

标签使用上表**专用色板**，不等同于 `--el-color-*` 语义色（后者仍用于按钮、进度条等）；中性态（info）文字 `#FFFFFF` 90%、底色白 15%。

规格：字号 16px，圆角 8px，无描边，底色取对应专用色 25%（info 为白 15%、文字白 90%）；内边距**上下 5px、左右 18px**（高随文字自适应）——实现为 `padding: 4px 18px 6px`，因中文字体（Noto Sans SC）墨迹中心相对行盒中心**偏下 1px**（canvas 实测），上下不对称内边距作光学修正，视觉等效上下各 5px；`line-height: 1`（不继承单元格 23px 行高）、`vertical-align: middle`。

表格内使用约束：

| 要点 | 规则 |
|---|---|
| 一色一状态 | 同一表格中，一种标签颜色只允许对应一种状态文本，**不允许同色不同文本**出现 |
| 等宽对齐 | 同一表格中的状态标签**长度保持一致**：宽度统一取**本表**最长标签的宽度（= 左右内边距 36px + 字数 × 16px；2 字 68px、3 字 84px、4 字 100px），文字居中对齐、上下行对齐。**作用域是单个表格**——每张表格独立取本表最长标签宽度，**互不跟随其他表格**（如首页告警列表样例标签均为 2 字文本，应自适应取 68px，不跟随界面内其他表格的 84px）；实现：全局默认 `.dash-panel .el-table .dash-tag { min-width: 84px }`（3 字文本表格），2 字文本表格在状态列加 `class-name="col-status"` 覆盖为 `min-width: 68px` |

## 4. 表格 table

| 项 | 值 / 变量 |
|---|---|
| 表头底 | `#96C0FA` 5%（`rgba(150, 192, 250, .05)`）——表头即第一条斑马纹 |
| 表头文字 | 16px / `#FFFFFF` 70% / 500 |
| 行背景 | 斑马纹：表头下第一行透明，第二行 `#96C0FA` 3%（`rgba(150, 192, 250, .03)`），以此类推交替 |
| 行 hover | `--el-table-row-hover-bg-color: rgba(104,160,248,.12)` |
| 行高 | 40px |
| 分隔线 | 无——取消横线划分，仅用斑马条纹分隔 |
| 斑马纹 | 开启 |
| 表格文字 | 16px；正文 `#FFFFFF` 100%（`--el-table-text-color: #FFFFFF`） |
| 文本折行 | 不折行——单元格文本单行展示；**≤20 字的文本必须完整显示**，不出现省略号或被裁切；仅超 20 字的长文本允许省略号截断（配 `show-overflow-tooltip`） |
| 列分布 | 列在表格内**均匀分布**：不写死 `width`，用 `min-width` 按内容估宽（保证 ≤20 字完整显示、不压缩列宽；估宽参考：时间列 192、状态列居中位 108 / 末列位 124=84px 标签+24px 内边距+24px 末列边距、首列须计入 24px 首列边距即 132、长文本列按内容估），剩余空间按比例均分；列间距至少 24px——`.cell` 内边距须显式设 `0 12px`（EP 2.9 起默认 8px，会导致列间距仅 16px 且末列内容溢出）；列内容总宽超出表格时 el-table 自动出**横向滚动条**，不压缩列宽。注意：表格所在模块卡片须设 `min-width: 0`，否则 grid 项会被表格 min-content 撑宽，横向滚动条与首末列边距都会失效 |
| 首末列边距 | 第一列内容距表格左缘 24px、最后一列内容距表格右缘 24px（`.cell:first-child` 左 24px / `:last-child` 右 24px） |
| 容器边距 | 表格组件同样遵循模块卡片容器规范：**表格距卡片右缘 20px、下缘 16px**——滚动容器 `.dash-panel__body--scroll { overflow: hidden }` 仅裁剪、沿用 `.dash-panel__body` 内边距（`0 20px 16px`），内部套 `<el-scrollbar>`（须设 `height: 100%`）接管滚动：竖向滚动整表（含表头）；横向溢出仍由 el-table 内建横向滚动处理 |
| 滚动条 | **遵循 Element Plus `el-scrollbar` 组件的滚动交互逻辑**（拖拽、点击跳转、显隐过渡全由组件内建，禁止自建交互 JS——不重复造轮子）；包裹须用 `<el-scrollbar>`（**不加 `always`**：滚动条仅在鼠标悬浮于滚动容器时显现，离开后按 EP 内建过渡隐藏）。视觉仅做样式覆盖：粗细 **6px**（`.el-scrollbar__bar.is-horizontal` 高 6px / `.is-vertical` 宽 6px）、**距表格边缘 4px**（bar 自容器右/下缘内缩 `bottom/right: 4px`、叠于内容之上）、圆角 3px；配色 `#96C0FA`——**显现时滑块 15%**（`rgba(150, 192, 250, .15)`），**悬浮或点击/拖拽滑块时 25%**（`rgba(150, 192, 250, .25)`，thumb 为普通 div、`:hover/:active` 直接生效）。作用域 `.dash-panel`，同时覆盖面板级滚动条与 el-table 内建横向滚动条（列表模块卡片内选择卡片列表的滚动条位置为特例：置于列表右侧外面、与列表间距 4px，见第 1 节）；非面板滚动条（下拉、弹层等）仍用全局 4px `::-webkit-scrollbar` 规格、色同步为 `rgba(150, 192, 250, .15)` |
| 变量作用域 | EP 2.x 把 `--el-table-*` 变量定义在 `.el-table` 类上，写在 `:root` 的赋值不生效；须在 `.dash-panel .el-table` 上重新赋值，并在 th/td 上显式 `border-bottom: none` 去横线 |
| 排序图标 | 12px `#5C6B82` |
| 操作列 | 表头「操作」；文字按钮带下划线、无矩形底座（无背景/描边），`#8CBCFF` 100%（`.dash-link`） |
| 空态 | 居中 12px `#5C6B82` |

表头不居中、列宽按内容分配；数值列右对齐并开启 `tabular-nums`。

## 5. 表单控件（选择器 / 输入框及其变体）

`el-select`、`el-input` 及以其为基础的变体（`el-date-picker` 等）统一以下规格。**仅调整样式，交互逻辑（悬浮、聚焦、清除、下拉展开、键盘导航等）一律遵循 Element Plus 组件规范，不做自定义交互**：

| 项 | 值 |
|---|---|
| 尺寸 | 默认宽 **200px**、高 **32px**（显式声明，不依赖 EP 默认宽度）；列表模块卡片内宽 **300px**（特例，见第 1 节「列表模块卡片」） |
| 填充 | `#050E1A` 15%（`rgba(5, 14, 26, .15)`） |
| 描边 | **白色系**：默认 `#FFFFFF` 25%（`rgba(255, 255, 255, .25)`），悬浮 / 下拉展开 50%，禁用 25%；**选中新选项后下拉关闭即恢复 25%**（即使焦点仍留在文本框）；**粗细 1.5px**，圆角 **8px** |
| 框内文字 | 16px；**占位（默认/悬浮/禁用）`#FFFFFF` 35%**、聚焦 100%、下拉展开 70%；**选中值/已输入文字 `#FFFFFF` 100%**（禁用 35%）；选择器小箭头同框内控件色、**粗细 1.5px**（EP 默认箭头为填充式图标、粗细不可调，须以 `stroke-width: 1.5` 的自定义 chevron SVG 作 `suffix-icon`，见下方实现要点） |
| 名称（label） | 位于文本框前（左），**16px `#FFFFFF` 100%**，与文本框间距 **16px**；行内表单行间距仍 12px |
| 下拉面板 | **无描边、无阴影**；底色 `#96C0FA` 12%（`rgba(150, 192, 250, .12)`）+ `backdrop-filter: blur(150px)` 毛玻璃；圆角 **8px**、宽 **200px**（与文本框同宽）、与文本框间距 **8px** |

EP 2.9 实现要点：`el-select` 边框由 `.el-select__wrapper` 的 `box-shadow` 绘制，`--el-input-border-color` 等变量不生效，须直接覆盖（已登记于 `element-plus-mapping.md` 例外登记）：

```css
.dash-panel .el-select { width: 200px; }
.dash-panel .el-select .el-select__wrapper,
.dash-panel .el-input .el-input__wrapper {
  min-height: 32px;
  background: rgba(5, 14, 26, .15);
  border-radius: 8px;
  box-shadow: 0 0 0 1.5px rgba(255, 255, 255, .25) inset;
  font-size: 16px;
}
/* 悬浮 / 聚焦 / 下拉展开：边框白 50% */
.dash-panel .el-select .el-select__wrapper.is-hovering,
.dash-panel .el-select .el-select__wrapper.is-focused,
.dash-panel .el-select .el-select__wrapper:hover,
.dash-panel .el-input .el-input__wrapper:hover,
.dash-panel .el-input .el-input__wrapper.is-focus { box-shadow: 0 0 0 1.5px rgba(255, 255, 255, .5) inset; }
/* 下拉展开：EP 2.9+ 焦点态可能不落在 wrapper 上，须按 input[aria-expanded] 显式判定 */
.dash-panel .el-select .el-select__wrapper:has(input[aria-expanded="true"]) { box-shadow: 0 0 0 1.5px rgba(255, 255, 255, .5) inset; }
/* 选中后下拉关闭：恢复白 25%（焦点仍在文本框也不保持 50%；悬浮时仍走上面的 50%） */
.dash-panel .el-select .el-select__wrapper:not(.is-hovering):not(:hover):has(input[aria-expanded="false"]) { box-shadow: 0 0 0 1.5px rgba(255, 255, 255, .25) inset; }
/* 禁用：底 96C0FA 15%、边框白 25%、文字与控件白 35% */
.dash-panel .el-select .el-select__wrapper.is-disabled,
.dash-panel .el-input .el-input__wrapper.is-disabled {
  background: rgba(150, 192, 250, .15);
  box-shadow: 0 0 0 1.5px rgba(255, 255, 255, .25) inset;
  color: rgba(255, 255, 255, .35);
}
/* 占位 35%；占位变色须限定空态（.is-transparent）——EP 选中值与占位共用同一元素切换 class，不限定时聚焦期间会盖住选中值 100% */
.dash-panel .el-select .el-select__placeholder { color: rgba(255, 255, 255, .35); }
.dash-panel .el-select .el-select__wrapper.is-focused .el-select__placeholder.is-transparent { color: rgba(255, 255, 255, .7); }
.dash-panel .el-select .el-select__selected-item { color: #FFFFFF; }  /* 选中值恒定 100%（含聚焦/展开，选中即生效） */
.dash-panel .el-input .el-input__inner { color: #FFFFFF; }
.dash-panel .el-input .el-input__inner::placeholder { color: rgba(255, 255, 255, .35); }
/* 框内控件：默认 35%，悬浮/聚焦/展开 70%；清除按钮悬浮 70% */
.dash-panel .el-select .el-select__suffix { color: rgba(255, 255, 255, .35); }
.dash-panel .el-select .el-select__wrapper.is-hovering .el-select__suffix,
.dash-panel .el-select .el-select__wrapper.is-focused .el-select__suffix { color: rgba(255, 255, 255, .7); }
.dash-panel .el-select .el-select__suffix .el-icon:hover { color: rgba(255, 255, 255, .7); }
```

下拉菜单（popper 传送至 body，样式须写在全局作用域）：

```css
.el-select__popper.el-popper {
  background: rgba(150, 192, 250, .12);
  backdrop-filter: blur(150px);
  border-radius: 8px;
  border: none; box-shadow: none;
  width: 200px;                          /* 与文本框同宽，避免按内容收缩成 198px */
  /* EP popper 默认在触发器下方 12px 处定位，须以 -4px 负外边距补偿，最终间距 8px */
  margin-top: -4px;
}
.el-select__popper.el-popper .el-popper__arrow { display: none; }   /* 无描边无阴影，箭头一并隐藏 */
.el-select__popper .el-select-dropdown__list { padding: 8px 0; }    /* 首/末选项距弹窗上下边 8px */
.el-select__popper .el-select-dropdown__item {
  height: 32px; line-height: 32px; width: 192px; margin: 0 auto;     /* 192×32、与弹窗水平居中（左右各 4px） */
  border-radius: 6px; padding: 0 10px;                               /* 文字 16px、左边距 10px、上下居中 */
  font-size: 16px; color: rgba(255, 255, 255, .7); background: transparent;
}
/* 选项悬浮/键盘导航：EP 2.9 悬浮类名为 is-hovering（不是 hover），须与 :hover 一并覆盖 */
.el-select__popper .el-select-dropdown__item.hover,
.el-select__popper .el-select-dropdown__item.is-hovering,
.el-select__popper .el-select-dropdown__item:hover { background: rgba(150, 192, 250, .12); color: #FFFFFF; }
/* 选中项（单选与多选统一，同多选规范）：底 69A5FA 25%、悬浮 35%、文字 8CBCFF；不加粗（EP 默认 is-selected 为 700，须覆写 400） */
.el-select__popper .el-select-dropdown__item.is-selected { color: #8CBCFF; background: rgba(105, 165, 250, .25); font-weight: 400; }
.el-select__popper .el-select-dropdown__item.is-selected.is-hovering,
.el-select__popper .el-select-dropdown__item.is-selected:hover { background: rgba(105, 165, 250, .35); }
/* 多选勾选图标（✓ 随选中项文字色） */
.el-select__popper .el-select-dropdown.is-multiple .el-select-dropdown__item.is-selected .el-icon { color: #8CBCFF; }
.el-select__popper .el-select__empty { color: rgba(255, 255, 255, .35); }
.el-select__popper .el-select-group__title { font-size: 14px; color: rgba(255, 255, 255, .35); }
/* 多选标签 */
.el-select__selection .el-tag { background: rgba(105, 165, 250, .25); color: #8CBCFF; }
.el-select__selection .el-tag:hover { background: rgba(105, 165, 250, .35); }
.el-select__selection .el-tag .el-tag__close { color: rgba(255, 255, 255, .35); }
.el-select__selection .el-tag .el-tag__close:hover { color: rgba(255, 255, 255, .7); background: transparent; }
/* 表单校验错误提示文字（危险色） */
.el-form-item__error { color: #F26193; }
```

注：选中项样式（单选与多选）**统一采用多选规范**——底色 69A5FA 25%/悬浮 35%、文字 `#8CBCFF`、**不加粗**（EP 默认 `.is-selected` 为 `font-weight: 700`，须覆写 400）；`.is-selected` 规则作用于单选与多选菜单，多选仅额外保留勾选图标着色规则。另两处 EP 2.9 实现陷阱：① 选项悬浮/键盘导航类名为 **`.is-hovering`**（非 `.hover`），且 `:hover` 与 `.is-selected` 同为 (0,3,0) 时后写的选中项规则会盖住悬浮效果，故选中项悬浮须显式写 `.is-selected.is-hovering` / `.is-selected:hover`；② 框内占位与选中值**共用同一元素切换 class**（空态带 `.is-transparent`），占位变色规则必须限定 `.is-transparent`，否则聚焦期间会盖住选中值 100%（表现为选中后要点空白处才变白）。

另：选中新选项后边框须立即由 50% 回到 25%；EP 选中后焦点可能仍停留在文本框（wrapper 是否带 `.is-focused` 随版本变化），因此边框状态改以 `input[aria-expanded]` 判定——展开 50%、关闭 25%，悬浮仍 50%。

箭头实现要点（1.5px 粗细）：EP 自带 `ArrowDown` 为填充式 SVG，CSS 无法改粗细；注册一个 `stroke-width: 1.5` 的 chevron 组件作 `suffix-icon`（`fill: none` + `currentColor`，颜色随 `.el-select__suffix` 状态变化，展开旋转由 el-icon 的 `is-reverse` 保留）：

```js
app.component('DashCaret', {
  render() {
    return Vue.h('svg', { viewBox: '0 0 12 12', width: '12', height: '12' }, [
      Vue.h('path', { d: 'M2.5 4.5L6 8l3.5-3.5', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' })
    ]);
  }
});
// 模板：<el-select suffix-icon="DashCaret">…</el-select>
```

### 交互状态颜色登记表（已补全）

选择器/输入框会随交互状态变化颜色的元素登记如下。状态定义：**状态1 默认**（未交互）、**状态2 悬浮**（鼠标悬停框体）、**状态3 聚焦**（点击获得焦点）、**状态4 下拉展开**（选择器菜单打开时框体及菜单内各元素）、**状态5 选项悬浮**（菜单内选项悬停）、**状态6 禁用**。线框粗细与箭头粗细不随状态变化，固定 **1.5px**；`—` 表示该元素在此状态下不存在、无需取值。

| 会变化的元素 | 状态1 默认 | 状态2 悬浮 | 状态3 聚焦 | 状态4 下拉展开 | 状态5 选项悬浮 | 状态6 禁用 |
|---|---|---|---|---|---|---|
| 文本字体颜色（框内·占位） | FFFFFF 35% | FFFFFF 35% | FFFFFF 100% | FFFFFF 70% | — | FFFFFF 35% |
| 框内选中值/已输入文字颜色（非占位） | FFFFFF 100% | FFFFFF 100% | FFFFFF 100% | FFFFFF 100% | — | FFFFFF 35% |
| 文本框底色 | 050E1A 15% | 050E1A 15% | 050E1A 15% | 050E1A 15% | — | 96C0FA 15% |
| 文本框边框颜色 | FFFFFF 25% | FFFFFF 50% | FFFFFF 50% | FFFFFF 50% | — | FFFFFF 25% |
| 文本框内控件颜色（箭头/前后缀图标） | FFFFFF 35% | FFFFFF 70% | FFFFFF 70% | FFFFFF 70% | — | FFFFFF 35% |
| 清除按钮颜色 | FFFFFF 35% | FFFFFF 70%（图标悬浮） | | | | |
| 下拉菜单底色 | — | — | — | 96C0FA 12% + blur 150 | 96C0FA 12% + blur 150 | — |
| 菜单内选项字体颜色 | — | — | — | FFFFFF 70% | FFFFFF 100% | — |
| 菜单内选项框底色 | — | — | — | 96C0FA 0%（透明） | 96C0FA 12% | — |
| 菜单内选中项底色（单选与多选统一） | — | — | — | 69A5FA 25% | 69A5FA 35% | — |
| 菜单内选中项字体颜色（单选与多选统一，不加粗） | — | — | — | 8CBCFF 100% | 8CBCFF 100% | — |
| 菜单外描边/阴影 | — | — | — | 无 | — | — |
| 菜单空态文字颜色 | — | — | — | FFFFFF 35% | — | — |
| 菜单加载中文字/图标颜色 | — | — | — | FFFFFF 35% | — | — |
| 菜单分组标题文字颜色（14px） | — | — | — | FFFFFF 35% | FFFFFF 70% | — |
| 表单错误提示文字颜色 | #F26193（危险色，恒定） | | | | | |

**多选专属补充**（选中项底色/文字已与单选统一为 69A5FA/8CBCFF 规范——见上表；以下为多选模式独有的元素）：

| 多选元素 | 下拉展开 | 选项悬浮 |
|---|---|---|
| 选中项勾选图标 ✓ | `#8CBCFF` | `#8CBCFF` |
| 标签（tag）底色 | 69A5FA 25% | 69A5FA 35% |
| 标签文字颜色 | `#8CBCFF` | `#8CBCFF` |
| 标签关闭按钮 ×（默认/悬浮） | FFFFFF 35% / FFFFFF 70% | — |

**菜单几何规格**：弹窗圆角 8px、宽 200px（与文本框同宽）、与文本框间距 8px、无描边无阴影；选项容器 192×32px、圆角 6px、与弹窗水平居中对齐（**选项容器与弹窗左右间距各 4px**；弹窗宽度变化时选项宽度随之取「弹窗宽 − 8px」，如列表模块卡片弹窗 300px 时选项宽 292px）、选项间无纵向间距、首/末选项距弹窗上下边 8px；选项文字 16px、上下居中、左边距 10px。

**未登记项的处理**：只读态边框、校验错误底色未另行登记 → 维持默认态表现；菜单滚动条 → 沿用面板滚动条规范（默认 15%/悬浮 25% `#96C0FA`）；日期选择器面板专属配色（单元格文字/今日标记/切换按钮等）**暂缓登记**，待有界面实例后再补充。

## 6. 按钮 button

| 类型 | 表现 |
|---|---|
| primary | 主色实心，文字 `#04122B`（深底反色，保证对比度），高 32px |
| primary hover | `--el-color-primary-light-3` |
| plain / 次要 | 透明底 + 主色 40% 描边 + 主色文字 |
| danger | 危险色实心，文字深色 |
| text | 主色文字，无边框，用于表格操作列 |
| disabled | `opacity: .45`，禁止点击 |

按钮不用渐变、不用投影、不做圆角胶囊（圆角固定 8px）。

## 7. 环形进度 / 占比

| 项 | 值 |
|---|---|
| 组件 | `el-progress type="dashboard"` 或 `type="circle"` |
| 线宽 | 10px |
| 底色环 | `rgba(104,160,248,.12)` |
| 进度色 | 按序列色取用，单个环形内不超过 4 段 |
| 中心文字 | 数值 20px / 500 / `#FFFFFF`，标签 12px / `#8090A0` |
| 渐变 | 允许 0°→360° 双色渐变（`--chart-1` → `--chart-2`） |

## 8. 步骤条 steps

| 状态 | 数字步骤框 / 数字 | 步骤标题 | 状态标签 |
|---|---|---|---|
| 已完成 | 绿色（取值见下表「状态色」） | 文字 `#FFFFFF` | 「已执行」成功色 |
| 进行中 | 绿色，另加呼吸动画（1.6s，仅透明度，作用于数字步骤框） | 沿用默认文字色 | 成功色 |
| 未解锁 | 灰白色（取值见下表「状态色」） | 文字 `#5C6B82` | 「未解锁」中性色 |

连接线：1px，已完成段用成功色（`--el-color-success`，暗色 `#4ED9A5`），未完成段为成功色 16% 不透明度（暗色 `rgba(78,217,165,.16)`）。

步骤条由「步骤容器」组成，每个容器框住数字步骤框、步骤标题、状态标签和下拉箭头：

| 要点 | 规则 |
|---|---|
| 数字步骤框 | 28×28px 方形，圆角 8px（`--dash-radius-md`）；底色为状态色 15% 不透明度；边框为状态色 100% 不透明度、1.5px 粗，**绘制在 28×28px 之内**（内部描边，不占用外部空间） |
| 数字 | 数字字体（`--dash-font-numeric`），16px，加粗（700），在数字步骤框内水平、垂直居中；颜色与数字步骤框同取状态色 |
| 状态色 | 已完成、进行中取规范内成功色 `--el-color-success`（暗色 `#4ED9A5`；白色变体见第 13 节）；未解锁取规范内灰白色——暗色 `#5C6B82`，白色变体取界面内占位 / 禁用灰 `#9AA7B8`（`--dash-text-4`） |
| 步骤标题 | 16px（`--dash-font-md`）；与数字步骤框**上下居中**对齐，左右间距 12px（`--dash-space-3`）；颜色按上方状态表 |
| 状态标签 | 采用第 3 节状态徽标（`dash-tag`）的规格与配色，色系与数字步骤框一致（成功色 / 中性色）；与步骤标题**左对齐**（距容器左缘 28px + 12px = 40px），与标题行上下间距 8px（`--dash-space-2`） |
| 下拉箭头 | 与步骤标题间距 8px（`--dash-space-2`） |
| 步骤容器 | 高 80px；左内边距 16px（`--dash-space-4`），右内边距 20px；内容整体在容器内垂直居中；**宽度自适应**——同一组件内所有容器统一取其中**最长一个容器**的宽度（渲染后测量，不写死数值） |
| 容器排列 | 各步骤组容器左右排列，间距自适应均分（两端对齐）；与模块卡片左右边距各 20px |
| 分支步骤 | 各步骤组默认排在同一排；某一步骤存在分支时，该步骤的各容器**上下成列**，间距 28px；列中**最上面一个与主线步骤对齐**（顶端对齐） |
| 连接线对齐 | 起于前一容器的右缘，止于后一容器的左缘；纵向对齐**序号与标题所在的行**，而不是容器的垂直中心，也不是下方的状态标签行 |
| 发散 / 收拢处 | 分支发散处的公共引出段、收拢处的公共汇入段及其箭头**只绘制一次**，不得由各分支连线各画一遍——同一段线叠加绘制会让 1px 线条的抗锯齿边缘叠加，显得更粗、更深 |
| 线条清晰度 | 连线的粗细、深浅必须**处处一致**，须按**屏幕物理像素**绘制：① 页面存在整体缩放（如缩放壳体按窗口比例缩放）时，连线图层须反向缩放抵消页面缩放；② 坐标须对齐到**物理像素中心**——把屏幕上的绝对位置乘以设备像素比（`devicePixelRatio`）后取 `Math.round(v) + 0.5`，再换算回图层坐标；线宽取设备像素比（即 1px）。**只对齐 CSS 像素是不够的**：在 125% / 150% 等系统缩放下，横线与竖线的抗锯齿结果不同，分支处的竖线会显得更粗更深或更细更浅 |

参考实现（白色变体业务页 `fault-diagnosis.html` 的关键样式）：

```css
.flow-track { display: flex; align-items: flex-start; justify-content: space-between; }  /* 容器两端对齐均分 */
.flow-group { display: flex; flex-direction: column; gap: 28px; }                        /* 分支步骤上下成列 */
.flow-node {
  --flow-tone: var(--el-color-success);                                                   /* 状态色；未解锁改为灰白色 */
  box-sizing: border-box; height: 80px; padding: 0 20px 0 16px;
  display: flex; flex-direction: column; justify-content: center;
}
.flow-node__head { display: flex; align-items: center; }                                  /* 标题与数字步骤框上下居中 */
.flow-node__num {
  flex: 0 0 28px; width: 28px; height: 28px; box-sizing: border-box; border-radius: var(--dash-radius-md);
  display: inline-flex; align-items: center; justify-content: center;
  background: rgba(22, 169, 122, .15);                                                    /* 状态色 15% */
  box-shadow: inset 0 0 0 1.5px var(--flow-tone);                                         /* 状态色 100%，1.5px，处于内部 */
  color: var(--flow-tone); font-size: var(--dash-font-md); font-weight: 700; font-family: var(--dash-font-numeric);
}
.flow-node__name { margin-left: var(--dash-space-3); font-size: var(--dash-font-md); }
.flow-node__caret { width: 12px; height: 12px; flex: 0 0 12px; margin-left: var(--dash-space-2); }
.flow-node__status { align-self: flex-start; margin: var(--dash-space-2) 0 0 40px; }       /* dash-tag：与标题左对齐，上间距 8px */
```

容器宽度由脚本在渲染后测量：先让容器按内容宽度（`width: max-content`）渲染，取最大值后统一下发；连接线按容器的实际位置绘制，窗口尺寸变化时重算——**必须监听窗口的 `resize` 事件**，不能只依赖画布的尺寸监听：页面带缩放壳体时（如按 1920×1080 等比缩放），切换全屏（F11）或拖动窗口只改变整体缩放比例，画布自身的布局尺寸不变，尺寸监听不会触发，连线图层会沿用旧的缩放比例而变粗、变深；重算须排在下一帧（`requestAnimationFrame`），以保证读取的是缩放壳体更新后的比例；每条连线拆成独立线段后按坐标去重，保证发散 / 收拢处的公共线段只画一次。连线图层 `.flow-lines` 设 `transform-origin: 0 0`，由脚本设置 `transform: scale(1 / (k * dpr))`（`k` = 画布 `getBoundingClientRect().width / offsetWidth`，`dpr` = `devicePixelRatio`），使图层的一个单位对应一个物理像素；线宽 `stroke-width` 取 `dpr`（即 1px，箭头随线宽等比缩放）；坐标先换算为物理像素并对齐到像素中心：

```js
const k = canvas.offsetWidth ? base.width / canvas.offsetWidth : 1;
const dpr = window.devicePixelRatio || 1;
svg.style.transform = `scale(${1 / (k * dpr)})`;            // 一个单位 = 一个物理像素
const snap = v => Math.round(v) + 0.5;                       // 物理像素中心
const edge = v => snap(v * dpr) - base.left * dpr;           // 屏幕横坐标 → 相对画布的物理像素
const line = v => snap(v * dpr) - base.top * dpr;
const x1 = edge(s.right), x2 = edge(t.left), y1 = line(s.y), y2 = line(t.y);
```

## 9. 树 / 导航列表

| 项 | 值 |
|---|---|
| 节点高度 | 32px |
| 选中 | 主色 12% 底 + 左侧 2px 主色条 + 文字 `#FFFFFF` |
| hover | 主色 6% 底 |
| 层级缩进 | 16px |
| 折叠图标 | 12px，`#8090A0` |
| 数字角标 | 12px，胶囊，主色 16% 底 |

## 10. 图表容器

- 统一用 ECharts，容器 `height: 100%`，`background: transparent`
- **曲线图表主体填满 body 内的 `.dash-metrics`**：`.dash-panel__body` 遵循模块卡片布局规范（距卡片上缘 60px、下 16px、左右 20px，不做豁免）；`.dash-metrics` 遵循第 1 节规范（网格间距 12px），曲线场景取单列 `grid-template-columns: minmax(0, 1fr)`、`height: 100%`，图表作为网格单元 `width/height: 100%` 填满；ECharts `grid: { left: 0, right: 0, top: 10, bottom: 0, containLabel: true }`（绘图区左右下边距 0；**顶部须预留 10px ≈ 最高刻度标签半高**——`top: 0` 时 y 轴最大值标签以顶部刻度线为中心，文字上半会被容器裁切，如「100」显示不全）
- **图例**（`.dash-legend--chart` + `.dash-panel__extra--legend`）：靠右固定，**距模块卡片右边 20px**；**Y 轴方向居中对齐模块卡片标题字体**（`top: 50%; transform: translateY(-50%)`，与 60px 标题栏内垂直居中的标题同轴，不再用固定 `top: 24px`）；图例间距 **24px**；色块 **14×14px 矩形、圆角 2px**；说明文字 **14px `#FFFFFF` 70%**，与色块间距 **8px**。**图表向量（系列）只有 1 个时不显示图例**（序列信息已由标题或数据类型下拉表达）。给曲线面板的图例专用修饰类，不影响通用图例/环图图例
- **图例与其他标题栏元素共存**（曲线面板）：图例仍按上条**绝对定位右上（距右 20px、垂直居中于标题）不变**；其余元素（下拉、图标按钮等，**不含单位标注**——已取消，见下方纵坐标规则）保持 `margin-left: auto` 靠右、在图例**左侧**依次排布（组件间距 24px，见第 1 节「标题栏右上组件通用规则」），并给操作区设置 `padding-right = 图例宽度 + 24px` 预留空间避免与图例重叠（图例宽度按项数估算：单项 ≈ 色块 14px + 间距 8px + 文字宽度，图例间距 24px）：
  
  ```html
  <!-- 曲线面板标题栏：其他操作靠右排布于图例左侧，图例绝对定位右上 -->
  <div class="dash-panel__header">
    <img class="dash-panel__ring" src="icons/panel-ring.svg" alt="" />
    <span class="dash-panel__title">负荷曲线样例</span>
    <div class="dash-panel__extra" style="padding-right: 148px;">  <!-- 148px = 图例宽度（约 124px）+ 24px 间距；不放「单位：xx」标注 -->
      <!-- 数据类控件（下拉、图标按钮等） -->
    </div>
    <div class="dash-panel__extra dash-panel__extra--legend">
      <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-1)"></i>今日</span>
      <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-2)"></i>昨日</span>
    </div>
  </div>
  ```
- **坐标轴**：横/纵刻度文字 **14px `#FFFFFF` 70%**，`axisLabel.margin: 8`（字体距图表基线 8px）
- **纵坐标单位**：**取消标题栏的「单位：xx」文字标注**（置于模块卡片上方碍眼、与图例/控件争夺空间）；单位以 `yAxis.axisLabel.formatter` **直接追加于纵坐标数值后**（如 `formatter: v => v + ' kW'`，右轴百分比等 `{value}%` 同理）；标题栏仅保留数据类控件与图例
- **横轴首尾标签贴边对齐 + 刻度均匀分布**：category 轴 `boundaryGap: false` 时两端标签默认以刻度为中心，会各溢出半个标签宽度到绘图区（基线）外；必须用 `axisLabel.formatter` + `rich` 让**首标签左缘对齐基线左端、尾标签右缘对齐基线右端**，中间标签仍以刻度为中心，**不得隐藏末标签规避溢出**。同时**显示出来的刻度标签必须均匀分布**——相邻显示标签的间距相等，不允许出现末尾两标签间距突变：`interval` 取固定步长 `k` 且 `(数据点数 − 1) % k === 0`（如 25 点取 `interval: 3`），或数据点较少（≤ 13）时 `interval: 0` 全显示；**禁止**用「偶数位 + 末索引」这类回调造成间距不均：
  
  ```js
  const edgeLabel = (labels, extra) => ({
    color: 'rgba(255,255,255,.7)', fontSize: 14, margin: 8, ...extra,
    formatter: (v, i) => i === 0 ? '{el|' + v + '}' : (i === labels.length - 1 ? '{er|' + v + '}' : v),
    rich: {
      el: { color: 'rgba(255,255,255,.7)', fontSize: 14, width: 0, align: 'left' },
      er: { color: 'rgba(255,255,255,.7)', fontSize: 14, width: 0, align: 'right' }
    }
  });
  // xAxis.axisLabel: edgeLabel(hours, { interval: 0 })        // 数据点少，全显示（等距）
  // xAxis.axisLabel: edgeLabel(hours, { interval: 3 })        // 25 点：0,3,…,24 等距且含首尾
  ```
- **零刻度基线**（`xAxis.axisLine`）`#FFFFFF` 70%；其余横向刻度基线（`yAxis.splitLine`，只保留横向）为**直线（实线）** `rgba(255, 255, 255, .15)`，不加虚线样式
- 面积图渐变：**仅当曲线向量（系列）< 4 时绘制** `rgba(色, .35) → rgba(色, .02)` 纵向渐变；**向量 ≥ 4 时不绘制面积渐变**（多序列渐变叠加互相混色、压暗面板并淹没折线）
- **柱状图柱宽与圆角**：柱顶圆角 **2px**（`itemStyle.borderRadius: [2, 2, 0, 0]`，仅左上/右上，底部直角）。柱宽与柱间距随向量数（系列数）变化——**1 或 2 个向量**：柱宽 **16px**（`barWidth: 16`）、柱间距 **12px**（单系列用 `barCategoryGap: 12`，多系列用 `barGap: 12`）；**≥ 3 个向量**：柱宽 **12px**（`barWidth: 12`）、柱间距 **8px**（`barGap: 8`），圆角不变
- **柱状图单向量渐变**：单一向量时柱体用**纵向渐变（下→上）`#5A76E5 → #85EDF3`**（`new echarts.graphic.LinearGradient(0, 1, 0, 0, [{ offset: 0, color: '#5A76E5' }, { offset: 1, color: '#85EDF3' }])`，色值固定、不随面板序列色变化）；多向量时仍按向量取 `--chart-*` 序列色、不做渐变
- **柱顶数值标签**：**12px `#FFFFFF` 100%**，与柱顶间距 **4px**（`label: { show: true, position: 'top', distance: 4, color: '#FFFFFF', fontSize: 12 }`），数字字体 `--dash-font-numeric`
- Tooltip：
  - **防裁切**：必须 `appendToBody: true` + `confine: false`，并给 `extraCssText: 'z-index: 9999;'`。ECharts 默认把弹窗挂在图表容器内，会被 `.dash-panel__body { overflow: hidden }` 遮盖；挂到 body 后可正常溢出图表边界
  - **弹窗图例色**：弹窗内色点必须与模块卡片右上角 `.dash-legend--chart` 的 `--chart-*` 序列色一致。序列除 `lineStyle.color` 外**必须同时写 `itemStyle.color`**（取 `--chart-*` 经 `getComputedStyle` 读取），否则 ECharts marker 会回落到默认调色板，与右上角图例不一致
  - **弹窗卡片 `.dash-chart-tooltip`**：沿用玻璃数据卡片 `--dash-metric-border` 的 **1px 渐变线框**（伪元素 + mask 排除法，不用透明 border 双背景）；填充改为 `--dash-chart-tooltip-bg`：`linear-gradient(135deg, rgba(5,14,26,.15) 0%, rgba(5,14,26,.20) 100%)`（#050E1A 15%→20%）；圆角 8px、无阴影、`backdrop-filter: blur(200px)`
  - 文字仍为 12px `#C0C8D0`

```js
const TOOLTIP = {
  trigger: 'axis',
  appendToBody: true,
  confine: false,
  className: 'dash-chart-tooltip',
  backgroundColor: 'transparent',
  borderWidth: 0,
  borderColor: 'transparent',
  borderRadius: 8,
  extraCssText: 'z-index: 9999;',
  textStyle: { color: '#C0C8D0', fontSize: 12 }
};
// 序列色：itemStyle.color 必须取 --chart-*（经 getComputedStyle 读取），与右上角图例同源
```

```css
.dash-chart-tooltip {
  border-radius: var(--dash-radius-md);
  background: var(--dash-chart-tooltip-bg) !important;
  border: none !important; box-shadow: none !important;
  backdrop-filter: blur(200px);
}
.dash-chart-tooltip::before {
  content: ""; position: absolute; inset: 0;
  border-radius: inherit; padding: 1px;
  background: var(--dash-metric-border);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
  pointer-events: none;
}
```

```js
// 曲线图表 option 关键项（样例：工作区 home-template.html / Skill 模板 assets/template-html/home.html）
const AXIS_TEXT = 'rgba(255, 255, 255, .7)';
const AXIS_BASELINE = 'rgba(255, 255, 255, .7)';
const AXIS_GRID = 'rgba(255, 255, 255, .15)';
grid: { left: 0, right: 0, top: 10, bottom: 0, containLabel: true },
xAxis: { axisLine: { lineStyle: { color: AXIS_BASELINE } }, axisLabel: { color: AXIS_TEXT, fontSize: 14, margin: 8 } },
yAxis: { splitLine: { lineStyle: { color: AXIS_GRID } }, axisLabel: { color: AXIS_TEXT, fontSize: 14, margin: 8 } },
```

### 变体：环状图（pie 圆环，替代原饼状图/玫瑰图规范）

- **图型**：环状图由 **N 个同心环**构成——每个向量一个环，共用同一圆心与**同一内径位置**（R0）；**环粗随数值从大到小依次递减 2px**：数值最大的向量最粗（**24px**），其余按数值降序依次 **22 / 20 / 18 / 16…px**（步进 2px），粗环向外扩展；扇区**圆角 2px**（`itemStyle.borderRadius: 2`）；**扇区间隙 4px**——同心环下各色块扇区角度首尾相接，须由每系列 `padAngle` 让出间隙：每侧 `2 / 该环外半径`（弧度→角度，随外径重算），相邻色块扇区间合计 **4px**（首尾相接规则见「实现要点」，两者叠加生效）；配色**引用 `--chart-1…n` Token**（`design-tokens.md` 第 6 节；ECharts 不解析 CSS 变量，须 `getComputedStyle` 读取后传入，禁止硬编码 hex），每环按向量序号取色，样例取 **4 个向量**
- **外径自适应**：最外环外缘随所在容器自适应，与容器**上下边距 12px**——外半径 = `min(容器宽, 容器高 − 24px) / 2`，且**最大外径不大于 80px**（外半径上限 80px，容器再大环也不再变大）；各环**内径位置一致**：R0 = `min(可用外半径, 80) − 最粗环粗 24px`。因环粗/内径/上限均无法用百分比表达，**`radius` 须以像素动态计算**，并在初始化与 `window.resize` 后重算
- **实现要点**：ECharts 单一饼图的扇区无法变厚——每个向量用**独立 `pie` 系列**，`data = [色块扇区, 透明补位扇区]`（补位扇区 `color: 'transparent'`、`emphasis.disabled`，tooltip formatter 对其返回空串以隐藏）；**起始角防重叠**——各系列 `startAngle = 90 − 360 × (前序向量数值和 / 数值总和)`，使色块扇区按向量顺序**顺时针首尾相接**（默认所有系列从 12 点钟起步会导致角度区间重叠）
- **模块卡片布局**：`.dash-metrics` 取**一排两列的等分网格**，直接对 `.dash-panel__body` 等分——容器 `width/height: 100%` 占满 body，`grid-template-columns: repeat(2, minmax(0, 1fr))` 左右两列各占 body 宽度的 **1/2**，`gap: 12px`；左图为环图单元、右列为图例单元：
  - **环图单元**（`.dash-metric-chart`）：环图**居中**布置（`center: ['50%', '50%']`）；单元上下内边距 **12px**（配合动态外半径，精确保证上下各 12px）；
  - **图例单元**（`.dash-metric-legend`）：图例组合**靠左**布置、**距容器左缘 16px**（`padding-left: 16px`）、整体垂直居中，竖排排列、**图例项间距随环状图大小自适应，范围 4–16px**（`gap: clamp(4px, calc((100% - 84px) / 3), 16px)`，84px ≈ 4 个图例项高度）；样式沿用曲线图表图例规范（`.dash-legend--chart`：色块 14×14px 矩形、圆角 2px，说明文字 14px `#FFFFFF` 70%，文字与色块间距 8px）
  - **图例占比数值**：每个图例项在**向量名称后追加占比数值**——数值 **18px `#FFFFFF` 100%**、数值单位 **16px `#FFFFFF` 70%**（同行、间距 2px）；**数值与单位靠右对齐**（`margin-left: auto`），**整个图例组合长度固定 160px**（`.dash-legend--chart` 在环状图图例内 `width: 160px`）。占比 = 向量数值 ÷ 数值总和 × 100%，保留 1 位小数（由 JS 按环图数据计算填入 `.dash-legend__value`，保证与环图数据同源）
- Tooltip、容器透明等其余项沿用第 10 节通用规则

```html
<div class="dash-metrics dash-metrics--pie">
  <div class="dash-metric-chart"><div class="chart" id="pie-demo"></div></div>
  <div class="dash-metric-legend">
    <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-1)"></i>正常运行<span class="dash-legend__num"><span class="dash-legend__value">66.7</span><i class="dash-legend__unit">%</i></span></span>
    <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-2)"></i>告警<span class="dash-legend__num"><span class="dash-legend__value">16.7</span><i class="dash-legend__unit">%</i></span></span>
    <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-3)"></i>备用<span class="dash-legend__num"><span class="dash-legend__value">11.1</span><i class="dash-legend__unit">%</i></span></span>
    <span class="dash-legend dash-legend--chart"><i class="dash-legend__swatch" style="background: var(--chart-4)"></i>离线<span class="dash-legend__num"><span class="dash-legend__value">5.6</span><i class="dash-legend__unit">%</i></span></span>
  </div>
</div>
```

```css
.dash-metrics.dash-metrics--pie { grid-template-columns: repeat(2, minmax(0, 1fr)); height: 100%; min-height: 0; }
.dash-metric-chart { display: flex; align-items: center; justify-content: center; padding: 12px 0; min-height: 0; }
.dash-metric-chart .chart { width: 100%; height: 100%; }
.dash-metric-legend { display: flex; flex-direction: column; align-items: flex-start; justify-content: center; padding-left: 16px; gap: clamp(4px, calc((100% - 84px) / 3), 16px); min-width: 0; }
.dash-metric-legend .dash-legend--chart { width: 160px; }  /* 图例组合总长固定 160px */
.dash-legend__num { margin-left: auto; display: inline-flex; align-items: baseline; }  /* 数值与单位靠右对齐 */
.dash-legend__value { font-size: 18px; line-height: 1; color: #FFFFFF; }  /* 数值 18px 白 100% */
.dash-legend__unit { font-style: normal; font-size: 16px; line-height: 1; color: rgba(255, 255, 255, .7); margin-left: 2px; }  /* 单位 16px 白 70% */
```

```js
// 环状图 option 关键项（N 个同心环：内径一致，环粗按数值从大到小 24/22/20/18…；外半径上限 80px、上下边距 12px 由单元内边距保证）
const el = document.getElementById('pie-demo');
const inst = echarts.init(el);
const palette = ['--chart-1', '--chart-2', '--chart-3', '--chart-4'].map(v => getComputedStyle(document.documentElement).getPropertyValue(v).trim());
const rows = [ /* 4 个向量 { name, value }，按向量顺序 */ ];
const total = rows.reduce((s, d) => s + d.value, 0);
const desc = [...rows].sort((a, b) => b.value - a.value);
const thk = d => 24 - 2 * desc.indexOf(d);   // 环粗按数值从大到小依次递减 2px（最粗 24px）
const series = rows.map((d, i) => ({
  name: d.name, type: 'pie', radius: [0, 0], center: ['50%', '50%'],
  startAngle: 90 - 360 * rows.slice(0, i).reduce((s, r) => s + r.value, 0) / total,  // 色块扇区顺时针首尾相接，防起始角重叠
  itemStyle: { borderRadius: 2 },  // 扇区圆角 2px
  label: { show: false },
  data: [
    { name: d.name, value: d.value, itemStyle: { color: palette[i] } },
    { name: '', value: total - d.value, itemStyle: { color: 'transparent' }, emphasis: { disabled: true } }  // 透明补位扇区
  ]
}));
inst.setOption({
  tooltip: { trigger: 'item', backgroundColor: '#0B2344', borderColor: 'rgba(104,160,248,.3)', textStyle: { color: '#C0C8D0', fontSize: 12 }, formatter: p => p.data.name ? p.marker + p.data.name + '：' + p.data.value : '' },  // 补位扇区（name 为空）不显示 tooltip
  series
});
const fitRing = () => {
  const outer = Math.min(Math.min(el.clientWidth, el.clientHeight) / 2, 80);   // 外半径上限 80px
  const inner = Math.max(outer - 24, 0);                                       // 各环内径位置一致（最粗 24px 向外顶满上限）
  inst.setOption({ series: series.map((s, i) => {
    const out = inner + thk(rows[i]);
    return { radius: [inner, out], padAngle: out ? Math.min(2 / out * 180 / Math.PI, 15) : 0 };  // 每侧 2px → 相邻色块扇区间隙 4px（随外径换算角度）
  }) });
};
fitRing();
document.querySelectorAll('.dash-metric-legend .dash-legend__value').forEach((v, i) => { v.textContent = (rows[i].value / total * 100).toFixed(1); });  // 图例占比数值与环图数据同源，保留 1 位小数
window.addEventListener('resize', () => { inst.resize(); fitRing(); });
```

## 11. 定制静态资源（assets/icons/）

项目定制图形一律使用以下 SVG 资源，按登记的位置规格引用，**禁止用 CSS/代码重绘近似形状**。

| 文件 | 内容 | 尺寸 | 位置规则 | 状态 |
|---|---|---|---|---|
| `interface-bg.svg` | 界面背景（静态资源，存放于 `assets/bg/`，工作区/模板 `bg/`） | 1920×1080 | 页面根背景：`background: url(...) center / cover no-repeat` 铺满视口，底色兜底 `--dash-bg-deep`。内容为 #1A4480 底 + 中心径向渐变（#002B66@0.5 → #001A40@0.75 → #001026），置于光带、内容层之下 | 无状态变化 |
| `metric-base-shell.svg` | 指标底座（**仅底座，不含中心图标**） | 60×60 | 指标条 / 玻璃数据卡片 / 模板一左侧的 `.dash-metric__base` 背景，圆角 8px、`#69A5FA` 25% 填充；中心图标另由 `heroicons/*.svg` 经 CSS mask 叠加（见第 2 节通用规格）。**资产约束：SVG 内部禁止 `<mask>` / `<filter>`**——Chromium GPU 光栅化下含 alpha 蒙版/滤镜的 SVG 会整图丢弃（软件渲染正常，表现为浏览器内图标空白、resize 时偶现），渐变与外阴影须在 HTML/CSS 层实现。白色变体改用 `metric-base-shell-light.svg` | 无状态变化 |
| `metric-base-shell-light.svg` | 指标底座——**白色变体专用**，启用 `light-white` 时替代 `metric-base-shell.svg` | 60×60 | 与 `metric-base-shell.svg` 几何完全相同，仅填充色改为 `#2F7DE1` 25%（主题色统一规则，见 `design-tokens.md` §12.2）；由白色变体样式 `body.dash-light .dash-metric__base { background-image: url("icons/metric-base-shell-light.svg"); }` 切换，尺寸与位置不变 | 无状态变化（仅白色变体使用） |
| `metric-base.svg` | 旧版合成底座图标（底座 + 固定中心图标，已不再用于新指标） | 60×60 | 仅为已有页面保留兼容；新指标一律改用 `metric-base-shell.svg` + Heroicons Solid 语义图标的组合 | 无状态变化 |
| `panel-ring.svg` | 面板标题圆环 | 40×40 | 面板左上角 `(7, 12)`，面板坐标系 | 无状态变化 |
| `panel-ring-light.svg` | 面板标题圆环——**白色变体专用**，启用 `light-white` 时替代 `panel-ring.svg` | 46.5×46.5 | 圆环图形与 `panel-ring.svg` 同大，在帧内右移 3.25px、下移 2.25px；按原始尺寸显示（不缩放到 40×40），定位在 `panel-ring.svg` 位置基础上左移 3.25px、上移 2.25px（模板 `(7, 10)` → `(3.75, 7.75)`）。渐变 `#2F7DE1 → #61A1F2 → #2F7DE1`，外发光 `#66A9FF` 80%、模糊 5px、向下 1px | 无状态变化（仅白色变体使用） |
| `nav-wave.svg` | 系统导航光带 | 1920×200（源帧） | 界面左上角 `(0, 0)`，**横向拉伸铺满视口宽度**（根节点已加 `preserveAspectRatio="none"`，高度恒 200px），伴随系统标题，置于内容层之下。斜线分割带位于视口宽度 29%–40%：左侧 0–29% 为系统名称分散对齐区（左缘 ≥48px，默认 40px、≥14 字降为 36px，折行均衡），右侧 40%–100% 为一级菜单均匀分布区（右缘 ≥48px，28px），见 layout-rules.md 第 7 节；opacity 默认 1，白色变体 `.65`（`--dash-wave-opacity`） | 无状态变化 |
| `menu-band-active.svg` | 一级菜单光带（选中） | 189×68 | 与选中一级菜单水平居中，`top: 44px`（界面坐标系）；opacity 默认 1，白色变体 `.65`（`--dash-band-opacity`） | 选中态 |
| `menu-band-hover.svg` | 一级菜单光带（悬浮） | 189×68 | 与悬浮一级菜单水平居中，`top: 44px`（界面坐标系）；opacity 同选中态 | 悬浮态 |
| `heroicons/*.svg` | 页面标签图标（Heroicons Solid 静态资源） | viewBox 24×24，图标盒 24×24（关闭按钮 17.6×17.6） | 页面标签内左侧图标位；经 CSS `mask` 引用，颜色随标签文字色。已下载：`home`（首页固定）、`bell`、`cpu-chip`、`chart-bar`、`presentation-chart-line`、`bolt`（预测页签）、`globe-alt`（兜底）、`x-mark`（关闭）、`arrow-trending-up`（已由 `bolt` 替代，保留备用）。字形实占 viewBox 81%–88%，故 24px 盒子下可视内容约 20px；`x-mark` 为**描边版**，`stroke-width` 按盒子缩放补偿取 2.05（24 格），屏幕实际线宽 1.5px、可视内容约 10px | 随标签状态变色 |
| `heroicons/outline/*.svg` | 图标按钮图标（Heroicons Outline 静态资源） | viewBox 24×24，图标盒 24×24，可视内容约 20px | 模块卡片标题栏右上角 `.dash-icon-btn` 内，经 CSS `mask` 引用、`background-color: currentColor` 随按钮状态变色；`stroke-width="2"` 直接按 24px 盒渲染，屏幕线宽 2px。已登记：`arrow-down-tray`（导出）、`chart-bar-square`（数据视图）、`arrow-trending-up`（切换图表）、`arrow-path`（刷新） | 随按钮状态变色（白 100% / 禁用白 35%） |
| `avatar-base.svg` | 用户头像底图 | 32×32 | 工具条右侧 `.dash-avatar` 背景（原始尺寸 32px）：渐变圆底（#808AFF→#3388FF→#309BBF）+ 白色内描边环。头像文字由 HTML 叠加 `.dash-avatar__letter`：16px / `font-weight: 700` / 白色，flex 居中，`translateY(-1px)` 补偿思源黑体度量偏下；示例文字 `XJ`（Vue 模板经 `avatarText` 属性传入） | 固定色 |

引用规则：

1. HTML 模板用 `<img src="icons/xxx.svg">`，模板目录自带 `icons/` 副本；Vue 工程经 `import` 后绑定 `:src`。
2. 选中/悬浮两个光带通过 `opacity` 切换，不做位移或缩放动画；显示态默认 1，白色变体 `.65`（`--dash-band-opacity`），隐藏态恒为 0。
3. 需要跟随主题换色的图形才改造为 `currentColor` 内联版本；当前 5 个资源均固定色，直接文件引用。
4. 新增定制图形时，必须在此表登记文件名、尺寸、位置与状态，并同步补充到两个模板。
5. 白色变体的面板标题圆环切换：HTML 保持 `<img class="dash-panel__ring" src="icons/panel-ring.svg">` 不变，由白色变体样式 `body.dash-light .dash-panel__ring { content: url("icons/panel-ring-light.svg"); left: 3.75px; top: 7.75px; width: 46.5px; height: 46.5px; }` 整体替换并修正定位（`content: url()` 的相对路径以所在样式表为准，样式写在独立 CSS 文件时按其位置改写路径）。
6. 白色变体的指标底座切换：同样保持 HTML 不变，由 `body.dash-light .dash-metric__base { background-image: url("icons/metric-base-shell-light.svg"); }` 换用白色变体底座资源；其余用到 `#69A5FA` / `#8CBCFF` 的元素按 `design-tokens.md` §12.2「主题色统一规则」在白色变体样式中逐项覆盖为 `#2F7DE1`。
7. **头部容器禁止 `overflow: hidden`**：系统导航光带（200px 高）与菜单光带（`top:44 + 68px`）的光晕均向下溢出 96px 头部，必须在工具条与内容区上设 `position: relative; z-index: 1` 保证内容在光晕之上，而光晕在背景之上正常可见。
8. 已知限制：菜单光带资源帧（189×68）边缘裁掉了部分光晕墨迹（MasterGo 导出帧偏小）。若需完整光晕，需在 MasterGo 加大导出帧后重新导出并更新本表尺寸，同时重新标定 `top` 偏移。

## 12. 页面标签 tab

工具栏左侧的页面标签组，形态由矩形填充 + 内部描边 + 全圆角实现，**不使用 `el-tag` 默认外观**（如需复用 `el-tag`，须在 `element-plus-mapping.md` 例外登记中说明内部 class 覆盖范围）。

| 项 | 值 |
|---|---|
| 高度 | 40px |
| 宽度 | 随内容自适应，左右内边距各 24px |
| 圆角 | 拉到最大（胶囊形，`border-radius: 9999px`） |
| 描边 | **内部描边**，线宽 1.5px（`box-shadow: inset 0 0 0 1.5px …`，不占布局）；未选中 25%（`rgba(255,255,255,.25)`）、悬浮 60%、选中 70% |
| 图标 | **Heroicons Solid（面性风格）**，图标盒子 24px，字形实占 viewBox 的 81%–88%，**可视内容约 20px**；首页固定 `home`，其余按页面含义取样（`bell` 告警、`cpu-chip` 设备、`chart-bar` 统计、`presentation-chart-line` 总览、`bolt` 预测）；无对应含义时统一回退 `globe-alt` |
| 图标与文字间距 | 8px |
| 字号 / 字重 | 18px，字重 **500**（`font-weight: 500`；暗色与白色变体均适用） |
| 文字垂直校正 | 标签文字包裹于 `.dash-tab__text` 并施加 `translateY(-2px)`（思源黑体实测墨迹偏下 1px，另按设计要求再上移 1px）。**更换默认字体后需重新实测** |
| 关闭按钮 | Heroicons **Outline** `x-mark`（描边式，便于控制线宽），图标盒 17.6px（**可视内容约 10px**），**屏幕实际线宽 1.5px**，与文字间距 4px |

**首页标签为纯图标标签**，单独处理：只有 `home` 图标，**不渲染文字内容、不渲染关闭按钮**，不可关闭；左右内边距仍为 24px，宽度 = 24 + 24 + 24 = 72px。鼠标悬停时显示 `title="首页"` 提示以保留语义（不占布局）。

**图标风格规则**：页面标签图标一律使用 **Heroicons Solid（面性）** 版本，且需挑选视觉上为实心块面的字形——部分 Solid 字形（如 `arrow-trending-up`）本身由细线条构成，观感近似描边，不得用于标签；应改用块面感强的字形（如 `bolt`）。唯一例外是关闭按钮 `x-mark`：按设计使用 Outline 描边版以精确控制 1.5px 线宽。

状态：

| 状态 | 填充 | 描边 | 图标与文字 | 关闭按钮 |
|---|---|---|---|---|
| default | `#050E1A` 15% | `#FFFFFF` 35% | `#FFFFFF` 35% | `#FFFFFF` 35% |
| hover | `#283D59` 15% | `#FFFFFF` 70% | `#FFFFFF` 100% | `#FFFFFF` 70% |
| selected | `#050E1A` 15% | `#FFFFFF` 60% | 文字 **`#8CBCFF`**（字体主题色，`--dash-tab-text-color-active`）；**图标取主题色 `#69A5FA`**（界面主题色，`--dash-tab-icon-color-active`，不继承文字色） | `#FFFFFF` 35% |

位置：首页标签固定于界面 `(28, 114)`，后续标签与前一个间隔 16px，见 `layout-rules.md` 第 9 节。

图标实现方式：图标作为静态资源经 CSS `mask` 引入，`background-color: currentColor` 使其自动继承标签文字色，无需为每种状态准备多份图标；**唯一例外是选中态**——图标取主题色（暗色为界面主题色 `#69A5FA`，白色变体为 `#2F7DE1`），须单独写 `.dash-tab.is-active .dash-tab__icon { background-color: #69A5FA; }`（白色变体见第 13 节）。

## 13. 白色变体（light-white）

白色变体是默认暗色 deep-dash 的**整页亮色对应风格**，颜色 Token 全量登记于 `design-tokens.md` §12，布局差异登记于 `layout-rules.md` §10。要点如下：

| 项 | 白色变体规则 |
|---|---|
| 系统标题 / 一级菜单字体色 | 均由 `#FFFFFF` 改为 **`#4B71A6`**（`--dash-title-color` / `--dash-menu-color`） |
| 系统导航光带 | `nav-wave.svg` opacity **65%**（`--dash-wave-opacity`） |
| 一级菜单光带（选中/悬浮） | `menu-band-active.svg` / `menu-band-hover.svg` 显示态 opacity **65%**（`--dash-band-opacity`），隐藏态仍为 0；不新增位移或缩放动画 |
| 面板与卡片 | 半透明白 `rgba(255,255,255,.82)`、描边 `rgba(74,122,184,.18)`、阴影 `4px 4px 40px rgba(31,55,90,.06)` |
| 主色 / 语义色 | 主色 `#2F7DE1`；成功 `#16A97A`、警告 `#D98A16`、危险 `#DC4659`、告警 TYPE01–04 `#DC4659`/`#D98A16`/`#8B5CF6`/`#0EA5A4` |
| 主题色统一 | 暗色规范中凡使用界面主题色 `#69A5FA` 或字体主题色 `#8CBCFF` 之处，白色变体**一律改为 `#2F7DE1`**（两者在白色变体下同为 `#2F7DE1`）；`rgba(105, 165, 250, α)` 同理改为 `rgba(47, 125, 225, α)`。例外（沿用 `design-tokens.md` §12.2 的单独登记值）：图表序列色板、图标按钮悬浮色 `#5C9AE8`、指标底座填充与外阴影的透明度 |
| 文字 | 主 `#1B2A41`、正文 `#3D4C60`、次要 `#6B7A8F`、占位 `#9AA7B8` |
| 页面标签 | 填充 `rgba(255,255,255,.85)`、悬浮 `rgba(235,243,253,.95)`；内部描边 `rgba(74,122,184,.30/.65/.60)`（默认/悬浮/选中），文字 `rgba(27,42,65,.40)` / `#2F7DE1` / `#2F7DE1`（选中态文字取主题色）；**图标独立配色**：默认 `#C2C6CC`、悬浮 `#2F7DE1`（沿用现状）、选中 `#2F7DE1`，不继承文字色 |
| 面板标题圆环 | 改用 `assets/icons/panel-ring-light.svg` 替代 `panel-ring.svg`，圆环位置不变（见第 11 节登记：帧 46.5×46.5，按原始尺寸显示，定位左移 3.25px、上移 2.25px）；禁止继续使用暗色版圆环，也禁止用 CSS 重绘 |
| 选择器（默认态） | 填充 `rgba(74,122,184,.05)`、描边 `rgba(74,122,184,.20)`（线宽 1.5px；选中新选项、下拉关闭后恢复此值）；悬浮 / 聚焦 / 下拉展开、禁用等其余状态及尺寸沿用第 5 节 |
| 数据统计标签（`dash-stat-tag`） | 底色 **`rgba(74, 122, 184, .08)`**——统计标签单独取值，不取 `--el-fill-color`；高度、圆角、内边距、字号沿用第 1 节 |
| 步骤条 | 尺寸、间距、排布沿用第 8 节，仅取色不同：数字步骤框与数字——已完成、进行中取成功色 `#16A97A`（底色 `rgba(22, 169, 122, .15)`、边框 `#16A97A`），未解锁取界面内占位 / 禁用灰 `#9AA7B8`（`--dash-text-4`，底色 `rgba(154, 167, 184, .15)`）；步骤标题沿用主文字色 `#1B2A41`（未解锁 `#6B7A8F`）；状态标签——成功色沿用 `dash-tag--success`，中性态 `dash-tag--info` 文字 `#6B7A8F`（`--dash-text-3`）、底色 `rgba(107, 122, 143, .12)`；连接线已完成段 `#16A97A`，未完成段 `rgba(22, 169, 122, .16)` |
| 玻璃数据卡片 | 中列顶部，宽 **884px**、高 80px；渐变填充 `rgba(255,255,255,.92) → rgba(235,243,253,.92)`，描边取 `rgba(74,122,184,.22/.14/0/.14/.30)`，分隔线 `rgba(74,122,184,.18)` |
| 首页三列 | `454px / 884px / 454px`，列间距 **36px**；模块卡片编组上缘 **178px**，底部通栏卡片 `grid-column: 1 / -1` |
| 中列可视化模块卡片（如异常分布） | 加 `dash-panel--map`：宽 **924px**（中列 884px 左右各外扩 20px）、居中，与左右模块卡片净距 **16px**；卡片**完全隐藏**（`background: transparent`、`backdrop-filter: none`、`box-shadow: none`、`border: 0`）；内部浮层卡片（设备规模 / 临时保电设备 / 图例）阴影需完整显示，模块 body 用 `overflow: visible`；玻璃数据卡片仍为 884px / 36px |

实现变量建议在 `:root` 增加 `--dash-title-color`、`--dash-menu-color`、`--dash-wave-opacity`、`--dash-band-opacity`，并在对应选择器中引用；参考实现为 `C:/Users/Administrator/WorkBuddy/2026-12-02-09-54-14/deep-dash/index.html`。

## 14. 禁止

- 不用 `el-alert` 做常驻提示，改用面板内文本行
- 不用 `el-divider` 做区块分隔，用间距
- 不用 `el-descriptions` 默认样式，键值对用自定义两列网格
- 不给表格加 `border` 外框
- 不用图标库替换面板标题圆环
