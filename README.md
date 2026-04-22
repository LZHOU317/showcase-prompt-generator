# 🎰 Showcase Prompt Generator

[English](#english) · [简体中文](#简体中文)

---

## English

A Claude skill that batch-generates high-quality, diverse prompts for multi-modal AI content platforms. Designed to consistently produce "flagship-tier" showcase prompts across 7 output types — Images, Slides, Videos, Sheets, Websites, General, and Multiple.

> Born from analyzing 120+ real showcase prompts and reverse-engineering what separates exceptional prompts from mediocre ones.

### What It Does

Each run generates **21 prompts** (3 per product type), each with:

- A **use case** describing the real-world scenario
- A **marketing logic** tag for categorization
- A **prompt overview** summarizing the output
- The **full prompt text** ready to feed into an AI platform
- **Companion data files** (CSV) when prompts reference uploaded datasets
- **Reference image tags** when prompts work with uploaded images

### The 6 Principles

The skill encodes 6 quality principles distilled from analyzing what makes top-tier prompts outperform the rest:

| # | Principle | What It Means |
| --- | --- | --- |
| 1 | **Memory Anchor** | Every prompt needs a specific creative hook in the first sentence — not "make something beautiful" but a concrete, unexpected technique |
| 2 | **Template Replaceability** | Design prompts with natural swap variables so one prompt becomes a reusable content series |
| 3 | **Style Transfer** | "Transform X into Y style" is the highest-performing image prompt pattern — at least 1 of 3 image prompts uses this |
| 4 | **Event-Driven Video** | Video prompts must describe something physically happening with consequences, not just a pretty atmosphere |
| 5 | **Short + Reference** | Some of the best prompts are under 300 chars — a strong creative idea + an uploaded reference image can outperform a 500-word brief |
| 6 | **Self-Review Loop** | Draft → Critique → Revise before output. Never ship the first draft |

### Quick Start

**Using as a Claude Skill**

1. Install the `.skill` file in your Claude environment
2. Say: *"Generate showcase prompts"* or *"Give me a fresh batch of prompts"*
3. The skill will produce 21 prompts across all 7 product types

**Using the methodology manually**

Even without the skill file, the `SKILL.md` is a complete reference document. You can:

- Use it as a system prompt for any LLM to generate prompts
- Reference the 6 Principles as a quality checklist for your own prompt writing
- Adapt the product type guidelines for your specific platform

### Repository Structure

```
showcase-prompt-generator/
├── SKILL.md                                    # The skill — core logic and methodology
├── references/
│   └── showcase_reference.example.json         # Example format for your own prompt library
├── examples/
│   └── sample_batch.md                         # A sample output batch for reference
├── .gitignore
├── LICENSE
└── README.md
```

**Adding your own reference library:** Create `references/showcase_reference.json` following the format in `showcase_reference.example.json`. Each entry should have `prompt`, `level` (Tier 1-4), `marketing` (category tag), `scenario` (use case), `overview` (summary). The more Tier 1 / Tier 2 examples you add, the better the skill calibrates quality. This file is `.gitignore`'d by default since prompt libraries are often proprietary.

### Product Types

| Type | Description | Special Requirements |
| --- | --- | --- |
| **Images** | Static visuals — photos, illustrations, infographics, sticker sets | ≥1 style-transfer prompt per batch |
| **Slides** | Presentation decks with defined slide structure | Slide count + per-slide content spec |
| **Videos** | Single continuous shot, 10-15 seconds | No multi-shot/cuts; must have physical action |
| **Sheets** | Data analysis dashboards from uploaded datasets | Companion CSV data file required |
| **Websites** | Full landing pages with section-by-section structure | Emotional atmosphere + conversion logic |
| **General** | Multi-modal outputs from a single prompt | Cross-output brand consistency |
| **Multiple** | Deep multi-deliverable workflows | Complex cross-references between outputs |

### Marketing Logic Tags

Each prompt is tagged with one of 10 categories:

`Creative Generation` · `Educational Content` · `Technical Visualization` · `Enterprise / Corporate` · `Video Production` · `Data Visualization` · `Advertising / Campaign` · `Data Analysis` · `Deep Research` · `Daily Life / Lifestyle`

Within each product type's 3 prompts, tags are never repeated.

### Diversity Guarantees

The skill enforces hard diversity constraints:

- **No industry overlap** within a product type
- **No marketing tag overlap** within a product type
- **Mixed prompt lengths** — long detailed + short-with-reference
- **Mixed creative styles** — never 3 prompts with the same tone
- **Cross-batch limit** — no industry appears more than twice across all 21 prompts

### Example Output

See [`examples/sample_batch.md`](./examples/sample_batch.md) for a complete 21-prompt batch. A single prompt looks like:

```
### Images — Prompt 1

**Use Case:** Content creators and social media managers restyling any movie poster 
into a tactile handcraft aesthetic for viral engagement posts.
**Marketing Logic:** Creative Generation
**Prompt Overview:** A movie poster reimagined as a hand-knitted textile artwork.
**[Requires: uploaded reference image — any movie poster]**

**Prompt:**
Transform this movie poster into a hand-knitted artwork, made entirely of colorful 
yarn stitches. Each detail — faces, text, and background — is recreated using woven 
thread texture, soft fibers, and visible knitting patterns. The overall look is cozy, 
perfect, and clearly handmade, as if crafted from wool with love and care. The 
composition and layout of the original poster are preserved, but reimagined in 
realistic textile form.
```

### Customization

- **Adjusting product types** — edit the "Product Type Guidelines" section in `SKILL.md`
- **Adjusting batch size** — change the "3 prompts per product type" number in the Purpose section
- **Platform-specific constraints** — if your platform supports multi-shot video, remove the single-shot constraint in Principle 4 and the Video guidelines

### Contributing

Contributions welcome, especially:

- New style-transfer pattern ideas (Principle 3)
- New marketing logic categories for niche industries
- Translations of the methodology to other languages
- Platform-specific adaptations (Midjourney, Runway, Sora, etc.)

### License

MIT — see [LICENSE](./LICENSE).

---

## 简体中文

一个 Claude Skill，用于批量生成高质量、多样化的 prompt，面向多模态 AI 内容平台。目标是稳定产出"旗舰级"showcase prompt，覆盖 7 种输出类型 —— Images、Slides、Videos、Sheets、Websites、General、Multiple。

> 来自对 120+ 真实 showcase prompt 的系统分析和逆向工程，总结出顶级 prompt 区别于普通 prompt 的核心要素。

### 它做什么

每次运行生成 **21 条 prompt**（每种产品类型 3 条），每条 prompt 包含：

- **Use Case**：描述真实使用场景
- **Marketing Logic 标签**：用于分类
- **Prompt Overview**：输出内容的一句话总结
- **完整 Prompt 文本**：可直接投入 AI 平台
- **配套数据文件 (CSV)**：当 prompt 引用上传数据集时
- **参考图标签**：当 prompt 配合上传图片工作时

### 6 条原则

Skill 内置 6 条质量原则，来自对顶级 prompt 的系统分析：

| # | 原则 | 含义 |
| --- | --- | --- |
| 1 | **Memory Anchor（记忆钩子）** | 每条 prompt 的第一句必须有具体创意钩子 —— 不是"做得好看点"，而是一个具体、出人意料的技法 |
| 2 | **Template Replaceability（模板可替换性）** | Prompt 中要有天然的变量替换位，让一条 prompt 能变成可复用的内容系列 |
| 3 | **Style Transfer（风格迁移）** | "将 X 转换为 Y 风格"是表现最好的图像 prompt 模式 —— 每批 3 条图像 prompt 中至少 1 条使用 |
| 4 | **Event-Driven Video（事件驱动视频）** | 视频 prompt 必须描述有物理动作和后果的事件，不只是好看的氛围 |
| 5 | **Short + Reference（短 + 参考）** | 最好的 prompt 有些在 300 字以内 —— 一个强创意想法 + 上传参考图，可以跑赢 500 字的长 brief |
| 6 | **Self-Review Loop（自审循环）** | 起草 → 自评 → 修改，再输出。绝不交付初稿 |

### 快速开始

**作为 Claude Skill 使用**

1. 在你的 Claude 环境中安装 `.skill` 文件
2. 说："Generate showcase prompts" 或 "帮我再来一批 prompt"
3. Skill 会在 7 种产品类型下产出共 21 条 prompt

**手动使用方法论**

即便不装 Skill 文件，`SKILL.md` 本身就是一份完整的参考文档。你可以：

- 作为 system prompt 让任意 LLM 帮你生成 prompt
- 参照 6 条原则作为自己写 prompt 的质量检查清单
- 根据自己的平台调整产品类型指引

### 仓库结构

```
showcase-prompt-generator/
├── SKILL.md                                    # Skill 本体 —— 核心逻辑和方法论
├── references/
│   └── showcase_reference.example.json         # 自定义 prompt 库的格式示例
├── examples/
│   └── sample_batch.md                         # 示例输出批次
├── .gitignore
├── LICENSE
└── README.md
```

**添加自定义参考库：** 按 `showcase_reference.example.json` 的格式创建 `references/showcase_reference.json`。每条记录包含 `prompt`、`level`（Tier 1-4）、`marketing`（分类标签）、`scenario`（使用场景）、`overview`（总结）。添加的 Tier 1/Tier 2 例子越多，Skill 对质量的校准越准。这个文件默认进 `.gitignore`，因为 prompt 库通常是专有资产。

### 产品类型

| 类型 | 说明 | 特殊要求 |
| --- | --- | --- |
| **Images** | 静态视觉 —— 照片、插画、信息图、贴纸组 | 每批 ≥1 条 style-transfer prompt |
| **Slides** | 有明确结构的演示文稿 | 需指定页数 + 每页内容要求 |
| **Videos** | 10-15 秒单镜头 | 不允许多镜头/剪辑；必须有物理动作 |
| **Sheets** | 基于上传数据集的数据分析看板 | 必须配套 CSV 数据文件 |
| **Websites** | 完整落地页，分区块结构 | 情绪氛围 + 转化逻辑 |
| **General** | 单个 prompt 产出多模态内容 | 跨输出的品牌一致性 |
| **Multiple** | 多交付物深度工作流 | 多输出之间复杂交叉引用 |

### Marketing Logic 标签

每条 prompt 从以下 10 个类别选一个标签：

`Creative Generation` · `Educational Content` · `Technical Visualization` · `Enterprise / Corporate` · `Video Production` · `Data Visualization` · `Advertising / Campaign` · `Data Analysis` · `Deep Research` · `Daily Life / Lifestyle`

同一产品类型下的 3 条 prompt 之间，标签不重复。

### 多样性保证

Skill 强制执行以下多样性约束：

- **产品类型内不重复行业**
- **产品类型内不重复 marketing 标签**
- **混合 prompt 长度** —— 长详细 + 短 + 参考图
- **混合创意风格** —— 绝不出现 3 条同样调性的 prompt
- **跨批次限制** —— 全部 21 条 prompt 里任何行业不超过 2 次

### 输出示例

完整的 21 条 prompt 批次见 [`examples/sample_batch.md`](./examples/sample_batch.md)。单条 prompt 示例：

```
### Images — Prompt 1

**Use Case:** Content creators and social media managers restyling any movie poster 
into a tactile handcraft aesthetic for viral engagement posts.
**Marketing Logic:** Creative Generation
**Prompt Overview:** A movie poster reimagined as a hand-knitted textile artwork.
**[Requires: uploaded reference image — any movie poster]**

**Prompt:**
Transform this movie poster into a hand-knitted artwork, made entirely of colorful 
yarn stitches. Each detail — faces, text, and background — is recreated using woven 
thread texture, soft fibers, and visible knitting patterns. The overall look is cozy, 
perfect, and clearly handmade, as if crafted from wool with love and care. The 
composition and layout of the original poster are preserved, but reimagined in 
realistic textile form.
```

### 自定义

- **调整产品类型** —— 编辑 `SKILL.md` 中的 "Product Type Guidelines" 章节
- **调整批次大小** —— 修改 Purpose 章节中"每种产品类型 3 条"的数字
- **平台特定约束** —— 如果你的平台支持多镜头视频生成，修改或移除 Principle 4 和 Video guidelines 中的单镜头约束

### 贡献

欢迎贡献！特别欢迎：

- 新的 style-transfer 模式思路（Principle 3）
- 针对细分行业的新 marketing logic 分类
- 方法论的其他语言翻译
- 平台特定适配（Midjourney、Runway、Sora 等）

### License

MIT — 见 [LICENSE](./LICENSE)。
