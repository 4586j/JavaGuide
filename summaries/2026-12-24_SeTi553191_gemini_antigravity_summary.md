# 把 Gemini 4 Neon 用到极致：Antigravity 完整实战教程与提示词拆解

## 基本信息

- **推荐帖链接**：<https://x.com/SeTi553191/status/2135963686678188508?s=19>
- **推荐帖作者**：瑟提（`@SeTi553191`）｜发布时间：2026-12-24 05:00（272.6K 浏览 / 3K 赞 / 5.4K 收藏）
- **原视频链接**：<https://x.com/EXM7777/status/2135770336826146830>
- **原视频作者**：Machina（`@EXM7777`，AI 代理机构主理人）｜发布时间：2026-12-23 16:11｜时长：`16:32`（399.9K 浏览 / 3.7K 赞 / 5.7K 收藏）
- **整理日期**：2026-12-24

---

## 一句话核心总结

很多人觉得 Gemini 会员不如 GPT-6.3 Astra 或 Opus 5.6，本质上是**只把它当网页版聊天框用，没有发挥其 Agent 框架（Antigravity）与多模态/并发工作流能力**；Machina 的 16 分钟视频以“AI 代理机构全自动获客—改版—外联”为例，系统演示了如何用 **精简 `AGENTS.md` + 5 个聚焦型 Skill + 本地抓取工具 + 8 路并发 Swarm** 把 **Gemini 4 Neon** 的真实能力拉满。

---

## 一、推荐帖（`@SeTi553191`）核心要点

1. **适用人群**：开了 Gemini 会员，但日常体验觉得不如 GPT-6.3 Astra 或 Opus 5.6 的用户。
2. **核心建议**：要么完整看一遍这期 17 分钟视频，要么直接把视频链接丢给自己的 Gemini，配合定制提示词做“个人工作流转化”。
3. **帖子附带的实操提示词（原文）**：

> 完整看完这个视频，跳过里面的客套和无关铺垫，结合你对我的全部了解，包括我平时的工作内容、技术水平和常用软件，直接告诉我现在这样用 Gemini 到底浪费了哪部分能力。
>
> 不要给我泛泛的功能介绍，直接帮我把视频里最值钱的那套玩法落到我自己的日常任务上：写清楚我最该先跑通哪 1 个自动化场景、需要配齐哪 3 个核心环节，以及怎么搭配才能既出效果又不白烧额度。
>
> 不要鼓励我，不要画饼，直接给我一份今晚就能动手搭起来的实操步骤。

---

## 二、关联视频（`@EXM7777`）核心内容拆解

> [!NOTE]
> 该 X 平台视频未提供内嵌字幕轨（CC 不可用），以下视频要点基于原帖文案及对 16:32 视频关键时间节点画面的逐段核查整理。

### 1. 核心论点：用 Harness（执行框架），而不是只用 Chat（聊天框）
- 视频开篇（`00:00–01:40`）对比了普通 Gemini 网页聊天框与 **Antigravity 桌面端**，并串联 Google 全栈工具生态（Antigravity、Gemini、Nano Banana、Veo、Maps、Docs）。
- 核心观点：当把 **Gemini 4 Neon** 放进完整的 Agent 框架（规则、技能、工具、并行执行）并压榨出上限时，在很多真实生产场景下能反超 GPT-6.3 Astra 与 Opus 5.6。

### 2. 核心架构：`Short AGENTS.md` + `5 focused skills`
视频展示了一套完整的 AI 代理机构实战流水线（以纽约餐厅/本地商户网站重做与外联为例），架构拆解非常清晰（`06:37`）：

| 模块 / Skill | 核心职责 |
| :--- | :--- |
| **`AGENTS.md`（精简版）** | 全局行为规则、工作流约束与模型/推理档位配置，保持短小聚焦 |
| **`scout-businesses`** | 真实商业线索发现：自动搜索本地商户并检查现有网站 |
| **`decision-triage`** | 多阶段筛选与分流（Decision-2 Triage），挑出真正有改版痛点与成交潜力的目标 |
| **`venue-assets`** | 生成/整理场地与餐厅视觉素材（结合 Nano Banana 2、Veo 3.1 等多模态能力） |
| **`website-redesign`** | 自动审计旧站问题（例如检测到某餐厅 Wix 菜单表在移动端拥挤难读）并生成新版网站预览 |
| **`outreach-pack`** | 生成带校验的、仅保存草稿（Draft-only）的 6 渠道外联素材包（含 Email A/B/C + 4 轮跟进、IG DM 等，配有 `hooks.json` 与 `56/56 PASS` 质量检查） |

### 3. 配套工具链与并发执行
- **外部数据与网页抓取**（`06:37`、`11:15`）：结合 **Apify Maps MCP** 获取真实商户地图数据，配合本地浏览器/抓取工具（视频中演示了通过 `cargo install firecrawl-local` 安装本地版 `firecrawl-local`）检查商家官网。
- **多 Worker 并发 Swarm**（`13:46–13:50`）：在 Antigravity 中通过 `/swarm` 同时启动 **8 个隔离的并发 Worker**，使用 `Gemini 4 Neon High` 并行处理 8 家餐厅线索（*Malatesta Trattoria*、*The Crosby Atelier*、*Bistro Bleecker*、*Cortlandt Oyster Club*、*Kurokawa Omakase*、*Maison Vermeil*、*Bowery Ember*、*The Hudson Conservatory*），把原本单线程耗时的调研+建站+写外联流水线大幅压缩。
- **按任务分档配模型**（`06:37`、`13:50`、`15:24`）：复杂推理与并发主任务用 `Gemini 4 Neon High`，结构化外联草稿生成用 `Neon Medium`，多媒体素材配 `Nano Banana 2 + Veo 3.1`，兼顾质量与额度消耗。

### 4. 视频关键时间轴参考
- `00:00–00:16`：引出问题——多数人停留在 Gemini 网页对话框，未用到生态与框架能力
- `01:40`：Why Antigravity instead of the Gemini website（为何转向 Antigravity）
- `03:18`：Gemini 4 Neon 横向对比演示
- `04:38`：Antigravity 规则、线程与模型推理设置详解
- `06:37`：整体架构图（模型组合、`Short AGENTS.md + 5 focused skills`、Apify Maps MCP 获客查站流程）
- `09:55`：自动重做后的网站效果预览
- `11:15`：本地网页抓取工具 `firecrawl-local` 安装与接入
- `13:46–13:50`：`Decision-2 Triage` 分流流程与 `/swarm` 8 路并发实战跑单
- `15:24`：`05 · 6-Channel Outreach`（`outreach-pack`）Skill 配置与 Draft-only 校验机制

---

## 三、评论区补充观点

- **`@Ryan728i`**：很多用户把 Gemini 当“纯聊天框”去跟 Opus 比写代码、抠逻辑，忽略了 Gemini 真正拉开差距的组合拳——原生处理长视频 + 超长上下文 + Google 生态联动。
- **`@jozo_jurica`**：提醒实操中的一个坑——直接把 X 链接丢给普通聊天版 Gemini 时，经常会遇到“无法打开链接”的限制（因此实际落地时往往需要配合可访问的来源、本地抓取工具或桌面端 Agent 环境）。
- **`@IzzyOzen`**：在原视频评论区贴出了 7 张图文速览（TL;DW），第一条核心原则即“Use the harness, not the chat”。
