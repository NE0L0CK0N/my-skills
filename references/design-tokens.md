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

## 4. 图表序列色

按顺序取用，不跳色。图表底色透明，只描边/填充渐变。

| 序号 | Token | 值 | 常见用途 |
|---|---|---|---|
| 1 | `--chart-1` | `#68A0F8` | 主序列（负荷、计划） |
| 2 | `--chart-2` | `#76D7CF` | 次序列（发电、预测） |
| 3 | `--chart-3` | `#79F0D3` | 第三序列（储能、达标） |
| 4 | `--chart-4` | `#6C7DED` | 第四序列（光伏、累计） |
| 5 | `--chart-5` | `#5FB5BE` | 第五序列 |
| 6 | `--chart-6` | `#9E64A4` | 第五以后循环，慎用 |

面积图填充：同色 `0.35 → 0.02` 纵向渐变。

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
| `--dash-font-body` | `"阿里妈妈方圆体 VF", "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif`（**界面默认字体**） |
| `--el-font-family` | 引用 `var(--dash-font-body)` |
| `--dash-font-display` | `"优设标题黑", "YouSheBiaoTiHei", "PingFang SC", "Microsoft YaHei", sans-serif`（仅用于系统名称与一级菜单，字重 bold） |
| `--dash-font-numeric` | `"PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif`（**数字专用**，数字不随默认字体变化） |
| 数字等宽 | `font-variant-numeric: tabular-nums`（全项目统一开启，避免数值跳动） |

界面默认字体为**阿里妈妈方圆体**（可变字体，`wght` 200–700 + `BEVL` 1–100 两轴）。默认字重取预设 **SemiBold-Square = `wght` 600 + `BEVL` 1**，实现方式：`body` 上声明 `font-weight: 600` 与 `font-variation-settings: 'BEVL' 1`（`wght` 由 `font-weight` 驱动）。

默认字体不作用于三处：系统名称与一级菜单（`--dash-font-display`）、数字（`--dash-font-numeric`）。数字字体作用于 `.dash-metric__value`、`.dash-toolbar__right`（时间）、`.el-pagination`、`.col-time`（时间列单元格，表格列需加 `class-name="col-time"`）。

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

例外一：`--dash-font-display`（系统名称、一级菜单）按用户要求使用「优设标题黑」+ `font-weight: 700`。

例外二：界面默认字体「阿里妈妈方圆体」按用户要求默认取 **SemiBold-Square**（`wght` 600 / `BEVL` 1），即全局默认字重 600；组件内仍按字号阶梯的 400/500 声明可覆盖该默认值。

字体文件随规范分发（`assets/fonts/`，HTML 模板 `fonts/`、工程 `src/assets/fonts/` 各带副本）：

| 文件 | 用途 |
|---|---|
| `YouSheBiaoTiHei.ttf` | 展示字体：系统名称（36px）、一级菜单（28px），`@font-face` 声明 `font-weight: 400 700`，不做合成加粗 |
| `AlimamaFangYuanTiVF-Thin.woff2` / `.ttf` | 界面默认字体（可变字体），`@font-face` 声明 `font-weight: 200 700`，`src` 按 woff2 → ttf 回退 |
| `AlimamaFangYuanTiVF-LICENSE.txt` | 阿里妈妈方圆体授权声明（免费商用，不得二次修改/转让） |

「优设标题黑」的 `src` 顺序为 `local()` 优先，本机已安装时不重复下载。

**字体兼容性处理（重要）**：阿里妈妈方圆体官方 VF 文件的 `STAT` 表声明 8 个设计轴，而 `fvar` 仅 2 个轴（`wght`、`BEVL`），Chromium 的 OTS 校验会因此拒绝整个字体（控制台报 `OTS parsing error: Unable to instantiate font face from font data`，字体静默回退）。分发副本已剔除 `STAT` 表并重建校验和，`fvar`/`gvar` 保留、可变轴正常。**重新下载官方字体后必须做同样处理**，否则页面会退回系统字体。

## 7. 间距与圆角

| Token | 值 | 用途 |
|---|---|---|
| `--dash-space-1` | 4px | 图标与文字 |
| `--dash-space-2` | 8px | 行内元素 |
| `--dash-space-3` | 12px | 标签间距 |
| `--dash-space-4` | 16px | 卡片间距、栅格 gutter |
| `--dash-space-5` | 24px | 面板内边距 |
| `--dash-space-6` | 32px | 页面外边距 |
| `--dash-radius-sm` | 4px | 标签、输入框 |
| `--dash-radius-md` | 8px | 面板、按钮 |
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

状态标签统一形态：`8%` 同色底 + `30%` 同色描边 + 同色文字，圆角 4px，高 22px，字号 12px。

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
