# Analytical Design

Use this reference when designing dashboards, dense displays, sparklines, explanatory graphics, or high-stakes reports where the chart must explain evidence rather than merely decorate it.

## Six Analytical Design Principles

1. Show comparisons, contrasts, and differences.
2. Show causality, mechanism, explanation, and systematic structure where the evidence supports it.
3. Show multivariate data; avoid reducing rich evidence to one thin summary.
4. Integrate words, numbers, images, and diagrams in one field of evidence.
5. Document the evidence with sources, units, definitions, methods, and uncertainty.
6. Content counts most; design should serve the evidence.

## Layering And Separation

Separate visual layers by function:

- Primary data: darkest and clearest.
- Context: lighter, thinner, or behind the data.
- Reference lines: low contrast unless they are the story.
- Annotation: adjacent to the evidence, modest in size, never competing with the data.
- Prose explanation: move to caption when it would crowd the plotting field.

Layering should create reading order. The viewer should see the main pattern first, then context, then detail.

## Micro And Macro Reading

Good dense graphics work at two distances:

- Macro: the overall structure is visible at a glance.
- Micro: individual values, exceptions, and local patterns can be inspected.

Use small multiples, rugs, sparklines, marginal summaries, and direct annotations to support both levels.

## Sparklines

Use sparklines for compact time-series context near text, tables, or dashboards.

Rules:

- Keep them small, wordlike, and embedded near the relevant value.
- Use a shared baseline or scale when comparing multiple sparklines.
- Mark endpoints, extremes, or the current value only when needed.
- Avoid turning sparklines into tiny full charts with legends and heavy axes.

## Range Frames And Data-Based Guides

Use range frames when a conventional rectangular frame wastes ink:

- The range frame should encode the observed extent of the data.
- Keep enough tick information to read the chart.
- Do not remove a meaningful zero baseline when absolute magnitude from zero matters.
- For panels, mark each panel's own data extent only if the shared scale remains clear.

Use data-based guide lines only when they reveal a meaningful observed value, threshold, baseline, or comparison point.

## Causality And Mechanism

When the user's goal is explanation, ask what mechanism the graphic should reveal:

- Time ordering.
- Intervention or event bands.
- Before/after contrast.
- Dose-response relationship.
- Spatial or network pathway.
- Baselines, counterfactuals, and comparison groups.

Do not imply causality with styling alone. Use annotations and design structure only when supported by the data or context.

## Confections

A confection combines different evidence types in one composed display: maps, timelines, diagrams, tables, labels, and charts. Use this when one chart form cannot explain the evidence alone.

Rules:

- Keep all parts in the same evidentiary frame.
- Make labels local to the evidence they explain.
- Use consistent units and scales.
- Avoid collage-like decoration; every part must answer the analytical question.

## Dashboard Guidance

For operational dashboards:

- Prefer dense, aligned, repeatable modules over decorative tiles.
- Use small multiples for repeated metrics across cohorts, regions, or products.
- Put exact current values near trends, not in detached hero numbers.
- Use alerts and color sparingly for state changes or thresholds.
- Preserve denominators and sample sizes.
- Make uncertainty and freshness visible when decisions depend on them.
