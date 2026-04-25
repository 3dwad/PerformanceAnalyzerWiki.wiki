# Settings and Advanced Options

This page explains the report window options and when to use them.

## Main Window Options

### Output Directory

Controls where generated reports are written.

Use this when:

- your team wants a consistent report location
- you want reports under project `Saved`
- you want a shared local convention for profiling output

### Interactive Graphs

Controls whether generated graphs are interactive.

Recommended:

- **On** for manual analysis
- **Off** for lightweight automated output

### Show Only Differing Metrics

Applies to comparison reports.

When enabled, the report hides metrics whose spread across the selected CSVs is below the configured thresholds.

Use this when:

- you want to focus on regressions
- you want a cleaner comparison report
- many captures are mostly identical

### Compact Report

Removes:

- Performance Advice
- metric detail sections
- budget banner

Recommended:

- **Off** for first-time users
- **On** for CI/CD or quick review

### Min Spread (ms)

Comparison threshold for timing metrics.

If the difference between compared CSVs is smaller than this value, the metric is treated as insignificant for comparison filtering.

### Min Spread (MB)

Comparison threshold for memory metrics.

Use this to avoid clutter from tiny memory differences.

## CSV Files

Use **Add CSV(s)...** to add one or more captures.

Rules:

- one CSV produces a single report
- two or more CSVs produce a comparison report
- duplicate file paths are ignored

## Output Directory

Controls where the report HTML file is written.

Useful actions:

- manual path entry
- browse button
- **Open Folder**

## Main Options

### Interactive

Enables interactive graph behavior.

Good for:

- local analysis
- hover-based investigation

### Compact Report

Generates a smaller, faster-to-scan report.

Good for:

- frequent iteration
- CI/CD artifacts

### Show Only Differing Metrics

Relevant only for comparison reports.

This option becomes most useful when comparing:

- before vs after optimization
- low vs high scalability
- two builds or branches

### Min Spread (ms) and Min Spread (MB)

These become active when **Show Only Differing Metrics** is enabled.

Practical guidance:

- increase the values to filter noise
- decrease the values to expose smaller changes

## Advanced Options

Open the **Advanced** section when you need more control.

> Screenshot placeholder: expanded Advanced section

### Metrics to Show

A comma-separated metric filter.

Supports exact names and wildcards.

Examples:

```text
GPU/*
Exclusive/GameThread/*
FrameTime,GPUTime,GameThreadTime
```

Leave it empty to include all available metrics discovered by the plugin.

Use this when:

- you want a focused subsystem report
- you want to reduce report size
- you are automating analysis for a known metric set

### Graph Color Preset

Shifts the graph color palette.

Useful when:

- you want visual variation between runs
- you prefer a different preset

### Show Events (single report)

Controls event markers in a single report.

Examples:

```text
*
Load*
BossFight*
```

Leave empty to disable event markers.

### Show Events (comparison)

Same idea as above, but used for comparison reports.

## Recommended Presets

## First-Time User Preset

- Interactive: On or Off based on preference
- Compact Report: Off
- Show Only Differing Metrics: Off
- Metrics to Show: empty
- Show Events: empty

## Comparison/Regression Preset

- Interactive: On
- Compact Report: Off
- Show Only Differing Metrics: On
- Min Spread (ms): start with the initial value shown in the UI
- Min Spread (MB): start with the initial value shown in the UI
- Metrics to Show: empty or focused wildcard set

## CI/CD Preset

- Interactive: Off
- Compact Report: On
- Show Only Differing Metrics: On
- Metrics to Show: focused list if needed

## Configuring Report Content with JSON Files

The plugin ships with configuration files under:

```text
PerformanceAnalyzer/Config
```

These files are part of the normal product workflow. You can edit them to tailor the report structure, metric naming, budgets, and built-in guidance to your own project.

If your team has project-specific metrics or different performance targets, this is where you adapt the plugin.

## Main Configuration Files

### `MainMetrics.json`

Controls the headline metrics shown in the top-level overview.

Use this file when you want to change which metrics get the most immediate visibility in reports.

Examples of good candidates:

- core frame timing metrics
- draw calls
- memory usage
- dynamic resolution indicators
- project-specific KPI metrics

### `MetricGroups.json`

Controls how metrics are grouped into report sections and graph blocks.

This file defines things like:

- section titles
- metric patterns
- ignore patterns
- stacked graph groups
- group main metrics
- hierarchy trimming
- thresholds for inclusion

Use this file when you want to:

- create project-specific breakdown sections
- split large subsystems into smaller groups
- hide noisy metric prefixes
- change which metrics appear together

### `MetricBudgets.json`

Defines performance budgets for key metrics.

These budgets are used for:

- budget-aware highlighting
- in-budget / over-budget messaging
- prioritizing advice in single reports

Use this file when you want to align the report with your target platform or internal performance goals.

Typical examples:

- `FrameTime`
- `GameThreadTime`
- `RenderThreadTime`
- `GPUTime`
- `RHI/DrawCalls`

### `MetricDescriptions.json`

Defines the built-in explanations shown for metrics inside the HTML report.

Each description can contain:

- what the metric means
- what affects it
- how to speed it up

Use this file when you want the report to teach your team how to interpret project-specific metrics, not just generic Unreal ones.

This is especially valuable if:

- your designers or producers read the reports
- you have custom CSV metrics
- you want consistent optimization guidance across the team

### `HigherIsBetterPatterns.json`

Defines metrics where a higher value should be treated as better.

This matters for:

- comparison colorization
- best/worst interpretation in comparison tables

Examples include:

- free memory style metrics
- idle metrics
- percentage metrics where larger values are desirable

## Practical Customization Workflow

For most teams, a good order is:

1. Start with the shipped configuration.
2. Generate reports from real captures.
3. Identify missing or confusing metrics.
4. Add or adjust descriptions in `MetricDescriptions.json`.
5. Tune budgets in `MetricBudgets.json`.
6. Reorganize sections in `MetricGroups.json` if needed.
7. Promote your most important KPIs in `MainMetrics.json`.

## Important Files at a Glance

- `MainMetrics.json`
- `MetricGroups.json`
- `MetricBudgets.json`
- `MetricDescriptions.json`
- `HigherIsBetterPatterns.json`
