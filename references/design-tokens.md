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

使用时必须与该等级文字标签同时出现，不允许仅靠颜色传达等级。
