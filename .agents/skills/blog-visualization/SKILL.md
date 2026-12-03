---
name: blog-visualization
description: Design, implement, and audit explanatory visuals for bilingual AI research essays and personal blogs. Use when writing or revising a blog, adding diagrams, plotting evidence, or building interactive explanations.
---

# Blog visualization skill

## Purpose
Optimize reader understanding, not figure count or decoration. Preserve the author's voice and claims. Use the existing site typography and layout. Figures must add explanatory value.

## Reference library
Study the relevant original article before drawing; extract principles, not copyrighted artwork.
- Distill: https://distill.pub/ ; The Building Blocks of Interpretability: https://distill.pub/2018/building-blocks/ — progressive explanation, interaction, consistent visual encodings.
- Chris Olah: https://colah.github.io/ ; Understanding LSTM Networks: https://colah.github.io/posts/2015-08-Understanding-LSTMs/ — step-by-step visual reasoning.
- Andrej Karpathy: https://karpathy.github.io/ ; https://karpathy.github.io/2015/05/21/rnn-effectiveness/ — concrete examples, code, evidence.
- Jay Alammar: https://jalammar.github.io/illustrated-transformer/ — decomposition and semantic color.
- Bret Victor: https://worrydream.com/ExplorableExplanations/ — exploration and interaction.
- AI 2027: https://ai-2027.com/ — scenario timelines and conditional futures.
- Anthropic Research: https://www.anthropic.com/research — mechanisms and evidence.
- Pending identification: AnswerBuild (user's recollection; do not guess a URL).

## Upstream tools (reference only; not installed or executed)
- https://github.com/google-research/papervizagent — retrieval, planning, styling, visualization, critique.
- https://github.com/javidmardanov/paper-banana-skill — community skill implementation; inspect license and dependencies before using.
- https://github.com/Panda-dda/Scientific-Visualization — reproducible scientific plots.
- https://github.com/K-Dense-AI/scientific-agent-skills — scientific visualization workflows.
- https://github.com/observablehq/plot — declarative web data visualization.
- https://github.com/openai/plugins/tree/main/plugins/build-web-data-visualization — web visualization engineering guidance.

## Workflow
1. Identify the specific reader question and supported claim; classify the visual as evidence, conceptual mechanism, scenario, illustration, or interactive explanation.
2. Retrieve 2–3 relevant examples from the reference library. Record their URLs and the principles worth adapting. Do not copy figures without appropriate permission.
3. Plan at least two visual encodings when the choice is consequential. Prefer the simplest accurate one.
4. Use inline SVG/HTML for editable conceptual diagrams, Matplotlib or Observable Plot for real data, and HTML/JS for meaningful interactions. Use image generation for editorial illustrations only when appropriate.
5. Render and inspect at desktop and mobile widths (e.g. 850px and 375px). Check labels, collisions, clipping, contrast, reading order, and zoom. Revise before publishing. If rendering cannot be inspected, say so.
6. Keep English and Chinese figures semantically equivalent, not necessarily identical in text placement. Use unique SVG IDs, accessible titles and captions, responsive sizing, and keyboard controls for interaction.
7. Cite primary sources inline at first mention (linked full title), and in References & Further Reading. Label hypothetical curves and scenarios explicitly; never invent observations or encode a speculative quantity as measured data.
8. Verify the actual deployed page and links separately from the Git commit. Do not claim deployed or visually tested if only source was checked.

## Visual language
- Editorial, restrained, spacious; reuse the existing blog's warm paper background and readable typography.
- Capability: muted blue; safety/control: teal; power/distribution: ochre; danger: muted rust; secondary: slate. Use text or shape as well as color.
- Keep labels short, direct, and large enough on phones; avoid decorative boxes and arbitrary arrows.
- One figure, one main question. Use small multiples for comparison, timelines for sequence, directed graphs for mechanisms, matrices for independent dimensions, and real charts for measured values.
- Avoid misleading Venn diagrams, false precision, invented rankings and unsupported causal claims.
- No mandatory figure quota. Place figures where they help the reader; captions must be understandable independently.
- Provide static fallbacks for interactive content; no unnecessary remote dependencies.

## Review rubric (0–2 each)
Semantic fidelity; visual encoding; explanatory gain; typography/layout; accessibility/mobile; source/provenance. Any factual distortion or misleading data encoding is a blocking failure regardless of score. Inspect actual output, not just source. Record unverified checks.

## Publishing
Keep existing content unchanged unless asked. Check references and bilingual parity. Preserve a readable article without figures. Commit only intended files and verify the deployment if possible. 

## Editorial design standard v1.0
Clarity is a minimum requirement, not the aesthetic target. A published figure should feel like part of a thoughtfully edited essay, not a default presentation slide.

- Composition: use an intentional focal point, a stable grid, generous negative space, and a clear reading path. Prefer open compositions to enclosing every label in a box. Choose a meaningful metaphor or visual encoding before adding decorative elements.
- Typography: use the site's serif family for editorial display titles and system sans-serif for labels, annotations, and captions. Keep hierarchy restrained (usually three levels). Use a comfortable body-size caption and avoid all-caps for long text. Ensure Chinese characters have appropriate fallbacks.
- Palette: warm ivory #f8f6ef, dark ink #182c35, muted slate #5b6e73, hairline #d9d7cc, intelligence blue #536e9b, safety teal #287a73, agency ochre #a27b42. Avoid gradients, heavy shadows, thick outlines, and indiscriminate pastel cards. Color carries meaning only where appropriate.
- Geometry: use fine rules, consistent alignment, restrained curves and purposeful shapes. Do not encode a relationship with a Venn diagram unless a genuine set intersection is meant. Do not imply measurement with arbitrary areas or distances.
- Figure framing: a quiet figure number, a short independently comprehensible title, a concise external caption. Avoid redundant titles or headings. A screenshot should retain enough context to stand on its own.
- Responsive behavior: test at actual article width and at 375px; choose shorter labels or a stacked mobile composition if necessary. Never assume SVG scaling alone guarantees legibility. Use accessible titles, non-color cues, and no external font dependency.
- Two-pass critique: first verify semantic structure and evidence; then independently critique rhythm, balance, typography, spacing and aesthetic coherence. Compare with relevant Distill, Chris Olah, Karpathy and other reference articles instead of using their names as a proxy for quality. Render, inspect, revise.
- Aesthetic rubric (0–2 each): hierarchy, balance/negative space, typography, color harmony, distinctive editorial composition. Record separately from the semantic rubric; reject factual errors regardless of aesthetic score. Subjective review, not an empirically calibrated metric.
- Initial implementation example: blog/living-in-the-shadow-of-agi.html, Figure 3, A Future Worth Having. Three colored paths converge on a shared aspiration. This is a design candidate, not a certified visual benchmark. Do not blindly reuse its composition for other concepts.

## Author-calibrated visual preferences — 2026-12-04
The author reviewed eight example families and tentatively preferred example 02 (Distill Feature Visualization) and example 08 (AI 2027 forecasts). Search thumbnails were too low-resolution for confident fine-grained aesthetic judgment. Other examples were not endorsed, but are not necessarily rejected. The author's earlier feedback on our simple box-and-arrow figures, Venn diagram, and editorial convergence redesign was that they were clear but not particularly beautiful. Do not treat those figures as positive aesthetic benchmarks.

### Primary calibration references
- https://distill.pub/2017/feature-visualization/ — actual feature images, progressive explanation, meaningful visual encodings.
- https://distill.pub/2019/activation-atlas/ — exploratory maps, rich but organized information.
- https://ai-2027.com/ — integrated narrative and scenario visuals.
- https://ai-2027.com/research/takeoff-forecast/ — uncertainty and milestone distributions.
- https://ai-2027.com/research/compute-forecast/ — quantitative resource and training narratives.

Inspect original pages, full-resolution assets, and interactive behavior where available rather than judging low-resolution search thumbnails. Record specific figure-level references. These references indicate a tentative preference for substantive scientific visual storytelling, not a mandate to imitate their colors or invent quantitative data. For a new figure, develop genuinely distinct compositions or encodings, render them at actual article width, and solicit author preference before propagating a new visual style across the site. Keep the previous figures until an approved replacement exists. Do not add visual complexity merely to appear sophisticated.
