# 🎰 Showcase Prompt Generator

A Claude skill that batch-generates high-quality, diverse prompts for multi-modal AI content platforms. Designed to consistently produce "flagship-tier" showcase prompts across 7 output types — Images, Slides, Videos, Sheets, Websites, General, and Multiple.

> Born from analyzing 120+ real showcase prompts and reverse-engineering what separates exceptional prompts from mediocre ones.

## What It Does

Each run generates **21 prompts** (3 per product type), each with:

- A **use case** describing the real-world scenario
- A **marketing logic** tag for categorization
- A **prompt overview** summarizing the output
- The **full prompt text** ready to feed into an AI platform
- **Companion data files** (CSV) when prompts reference uploaded datasets
- **Reference image tags** when prompts work with uploaded images

## The 6 Principles

The skill encodes 6 quality principles distilled from analyzing what makes top-tier prompts outperform the rest:

| # | Principle | What It Means |
|---|-----------|---------------|
| 1 | **Memory Anchor** | Every prompt needs a specific creative hook in the first sentence — not "make something beautiful" but a concrete, unexpected technique |
| 2 | **Template Replaceability** | Design prompts with natural swap variables so one prompt becomes a reusable content series |
| 3 | **Style Transfer** | "Transform X into Y style" is the highest-performing image prompt pattern — at least 1 of 3 image prompts uses this |
| 4 | **Event-Driven Video** | Video prompts must describe something physically happening with consequences, not just a pretty atmosphere |
| 5 | **Short + Reference** | Some of the best prompts are under 300 chars — a strong creative idea + an uploaded reference image can outperform a 500-word brief |
| 6 | **Self-Review Loop** | Draft → Critique → Revise before output. Never ship the first draft |

## Quick Start

### Using as a Claude Skill

1. Install the `.skill` file in your Claude environment
2. Say: *"Generate showcase prompts"* or *"Give me a fresh batch of prompts"*
3. The skill will produce 21 prompts across all 7 product types

### Using the Methodology Manually

Even without the skill file, the `SKILL.md` is a complete reference document. You can:

- Use it as a system prompt for any LLM to generate prompts
- Reference the 6 Principles as a quality checklist for your own prompt writing
- Adapt the product type guidelines for your specific platform

## Repository Structure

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

### Adding Your Own Reference Library

The skill works best when it can study real examples. To add your own:

1. Create `references/showcase_reference.json` following the format in `showcase_reference.example.json`
2. Each entry should have: `prompt`, `level` (Tier 1-4), `marketing` (category tag), `scenario` (use case), `overview` (summary)
3. The more examples you add (especially Tier 1 and Tier 2), the better the skill calibrates quality

This file is `.gitignore`'d by default since prompt libraries are often proprietary.

## Product Types

| Type | Description | Special Requirements |
|------|-------------|---------------------|
| **Images** | Static visuals — photos, illustrations, infographics, sticker sets | ≥1 style-transfer prompt per batch |
| **Slides** | Presentation decks with defined slide structure | Slide count + per-slide content spec |
| **Videos** | Single continuous shot, 10-15 seconds | No multi-shot/cuts; must have physical action |
| **Sheets** | Data analysis dashboards from uploaded datasets | Companion CSV data file required |
| **Websites** | Full landing pages with section-by-section structure | Emotional atmosphere + conversion logic |
| **General** | Multi-modal outputs from a single prompt | Cross-output brand consistency |
| **Multiple** | Deep multi-deliverable workflows | Complex cross-references between outputs |

## Marketing Logic Tags

Each prompt is tagged with one of 10 categories:

`Creative Generation` · `Educational Content` · `Technical Visualization` · `Enterprise / Corporate` · `Video Production` · `Data Visualization` · `Advertising / Campaign` · `Data Analysis` · `Deep Research` · `Daily Life / Lifestyle`

Within each product type's 3 prompts, tags are never repeated.

## Diversity Guarantees

The skill enforces hard diversity constraints:

- **No industry overlap** within a product type
- **No marketing tag overlap** within a product type
- **Mixed prompt lengths** — long detailed + short-with-reference
- **Mixed creative styles** — never 3 prompts with the same tone
- **Cross-batch limit** — no industry appears more than twice across all 21 prompts

## Example Output

See [`examples/sample_batch.md`](examples/sample_batch.md) for a complete 21-prompt batch.

A single prompt looks like this:

```markdown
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

## Customization

### Adjusting Product Types

Edit the "Product Type Guidelines" section in `SKILL.md` to add, remove, or modify types for your platform.

### Adjusting Batch Size

Change the "3 prompts per product type" number in the Purpose section. The diversity constraints scale accordingly.

### Platform-Specific Constraints

The Video section includes a "single continuous shot" constraint. If your platform supports multi-shot generation, remove or modify the constraint in Principle 4 and the Video guidelines.

## Contributing

Contributions welcome! Especially:

- New style-transfer pattern ideas (Principle 3)
- New marketing logic categories for niche industries
- Translations of the methodology to other languages
- Platform-specific adaptations (Midjourney, Runway, Sora, etc.)

## License

MIT — see [LICENSE](LICENSE).
