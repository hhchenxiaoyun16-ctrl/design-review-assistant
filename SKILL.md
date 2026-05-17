---
name: category-openplan
description: Reusable Chinese workflow for turning any product category into a full analysis stack and final open-plan proposal. Use when the user gives a new category or product direction and wants structured outputs across project background, market analysis, competitor analysis, user analysis, product strategy, product planning, and final 开品方案整合. Also use when Codex needs to write or refine Lisp-style prompts that produce these documents with strong first-principles structure, evidence fusion, and proposal-style expression.
---

# Category Openplan

Build a reusable, Chinese-language category analysis workflow that can be reapplied to other categories without changing the underlying method.

## Core stance

- Treat the job as decision support, not information dumping.
- Push every stage toward a product-definition decision.
- Prefer `deep > broad`, `structure > accumulation`, `integration > parallel summaries`.
- Write like a mature proposal, not like a meeting memo or a research appendix.
- Preserve old files and create new versioned outputs instead of overwriting historical analysis.

## Use this workflow

When a user gives a new category, run the analysis in this order unless they explicitly ask for only one stage:

1. `01-项目背景`
2. `02-市场分析`
3. `03-竞品分析`
4. `04-用户分析`
5. `05-产品策略`
6. `06-产品策划`
7. `07-方案整合`

If the workspace does not already have this structure, create it.

For file naming, output one new markdown file per stage with a clear version/date suffix. Keep all prior drafts.

Read [references/workflow.md](references/workflow.md) before doing the full chain.
Read [references/lisp-prompts.md](references/lisp-prompts.md) when the user asks for prompt solidification, reusable prompt systems, or Lisp-format prompts.

## Required operating rules

1. Separate `已知事实`, `合理推断`, and `待验证假设` whenever external judgment is involved.
2. Use current, checkable public data for market, competitor, user-trend, and channel-trend claims when the task requires real-world analysis.
3. Do not restate source documents chapter by chapter. Reorganize them around the decision that needs to be made.
4. Let each stage answer one core question:
   - Market: is the opportunity real
   - Competitor: where is the gap
   - User: what exact task/pain drives purchase
   - Strategy: what is the right entry wedge
   - Planning: what exact product should be built
   - Open-plan: why this path, why now, why us, what next
5. Make every later stage absorb the best conclusions from earlier stages instead of treating them as separate attachments.

## Output contract

For a full-chain request, the final deliverable should make a team capable of answering:

- Is this category worth entering
- Which wedge is best
- Why this brand has a right to win
- What product definition should be chosen
- What claims, structures, and tests matter first

For `07-方案整合`, aim for a proposal-length document with clear page rhythm. A good default is a long-form deck script equivalent to roughly `28-42 pages`, where each page carries one judgment, one expansion, and a few supporting points.

## Writing standard

- Use Chinese.
- Prefer complete paragraphs over bullet dumps.
- Keep section titles sharp and proposal-like.
- Make the language readable, mature, and commercially useful.
- Avoid empty phrases such as “市场很大”“需求旺盛”“值得布局” unless they are immediately proved and translated into a decision.

## Prompt solidification mode

When the user asks to “固定成一个提示词” or “改成 skill / prompt system”, do not just summarize the methodology.

Do this instead:

1. Distill the invariant method from the current project.
2. Remove category-specific nouns where possible and convert them into slots.
3. Preserve the strongest structure, value ordering, and output interface.
4. If the user wants a prompt, output it in Lisp format.
5. If the user wants a skill, embed the workflow in this skill and keep reusable prompt skeletons in references.

## Startup line

When invoked for a new category, start by identifying:

- category name
- brand context
- desired analysis depth
- whether the user wants the full chain or only specific stages

Then execute the relevant workflow.
