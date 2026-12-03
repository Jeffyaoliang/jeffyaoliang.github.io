# Research Communication Benchmark / Taste Scaling — research note

Date: 2026-12-04
Status: idea, not validated; prioritize finishing the existing blog first.

## Motivation
A model can produce logically correct diagrams that are aesthetically weak, redundant, or visibly AIGC. Our Vol. 01 iteration provides a real example: default boxes, Venn diagrams, convergence curves, generated sci-fi illustrations, and redundant interactive prototypes all received negative feedback. The author tentatively prefers Distill and AI 2027. This is one person's feedback, not population-level evidence.

## Research questions
Can intelligence scale taste? Does increased inference budget help? Do reference retrieval, executable visual components, author preference memory, and iterative critique outperform generic prompting? Can an evaluator detect unnecessary figures and AIGC-like design without suppressing legitimate stylistic diversity?

## Pilot protocol
Start with the same source article and constraints; compare base model, our skill, upstream skills (explain-this, geo-mena/distill, spiermar/skills), and combined workflow. Use fixed model/budget where feasible, report actual costs and runtime, and permit a no-figure answer. First inspect licenses and actual examples, then execute in isolated environments. Do not install blindly. Hold source accuracy, author voice, inline citations and bilingual parity fixed. Evaluate rendered pages, not prompts or screenshots alone. Randomize anonymous pairwise comparisons; include ties and neither-preferred. Check factual fidelity, explanatory gain, non-redundancy, aesthetic quality, naturalness, interaction, mobile accessibility, and preference adaptation. Record disagreement rather than collapse all taste into a universal score. Separate author-specific preference from broader reader feedback; obtain consent for any external evaluation. Test multiple genres and held-out tasks before claiming generalization. An initial 20–30 tasks is a proposed pilot, not a completed dataset.

## Prior work to verify before claiming novelty
PaperBananaBench, PaperBanana-Interact, Frontier Design Benchmark, 说人话 benchmark; inspect primary papers and actual evaluation protocols. See .agents/skills/blog-visualization/SKILL.md for candidate upstream tools.

## Priority
1. Finish Living in the Shadow of AGI Vol. 01 with the figure necessity gate.
2. Compare upstream implementations on the same article using actual rendered outputs.
3. Only then decide whether a benchmark, paper, or product is warranted.
