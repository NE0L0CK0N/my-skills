---
name: deep-dash-ui
description: 为配电网监控系统（deep-dash 暗色监控风格及其白色变体 light-white）生成或改造界面时使用的项目视觉规范。提供页面布局规则、Element Plus 组件的状态样式、字体与颜色 Token、项目自定义业务组件的视觉定义，并把 Token 映射到 Element Plus 主题变量。不定义交互行为、状态机、无障碍与响应式逻辑，这些一律遵循 Element Plus 官方最佳实践。
---

# deep-dash-ui

## 定位

本项目是**视觉规范层**，叠加在 Element Plus 之上。只回答「长什么样」，不回答「怎么运作」。

三层职责划分：

- **业务页面**：由本规范驱动的生成结果
- **本规范（Skill）**：布局、状态样式、字体、颜色、业务组件
- **Element Plus**：交互行为、无障碍、响应式、组件逻辑

## 风格变体

| 变体 | 标识 | 取值来源 | 关键差异 |
|---|---|---|---|
| 暗色（默认） | `deep-dash` | `design-tokens.md` §1–§11、`components.md` §1–§12 | 深蓝背景、白色文字、光带 100%；页面标签选中态图标取界面主题色 `#69A5FA`、文字取字体主题色 `#8CBCFF` |
| 白色 | `light-white` | `design-tokens.md` §12、`components.md` §13、`layout-rules.md` §10 | 浅色背景、文字 `#1B2A41`、系统标题与一级菜单 `#4B71A6`、三条光带 65%；暗色规范中的界面主题色 `#69A5FA` 与字体主题色 `#8CBCFF` 统一为 `#2F7DE1`（图表序列色板、图标按钮悬浮色除外）；标签图标默认 `#C2C6CC` / 悬浮 `#2F7DE1` / 选中 `#2F7DE1`，选中态文字 `#2F7DE1`；数据统计标签底色 `rgba(74,122,184,.12)`；面板标题圆环改用 `assets/icons/panel-ring-light.svg`；首页三列 `454 / 884 / 454`、列间距 36px、编组上缘 178px；中列可视化模块卡片（如异常分布）宽 924px、与左右模块卡片净距 16px、卡片完全隐藏，内部浮层阴影不被裁切 |

两种变体整页统一，不混用 Token；未指明时按默认暗色输出。

## 使用时机

- 生成新的监控页面（告警总览、告警列表、统计分析、设备详情等）
- 改造已有页面视觉，使其符合项目规范
- 新增业务组件（告警徽标、状态卡、设备卡片等）需要确定视觉表现

## 硬约束（按顺序遵守）

1. **复用优先**：优先使用 Element Plus 组件与 CSS 变量，禁止手工实现已有组件（下拉、日期选择、表格、分页、弹窗、表单校验等）。
2. **变量优先**：视觉差异优先通过覆盖 `--el-*` 变量实现；变量确实无法表达时才写项目私有样式，并在 `references/element-plus-mapping.md` 登记原因。
3. **只定视觉**：状态样式只定义外观（default / hover / active / disabled / selected / danger），不定义行为、事件与过渡逻辑。
4. **断点不自定义**：响应式行为直接沿用 Element Plus 断点（xs <768 / sm ≥768 / md ≥992 / lg ≥1200 / xl ≥1920），不新增断点语义。
5. **不引入新体系**：不额外引入 UI 组件库或图标体系，除非用户明确要求。
6. **业务组件靠组合**：项目自定义组件必须由 `el-*` 原语组合而成，不自行实现可复用的交互能力。
7. **定制图形用资源**：`assets/icons/` 中登记的 SVG（面板圆环、指标底座、导航光带等）必须按登记的位置规格引用文件，禁止用 CSS/代码重绘近似形状。

## 生成流程

1. 读 `references/design-tokens.md`，先确认使用暗色默认还是白色变体 `light-white`（见「风格变体」），再取颜色、字体、间距、圆角、阴影；白色变体直接取 §12。
2. 读 `references/element-plus-mapping.md`，确认 Token 到 `--el-*` 变量的映射方式。
3. 读 `references/layout-rules.md`，选定页面骨架与栅格。
4. 读 `references/components.md`，取组件结构与各状态样式。
5. 从 `assets/template-html/`（单文件原型）或 `assets/template-vue/`（工程 SFC）起步，不要从零手写页面骨架。
6. 按「交付自查」逐条核对后再输出。

## 交付自查

- [ ] 所有颜色、字号、间距、圆角都来自 Token，没有随手写的裸值
- [ ] 复用了 `el-*` 组件，没有重复实现已有能力
- [ ] 自定义样式收敛在变量层，没有大段覆盖 el 内部 class
- [ ] 组件状态覆盖完整：default / hover / active / disabled / selected / danger
- [ ] 没有引入规范之外的交互或动画
- [ ] 暗色 / 白色变体背景下的文字对比度满足可读性（正文不低于 4.5:1）
- [ ] 响应式直接使用 el 栅格与断点，没有自写媒体查询语义

## 资源索引

| 文件 | 用途 |
|---|---|
| `references/design-tokens.md` | 颜色、字体、间距、圆角、阴影的精确值；§12 为白色变体 `light-white` 全量 Token |
| `references/element-plus-mapping.md` | Token → `--el-*` 变量映射与覆盖方式 |
| `references/layout-rules.md` | 页面骨架、栅格、间距节奏、信息密度；§10 含白色变体首页三列规则 |
| `references/components.md` | 组件结构、状态样式矩阵、业务自定义组件；§13 为白色变体要点 |
| `assets/template-html/` | HTML + Element Plus CDN 单文件原型模板（`index.html` 页面骨架、`home.html` 首页运行总览） |
| `assets/template-vue/` | Vue 3 + Element Plus + Vite 工程模板 |
| `assets/icons/` | 项目定制 SVG 静态资源（圆环/底座/光带），清单与位置规格见 `references/components.md` 第 11 节 |

## 数值来源

`design-tokens.md`、`layout-rules.md`、`components.md` 的数值来自项目设计稿抽取。在拿到设计源（MasterGo 导出的 HTML 或截图）之前，这三份文件只有结构、没有数值；填充前不要凭猜测生成页面。
