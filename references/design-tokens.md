# 设计 Token

数值来源：8 张设计稿（1920×1080）逐像素采样。标注「建议值」的条目尚未在设计稿中出现，属推导值，使用前需确认。

画布基准：**1920 × 1080**，所有 px 为该基准下的绝对值。

## 1. 背景层

页面背景是**两层叠加**：底层深色渐变 + 上层中心径向高光。缺少任何一层都会显得发灰发平。

| Token | 值 | 说明 |
|---|---|---|
| `--dash-bg-deep` | `#001026` | 画面四角最深，接近黑蓝 |
| `--dash-bg-base` | `#041B3C` | 页面基础底色（面板外区域） |
| `--dash-bg-mid` | `#05214A` | 背景渐变中段 |
| `--dash-glow-center` | `#0C2F63` | 中心区域的径向高光色 |

推荐实现（顺序不可颠倒）：

```css
body {
  background:
    radial-gradient(1200px 700px at 50% 35%, rgba(12, 47, 99, 0.85) 0%, rgba(12, 47, 99, 0) 70%),
    linear-gradient(180deg, #041B3C 0%, #05214A 50%, #041B3C 100%);
  background-color: #001026;
}
```

## 2. 面板（卡片）

面板是半透明填充 + 极细描边 + 顶部略亮的纵向渐变，**不是纯色块**。

| Token | 值 | 说明 |
|---|---|---|
| `--dash-panel-bg` | `linear-gradient(180deg, rgba(21, 58, 116, 0.55) 0%, rgba(10, 34, 68, 0.55) 100%)` | 面板填充 |
| `--dash-panel-bg-solid` | `#0C2547` | 需要不透明时的等效色 |
| `--dash-panel-border` | `rgba(104, 160, 248, 0.16)` | 默认描边，1px |
| `--dash-panel-border-hover` | `rgba(104, 160, 248, 0.34)` | 悬浮/聚焦描边 |
| `--dash-panel-header-bg` | `rgba(104, 160, 248, 0.06)` | 面板标题栏底（可选） |
| `--dash-panel-divider` | `rgba(104, 160, 248, 0.12)` | 面板内分割线 |
| `--dash-metric-bg` | `linear-gradient(135deg, rgba(150, 192, 250, 0.04) 0%, rgba(150, 192, 250, 0.08) 100%)` | 玻璃数据卡片（dash-metric-strip）填充：#96C0FA 左上→右下对角渐变 4%→8%（CSS 135deg） |
| `--dash-metric-border` | `linear-gradient(150deg, rgba(150, 192, 250, 0.15) 0%, rgba(150, 192, 250, 0.10) 15%, rgba(150, 192, 250, 0) 50%, rgba(150, 192, 250, 0.10) 85%, rgba(150, 192, 250, 0.25) 100%)` | 玻璃数据卡片 1px 渐变描边：#96C0FA，渐变线左上→右下 60° 倾斜并与图形居中（CSS 150deg），两端亮、中段全隐 |
| `--dash-metric-divider` | `rgba(255, 255, 255, 0.35)` | 玻璃数据卡片内相邻指标交接分割线（白 35%） |

带底座指标图标专用值（见 `components.md` 第 2 节「带底座指标图标」）：

| Token | 值 | 用途 |
|---|---|---|
| `--dash-metric-icon-bg` | `rgba(105, 165, 250, .25)` | 底座填充（#69A5FA 25%） |
| `--dash-metric-icon-gradient` | `linear-gradient(135deg, #8CECFF 0%, #508EE5 100%)` | 中心图标填充，左上→右下 |
| `--dash-metric-icon-shadow` | `0 0 20px rgba(105, 165, 250, .35)` | 中心图标外阴影（drop-shadow，#69A5FA 35%、模糊 20px） |
| `--dash-chart-tooltip-bg` | `linear-gradient(135deg, rgba(5, 14, 26, .15) 0%, rgba(5, 14, 26, .20) 100%)` | 图表悬浮弹窗填充：#050E1A 左上 15% → 右下 20%；线框沿用 `--dash-metric-border` |

## 3. 主色

主强调色是**亮蓝**（不是青色）。青色仅用于图表序列，不要拿去当按钮色。

| Token | 变量 | 值 | 用途 |
|---|---|---|---|
| 主色 | `--el-color-primary` | `#68A0F8` | 主按钮、选中、进度条、关键数值 |
| 浅 3 | `--el-color-primary-light-3` | `#8DB8FA` | hover |
| 浅 5 | `--el-color-primary-light-5` | `#A8C9FB` | 选中背景 |
| 浅 7 | `--el-color-primary-light-7` | `#C6DCFD` | 弱描边 |
| 浅 8 | `--el-color-primary-light-8` | `#D8E7FE` | 标签底 |
| 浅 9 | `--el-color-primary-light-9` | `#EBF2FE` | 最弱填充 |
| 深 2 | `--el-color-primary-dark-2` | `#4A80D8` | active |

深色环境下的品牌衍生色（用于面板高光、选中行底）：

| Token | 值 |
|---|---|
| `--dash-primary-deep` | `#4070B8` |
| `--dash-primary-darker` | `#284F88` |
| `--dash-primary-glow` | `rgba(104, 160, 248, 0.22)` |

主题色按用途分两档（暗色默认；白色变体两档统一为 `#2F7DE1`，见 §12.2）：

| 档位 | 值 | 用途 |
|---|---|---|
| 界面主题色 | `#69A5FA` | 非文字元素：图标按钮默认底座（`--dash-icon-btn-bg`）、指标矩形符号、指标底座资源填充、图表主序列（`--chart-1`）、选中项底色 `rgba(105, 165, 250, α)` 等 |
| 字体主题色 | `#8CBCFF` | 文字类：统计标签数值、指标数值、主色状态标签文字、操作列文字按钮、选择器选中项文字与勾选图标等 |

标题栏图标按钮专用色（见 `components.md`「图标按钮 dash-icon-btn」）：

| Token | 值 | 用途 |
|---|---|---|
| `--dash-icon-btn-bg` | `#69A5FA` | 底座 default |
| `--dash-icon-btn-bg-hover` | `#8CBCFF` | 底座 hover |
| `--dash-icon-btn-bg-active` | `#4F85D1` | 底座 active / 点击 |
| `--dash-icon-btn-bg-disabled` | `rgba(150, 192, 250, .15)` | 底座 disabled（#96C0FA 15%） |
| `--dash-icon-btn-fg-disabled` | `rgba(255, 255, 255, .35)` | 图标 disabled（白 35%）；常态图标用 `--el-text-color-primary` |

## 4. 图表序列色

按顺序取用，不跳色。图表底色透明，只描边/填充渐变。

| 序号 | Token | 值 | 常见用途 |
|---|---|---|---|
| 1 | `--chart-1` | `#69A5FA` | 主序列（负荷、计划）——优先级 1 |
| 2 | `--chart-2` | `#79F2D4` | 次序列（发电、预测）——优先级 2 |
| 3 | `--chart-3` | `#6D7FF2` | 第三序列（储能、达标）——优先级 3 |
| 4 | `--chart-4` | `#62DCF5` | 第四序列（光伏、累计）——优先级 4 |
| 5 | `--chart-5` | `#8E6DF2` | 第五序列——优先级 5（第五以后循环取用，慎用） |

面积图填充：同色 `0.35 → 0.02` 纵向渐变；仅曲线向量（系列）`< 4` 时绘制，向量 `≥ 4` 时不绘制面积渐变（多序列叠加混色、压暗面板）。

柱状图填充：单一向量时柱体用纵向渐变（下→上）`#5A76E5 → #85EDF3`（专用柱色，不随面板序列色变化）；多向量时按向量取 `--chart-*` 序列色、不做渐变。

## 5. 文字

| Token | 变量 | 值 | 用途 |
|---|---|---|---|
| 主文字 | `--el-text-color-primary` | `#FFFFFF` | 页面标题、面板标题、关键数值 |
| 正文 | `--el-text-color-regular` | `#C0C8D0` | 表格内容、说明文字 |
| 次要 | `--el-text-color-secondary` | `#8090A0` | 表头、单位、弱标签 |
| 弱化 | `--el-text-color-placeholder` | `#5C6B82` | 占位符、坐标轴 |
| 强调数字 | `--dash-number` | `#FFFFFF` + `font-variant-numeric: tabular-nums` | 大号统计数字 |

## 6. 字体

| Token | 值 |
|---|---|
| `--el-font-family` | `"Noto Sans SC", "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif`（**界面默认字体：思源黑体**） |
| `--dash-font-display` | `"优设标题黑", "YouSheBiaoTiHei", "PingFang SC", "Microsoft YaHei", sans-serif`（仅用于系统名称与一级菜单，字重 bold） |
| `--dash-font-numeric` | `"Noto Sans SC", "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif`（数字与默认字体一致，独立 Token 便于日后单独替换） |
| 数字等宽 | `font-variant-numeric: tabular-nums`（全项目统一开启，避免数值跳动） |

界面默认字体为**思源黑体（Noto Sans SC，与 Source Han Sans SC 同源同形）**，覆盖正文、数字；仅两处例外：系统名称与一级菜单（`--dash-font-display`，优设标题黑）。引入方式为 fontsource 分片包（`noto-sans-sc.css` + `files/*.woff2`，字重 400/500/700），按 `unicode-range` 分片、浏览器只加载页面实际用到的片段（约 303 个分片，页面通常只命中十几个）。

字号阶梯（1920 基准，实测）：

| Token | 值 | 用途 |
|---|---|---|
| `--dash-font-xxl` | 30px / 行高 40px | 页面主标题 |
| `--dash-font-xl` | 20px / 行高 28px | 区块主标题、大号统计值 |
| `--dash-font-lg` | 18px / 行高 26px | 关键指标数字 |
| `--dash-font-md` | 16px / 行高 24px | 面板标题 |
| `--dash-font-base` | 14px / 行高 22px | 表格正文、正文 |
| `--dash-font-sm` | 13px / 行高 20px | 表头、次要信息 |
| `--dash-font-xs` | 12px / 行高 18px | 辅助说明、图例 |

字重只用 400 / 500。标题 500，正文 400，**不使用 600 及以上**。

例外：`--dash-font-display`（系统名称、一级菜单）按用户要求使用「优设标题黑」+ `font-weight: 700`。

字体文件随规范分发，目录按字族分（`assets/fonts/`，HTML 模板 `fonts/`、工程 `src/assets/fonts/` 各带副本）。注意 `.gitignore` 已配置**字体二进制不入库**（`assets/fonts/**` 下的 woff2/woff/ttf/otf），仓库只跟踪 `*.css` 与 LICENSE/COPYING，二进制由本地/网盘单独分发：

| 目录 | 内容 | 声明 | 用途 |
|---|---|---|---|
| `noto-sans-sc/` | `noto-sans-sc.css` + `files/*.woff2`（分片）+ `OFL-LICENSE.txt` | `font-family: 'Noto Sans SC'`，400/500/700 | **界面默认字体**（含数字）；HTML/Vue 模板经 `<link>` / `@import` 引入分片 css |
| `youshe-biaotihei/` | `YouSheBiaoTiHei.ttf` | `font-family: "优设标题黑"`，`font-weight: 400 700` | 展示字体：系统名称、一级菜单；`src` 用 `local()` 优先，本机已装则不下载 |
| `d-din/` | D-DIN 全家族（Regular/Bold/Condensed/Exp/Exp-Bold/Italic 各格式）+ COPYING | `font-family: "D-DIN"` / `"D-DIN Condensed"` / `"D-DIN Exp"` | **当前未被引用**（数字已改用思源黑体），留作备用数字字体 |

数字字体的生效范围由选择器白名单控制：`.dash-metric__value`（指标数值）、`.dash-clock`（顶栏时钟）、`.el-pagination`（分页器）、`.col-time`（表格时间列单元格，表格列需加 `class-name="col-time"`）。当前该 Token 与默认字体相同，规则仅起"数字可单独换字体"的预留作用。

思源黑体字重覆盖 400/500/700，与字重阶梯（400/500）完全对应，无需合成加粗。

## 7. 间距与圆角

| Token | 值 | 用途 |
|---|---|---|
| `--dash-space-1` | 4px | 图标与文字 |
| `--dash-space-2` | 8px | 行内元素 |
| `--dash-space-3` | 12px | 标签间距 |
| `--dash-space-4` | 16px | 卡片间距、栅格 gutter |
| `--dash-space-5` | 24px | 面板内边距 |
| `--dash-space-6` | 32px | 页面外边距 |
| `--dash-radius-sm` | 4px | 标签 |
| `--dash-radius-md` | 8px | 面板、按钮、选择器/输入框 |
| `--dash-radius-lg` | 12px | 弹窗、大卡片 |

间距一律取 4 的倍数。

## 8. 阴影与描边

| Token | 值 |
|---|---|
| `--dash-shadow-panel` | `0 2px 12px rgba(0, 12, 32, 0.45)` |
| `--dash-shadow-float` | `0 6px 24px rgba(0, 8, 24, 0.55)` |
| 默认描边宽度 | 1px |

暗色环境下阴影要克制，主要靠**描边 + 填充差**区分层级，不要堆叠大阴影。

## 9. 状态色

| 状态 | Token | 值 | 说明 |
|---|---|---|---|
| 成功/达标/运行正常 | `--el-color-success` | `#4ED9A5` | 实测自「达标」标签 |
| 警告/待处理 | `--el-color-warning` | `#F0B24A` | 建议值 |
| 危险/故障 | `--el-color-danger` | `#F0566B` | 建议值 |
| 信息 | `--el-color-info` | `#68A0F8` | 同主色 |

状态标签统一形态：无描边，圆角 8px，内边距上下 5px、左右 18px（高随文字自适应；实现为 4px/6px 光学修正，见 `components.md` 第 3 节），字号 16px；颜色用标签专用色板（见 `components.md` 第 3 节），底色为对应色 25% 不透明度（中性态为白 15% 底 + 白 90% 文字）。

## 10. 告警等级色（预留）

当前 8 张设计稿未覆盖告警页，以下为**建议值**，待告警模块设计稿确认后替换：

| 等级 | Token | 建议值 |
|---|---|---|
| TYPE01 故障 | `--alarm-type-01` | `#F0566B` |
| TYPE02 电网异常 | `--alarm-type-02` | `#F0B24A` |
| TYPE03 设备异常 | `--alarm-type-03` | `#9E64A4` |
| TYPE04 环境异常 | `--alarm-type-04` | `#76D7CF` |

## 11. 页面标签（tab）

| Token | 值 | 用途 |
|---|---|---|
| `--dash-tab-fill` | `rgba(5, 14, 26, .15)` | 默认 / 选中填充（`#050E1A` 15%） |
| `--dash-tab-fill-hover` | `rgba(40, 61, 89, .15)` | 悬浮填充（`#283D59` 15%） |
| `--dash-tab-stroke` | `rgba(255, 255, 255, .35)` | 默认描边、图标、文字（35%） |
| `--dash-tab-stroke-hover` | `rgba(255, 255, 255, .7)` | 悬浮描边（70%） |
| `--dash-tab-stroke-active` | `rgba(255, 255, 255, .6)` | 选中描边（60%） |
| `--dash-tab-close` | `rgba(255, 255, 255, .35)` | 关闭按钮（35%，悬浮 70%） |
| `--dash-tab-icon-color-active` | `#69A5FA` | 选中态图标：取**界面主题色**（`#69A5FA`，见 §3），不继承标签文字色。默认 / 悬浮态图标仍继承文字色 |
| `--dash-tab-text-color-active` | `#8CBCFF` | 选中态文字：取**字体主题色**（`#8CBCFF`，见 §3）；默认 / 悬浮态文字仍为白 35% / 100% |

使用时必须与该等级文字标签同时出现，不允许仅靠颜色传达等级。

## 12. 白色变体（light-white）

默认风格为 §1–§11 的暗色 deep-dash；**白色变体 light-white** 用于明亮环境监控首页，整页统一覆盖，不与暗色 Token 混用。参考实现：`C:/Users/Administrator/WorkBuddy/2026-12-02-09-54-14/deep-dash/index.html`。

### 12.1 背景与面板

| Token | 值 | 说明 |
|---|---|---|
| `--dash-bg-deep` | `#F4F7FB` | 四角最浅底 |
| `--dash-bg-base` | `#EAF1FA` | 页面基础底色 |
| `--dash-bg-mid` | `#DCE8F6` | 渐变中段 |
| `--dash-glow-center` | `#FFFFFF` | 中心高光 |
| `--dash-panel-bg` | `rgba(255, 255, 255, .82)` | 面板半透明白 |
| `--dash-panel-bg-solid` | `#FFFFFF` | 面板不透明等效色 |
| `--dash-panel-border` | `rgba(74, 122, 184, .18)` | 默认描边 |
| `--dash-panel-border-hover` | `rgba(74, 122, 184, .36)` | 悬浮/聚焦描边 |
| `--dash-panel-divider` | `rgba(74, 122, 184, .14)` | 面板内分割线 |
| `--dash-metric-bg` | `linear-gradient(135deg, rgba(255,255,255,.92) 0%, rgba(235,243,253,.92) 100%)` | 玻璃数据卡片填充 |
| `--dash-metric-border` | `linear-gradient(150deg, rgba(74,122,184,.22) 0%, rgba(74,122,184,.14) 15%, rgba(74,122,184,0) 50%, rgba(74,122,184,.14) 85%, rgba(74,122,184,.30) 100%)` | 玻璃卡 1px 渐变描边 |
| `--dash-metric-divider` | `rgba(74, 122, 184, .18)` | 指标分隔线 |
| `--dash-metric-icon-bg` | `rgba(47, 125, 225, .12)` | 指标底座填充；带底座图标引用的底座资源改用 `metric-base-shell-light.svg`（`#2F7DE1` 25% 填充） |
| `--dash-metric-icon-gradient` | `linear-gradient(135deg, #5BC8F5 0%, #2F7DE1 100%)` | 中心图标渐变 |
| `--dash-metric-icon-shadow` | `0 0 20px rgba(47, 125, 225, .28)` | 中心图标外阴影 |
| `--dash-chart-tooltip-bg` | `linear-gradient(135deg, rgba(255,255,255,.94) 0%, rgba(240,246,253,.94) 100%)` | 图表 tooltip 填充 |

背景实现：

```css
body {
  background:
    radial-gradient(1200px 700px at 50% 35%, rgba(255,255,255,.95) 0%, rgba(255,255,255,0) 70%),
    linear-gradient(180deg, #F4F7FB 0%, #EAF1FA 50%, #F4F7FB 100%);
  background-color: var(--dash-bg-deep);
}
```

### 12.2 主色、语义色与图表色

| Token | 值 | Token | 值 |
|---|---|---|---|
| `--el-color-primary` | `#2F7DE1` | `--el-color-primary-light-3` | `#5C9AE8` |
| `--el-color-primary-light-5` | `#86B5EF` | `--el-color-primary-light-7` | `#B4D2F5` |
| `--el-color-primary-light-8` | `#D2E3F9` | `--el-color-primary-light-9` | `#EDF4FD` |
| `--el-color-primary-dark-2` | `#2264BC` | `--el-color-info` | `#2F7DE1` |
| `--el-color-success` / dark-2 | `#16A97A` / `#0F8A62` | success light-3/5/7/8/9 | `#43C397` / `#79D6B5` / `#A9E7D1` / `#CEF2E4` / `#ECFAF5` |
| `--el-color-warning` / dark-2 | `#D98A16` / `#B26E0D` | warning light-3/5/7/8/9 | `#E5A743` / `#EEC273` / `#F5DAA3` / `#F9E9CA` / `#FDF6EA` |
| `--el-color-danger` / dark-2 | `#DC4659` / `#B83446` | danger light-3/5/7/8/9 | `#E57382` / `#EDA0AA` / `#F5C6CD` / `#F9DEE2` / `#FDF1F3` |
| `--dash-primary-deep` | `#1E5FB2` | `--dash-primary-darker` | `#154780` |
| `--dash-primary-glow` | `rgba(47, 125, 225, .14)` | `--dash-icon-btn-bg` / hover / active | `#2F7DE1` / `#5C9AE8` / `#2264BC` |

告警类型色：`--alarm-type-01` `#DC4659`、`--alarm-type-02` `#D98A16`、`--alarm-type-03` `#8B5CF6`、`--alarm-type-04` `#0EA5A4`。

图表序列色：`--chart-1` `#3B82F6`、`--chart-2` `#10B981`、`--chart-3` `#6366F1`、`--chart-4` `#06B6D4`、`--chart-5` `#8B5CF6`。

**主题色统一规则**：采用白色变体时，暗色规范（本文 §1–§11、`components.md` §1–§12）中凡使用界面主题色 `#69A5FA` 或字体主题色 `#8CBCFF` 之处，**一律改为白色变体主题色 `#2F7DE1`**（见 §3「主题色按用途分两档」）；`#69A5FA` 的半透明写法 `rgba(105, 165, 250, α)` 同理改为 `rgba(47, 125, 225, α)`，透明度不变。涉及：统计标签数值、指标数值、矩形符号、主色状态标签的文字与底色、操作列文字按钮、选择器选中项的文字 / 勾选图标 / 底色、图标按钮默认底座、指标底座资源（改用 `metric-base-shell-light.svg`）等。

本节以下为已单独登记的白色变体取值，不套用上述规则：图表序列色板（`--chart-1` 为 `#3B82F6`，非 `#2F7DE1`）、图标按钮悬浮色（`#5C9AE8`，保留悬浮与默认的区分）、指标底座填充与外阴影的透明度（§12.1 的 `.12` / `.28`）。

### 12.3 文字、描边、阴影与标签

| Token | 值 | Token | 值 |
|---|---|---|---|
| `--el-text-color-primary` / `--dash-text-1` | `#1B2A41` | `--el-text-color-regular` / `--dash-text-2` | `#3D4C60` |
| `--el-text-color-secondary` / `--dash-text-3` | `#6B7A8F` | `--el-text-color-placeholder` / `--dash-text-4` | `#9AA7B8` |
| `--el-text-color-disabled` | `#9AA7B8` | `--el-disabled-text-color` | `rgba(27, 42, 65, .35)` |
| `--el-bg-color-page` | `#F4F7FB` | `--el-bg-color-overlay` | `#FFFFFF` |
| `--el-border-color` | `rgba(74, 122, 184, .20)` | `--el-border-color-light` / lighter | `rgba(74,122,184,.14)` / `rgba(74,122,184,.10)` |
| `--el-fill-color` | `rgba(74, 122, 184, .08)` | `--el-fill-color-light` | `rgba(74, 122, 184, .05)` |
| `--el-disabled-bg-color` | `rgba(74, 122, 184, .10)` | `--dash-shadow-panel` | `4px 4px 40px rgba(31, 55, 90, .06)` |
| `--dash-shadow-float` | `0 6px 24px rgba(31, 55, 90, .14)` | `--dash-tab-fill` / hover | `rgba(255,255,255,.85)` / `rgba(235,243,253,.95)` |
| 选择器默认态填充 | `rgba(74, 122, 184, .05)`（同 `--el-fill-color-light`） | 选择器默认态描边 | `rgba(74, 122, 184, .20)`（同 `--el-border-color`，线宽 1.5px；选中新选项、下拉关闭后恢复此值） |
| 数据统计标签底色 | `rgba(74, 122, 184, .08)`（`.dash-stat-tag`，单独取值，不取 `--el-fill-color`） | 步骤条状态色（`components.md` 第 8 节） | 已完成 / 进行中 `--el-color-success` `#16A97A`；未解锁 `#9AA7B8`（`--dash-text-4`，取自界面内占位 / 禁用灰） |

### 12.4 导航光带与标题（本次新增要点）

| Token | 值 | 说明 |
|---|---|---|
| `--dash-title-color` | `#4B71A6` | 系统标题字体颜色 |
| `--dash-menu-color` | `#4B71A6` | 一级菜单字体颜色 |
| `--dash-wave-opacity` | `.65` | 系统导航光带 `nav-wave.svg` 不透明度 |
| `--dash-band-opacity` | `.65` | 一级菜单光带（选中/悬浮）不透明度，默认隐藏态仍为 0 |
| `--dash-tab-icon-color` | `#C2C6CC` | 页面标签内图标默认色 |
| `--dash-tab-icon-color-hover` | `#2F7DE1` | 页面标签内图标悬浮色（沿用白色变体标签悬浮文字色） |
| `--dash-tab-icon-color-active` | `#2F7DE1` | 页面标签内图标选中色 |

页面标签内部描边随白色变体改为 `rgba(74,122,184,.30/.65/.60)`（默认/悬浮/选中），文字 `rgba(27,42,65,.40)` / `#2F7DE1` / `#2F7DE1`（选中态文字取主题色，`--dash-tab-text-color-active`）；关闭按钮 `rgba(27,42,65,.35)`，悬浮 `.70`。**图标不继承标签文字色**，单独取上表三项 Token（实现：`.dash-tab__icon` 用 `background-color: var(...)`，选中规则置于悬浮规则之后）。

### 12.5 首页布局（本次新增要点）

| 项 | 值 |
|---|---|
| 模块卡片编组上缘 | **178px**（96 头部 + 56 工具条 + 26 `padding-top`），左右及下 28px |
| 三列宽度 | **454px / 884px / 454px** |
| 列间距 | **36px**（中列玻璃卡与左右模块卡片的间距） |
| 玻璃数据卡片 | 中列顶部，高 80px、宽 **884px**，与中列等宽居中 |
| 中列可视化模块卡片（如异常分布） | 宽 **924px**（884px 中列左右各外扩 20px），与左右模块卡片净距 **16px**；卡片**完全隐藏**：`background: transparent`、`backdrop-filter: none`、`box-shadow: none`、`border: 0`（仅透明底色仍会留下毛玻璃/阴影痕迹）；内部浮层卡片（设备规模 / 临时保电设备 / 图例）的阴影不得被面板 body 裁切，须设 `overflow: visible` |
| 底部通栏卡片 | `grid-column: 1 / -1`，高 264px（见 `layout-rules.md` §10） |

实现片段（`home.html` 结构：玻璃卡在中列容器内）：

```css
.dash-main { display: grid; grid-template-rows: minmax(0, 1fr) 264px; gap: 16px; padding: 26px 28px 28px; }
.home-grid { display: grid; grid-template-columns: 454px 884px 454px; gap: 36px; }
.home-col--center { grid-template-columns: minmax(0, 1fr); grid-template-rows: 80px minmax(0, 1fr); }
.home-col--mid { grid-template-columns: minmax(0, 1fr); }  /* 固定隐式列，避免 924px 卡片撑开后玻璃卡偏移 */
.dash-metric-strip { width: 884px; justify-self: center; }
.home-col--mid > .dash-panel--map, .home-col--center > .dash-panel--map {
  width: 924px; justify-self: center;
  background: transparent; backdrop-filter: none; -webkit-backdrop-filter: none;
  box-shadow: none; border: 0;
}
.dash-panel--map > .dash-panel__body { overflow: visible; }  /* 浮层卡片阴影完整显示，不被面板 body 裁切 */
.dash-main > .dash-panel { grid-column: 1 / -1; }
```
