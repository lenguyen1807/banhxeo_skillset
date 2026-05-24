# Tufte Skill Workflows

Use these workflows as reusable procedures for common requests.

## Review A Chart

1. State the chart's purpose and intended comparison.
2. Score the rubric from `SKILL.md`.
3. Calculate lie factor if a visual change appears disproportionate.
4. Separate integrity problems from style problems.
5. List fixes in impact order.

Recommended response shape:

```text
Overall: 6.2/10
Main issue: truncated y-axis exaggerates a 12% change.
Fixes:
1. Restore an honest scale or clearly label the zoom.
2. Replace the 3D bars with a dot plot.
3. Move labels directly next to the marks.
```

## Fix A Misleading Comparison

1. Recover the underlying values and the visual dimensions shown.
2. Compute actual percent change and visual percent change.
3. Compute lie factor.
4. Redesign with proportional marks.
5. Add context: baseline, denominator, time span, uncertainty, and sample size when available.

## Declutter A Graphic

1. Inventory visual elements.
2. Classify each element as data ink, necessary reading aid, or decoration.
3. Remove decoration first.
4. Remove redundant data ink second.
5. Recheck whether labels, scale, and comparisons remain readable.

Common transformations:

- Full rectangular frame -> minimal axes or range frame.
- Heavy grid -> no grid or thin low-contrast guide lines.
- Legend -> direct labels.
- Colored bars for every category -> neutral marks plus highlighted comparison.
- Value labels on every point -> labels only for endpoints, outliers, or key values.

## Design From Data

1. Identify variables, units, grain, and required comparisons.
2. Choose chart form by task.
3. Transform data before visual styling, including inflation adjustment for monetary time series.
4. Specify encodings: x, y, grouping, color, labels, uncertainty, annotations.
5. Use consistent scales for comparisons.
6. Render and verify label collision, scale honesty, and legibility.

## Monetary Time Series

1. Ask whether cross-year purchasing power matters.
2. Choose the most recent year or a user-specified year as the base year.
3. Use an appropriate official or project-provided price index.
4. Calculate:

```text
real_value = nominal_value * (index_base_year / index_observed_year)
```

5. Label the chart as real or inflation-adjusted, including the base year.
6. Keep nominal values only if the task is accounting, cash flow, or current-dollar reporting.

## Small Multiples

1. Split by the comparison variable.
2. Keep scales and styling invariant.
3. Sort panels by time, geography, rank, or domain logic.
4. Use shared axes and labels where possible.
5. Annotate exceptions, missing data, and notable pattern changes directly in panels.

## Rendered Artifact Verification

Before delivering a generated chart:

1. Open or render it in the target medium.
2. Check that axes, labels, and annotations are not cropped.
3. Confirm scales are consistent across panels.
4. Confirm colors have enough contrast and do not encode unsupported meaning.
5. Confirm the resulting chart still answers the user's stated question.
