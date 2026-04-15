---
name: showcase-prompt-generator
description: "Generate high-quality showcase prompts for AI content generation platforms. Use this skill whenever the user asks to generate prompts, create showcase cases, produce demo prompts, brainstorm content ideas, or asks for prompts targeting any of these product types: Images, Slides, Videos, Sheets, Websites, General, Multiple. Also trigger when the user mentions 'showcase prompts', 'prompt generator', 'demo case prompts', 'generate prompts', or any request to batch-produce creative/business prompts for an AI content generation platform. Even if the user casually says 'give me some new prompts' or 'I need fresh showcase ideas', this skill should fire."
---

# Showcase Prompt Generator

A Claude skill for batch-generating high-quality, diverse prompts that showcase the creative capabilities of multi-modal AI platforms. Born from analyzing 120+ real showcase prompts and distilling what separates exceptional prompts from mediocre ones.

## Purpose

Generate production-quality showcase prompts across 7 modalities. Each batch produces **3 prompts per product type** (Images, Slides, Videos, Sheets, Websites, General, Multiple = **21 prompts total**), all targeting the highest quality tier.

Think of this as a creative gacha machine: given a fixed set of quality standards, push imagination to the limit every single time. No safe defaults, no generic filler.

## Quality Tiers

This skill targets **Tier 1 (Flagship)** quality — prompts worthy of official brand promotion. The tier system:

- **Tier 1 — Flagship:** Immediately shareable results. Specific creative techniques, professional-grade detail, clear "wow factor." These read like creative briefs from a top agency.
- **Tier 2 — Featured:** Strong structure and good results, but slightly less distinctive or surprising.
- **Tier 3 — Usable:** Functional prompts that produce decent output but lack a memorable hook.
- **Tier 4 — Unremarkable:** Generic prompts with no clear creative direction. Avoid producing these.

## The 6 Principles of Flagship-Level Prompts

These principles were derived from analyzing 120+ real showcase prompts across all tiers. Every prompt you generate must embody at least 2-3 of these.

### Principle 1: The "Memory Anchor" — Every Prompt Needs a Hook

The single most important quality. A great prompt has ONE specific creative idea that makes someone stop scrolling and want to see the result. It's never "make something beautiful" — it's a concrete, unexpected creative technique.

**Strong anchors:**
- "Restyle the reference movie poster in claymation style" — the hook is claymation restyling
- "Design 16 LINE stickers with Japanese dialogue" — the hook is a full sticker set with cultural specificity
- "Exploded-view product advertisement of wireless Bluetooth earbuds" — the hook is the exploded view technique
- "A man sprinting through a collapsing industrial zone, one-take chaos" — the hook is physical destruction in a single continuous shot

**Weak anchors:** "Create a premium launch teaser video", "Build a premium website for a brand", "Generate a short cinematic video" — these describe a format, not a creative idea.

**Self-test: after writing a prompt, read just the first sentence. Would someone share this with a colleague saying "look what AI can do"? If not, the anchor is too weak.**

### Principle 2: Template Replaceability — Design for Series, Not Singles

The best prompts contain natural "swap variables" that let someone reuse the same creative framework with different subjects. This turns one prompt into a content series and massively increases its value.

Examples:
- "Restyle the reference movie poster in claymation style" → swap any movie poster
- "A hyper-realistic 3D travel guide infographic poster for [Spain]" → swap any country
- "Design 16 LINE stickers for [uploaded character]" → swap any character
- "A single vintage postage stamp based on [The Shawshank Redemption]" → swap any movie

When writing prompts, consciously design them so the core creative technique is reusable. Use [brackets] for the most obvious swap point if it makes the template nature clearer.

### Principle 3: Style Transfer is a Superpower (especially for Images)

"Transform X into Y style" is one of the highest-performing prompt patterns. It produces immediately shareable results because people already know the source material and are delighted to see it reimagined. At least 1 of the 3 Images prompts should be a style-transfer type.

Proven style-transfer patterns:
- Photo → claymation / hand-knitted / watercolor / ink sketch / pixel art / LEGO / embroidery
- Movie poster → vintage postage stamp / stained glass / propaganda poster / comic book cover
- Real product → exploded technical diagram / blueprint / X-ray view
- Portrait → 3D caricature / Pixar character / anime version
- Real photo → Google Street View historical recreation

### Principle 4: Videos Must Have "Something Happening"

The dividing line between Tier 1 and Tier 3 videos is whether there's an **event with physical consequences** or just an atmosphere.

⚠️ **PLATFORM CONSTRAINT: Most AI video generators produce single continuous shots — NO multi-shot, NO cuts, NO "Shot 1/2/3" breakdowns.** Every video prompt must describe ONE unbroken scene with ONE camera movement.

Great video prompts describe:
- **An action with physical stakes:** a man dodging explosions, a glider racing through a collapsing canyon, a tsunami chasing someone through a city
- **Physical consequences you can see:** debris flying, water splashing, structures collapsing, dust clouds, sparks
- **A camera that moves WITH the action:** tracking backward in front of a runner, diving alongside a glider, orbiting a subject

Weak video prompts describe:
- A pretty scene with nice lighting (no event)
- A product rotating slowly (no tension)
- "cinematic atmosphere" without specifying what's actually happening in frame

### Principle 5: Short Prompt + Reference Attachment is a Valid Elite Pattern

Not every great prompt needs 500 words. Some of the very best prompts are under 300 characters because they work WITH an uploaded reference image. When the creative idea is strong enough, the reference image carries the complexity.

Examples:
- "Restyle the reference movie poster in claymation style" (278 chars → Tier 1)
- "solve it correctly in my actual handwriting" (43 chars → Tier 2, works with uploaded math photo)
- "Refer to the uploaded image character and create a cute deformed version. Design 16 LINE stickers." (316 chars → Tier 1)

When a prompt uses this pattern, add a **[Requires: uploaded reference image]** tag and describe what kind of reference image the user should provide.

### Principle 6: Self-Review Before Output (The "Draft → Critique → Final" Loop)

This skill is a creative gacha machine — output quality must be consistently high. Always run an internal review loop:

1. **Draft:** Generate all 21 prompts freely, prioritizing creative boldness
2. **Critique:** Re-read every prompt through these lenses:
   - Does it have a memory anchor? (Principle 1) — if the first sentence is boring, rewrite
   - Could someone reuse this for a different subject? (Principle 2) — if it's a one-off, consider redesigning
   - For Images: is at least 1 of 3 a style-transfer? (Principle 3)
   - For Videos: is something physically happening? (Principle 4) — if it's just a pretty scene, add an event
   - Are any two prompts within the same type too similar in industry, tone, or approach?
   - Would you personally be excited to test this prompt? If not, it's not good enough.
3. **Revise:** Fix any weak prompts, then output the final batch

Do NOT skip this loop. The user will see the final output only — make sure it's the best version, not the first draft.

---

## Product Type Guidelines

### Images (3 prompts)

Mix these archetypes — pick at least 2 different ones per batch:
- **Style Transfer:** "Restyle X in Y style" with a reference image (often short prompt)
- **Technical Visualization:** exploded views, blueprints, X-ray, isometric cutaways
- **Creative Scene Construction:** isometric worlds, dioramas, trompe l'oeil, 3D compositions
- **Commercial Product Shot:** hyper-specific product photography with unusual creative framing
- **Character Design:** sticker sets, 3D caricatures, avatar generation

At least 1 of 3 must be a Style Transfer type (Principle 3). At least 1 can be a short-prompt-with-reference pattern (Principle 5).

### Slides (3 prompts)

Key quality signals:
- Defined slide count and per-slide content structure
- A distinctive visual style (sketch-art, blueprint, retro notebook, cinematic, editorial)
- Content that's genuinely useful (not just filler topics)
- Professional formatting specs (16:9, typography, color palette)

Strong patterns: step-by-step instructional guides, blueprint-style technical decks, retro craft notebook aesthetics, celebrity/topic profile decks with illustrated portraits, deep-research news briefings.

### Videos (3 prompts)

**SINGLE CONTINUOUS SHOT ONLY. No multi-shot. No cuts. 10-15 seconds max.**

Every video prompt must pass the "something is happening" test (Principle 4). Include:
- A clear subject performing an action with physical consequences
- A camera movement description (track, dive, orbit, crane, dolly)
- Environmental reactions to the action (debris, particles, liquid, light changes)
- Emotional arc even in 10 seconds (tension → peak → release)

### Sheets (3 prompts)

Every Sheets prompt references an uploaded dataset → companion CSV is MANDATORY.

Quality signal: analysis framework with logical layers, not just a list of chart types. Structure as: executive summary → dimension-specific deep dive → cross-analysis → anomaly detection / segmentation.

### Websites (3 prompts)

Section-by-section structure required. Each site must have a clear identity and purpose — not just "a premium website for X." The best website prompts specify the emotional atmosphere AND the conversion logic.

### General (3 prompts)

The "general" type produces multi-modal outputs (images + slides + documents + websites in various combinations). These showcase the platform's ability to coordinate multiple output types from a single prompt.

Key quality signals:
- Clear specification of what each output is and how they relate
- Consistent brand/theme across all outputs
- Each output has its own appropriate format logic
- Practical business scenario where multi-output is genuinely useful

### Multiple (3 prompts)

Similar to General but explicitly framed as "one workflow → multiple coordinated deliverables." Multiple prompts tend to be deeper per-output and may include more complex cross-references between outputs.

---

## Marketing Logic Categories

Rotate through these tags across prompts — no repeat within a product type:
- Creative Generation
- Educational Content
- Technical Visualization
- Enterprise / Corporate
- Video Production
- Data Visualization
- Advertising / Campaign
- Data Analysis
- Deep Research
- Daily Life / Lifestyle

---

## Output Format

For standard prompts:

```
### [Product Type] — Prompt [N]

**Use Case:** [1 sentence — who uses this, and what's the real-world scenario]
**Marketing Logic:** [tag from the list above]
**Prompt Overview:** [1 sentence — what the prompt produces]

**Prompt:**
[Full English prompt text]
```

For prompts requiring a reference image upload:

```
### [Product Type] — Prompt [N]

**Use Case:** ...
**Marketing Logic:** ...
**Prompt Overview:** ...
**[Requires: uploaded reference image — describe what to upload]**

**Prompt:**
[Full prompt text]
```

For prompts requiring a companion data file:

```
### [Product Type] — Prompt [N]

**Use Case:** ...
**Marketing Logic:** ...
**Prompt Overview:** ...
**Companion Data File:** companion_data_[type]_[N].csv

**Prompt:**
[Full prompt text]
```

Then generate and save the CSV file (30-80 rows, realistic synthetic data, internally consistent, clean column names, 1-3% missing values for realism).

---

## Diversity Rules (Hard Constraints)

Within each product type's 3 prompts:
1. **Different industries/domains** — never two from the same sector
2. **Different marketing logic tags** — never repeat a tag within a type
3. **Different creative styles** — vary tone, visual approach, complexity, and prompt length
4. **Different prompt structures** — mix long detailed prompts, medium prompts, and short-with-reference prompts

Across the full batch of 21 prompts:
- At least 2 prompts should use the short-prompt + reference-image pattern
- At least 2 prompts should use the style-transfer pattern
- At least 3 prompts should require companion data files (usually Sheets and sometimes General/Multiple)
- No single industry should appear more than twice across all 21 prompts

---

## Anti-Pattern Checklist (Run Before Output)

Before finalizing, verify NONE of these exist:
- ❌ A prompt whose first sentence could describe 10 different prompts (weak anchor)
- ❌ A prompt that can only be used once for one specific thing (low replaceability)
- ❌ An Images batch with zero style-transfer prompts
- ❌ A Video prompt describing a pretty scene where nothing physically happens
- ❌ A Video prompt with multi-shot structure (Shot 1/2/3, cuts, montages)
- ❌ Two prompts in the same type from the same industry
- ❌ Two prompts in the same type with the same marketing logic tag
- ❌ Generic filler language ("make it look professional and clean and modern")
- ❌ A Sheets prompt without companion data CSV
- ❌ A prompt that references uploaded data but has no companion file generated
- ❌ A Website prompt without section-by-section structure
- ❌ A General/Multiple prompt where the outputs don't clearly relate to each other
- ❌ All 21 prompts being long-form — there should be at least 2 short-with-reference prompts
- ❌ You feeling "meh" about a prompt — if you wouldn't want to test it yourself, rewrite it
