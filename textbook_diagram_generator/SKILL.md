---
name: generating-textbook-diagrams
description: Use when generating STEM textbook-style black/white diagrams, formula figures, mechanics illustrations, structural schematics, geometry drawings, or knowledge summary cards. Triggers when the user requests teaching illustrations, courseware figures, lecture slides, or batch generation of unified-style academic images with LaTeX formulas, coordinate axes, force arrows, stress symbols, or multi-panel layouts.
---

# Generating Textbook Diagrams

## Overview

Generate standardized black-and-white STEM textbook diagrams via AI image generation tools. The output mimics formal university-level textbook figures: clean line art, consistent typography, LaTeX-formatted equations, and structured multi-panel layouts.

## When to Use

- User requests a textbook-style diagram for a STEM concept
- User needs batch generation of unified-style figures for a course chapter
- User provides formulas, mechanics concepts, or geometric problems needing illustration
- User asks for "knowledge cards" or "summary diagrams" in formal academic style
- User specifies keywords: 教材, 讲义, 课件, 力学图, 应力, 公式图, 概念图

Do NOT use for: data visualizations (charts/graphs from datasets), photo-realistic renderings, colored/marketing infographics, or comic-style illustrations.

## Supported Diagram Types

### Type 1: Single Concept Diagram
One focused illustration for a specific concept (e.g., beam bending stress distribution, thin-walled tube torsion, Mohr's circle, coordinate systems).

### Type 2: Multi-Panel Summary Diagram
Partitions the canvas into labeled sections (A/B/C/D), each with title, short explanation, formula, and sub-diagram. Suitable for chapter summaries and quick-reference cards.

### Type 3: Batch Textbook Figures
Given a list of topics, generate uniform-style prompts for each. Ensures consistent layout, line weight, typography, annotation rules, and file naming conventions across the batch.

## Input Format

The skill accepts three input modes:

### JSON Input (preferred for batch/multi-panel)

```json
{
  "subject": "Materials Mechanics",
  "topic": "Stress State in Closed Thin-Walled Tube",
  "image_type": "multi_panel_summary",
  "language": "zh-CN",
  "canvas": "wide_16_9",
  "sections": [
    {
      "title": "A. Wall Element & Local Coordinates",
      "content": "Micro-element on tube wall, label z/theta/r axes, stresses sigma_z, sigma_theta, tau."
    },
    {
      "title": "B. Load Sources & Derivation",
      "content": "Axial force, internal pressure, torque causing stresses. Show fundamental formulas."
    }
  ],
  "formulas": [
    "\\sigma_z = \\frac{pR}{2t}",
    "\\sigma_\\theta = \\frac{pR}{t}",
    "\\tau = \\frac{T}{2\\pi R^2 t}"
  ],
  "style": "black_white_textbook"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `subject` | Yes | Parent discipline (Materials Mechanics, Structural Engineering, etc.) |
| `topic` | Yes | Specific topic for the diagram title |
| `image_type` | Yes | One of: `single_concept`, `multi_panel_summary`, `batch_figures` |
| `language` | No | `zh-CN` (default) or `en-US` |
| `canvas` | No | `square_1_1`, `wide_16_9` (default), `portrait_3_4`, `A4_ratio` |
| `sections` | Conditional | Required for `multi_panel_summary`; array of {title, content} objects |
| `formulas` | No | Array of LaTeX strings to render in-display or inline |
| `style` | No | `black_white_textbook` (default) |
| `output_count` | No | Number of variants per topic (default: 1, for batch: 1 per topic) |
| `topics` | Conditional | Required for `batch_figures`; array of strings |

### Markdown Input

```markdown
# 材料力学 — 闭口薄壁圆管受力状态

## A. 壁面微元与局部坐标
展示圆管壁面上的微元体，标注 z、θ、r 坐标。应力分量：σ_z、σ_θ、τ。

## B. 受力来源与推导
轴向力产生 σ_z，内压产生 σ_θ，扭矩产生 τ。公式如下。

> σ_z = pR/(2t), σ_θ = pR/t, τ = T/(2πR²t)
```

### Natural Language Input

"生成一张材料力学教科书风格图：主题是闭口薄壁圆管受力状态，分四个区域，分别展示壁面微元坐标、轴向/内压/扭转应力公式、应力状态汇总、屈服准则。黑白线稿风格，16:9比例，中文标注，LaTeX公式。"

## Style Specification

Every generated prompt MUST enforce the following style standard:

### Visual Style Rules

| Element | Specification |
|---------|--------------|
| Background | Pure white (#FFFFFF) or very light gray (#F5F5F5) |
| Lines | Black (#000000) or dark gray (#333333), uniform weight 1.5-2.5pt |
| Borders/Boxes | Thin solid lines, no rounded corners (rectangular only) |
| Fills | Light gray (#E8E8E8) for distinction zones; no color gradients |
| Typography | Sans-serif (Arial/Helvetica-like) for Chinese; serif (Times-like) for math symbols |
| Title | Bold, centered at top, 14-18pt |
| Section labels | Bold "A.", "B.", "C.", "D." in top-left of each panel |
| Annotation lines | Thin straight leader lines with arrowheads; text at endpoints |
| Arrow style | Thin, sharp triangular arrowheads for force vectors |
| Coordinate axes | Thin lines with arrowheads, labeled with Greek/italic symbols |
| Grid lines | If used, very faint gray, 0.3pt, behind content |

### Explicit Anti-Patterns

The prompt MUST explicitly forbid:
- Colored elements (no red, blue, green)
- Gradients, shadows, or 3D effects
- Rounded corners or decorative borders
- Comic-style, hand-drawn, or sketch aesthetics
- Tech-poster or infographic styling
- Photorealistic rendering, isometric perspective, artistic flair
- Emojis or decorative icons
- Anything that looks like a marketing slide or science-fair poster

### Formula Rendering

- All formulas rendered as proper mathematical notation (LaTeX style)
- Display formulas centered on their own line
- Inline variables rendered in italic serif font
- Consistent sizing between all formulas in one image
- Greek letters: upright for operators, italic for variables

## Prompt Engineering Workflow

### Step 1: Collect and Normalize Input

Parse the user's input (JSON, Markdown, or natural language) into a structured specification containing subject, topic, sections, formulas, canvas size, and language.

### Step 2: Build the Base Prompt

Construct the English prompt using the template below. Always write prompts in English for better generation results, even for Chinese-labeled output.

```
A black-and-white textbook-style educational diagram for [SUBJECT].
Topic: [TOPIC].
Canvas: [ASPECT_RATIO], white background, black lines only, no color, no gradients.

[LAYOUT_INSTRUCTIONS based on image_type]

Style: Clean line-art illustration, uniform thin black lines (1.5-2pt), sans-serif Chinese labels, serif math symbols. No rounded corners. No shadows. No color. No decorative elements. Precise engineering drawing style suitable for university textbook publication.
```

### Step 3: Add Layout Instructions by Type

**For `single_concept`:**
```
Layout: Single central illustration occupying 70% of canvas with title at top and annotation labels around the diagram.
Include: [concept description], coordinate axes where applicable, force/stress arrows, dimension lines, boundary condition markers.
```

**For `multi_panel_summary`:**
```
Layout: Grid of [N] equal panels with thin black borders separating them. Each panel contains:
- Bold label "A." / "B." / etc. in top-left corner
- Panel title below the label
- Brief descriptive text and formulas
- A small sub-diagram illustrating the concept

Panel details:
[For each section, list: label, title, content, formulas]
```

**For `batch_figures`:**
```
For each topic in the batch, generate a separate prompt following the single concept template.
Ensure identical style keywords across all prompts:
- "white background, black lines only, no color"
- "1.5pt uniform line weight"
- "sans-serif Chinese labels, serif math symbols"
- "clean textbook line-art, no decorative elements"
Prefix each output filename as [subject_sanitized]_[index]_[topic_sanitized].
```

### Step 4: Append Formulas

If `formulas` array is provided:
```
Mathematical formulas to display in the diagram using proper LaTeX notation:
[numbered list of formulas]
Render each formula in serif italic math font, centered in its designated area, matching the size of surrounding text labels.
```

### Step 5: Append Anti-Pattern Constraints

Always append to every prompt:
```
DO NOT include: color, gradients, shadows, 3D effects, rounded corners, decorative borders, hand-drawn styles, comic styles, photorealistic rendering, isometric views, emojis, icons, or marketing-style layouts. This must look like a page from a formal engineering textbook printed in black and white.
```

### Step 6: Output the Prompt(s)

- For `single_concept` and `multi_panel_summary`: output 1 prompt
- For `batch_figures`: output N prompts, one per topic
- Present each prompt in a fenced code block with a header indicating the target topic

## Output Conventions

### File Naming

Generated images should follow this convention:
```
[SUBJECT]_[INDEX]_[TOPIC_SANITIZED]_[TYPE]_[DATE].png
```

Example: `MaterialMechanics_01_ThinWallTube_Stress_summary_20260603.png`

Display the intended filename alongside each generated prompt.

### Prompt Presentation Format

```markdown
## Topic: [topic name]

**Filename:** `[sanitized filename].png`

**Prompt:**
[full prompt text in code block]

**Expected content:**
- [bullet list of what the image should contain]
- [key elements to verify]
```

## Examples

### Example 1: Single Concept — Beam Bending Stress

**Input:**
```
自然语言：生成材料力学中梁弯曲正应力分布图。矩形截面梁受纯弯曲，标注中性轴、拉应力区、压应力区，显示 σ = My/I 公式。中文标注，16:9比例。
```

**Generated Prompt:**
```
A black-and-white textbook-style educational diagram for Materials Mechanics.
Topic: Normal Stress Distribution in Beam Bending.
Canvas: 16:9 aspect ratio, white background, black lines only, no color, no gradients.

Layout: Single central illustration showing a rectangular cross-section beam under pure bending. The diagram occupies 70% of the canvas with the title "梁弯曲正应力分布" centered at the top.

Content:
- Rectangular beam cross-section in the center, with neutral axis clearly marked as a thin dashed horizontal line through the centroid
- Top half labeled "压应力区 (Compression)" with arrows pointing inward (compressive)
- Bottom half labeled "拉应力区 (Tension)" with arrows pointing outward (tensile)
- Stress distribution shown as a linear stress diagram along the vertical axis: zero at neutral axis, maximum at top and bottom fibers
- Coordinate axes: y-axis vertical through centroid, labeled "y"
- Annotation: "σ_max = Mc/I" at the top fiber, "σ = 0" at neutral axis
- Formula displayed at bottom-right: σ = My/I in serif italic math font

Style: Clean line-art illustration, uniform thin black lines (1.5-2pt), sans-serif Chinese labels, serif math symbols. No rounded corners. No shadows. No color. No decorative elements. Precise engineering drawing style suitable for university textbook publication.

DO NOT include: color, gradients, shadows, 3D effects, rounded corners, decorative borders, hand-drawn styles, comic styles, photorealistic rendering, isometric views, emojis, icons, or marketing-style layouts. This must look like a page from a formal engineering textbook printed in black and white.
```

### Example 2: Multi-Panel Summary — Thin-Walled Tube Stress

**Input:**
```json
{
  "subject": "材料力学",
  "topic": "闭口薄壁圆管的受力状态",
  "image_type": "multi_panel_summary",
  "language": "zh-CN",
  "canvas": "wide_16_9",
  "sections": [
    {"title": "A. 壁面微元与局部坐标", "content": "圆管壁面微元体，标注z/θ/r坐标，应力分量σ_z、σ_θ、τ。"},
    {"title": "B. 轴向力与内压", "content": "轴向力F产生σ_z = F/(2πRt)；内压p产生σ_θ = pR/t。"},
    {"title": "C. 扭矩与剪应力", "content": "扭矩T产生剪应力τ = T/(2πR²t)，沿壁厚均匀分布。"},
    {"title": "D. 应力状态总结", "content": "主应力公式、Tresca和Mises屈服准则在该应力状态下的表达。"}
  ],
  "formulas": [
    "\\sigma_z = \\frac{pR}{2t}",
    "\\sigma_\\theta = \\frac{pR}{t}",
    "\\tau = \\frac{T}{2\\pi R^2 t}"
  ]
}
```

**Generated Prompt:**
```
A black-and-white textbook-style educational diagram for 材料力学.
Topic: 闭口薄壁圆管的受力状态.
Canvas: 16:9 aspect ratio, white background, black lines only, no color, no gradients.

Layout: Grid of 4 equal panels (2x2) with thin black borders separating them. Title "闭口薄壁圆管的受力状态" centered at the top of the canvas.

Panel A (top-left) — "A. 壁面微元与局部坐标":
- A small 3D-like wireframe sketch of a thin-walled cylindrical tube section
- A callout magnifying a wall micro-element rectangle
- Local coordinate axes (z axial, θ circumferential, r radial) labeled with arrowheads
- Stress components labeled on the element faces: σ_z, σ_θ, τ
- Thin leader lines from labels to element faces

Panel B (top-right) — "B. 轴向力与内压":
- Simplified tube cross-section showing internal pressure p arrows pushing outward on inner wall
- Axial force F shown as arrows along the tube axis
- Formulas displayed: σ_z = pR/(2t) and σ_θ = pR/t
- Brief derivation hint: equilibrium equations

Panel C (bottom-left) — "C. 扭矩与剪应力":
- Tube cross-section with torque T shown as a curved arrow around the circumference
- Shear stress τ arrows tangent to the cross-section, evenly distributed
- Formula: τ = T/(2πR²t)
- Notation: thin-wall assumption t << R

Panel D (bottom-right) — "D. 应力状态总结":
- A Mohr's circle sketch for the 2D stress state (σ_z, σ_θ, τ)
- Principal stress formulas: σ_{1,2} = (σ_z+σ_θ)/2 ± √[((σ_z-σ_θ)/2)² + τ²]
- Tresca criterion: τ_max = (σ_1-σ_3)/2
- Mises criterion simplified for this stress state

Mathematical formulas rendered in serif italic math font, consistent size across all panels:
1. σ_z = pR/(2t)
2. σ_θ = pR/t
3. τ = T/(2πR²t)

Style: Clean line-art illustration, uniform thin black lines (1.5-2pt), sans-serif Chinese labels, serif math symbols. No rounded corners. No shadows. No color. No decorative elements. Precise engineering drawing style suitable for university textbook publication.

DO NOT include: color, gradients, shadows, 3D effects, rounded corners, decorative borders, hand-drawn styles, comic styles, photorealistic rendering, isometric views, emojis, icons, or marketing-style layouts. This must look like a page from a formal engineering textbook printed in black and white.
```

### Example 3: Batch Figures

**Input:**
```json
{
  "subject": "材料力学",
  "image_type": "batch_figures",
  "language": "zh-CN",
  "canvas": "wide_16_9",
  "topics": [
    "梁的弯曲正应力分布",
    "圆轴扭转剪应力分布",
    "二向应力状态莫尔圆",
    "薄壁圆管组合变形"
  ]
}
```

**Output:** Four separate prompts, each following the single-concept template, with identical style constraints and sequential file naming: `MaterialMechanics_01_BeamBendingStress_...`, `MaterialMechanics_02_ShaftTorsionStress_...`, etc.

## Canvas Aspect Ratios

| Ratio Key | Dimensions | Best For |
|-----------|-----------|----------|
| `square_1_1` | 1:1 | Social media cards, single focused diagrams |
| `wide_16_9` | 16:9 (default) | Slides, lecture notes, widescreen displays |
| `portrait_3_4` | 3:4 | Print handouts, worksheet inserts |
| `A4_ratio` | ~1:√2 | Direct A4/letter paper integration |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Prompt allows "shading" or "depth" | Explicitly forbid all 3D/shadow/gradient keywords |
| Chinese text described as decorative | Use "sans-serif labels, identical to engineering textbook annotations" |
| Forgetting anti-pattern block | Always append the full DO NOT paragraph |
| Formula syntax breaks prompt parsing | Use double-backslash LaTeX (e.g., `\\sigma` not `\sigma`) |
| Inconsistent line weight across prompts | Always specify "1.5-2pt uniform line weight" |
| Batch prompts diverge in style | Use identical style block across all batch prompts |
| Vague "illustrate this concept" | Be specific: list every element, its position, and its label |

## Quick Reference

```
Trigger keywords: 教材插图, 力学图, 公式图, 应力图, 几何图, 结构图, 概念图, textbook diagram, knowledge card
Image types:     single_concept | multi_panel_summary | batch_figures
Canvas:          square_1_1 | wide_16_9 | portrait_3_4 | A4_ratio
Style:           black_white_textbook (always)
Prompt language: Always English (labels render per `language` field)
Output:          Markdown with filename + prompt in code block
```

## Integration Notes

- This skill generates **prompts** for AI image generation tools (DALL·E, Midjourney, Stable Diffusion, etc.). It does not itself produce images.
- For optimal results with Chinese labels, verify the target image model supports Chinese text rendering. Models like DALL·E 3 and Midjourney v6+ handle Chinese text well.
- When using with Midjourney, append `--ar 16:9 --style raw --no color gradients shadows 3d` for maximum fidelity.
- For Stable Diffusion workflows, use the prompt as the positive prompt and the "DO NOT include" block as the negative prompt.
