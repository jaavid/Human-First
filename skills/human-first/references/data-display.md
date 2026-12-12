# Data display — charts, tables, dashboards

## Start from a question

A visualization must answer a real question: current state, change over time, comparison, distribution, relationship, composition, or exception. Do not generate a chart merely because a metric exists. Prefer a number or table when exact lookup is the main task.

| Human question | Default representation |
|---|---|
| What is the current value? | Number with unit, timestamp and useful reference |
| How has it changed? | Line chart with time axis |
| Which category is larger? | Sorted bar chart, unless natural order matters |
| What are the exact values? | Aligned table, with sorting or filtering when useful |
| What is the distribution? | Histogram or box plot, with appropriate labels |
| Are two variables related? | Scatter plot, without implying causality |
| What is the composition? | Stacked bar or a simple part-to-whole view when categories are few |

## Remove duplication without removing meaning

- A KPI, chart and table may show the same data if they support different tasks (current value, trend, exact lookup). Otherwise consolidate or use drill-down.
- Use compact small multiples or aligned plots for related time-series. Use common time ranges and comparable axes where appropriate. Different units need separate scales with explicit labels; avoid confusing dual axes.
- Do not use redundant legends if directly labeled series are clearer. Avoid both a legend and a repeated color key unless needed.
- Prefer annotations for real thresholds, incidents or noteworthy changes; do not invent explanatory causes. Use color for meaningful distinctions, never decoration alone.
- Use consistent precision and units. Do not imply more measurement precision than the source. State aggregation, time window, timezone, baseline and denominator when material.
- Use zero baseline for ordinary magnitude bars; nonzero line-chart ranges may be appropriate when clearly labeled and not misleading. Distinguish missing data, zero, stale data and not applicable. Do not connect gaps without a defensible, disclosed method.
- Avoid 3D perspective, excessive gridlines, gratuitous gauges, unjustified dual axes, inconsistent scales and decorative charts. Do not smooth real measurements without making the method clear.
- Tables: put comparison keys first, align numbers, use clear headers and units, avoid repeating a unit in every cell when the column header suffices, and preserve access to full precision when needed.

## Verification

Trace displayed values to actual data. Confirm filtering, time ranges, rounding, totals, denominators, missingness and ordering. Inspect chart labels and responsive layout; verify that data is distinguishable without color alone and accessible in a suitable alternative form. If data is unavailable, label examples or mock values as illustrative. Never claim that a chart was validated against data you did not inspect.

## Analytical message and dashboard coherence

Identify the intended question and, if the evidence supports it, a one-sentence finding; do not force a narrative onto exploratory data or invent causality. Arrange overview, trends, breakdowns and detail by decision flow. Use common filters and date range for related measures only when semantically valid; mark stale, partial and sampled data. A KPI needs a defensible definition, unit, period and meaningful comparison if applicable. Prefer meaningful visual comparison over chart count. Use existing chart tooling and inspect the actual rendered result; do not introduce a library just for polish.

## Do not hide disagreement

When totals, time windows or definitions differ, make the distinction visible rather than forcing a shared scale/filter or silently reconciling numbers. Keep source and freshness available where they affect the decision. Prefer an explicit no-data state to a convincing placeholder.
