# <img src="assets/planners-desk.svg" width="32" height="32" alt="" /> Planner's Desk

> **Marketing Rebuilt with AI — 面向品牌策略师、营销从业者与内容创作者的开源 AI Agent Skill 套件。**

<p align="center">
  <a href="https://demyth.info/skills/" title="观看 Planner's Desk 1080p 有声全景发布片与全部 16 个 Skill 交互演示">
    <img src="https://demyth.info/skills/media/suite-anthem-preview-v1.webp?v=2" alt="Planner's Desk 全景概念发布片动态预览" width="100%" />
  </a>
</p>

<p align="center">
  <em>为什么 AI 写的方案永远不够好？ · <a href="https://demyth.info/skills/">观看 1080p 有声全景发布片与全套件展厅 ↗</a></em>
</p>

---

AI 无法替代锋利的商业判断、一手洞察与审美取舍；但研究整理、假设碰撞、主线推演、事实核查、商业画布编排与视频后期，均可以被组织为可验证、可复用、且保留人类决策界面的 Agent 工作流。

**Planner's Desk** 由 **Ivan Luo（阿祖）** 维护（个人站 [demyth.info](https://demyth.info/) · 全套件演示展厅 [demyth.info/skills](https://demyth.info/skills/) · 小红书「阿祖不看 TVC」 · `Lawyif@163.com`），将真实商业品牌项目中的策略方法与人机分工沉淀为 **16 个独立开源 Skill**，支持 **Claude Code、Codex、Antigravity、Cursor** 等主流 Agent 平台开箱即用。

---

## 体系架构

整套工具围绕品牌策略与内容交付的真实环节拆分为四幕工作流——既可按端到端产线串联运行，也可按当下任务单独调用任意模块。所有交互审阅面均内置本地浏览器宿主，无需专属客户端。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/planners-desk-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/planners-desk-light.svg" />
    <img alt="Planner's Desk — 四幕工作流体系架构图" src="./assets/planners-desk-light.svg" width="100%" />
  </picture>
</p>

> 主题检索：[成型工作流 (`production-line`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:production-line) · [专项手艺 (`craft-tool`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:craft-tool) · [全套件 (`planners-desk`)](https://github.com/thePlannerIvan?tab=repositories&q=topic:planners-desk) · [交互式产品展厅](https://demyth.info/skills/)

---

## Skill 总览

与 [demyth.info/skills](https://demyth.info/skills/) 保持完全同构的四幕分类；点击「演示」可直达对应 Skill 的 1080p 有声实操演示或 24fps 轻动效详单。

### 01 · 研究与破题（Research & Framing）

| Skill | 职责定义 | 演示 |
| --- | --- | --- |
| [`planners-quali-box`](https://github.com/thePlannerIvan/planners-quali-box) | 定性洞察分析箱：匹配 8+1 经典品牌框架，将访谈与评论凝练为带原话锚点与反证边界的离线报告 | [实操片 ↗](https://demyth.info/skills/#planners-quali-box) |
| [`planners-quanti-box`](https://github.com/thePlannerIvan/planners-quanti-box) | 定量决策分析箱：面向 CSV / Excel 数据表执行脚本实算，严格分离事实与判断，输出出版级 SVG 图表报告 | [实操片 ↗](https://demyth.info/skills/#planners-quanti-box) |
| [`sparkling`](https://github.com/thePlannerIvan/sparkling) | 高认知摩擦力研讨协议：以正交探针、概念混成、奥卡姆剃刀与动态思维树击穿隐性假设 | [实操片 ↗](https://demyth.info/skills/#sparkling) |
| [`planners-methods`](https://github.com/thePlannerIvan/planners-methods) | 私有工作方法图谱引擎：开源工具与私有知识包物理分离，支持人工权威锁、复审周期与离线图谱阅读器 | [实操片 ↗](https://demyth.info/skills/#planners-methods) |
| [`keywords`](https://github.com/thePlannerIvan/keywords) | 领域杠杆词图谱生成器：一手核验陌生领域专业术语，编译带 360px 概念微卡片的离线交互导图 | [轻动效 ↗](https://demyth.info/skills/#keywords) |

### 02 · 写作与叙事（Writing & Narrative）

| Skill | 职责定义 | 演示 |
| --- | --- | --- |
| [`planners-proposal`](https://github.com/thePlannerIvan/planners-proposal) | 商业提案主线共创：消化多源调研与 Brief，先对齐策略取舍，再在实时工作台打磨逐页 Storyline | [实操片 ↗](https://demyth.info/skills/#planners-proposal) |
| [`planners-note`](https://github.com/thePlannerIvan/planners-note) | 纯净所见即所得 Markdown 共写编辑器：划词 `⌘K` 批注、红绿点选修订与淡黄存疑标记，磁盘零锚点污染 | [实操片 ↗](https://demyth.info/skills/#planners-note) |
| [`planners-bypage`](https://github.com/thePlannerIvan/planners-bypage) | 逐页 PPT 文案展开：将确认后的主线扩写为高密度上屏正文，内嵌独立事实核查并衔接画布制作 | [轻动效 ↗](https://demyth.info/skills/#planners-bypage) |
| [`storytelling`](https://github.com/thePlannerIvan/storytelling) | 叙事结构引擎：消除静态罗列腔，建立认知鸿沟、因果咬合与悬念推进动量 | [轻动效 ↗](https://demyth.info/skills/#storytelling) |
| [`slide-copy`](https://github.com/thePlannerIvan/slide-copy) | 商业幻灯片文案规范：拒绝大段散文，校准标题即判断、高密度可扫读的策略师上屏语域 | [轻动效 ↗](https://demyth.info/skills/#slide-copy) |
| [`editor`](https://github.com/thePlannerIvan/editor) | 中文文章三层校对：分离字词标点、表达精修与事实存疑，通过 Planners Note 点选采纳、保留个人文风 | [轻动效 ↗](https://demyth.info/skills/#editor) |

### 03 · 画布与成片（Visuals & Video）

| Skill | 职责定义 | 演示 |
| --- | --- | --- |
| [`planners-board`](https://github.com/thePlannerIvan/planners-board) | 商业视觉画布工作台（原 `planners-ppt-hell` 升级）：浏览器直改文字、框选定点返修、一键换肤与可编辑 PPTX / 矢量 PDF 导出 | [实操片 ↗](https://demyth.info/skills/#planners-board) |
| [`video-craft`](https://github.com/thePlannerIvan/video-craft) | 口播视频工程剪辑与动效引擎：词级删字粗剪、双轨声景混音、锁帧审阅返修与四道门禁分轨交付 | [实操片 ↗](https://demyth.info/skills/#video-craft) |

### 04 · 审阅与底层（Core & Craft）

| Skill | 职责定义 | 演示 |
| --- | --- | --- |
| [`planners-review-core`](https://github.com/thePlannerIvan/planners-review-core) | 跨宿主审阅接缝：统一本地浏览器宿主与 DSH 侧栏，不改原 HTML 即可开启空间框选批注并回流 Agent | [轻动效 ↗](https://demyth.info/skills/#planners-review-core) |
| [`planners-fact-check`](https://github.com/thePlannerIvan/planners-fact-check) | 独立事实核查底座：维护一手来源台账与未读盲区，隔离上下文核对数字漂移、算式与主体时间匹配 | [轻动效 ↗](https://demyth.info/skills/#planners-fact-check) |
| [`planning-before-create-skill`](https://github.com/thePlannerIvan/planning-before-create-skill) | Agent Skill 工程设计准则：规划 OKR、Deep-Module CLI 下沉与确定性门禁，将提示词升级为可靠 Skill | [轻动效 ↗](https://demyth.info/skills/#planning-before-create-skill) |

---

## 接入方式

### 通用 Agent 平台（Claude Code / Codex / Antigravity / Cursor）

所有交互审阅面均自带本地浏览器宿主，通过 `npx skills add` 即可完成安装。

**按需安装单模块：**

```bash
npx skills add https://github.com/thePlannerIvan/sparkling --skill sparkling -y
npx skills add https://github.com/thePlannerIvan/planners-methods --skill planners-methods -y
npx skills add https://github.com/thePlannerIvan/planners-board --skill planners-board -y
```

**直接向 Agent 下达整套商业提案产线安装指令：**

> `请使用 npx skills add 依次安装 Planner's Desk 商业提案产线：thePlannerIvan/planners-review-core、thePlannerIvan/planners-fact-check、thePlannerIvan/planners-note、thePlannerIvan/planners-quali-box、thePlannerIvan/planners-quanti-box、thePlannerIvan/planners-methods、thePlannerIvan/planners-proposal、thePlannerIvan/planners-bypage、thePlannerIvan/planners-board、thePlannerIvan/sparkling、thePlannerIvan/storytelling 与 thePlannerIvan/slide-copy。`

*(如需通过 `planners-board` 导出 PPTX / PDF，按其仓库说明执行 `pip install -r scripts/requirements.txt` 与 `playwright install chromium`。)*

---

## 典型调用示例

- **从原始资料构建策略主线**
  > `使用 $planners-proposal 阅读当前目录的 Brief 与调研材料，完成判断对齐后输出 storyline.md 并拉起审阅工作台。`
- **展开逐页正文并执行独立核查**
  > `使用 $planners-bypage 读取 .planners/storyline.md 展开逐页稿 by-page.md，通过独立事实核查后打开 Planners Note 审阅。`
- **生成商业视觉画布并导出交付件**
  > `使用 $planners-board 基于 .planners/by-page.md 构建商业画布，在工作台微调确认后导出可编辑 PPTX。`
- **高摩擦研讨 / 方法库沉淀 / 全文校对**
  > `使用 $sparkling 携带当前材料进行高摩擦研讨，定位核心矛盾并收敛为一页纸结论。`
  > `使用 $planners-methods 绑定我的私有方法库目录，从历史项目蒸馏方法页并编译离线阅读器。`
  > `使用 $editor 对当前文稿执行三层校对，并通过 Planners Note 呈现点选式红绿修订。`

---

<details>
<summary><h2>DSH 生态扩展（Optional Extensions）</h2></summary>

若使用 DeepSeek Harness（DSH）桌面端或 Web 端，可通过以下原生插件获得设置页勾选安装与右侧栏直挂审阅体验：

| 插件 | 职责 |
| --- | --- |
| [`planners-form`](https://github.com/thePlannerIvan/planners-form) | DSH 统一安装器：勾选安装与更新整套 Skill，自动配置 Python 与 Chromium 运行环境 |
| [`dsh-review-dock`](https://github.com/thePlannerIvan/dsh-review-dock) | DSH 右侧栏通用审阅宿主：挂载所有文字与视觉工作台并实时唤醒局部返修 |
| [`DSH-better-sidebar`](https://github.com/thePlannerIvan/DSH-better-sidebar) | DSH 增强侧边栏工作台：支持自定义扩展 Tab、文件渲染编辑、终端与子代理视图 |

安装方式：在 DSH 中进入 **插件 → 添加插件**，填入 `https://github.com/thePlannerIvan/planners-form` 完成安装后，在设置页勾选所需模块即可。

</details>

---

## English Summary

**Planner's Desk** (`Marketing Rebuilt with AI`) is an open-source suite of **16 AI agent skills** for brand strategists, marketers, and content creators, structured around a clear boundary: **humans own judgment, framing, and taste; agents execute research synthesis, dialectical sparring, structuring, independent fact-checking, visual canvas drafting, and video post-production.**

- **Four-Act Workflow**: **01 Research & Framing** (`quali-box`, `quanti-box`, `sparkling`, `planners-methods`, `keywords`) → **02 Writing & Narrative** (`proposal`, `note`, `bypage`, `storytelling`, `slide-copy`, `editor`) → **03 Visuals & Video** (`board`, `video-craft`) → **04 Core & Craft** (`review-core`, `fact-check`, `planning-before-create-skill`).
- **Platform-Agnostic**: Works out of the box across Claude Code, Codex, Antigravity, and Cursor with built-in local browser review workbenches, plus optional native sidebar integration for DeepSeek Harness (DSH).
- **Interactive Showcase**: Watch the full 1080p Suite Anthem Film and browse all 16 skills at [demyth.info/skills](https://demyth.info/skills/).
