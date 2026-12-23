# Element Plus 变量映射与覆盖规范

本文件定义 Token 如何落到 Element Plus 主题变量上。原则：**能改变量就不改样式，能写样式就不改结构**。

## 覆盖位置

样式入口只有一个，放在项目全局样式中（原型模板为 `assets/template-html/index.html` 的 `<style>`，工程模板为 `assets/template-vue/src/styles/theme.css`）：

```css
/* 1. 亮色/默认 */
:root {
  --el-color-primary: #xxxxxx;
}

/* 2. 暗色（Element Plus 官方暗色模式使用 html.dark） */
html.dark {
  --el-bg-color-page: #xxxxxx;
}
```

规则：

1. 必须写在本规范指定的 theme 文件内，禁止散落在组件 `<style>` 里。
2. 禁止使用 `!important`；变量优先级已经足够。
3. 禁止直接覆盖 el 内部 class（如 `.el-card__body`），除非变量无法表达，且必须在下文「例外登记」中登记。
4. 组件级差异用项目私有 class 包裹（如 `.dash-card`），再在其内部覆盖，避免污染全局。

## 核心变量映射表

### 颜色

| Token | Element Plus 变量 | 说明 |
|---|---|---|
| color-primary | `--el-color-primary` | 主色 |
| color-primary-light-3/5/7/8/9 | `--el-color-primary-light-3` … | 派生浅色，必须手工补齐，el 不会自动计算 |
| color-primary-dark-2 | `--el-color-primary-dark-2` | 派生深色（hover/active） |
| color-success / warning / danger / error / info | `--el-color-success` 等 | 语义色，同样需补 light-3/5/7/8/9 与 dark-2 |
| color-text-primary | `--el-text-color-primary` | 标题、主要信息 |
| color-text-regular | `--el-text-color-regular` | 正文 |
| color-text-secondary | `--el-text-color-secondary` | 辅助说明 |
| color-text-placeholder | `--el-text-color-placeholder` | 占位符 |
| color-text-disabled | `--el-text-color-disabled` | 禁用态文字 |
| color-bg-page | `--el-bg-color-page` | 页面底色 |
| color-bg-container | `--el-bg-color` | 卡片/面板底色 |
| color-bg-overlay | `--el-bg-color-overlay` | 弹层、下拉、Popover |
| color-border | `--el-border-color` | 默认描边 |
| color-border-light / lighter / extra-light | `--el-border-color-light` 等 | 分隔线、弱描边 |
| color-fill / fill-light / fill-lighter | `--el-fill-color` 等 | 输入框底、表头底、hover 底 |
| color-mask | `--el-mask-color` | 遮罩 |

### 字体

| Token | Element Plus 变量 | 默认值参考 |
|---|---|---|
| font-family | `--el-font-family` | — |
| font-size-extra-large | `--el-font-size-extra-large` | 20px |
| font-size-large | `--el-font-size-large` | 18px |
| font-size-medium | `--el-font-size-medium` | 16px |
| font-size-base | `--el-font-size-base` | 14px |
| font-size-small | `--el-font-size-small` | 13px |
| font-size-extra-small | `--el-font-size-extra-small` | 12px |
| line-height | 无全局变量 | 通过 `--el-font-line-height` 或在 token 层定义使用 |

### 圆角、阴影、尺寸

| Token | Element Plus 变量 | 默认值参考 |
|---|---|---|
| radius-base | `--el-border-radius-base` | 4px |
| radius-small | `--el-border-radius-small` | 2px |
| radius-round | `--el-border-radius-round` | 20px |
| shadow-base | `--el-box-shadow` | — |
| shadow-light / lighter / dark | `--el-box-shadow-light` 等 | — |
| component-size / large / small | `--el-component-size` 等 | 32 / 40 / 24px |

### 禁用态

| Token | Element Plus 变量 |
|---|---|
| 禁用背景 | `--el-disabled-bg-color` |
| 禁用文字 | `--el-disabled-text-color` |
| 禁用描边 | `--el-disabled-border-color` |

## 需要补派生色的组件

Element Plus 在 CSS 变量模式下不会自动计算 `light-3/5/7/8/9` 与 `dark-2`，凡覆盖了以下变量都必须补齐派生色，否则 hover、选中、朴素按钮（plain）会露出默认蓝：

- `--el-color-primary`
- `--el-color-success` / `--el-color-warning` / `--el-color-danger` / `--el-color-info`

补齐方式（按 `design-tokens.md` 中给出的派生值直接写死，不要用 `color-mix` 依赖运行时支持）。

## 常用组件的样式落点

| 组件 | 优先变量 | 变量无法表达时才写的属性 |
|---|---|---|
| `el-card` | `--el-bg-color`、`--el-border-color-light`、`--el-border-radius-base` | 自定义 header 高度、左侧状态色条 |
| `el-tag` | `--el-color-*` + 派生色 | 圆角形态、边框宽度、字号 |
| `el-button` | `--el-color-primary` 系列、`--el-component-size` | 图标与文字间距 |
| `el-table` | `--el-table-*` 系列（`--el-table-border-color`、`--el-table-header-bg-color`、`--el-table-row-hover-bg-color`、`--el-table-tr-bg-color`） | 行高、单元格内边距 |
| `el-input` | `--el-input-*` 系列（`--el-input-bg-color`、`--el-input-border-color`、`--el-input-text-color`、`--el-input-placeholder-color`） | 高度、内边距 |
| `el-select` / `el-date-picker` | 继承 `--el-border-color`、`--el-bg-color-overlay` | 仅在下拉面板尺寸不足时覆盖 |
| `el-dialog` | `--el-dialog-bg-color`、`--el-box-shadow`、`--el-border-radius-base` | header 排版 |
| `el-pagination` | 继承文字与描边变量 | 尺寸密度 |

## 例外登记

当某处必须覆盖 el 内部 class 时，在此登记，说明原因与作用域。未登记的覆盖视为违规。

| 日期 | 位置 | 覆盖内容 | 原因 |
|---|---|---|---|
| 2026-11-23 | `.dash-panel .el-table`（th/td 单元格、`tr.el-table__row--striped`） | 表头填充/文字色、行高 40px、斑马纹底色 `rgba(150,192,250,.03)`、取消行分隔横线 | EP 变量无法表达斑马纹双色交替与去横线；行高/字号经内部 class 控制密度 |
| 2026-11-27（更新 2026-11-30） | `.dash-panel .el-select .el-select__wrapper`（含 `.is-hovering/.is-focused/.is-disabled`、`:hover`、`:has(input[aria-expanded])`、`.el-select__placeholder`、`.el-select__suffix`、`.el-select__selected-item`） | 填充 `rgba(5,14,26,.15)`、描边（box-shadow inset **1.5px** 白 25%，悬浮/下拉展开 50%，**选中后下拉关闭恢复 25%**）、圆角 8px、占位/箭头白 35%（悬浮聚焦展开 70%）、选中值白 100% | EP 2.9 选择器边框由 box-shadow 绘制，`--el-input-*` 变量不生效，须直接覆盖以统一表单控件新规格（见 components.md 第 5 节）；选中后焦点可能仍留在文本框，故用 `input[aria-expanded]` 判定展开/关闭，避免依赖随版本变化的 `.is-focused` |
| 2026-11-27 | 全局 `.el-select__popper`（菜单容器/选项/选中项/空态/分组标题）与 `.el-select__selection .el-tag` | 菜单底 `rgba(150,192,250,.12)` + blur(150)、无描边无阴影、圆角 8px、隐藏箭头；选项 192×32 圆角 6px 居中、文字白 70%/悬浮 100%；**选中项统一（单选+多选）：底 69A5FA 25%/悬浮 35%、文字 8CBCFF、`font-weight: 400` 覆写 EP 默认加粗** | 菜单 popper 传送至 body，`.dash-panel` 作用域覆盖不到；EP 默认 `.is-selected` 加粗 700 与选中高亮样式须逐项覆盖 |
| 2026-11-27 | `el-select` 的 `suffix-icon`（全局组件 `DashCaret`） | 以 `stroke-width: 1.5` 的 chevron SVG 替换 EP 填充式 `ArrowDown`，粗细固定 1.5px、颜色随 `.el-select__suffix` currentColor | EP 箭头为填充式图标，CSS 无法调整粗细，仅能替换组件实现 1.5px 规格 |
| 2026-12-23 | `.dash-panel.dash-panel--list .el-select`、`.dash-panel--list .el-select__popper.el-popper` 与 `.dash-panel--list .el-select__popper .el-select-dropdown__item` | 选择器与其下拉面板宽度改为 300px，下拉选项宽 292px（与弹窗左右间距各 4px） | 列表模块卡片的选择器宽度特例（components.md 第 1 节「列表模块卡片」）；`.dash-panel .el-select { width: 200px }`、全局 `.el-select__popper.el-popper { width: 200px }` 与 `.el-select__popper .el-select-dropdown__item { width: 192px }` 特异性相同或更高，须提高特异性才能生效 |
| 2026-11-30（更新 2026-11-30） | `.dash-icon-btn`（基于 `el-button` 的标题栏图标按钮） | 28×28px、圆角 8px、无边框；底座 `#69A5FA` / hover `#8CBCFF` / active `#4F85D1` / disabled `#96C0FA` 15%；图标经 CSS `mask` 引入 Heroicons Outline（24px 盒、可视约 20px、`stroke-width: 2`、白 100%，禁用白 35%）；与标题文字垂直居中 | EP `el-button` 默认文字按钮无底色、`el-icon` 固定为组件自带图标，无法表达项目实心底座与 2px 描边图标规格；悬浮/点击还须显式覆盖 EP 的 hover/active text color，否则 currentColor 图标变蓝；交互仍沿用 `el-button`，仅覆盖视觉（见 components.md「图标按钮 dash-icon-btn」） |
