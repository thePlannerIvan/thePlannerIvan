# Planner's Desk

> **人的价值在于判断和创意，那就把收集整理、推演写作、核查与制作交给 Agent——为 Marketer 与品牌策略人打造的开源 AI 协同案台。**

<br/>

AI 看起来像程序员的专属领域。工程师早已在用 Agent 和工作流重构一切，而做 Marketing 的人，往往还在争论「AI 到底有没有用」。

经过半年的自我颠覆，我越来越笃定一个边界：**AI 想不出真正打动人的 Brilliant Idea，也做不出有锋芒的商业判断和消费者洞察。** 但剩下的绝大多数重体力活：啃完几十份访谈和行业报告、展开高摩擦脑暴、磨顺提案 Storyline、写透可编排的逐页正文、核查每一处数字出处、排成可交付的商业画布与 PPT，甚至剪成一条口播视频——**全都可以被组织成一套稳定运转的 AI 工作流。**

当重复无聊的工作能交给 AI，人就能迸发出无穷无尽的 Idea，能够被快速验证、落地和交付。

我是**阿祖**，一名品牌策略（小红书同名 · 个人站 [demyth.info](https://demyth.info/) · `Lawyif@163.com`）。我把自己在真实品牌项目里摸索出 AI 边界、打磨出来的人机协作方法，开源整理成 **Planner's Desk**——希望让所有做 Marketing、做品牌、做内容的人，不必从零踩坑，真正放大自己的能力。

---

## 一张图看懂怎么用

你可以从一条已成型的**产线工作流（`01` / `02`）**直接开跑，也可以只抽下面**单独好用的手艺工具（`03`）**立刻上手——**支持 Claude Code、Codex、Antigravity、Cursor 等任意主流 Agent 平台（零插件，本地浏览器即开即用）**，在 DSH 桌面端还可获得原生右侧栏协同体验。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/planners-desk-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/planners-desk-light.svg" />
    <img alt="Planner's Desk — 策略人的 AI 协作地图" src="./assets/planners-desk-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <img alt="Planner's Board / Planners-note / Quali-box 实景工作台" src="./assets/planners-desk-showcase-3up.png" width="100%" />
</p>

> 按类别直达仓库：[成型工作流 (`production-line`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:production-line) · [单兵手艺工具 (`craft-tool`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:craft-tool) · [全部套件 (`planners-desk`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:planners-desk)

---

## 30 秒安装上手

你不需要研究仓库之间复杂的依赖关系，两条路都能直接开跑：

### 方式一：通用 Agent 平台（Claude Code / Codex / Antigravity / Cursor，推荐）

所有审阅工作台均内置本地浏览器宿主，**无需任何专属软件**即可完成画布直改、红绿修订与图谱浏览。

**最省事的方法——直接把下面任意一段安装提示词发给你的 Agent，让它帮你一次装齐：**

- **装「商业提案全套产线」（研报分析 → 提案主线 → 逐页稿 → 视觉画布与 PPTX）**：
  > `请帮我安装 Planner's Desk 商业提案全套 Skill：使用 npx skills add 依次安装 thePlannerIvan/planners-review-core、thePlannerIvan/planners-fact-check、thePlannerIvan/planners-note、thePlannerIvan/planners-quali-box、thePlannerIvan/planners-quanti-box、thePlannerIvan/planners-proposal、thePlannerIvan/planners-bypage、thePlannerIvan/planners-board、thePlannerIvan/sparkling、thePlannerIvan/storytelling 和 thePlannerIvan/slide-copy。`
- **只想单装一把好用的手艺工具（如纯净 Markdown 协同 / 文章校对 / 高摩擦研讨）**：
  > `请帮我安装 Planners-note 与文章校对 Skill：使用 npx skills add 依次安装 thePlannerIvan/planners-review-core、thePlannerIvan/planners-note 和 thePlannerIvan/editor。`
- **或直接用终端一行命令安装指定 Skill**：
  ```bash
  # 例：只装单兵研讨、杠杆词图谱，或视觉画布（含必要共享底座）
  npx skills add https://github.com/thePlannerIvan/sparkling --skill sparkling -y
  npx skills add https://github.com/thePlannerIvan/keywords --skill keywords -y
  npx skills add https://github.com/thePlannerIvan/planners-board --skill planners-board -y
  ```
  *(使用 `planners-board` 导出 PPTX/PDF 前，按其 README 运行 `pip install -r scripts/requirements.txt` 与 `playwright install chromium`。)*

### 方式二：DSH（DeepSeek Harness）用户（原生右侧栏进阶体验）

如果你使用 DeepSeek Harness（DSH）桌面端或 Web 端，可以通过统一安装器 **[Planners Form](https://github.com/thePlannerIvan/planners-form)** 在设置页一键勾选并自动准备 Python/Chromium 运行环境：

1. 打开 DSH → **插件 → 添加插件**，粘贴下面地址并点击 **安装**：
   ```text
   https://github.com/thePlannerIvan/planners-form
   ```
2. 启用后打开 **设置 → Planners Form**，按需要勾选功能并点击 **安装所选 Skill**（配套安装独立侧栏插件 **[DSH Review Dock](https://github.com/thePlannerIvan/dsh-review-dock)** 即可在右侧栏原生打开所有审阅工作台）。

### 装完怎么对 AI 开口？（直接复制这几句）

- **手里有一堆调研资料，想理出策略主线**：
  > `使用 $planners-proposal 完整阅读这个目录的 Brief 和调研资料，和我一起收敛策略判断，写成 storyline.md 并打开工作台让我调整。`
- **主线定好了，要写成逐页正文并严查数据**：
  > `使用 $planners-bypage 读取 .planners/storyline.md，写成逐页稿 by-page.md，跑完独立事实核查后再开 Planners-note 给我审阅。`
- **把逐页稿或资料做成商业视觉画布 / 导出可编辑 PPTX**：
  > `使用 $planners-board 基于 .planners/by-page.md 制作商业提案画布，并在工作台打开让我直改和换肤。`
- **长文校对 / 高摩擦拆业务卡点 / 沉淀私有方法图谱**：
  > `使用 $editor 帮我对这份中文稿做三层校对，把红绿修订推到 Planners-note 让我逐条点选。`
  > `使用 $sparkling 带我用证据对撞拆解这份业务材料，给出一页纸战略结论。`
  > `使用 $planners-methods 初始化并绑定我的个人工作方法知识包，扫描历史项目目录蒸馏初版活方法页并编译离线阅读页给我审阅。`

---

## 1. Production Lines · 已成型的端到端工作流

每一环都对应真实的策略顾问工作阶段——从任意一环切入都能跑通，上一环产出的标准文件，下一环会直接认领并继续推进。

### 商业调研、提案与视觉画布产线

| 阶段 | 仓库 | 替你接管什么工作 |
|---|---|---|
| **01 · 拆透资料** | [`planners-quali-box`](https://github.com/thePlannerIvan/planners-quali-box) · [`planners-quanti-box`](https://github.com/thePlannerIvan/planners-quanti-box) | 分别消化社媒评论/访谈与 CSV/Excel 表格，输出原话可溯源的策略洞察与断网可读 HTML 报告 |
| **02 · 共创主线** | [`planners-proposal`](https://github.com/thePlannerIvan/planners-proposal) | 消化 Brief 与调研材料、多轮对齐取舍，生成可在 `Planners-note` 拖拽改字的 `storyline.md` |
| **03 · 写透核准** | [`planners-bypage`](https://github.com/thePlannerIvan/planners-bypage) | 把主线扩写成适合视觉排版的 `by-page.md`，自动抽建来源底账并通过独立事实核查 |
| **04 · 视觉画布与交付** | [`planners-board`](https://github.com/thePlannerIvan/planners-board) | 原 250★ `planners-ppt-hell` 全面升级：单页商业图、多页 Deck、可换肤图表/架构图插槽，按需导出可编辑 `.pptx` 与矢量 `.pdf` |

### 观点短视频产线

| 阶段 | 仓库 | 替你接管什么工作 |
|---|---|---|
| **01 · 静态关键帧** | [`planners-board`](https://github.com/thePlannerIvan/planners-board) | 在视觉工作台输出风格统一的静态关键帧 SVG 与图表卡片 |
| **02 · 剪辑成片** | [`video-craft`](https://github.com/thePlannerIvan/video-craft) | 承接口播录音与静态 SVG，完成词级粗剪、实测时间轴动效、语义字幕与审阅合成 |

---

## 2. Craft Tools · 随时可单拔的手艺小工具

不用开整套工程，随时拉一个起来就能帮具体工作提速（其中 `planners-note`、`planners-methods`、`sparkling`、`storytelling`、`slide-copy` 在跑上方产线时也会自然协同）：

| 工具 | 什么时候拉它出来 |
|---|---|
| [`planners-note`](https://github.com/thePlannerIvan/planners-note) | 想在所见即所得的纯净 Markdown 编辑器里与 AI 协作改稿——红绿点选式建议、淡黄存疑标记、磁盘 100% 纯净无锚点 |
| [`planners-methods`](https://github.com/thePlannerIvan/planners-methods) | 想把历史项目与一线复盘沉淀成私有工作方法图谱（引擎与私有知识包分离、5 种子页型、人类权威锁与离线阅读页），写方案时自动召回方法与误用红线 |
| [`sparkling`](https://github.com/thePlannerIvan/sparkling) | 带着材料讨论业务卡点、需要用证据对撞打破旧判断，收敛成一页纸结论时 |
| [`storytelling`](https://github.com/thePlannerIvan/storytelling) | 写出来的方案或文章全是干巴巴的事实罗列，需要注入认知引力与推进动量时 |
| [`slide-copy`](https://github.com/thePlannerIvan/slide-copy) | PPT 总是写成大段散文，需要写出标题即判断、结构高密度上屏文案时 |
| [`editor`](https://github.com/thePlannerIvan/editor) | 一篇文章写完了需要保留个人文风并逐句精校——红绿内联建议点绿采纳、未点一律留原文 |
| [`keywords`](https://github.com/thePlannerIvan/keywords) | 刚切入一个陌生行业或专业领域，想快速建一张带微缩图示与一键调度指令的杠杆词图谱时 |
| [`planning-before-create-skill`](https://github.com/thePlannerIvan/planning-before-create-skill) | 想把自己反复在做的某套工作方法，从一次性 Prompt 沉淀成可靠的 Agent Skill 时 |

---

<details>
<summary><h2>3. Core &amp; Plugins · 幕后公共底座与 DSH 插件</h2></summary>

这些仓库不直接面向最终任务提问，但保证了整张案台的数据可溯源、页面能拖拽、数字不出错、跨平台安装不折腾：

| 类型 | 仓库 | 作用 |
|---|---|---|
| DSH 插件 | [`planners-form`](https://github.com/thePlannerIvan/planners-form) | DSH 设置页一键勾选安装套件 Skill、配置 Python/Chromium 与更新管理 |
| DSH 插件 | [`dsh-review-dock`](https://github.com/thePlannerIvan/dsh-review-dock) | DSH 右侧栏通用审阅宿主（挂载所有文字 / 视觉工作台并唤醒改稿） |
| 公共底座 | [`planners-review-core`](https://github.com/thePlannerIvan/planners-review-core) | 跨宿主审阅接缝：本地浏览器宿主、位置信任后端发现、任意 HTML 一键划词/框选批注 |
| 公共底座 | [`planners-fact-check`](https://github.com/thePlannerIvan/planners-fact-check) | 统一来源台账与独立上下文事实核查底座：专抓数字漂移、算错与主体时间错配 |

</details>

---

## English Summary

**Planner's Desk** is an open-source suite of AI agent skills built for brand strategists, marketers, and content creators under a clear division of labor: **humans own judgment and taste; agents handle research synthesis, structuring, fact-checking, visual canvas drafting, and video post-production.**

- **Works everywhere out of the box**: Designed for Claude Code, Codex, Antigravity, and Cursor (with built-in local browser review workbenches), plus native sidebar integration for DeepSeek Harness (DSH) users via `planners-form` and `dsh-review-dock`.
- **Two flagship upgrades**: `planners-ppt-hell` (250★) has evolved in-place into [`planners-board`](https://github.com/thePlannerIvan/planners-board) (programmable SVG business canvas + `elkjs`/`Vega-Lite` slots + PPTX/PDF export), and [`planners-note`](https://github.com/thePlannerIvan/planners-note) is now open-source as a clean, anchor-free WYSIWYG Markdown co-creation editor.
- **Open-source working-method engine**: [`planners-methods`](https://github.com/thePlannerIvan/planners-methods) separates the public Karpathy LLM Wiki + Google OKF engine from your private Markdown Knowledge Bundle, turning past projects into an evolving methodology graph with Authority Lock and an offline HTML viewer.
