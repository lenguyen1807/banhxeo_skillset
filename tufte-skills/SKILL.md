---
name: tufte-skill
description: Apply Edward Tufte-inspired visual display principles to ideate, evaluate, redesign, and render quantitative graphics. Use for designing new visualizations, critiquing charts, reviewing dashboards or reports for graphical integrity, deciding between visualization approaches, calculating lie factor, reducing chartjunk, improving data-ink ratio, direct labeling, range-frame axes, small multiples, high-density displays, sparklines, inflation-adjusted monetary time series, and publication-quality visualization guidance or implementation.
---

# Tufte Skill

Use this skill to make quantitative graphics more truthful, legible, dense, and restrained. Prefer concrete redesign actions over aesthetic commentary. Treat Tufte principles as a decision framework, not a decorative style.

## Core Workflow

1. Clarify the graphic's job: description, exploration, comparison, lookup, or presentation.
2. Inspect the data and current visual encoding before changing styling.
3. Check integrity first: proportional representation, complete context, honest scales, and dimensional consistency.
4. Remove non-data ink and redundant data ink while preserving readability.
5. Integrate words, numbers, and graphics directly in the visual field.
6. Choose the simplest graphic form that reveals the structure of the data.
7. If producing an artifact, render it and visually verify the result.

When the request is broad, start with assessment and then propose or implement the highest-impact fixes.

## Ideation Workflow

For a new visualization:

1. Clarify the data story: comparison, key insight, audience, decision, and medium.
2. Select the approach with Tufte principles:
   - High comparison need: use small multiples.
   - Dense data: consider tables, sparklines, or high-density dot/line displays.
   - Time series: use line charts, sparklines, horizon charts, or small multiples with restrained grids.
   - Part-to-whole: avoid pies by default; prefer a bar, table, or direct proportion display.
3. Start minimal, then add only what earns its ink.
4. Default to neutral marks and use color purposefully for grouping, emphasis, or semantic meaning.
5. Apply the eraser test and collision test before shipping.

For critique:

1. Check graphical integrity: scale, baseline, denominator, time window, dimensionality, and lie factor.
2. Identify chartjunk: decoration, heavy grids, unnecessary 3D, shadows, moire patterns, and legends that can become direct labels.
3. Evaluate data-ink ratio and redundant encodings.
4. Recommend specific before/after changes, not vague aesthetic preferences.

## Shipping Tests

Use these tests before delivering a chart, dashboard, report figure, or generated artifact.

**Eraser test**

For every label, tick, gridline, border, annotation, legend, color, and background mark, ask whether it can be erased without losing information not already conveyed elsewhere. Watch for duplicate encodings: numeric labels next to values already readable from ticks, legends duplicating direct labels, and per-panel scale notes duplicating a shared caption. If two elements compete for the same job, keep the clearer one.

**Collision test**

For every text element in the plot, mentally draw its bounding box. Check whether another text element, data line, dense marker cloud, band label, baseline label, or annotation crosses it. Standard fixes: move prose into the caption, relocate epoch labels to a dedicated strip above the plot, push baseline labels to an outside margin, or use leader lines so markers and labels occupy separate space.

Watch especially for inverted axes, shared-scale small multiples with labels stacked near zero, and dense scatterplots where labels vanish into the mark cloud.

## Assessment Rubric

Score each dimension from 0 to 10 and explain the evidence briefly.

| Criterion | Weight | What To Check |
| --- | ---: | --- |
| Integrity | 3 | Honest scale, full context, no cherry-picking or distortive projection |
| Proportionality | 2 | Visual change is proportional to data change |
| Data-ink ratio | 2 | Most marks encode data or necessary structure |
| Clarity | 1 | Labels, units, ordering, and comparisons are unambiguous |
| Context | 1 | Baselines, denominators, time span, and comparison groups are present |
| Data density | 1 | The graphic uses space efficiently without hiding detail |
| Minimal redundancy | 1 | The same value is not encoded repeatedly without a reason |
| Integration | 1 | Labels and explanations sit near the marks they explain |
| Typography | 0.5 | Type is modest, readable, and subordinate to the evidence |

Weighted overall score:

```text
overall = sum(score * weight) / sum(weights)
```

Prioritize fixes in this order: integrity, proportionality, context, data-ink, labeling, typography.

## Lie Factor

Use lie factor when a graphic may exaggerate or understate change.

```text
lie_factor = size_of_effect_shown_in_graphic / size_of_effect_in_data
```

Interpretation:

- `0.95` to `1.05`: acceptable.
- Above `1.05`: the graphic exaggerates.
- Below `0.95`: the graphic understates.
- Undefined data change: report that the ratio cannot be computed and inspect the scale choice directly.

For length, area, and volume encodings, measure the actual visual dimension used by the viewer. A doubled radius is a 4x area change; a doubled side length can imply 4x area or 8x volume depending on the mark.

## Redesign Rules

Apply these transformations as appropriate:

- Remove chartjunk: 3D effects, shadows, decorative icons, ornamental borders, heavy grids, textured fills, moire patterns, and background decoration.
- Remove redundant data ink: duplicate labels, borders around bars, color plus shape plus label for the same variable, and legends that repeat direct labels.
- Preserve necessary structure: axes, units, scale breaks, uncertainty intervals, explanatory labels, and lookup grids when exact reading is the task.
- Prefer direct labeling over legends. Label line endpoints, key outliers, groups, and annotations next to the relevant marks.
- Use color only for information. Keep palettes restrained and accessible; do not vary color merely to decorate categories.
- Avoid false dimensionality. Do not use 3D bars, exploded pies, volume marks, or pictorial scaling for scalar comparisons.
- Use consistent scales for comparisons, especially in small multiples.
- For monetary time series, convert nominal values to real values using an explicit base year and label the result as inflation-adjusted.

## Chart Selection

Choose form by task:

- Fewer than 5 numbers: use a sentence.
- 5 to 20 values requiring exact lookup: use a compact table.
- Trends over ordered time: use a line chart, horizon chart, or small multiples.
- Ranked comparisons: use a dot plot or sorted bar chart; prefer dot plots when the baseline is not analytically important.
- Two quantitative variables: use a scatterplot; add marginal rugs or direct labels only when they add information.
- Many comparable groups: use small multiples with invariant design.
- Uncertainty matters: show intervals, distributions, or annotations rather than a single decorative aggregate.

Avoid pie charts except for very simple part-to-whole readings with few categories. Avoid dual axes unless the relationship is explicitly normalized and labeled.

## Range Frames And Small Multiples

Use range frames when they improve clarity:

- Draw axis segments only across the observed data range.
- Keep tick labels sufficient for interpretation.
- Do not hide a meaningful zero baseline when magnitude from zero is the point.
- Use data-based gridlines sparingly when they reveal actual observed values or support precise comparison.

Use small multiples when comparing categories, regions, years, models, cohorts, or scenarios:

- Keep chart type, scales, ordering, colors, and mark styling invariant across panels.
- Arrange panels in a meaningful order: time, geography, rank, or domain logic.
- Shrink charts only until labels and trends remain readable.
- Mark missing data explicitly with gaps or muted annotations.
- Use shared labels and axes where possible; avoid repeating boilerplate in every panel.

## Rendering Guidance

When implementing charts in code:

- Prefer SVG or canvas output with deterministic data transforms.
- Use simple marks: thin lines, small points, muted axes, direct labels, and clear uncertainty intervals.
- Use off-white or white backgrounds unless the surrounding product design requires otherwise.
- Keep gridlines thin and low contrast; omit them when labels and axes suffice.
- Verify rendered output in the target viewport or document, especially label collision, cropped axes, scale consistency, and color contrast.
- Report meaningful limitations, such as missing raw data, unavailable inflation index, or unmeasurable visual dimensions.

## Output Format

For a review, return:

1. Overall judgment and weighted score.
2. Highest-severity integrity issues.
3. Specific redesign actions.
4. Optional revised chart specification or implementation notes.

For a redesign, return:

1. Recommended chart form.
2. Data transforms required.
3. Encoding specification.
4. Labeling and annotation plan.
5. Rendering or implementation steps.

For an implemented artifact, include the output path and the verification performed.

## Bundled References

Load these only when needed:

- `references/principles.md`: compact principle checklist and decision rules.
- `references/workflows.md`: reusable review, redesign, and rendering workflows.
- `references/analytical-design.md`: analytical design extensions for dashboards, dense displays, sparklines, explanatory graphics, layering, causality, and micro/macro reading.

Use `examples/kyoto-cherry-blossom-demo.html` and `examples/temperature-small-multiples-demo.html` as compact before/after HTML references for generated SVG chart treatments.
