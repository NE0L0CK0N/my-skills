# deep-dash-ui

> 配电网监控系统的暗色大屏视觉规范及其白色变体 light-white，一套交给 AI 的「照着画」说明书。

## 1. 这是什么

一个给 AI 编程助手用的 **Skill（技能）**。它把配电网监控界面（deep-dash 风格）的视觉标准整理成规则：颜色、字体、间距、组件状态、布局骨架、定制图标。

安装后，你只要用自然语言提需求——

> 「按 deep-dash-ui 规范做一个告警列表页」

AI 就会自动读取这套规范来生成界面，而不是凭感觉乱画。

**它只管「长什么样」**：布局、配色、字号、组件状态、定制图标。
**它不管「怎么运作」**：交互逻辑、响应式、组件行为全部沿用 Element Plus 官方最佳实践，不重复造轮子。

---

## 2. 快速开始

### 在 WorkBuddy 中使用

技能放在用户级目录，所有工作区都能用：

```
C:\Users\<你的用户名>\.workbuddy\skills\deep-dash-ui\
```

1. 把整个 `deep-dash-ui` 文件夹放进上面的 `skills` 目录（目录名保持 `deep-dash-ui`，里面要能直接看到 `SKILL.md`）
2. 重新打开 WorkBuddy（技能在启动时扫描）
3. 直接说「按 deep-dash-ui 规范生成 XX 页面」即可自动触发

### 在 CodeBuddy 中使用

技能放在用户级目录，所有项目都能用：

```
C:\Users\<你的用户名>\.codebuddy\skills\deep-dash-ui\
```

1. 把整个 `deep-dash-ui` 文件夹放进上面的 `skills` 目录
2. 重启 CodeBuddy
3. 两种方式任选：
   - 自动触发：说「按 deep-dash-ui 规范生成 XX 页面」
   - 手动触发：输入 `/deep-dash-ui`

> 团队共享时，可改放项目根目录下 `.codebuddy/skills/deep-dash-ui/`，随 git 仓库分发；但该技能只在那个项目里生效。

---

## 3. 文件结构

```
deep-dash-ui/
├── SKILL.md                        # 技能入口：触发时机、硬约束、生成流程
├── references/                     # 规范细则（AI 生成时读取）
│   ├── design-tokens.md            #   颜色 / 字体 / 间距 / 圆角 / 阴影精确值
│   ├── element-plus-mapping.md     #   Token → --el-* 变量映射
│   ├── layout-rules.md             #   页面骨架 / 栅格 / 信息密度
│   └── components.md               #   组件结构 / 状态样式 / 定制 SVG 清单
└── assets/
    ├── icons/                      # 项目定制 SVG（光带、圆环、底座等）
    ├── bg/                         # 界面底图
    ├── fonts/                      # 本地字体（D-DIN / Noto Sans SC 等）
    ├── template-html/              # HTML 单文件原型模板（可直接打开）
    └── template-vue/               # Vue 3 + Element Plus 工程模板
```

两个模板二选一作为起点：

| 模板 | 用途 |
|---|---|
| `assets/template-html/` | 快速原型，浏览器打开即看，适合演示评审 |
| `assets/template-vue/` | 真实工程接入，Vue 3 单文件组件 |

---

## 4. 获取最新版本

仓库地址：<https://github.com/NE0L0CK0N/my-skills.git>

```bash
git clone https://github.com/NE0L0CK0N/my-skills.git
```

克隆后把其中的 `deep-dash-ui` 目录按上面第 2 节的路径放进对应工具的 `skills` 目录即可。

已装过的想更新：拉取仓库最新代码后，覆盖本地 `skills` 目录里的同名文件夹，重启工具。
