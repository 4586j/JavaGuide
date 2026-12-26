# 把大厂官方设计规范做成 AI Skill：6 套免费前端布局与间距指南整理

## 基本信息

- **原帖链接**：<https://x.com/jackluos3lpo/status/2135264321584128336?s=19>
- **作者**：jackluos（`@jackluos3lpo`）
- **发布时间**：2026-12-22 06:41（738.4K 浏览 / 8.4K 赞 / 13K 收藏 / 773 转发 / 125 评论）
- **附件形式**：18 秒可视化演示视频（`00:18`）
- **整理日期**：2026-12-24

---

## 一句话核心总结

大厂产品与官网的“高级感”并非玄学，而是建立在高度量化、公开免费的**官方设计系统规范**（安全区、自适应布局、间距体系、栅格系统）之上；作者提出一个非常实用的思路——把这些官方设计说明书整理成 **Skill** 喂给 **Codex、Muse、Antigravity（反重力）** 等 AI 编程工具，就能显著提升 AI 生成前端界面的视觉一致性与精致度。

---

## 一、帖子核心观点

1. **审美可量化**：从图标与文字的像素间距，到多设备响应式排版和留白比例，各大科技公司都已经沉淀出成体系的公开免费文档。
2. **AI 前端提质思路**：结合“现成组件库 + 官方设计规范文档”，将其封装成 Agent 的 **Skill**，让 AI 在写 UI 时严格按大厂的间距、栅格和布局规则执行，而不是靠模型自由发挥。

---

## 二、整理收录的 6 大官方设计规范（含完整直达链接）

| 序号 | 设计系统 | 核心看点 | 官方文档链接 |
| :---: | :--- | :--- | :--- |
| ① | **Apple Human Interface Guidelines** | 苹果人机界面布局与安全区（Safe area）指南 | <https://developer.apple.com/design/human-interface-guidelines/layout> |
| ② | **Google Material Design 3** | 不同设备与屏幕尺寸下的自适应页面布局范例 | <https://m3.material.io/foundations/layout/canonical-examples/overview> |
| ③ | **Microsoft Fluent 2** | 微软基于 `4px` 基准网格的间距与布局体系 | <https://fluent2.microsoft.design/layout> |
| ④ | **IBM Carbon Design System** | 从 `2px` 到 `64px` 的标准化组件间距刻度（Spacing Scale） | <https://carbondesignsystem.com/building-blocks/foundations/spacing/overview> |
| ⑤ | **Atlassian Design System** | 面向完整项目的 Spacing Token 间距管理规范 | <https://atlassian.design/foundations/spacing/> |
| ⑥ | **Ant Design** | 蚂蚁集团的 24 栏响应式栅格布局系统 | <https://ant.design/docs/spec/layout/> |

---

## 三、配套 18 秒演示视频核心画面拆解

原帖附带了一段 `00:18` 的动效演示视频，按顺序用 UI 实例可视化展示了上述 6 家规范的核心概念：

| 时间段 | 视频右上角标签 | 画面演示内容 |
| :--- | :--- | :--- |
| `00:00–00:02` | **Apple / Safe area** | 霓虹渐变背景上的毛玻璃悬浮胶囊 Dock（4 个图标）与底部 Home Indicator 之间的安全区留白演示 |
| `00:03–00:04` | **Google / Adaptive layout** | 深色音乐播放器卡片（`NOW PLAYING / Afterglow`），展示封面图、波形可视化与控制按钮的自适应布局结构 |
| `00:05–00:08` | **Microsoft / 4 px grid** | 一排 5 个圆角方形图标卡片的选中高亮动效，底部标尺直观标出 `4 px` 网格间距 |
| `00:11` | **IBM / Spacing scale** | 蓝色竖点音频频谱可视化效果，底部标出对应间距 Token：`$spacing-05 / 16 px` |
| `00:14` | **Atlassian / Space tokens** | 3 张堆叠的深色曲目列表卡片，下方提供 `space.100` / `space.200` 胶囊切换按钮，演示切换 Token 对卡片间距的动态控制 |
| `00:17` | **Ant Design / 24 columns** | 3 张流光卡片（*Ember*、*Tidal*、*Jade*）排布在 24 栏栅格中，底部标明各自栏宽占比：`7 col`、`10 col`、`7 col` |

---

## 四、实用参考：如何把这套思路落地成 Skill

如果要照作者的思路把这些规范做成前端设计 Skill，可以直接按以下结构拆分：
- **Token 约束层**：定义固定的间距刻度（如 `4px` 步进或 `$spacing-05` / `space.100` 等语义化变量），禁止随意写死零散像素值。
- **栅格与断点层**：明确采用 24 栏（Ant Design）或自适应典型布局（Material 3），固定各断点下的栏宽分配与留白比例。
- **组件安全区与视觉层级层**：参考 Apple HIG 的安全区与留白规则，统一卡片内边距、图标文字间距和交互态高亮。
