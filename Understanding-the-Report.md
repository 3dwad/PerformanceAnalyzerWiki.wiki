# Understanding the Report

This page explains what the generated HTML report contains and how to read it effectively.

## Single Report vs Comparison Report

Performance Analyzer generates two report types:

- **Single report** from one CSV
- **Comparison report** from two or more CSVs

The high-level layout is similar, but the content focus is different:

- single reports focus on understanding one run in depth
- comparison reports focus on differences between runs

## Single Report Contents

A single report can include:

- top summary cards
- a budget banner
- a **Performance Advice** section
- grouped summary tables
- grouped graphs
- per-metric descriptions
- optional event markers
- command-line metadata

The summary cards at the top include information such as:

- frame count
- number of metric groups
- total time
- hitch count

## Comparison Report Contents

A comparison report can include:

- top summary cards
- a **Main Metrics** overview
- a global summary section
- grouped comparison tables
- grouped graphs
- metric descriptions
- command-line metadata

The summary cards at the top include information such as:

- number of CSV files
- number of main metrics
- number of discovered metrics
- number of generated graphs

## Main Metrics

The plugin ships with a set of main metrics used for quick overview.

By default these include:

- `FrameTime`
- `GameThreadTime`
- `RenderThreadTime`
- `RHIThreadTime`
- `GPUTime`
- `RHI/DrawCalls`
- `DynamicResolutionPercentage`
- `MemoryFreeMB`
- `PhysicalUsedMB`
- `VirtualUsedMB`
- `Basic/TicksQueued`

These are intended to answer the first questions quickly:

- Is the frame over budget?
- Is the bottleneck likely GT, RT, RHI, or GPU?
- Are draw calls or memory suspicious?
- Is dynamic resolution active?

## Budget Highlighting

Some metrics have configured budgets.

Examples include:

- `FrameTime`
- `GameThreadTime`
- `RenderThreadTime`
- `RHIThreadTime`
- `GPUTime`
- `RHI/DrawCalls`

When a budget exists, the report can use it to:

- colorize values
- show whether the run is within budget
- prioritize advice

In a full single report, the budget banner at the top helps answer a simple question:

- **Is this capture within budget or over budget?**

## Performance Advice

The full single-report mode includes a **Performance Advice** section.

This section uses the plugin's metric catalog to explain:

- what the metric means
- what typically affects it
- how to improve it

This is especially useful for first-time users because it turns raw counters into actionable context.

## Metric Descriptions

Many metrics include built-in descriptions.

A metric description can contain:

- **What** the metric represents
- **What affects it**
- **How to speed it up**

These descriptions are shown inline inside the report and are one of the plugin's main value points for non-expert users.

## Graph Groups

The plugin organizes metrics into logical groups such as:

- Main Metrics
- Gamethread Breakdown
- Gamethread Waits
- Renderthread Breakdown
- GPU Breakdown
- Lumen GPU
- Shadow Rendering
- Nanite GPU
- Post-Processing GPU
- Niagara Breakdown
- Physical Memory

This grouping makes it easier to move from high-level symptoms to a more specific subsystem.

## Event Markers

You can optionally show event markers in graphs.

Typical use cases:

- mark specific gameplay phases
- show named benchmark events
- focus on a subset of interesting events

You can:

- leave the field empty to disable event markers
- use `*` to show all events
- use a wildcard pattern to match a subset

## Interactive vs Non-Interactive Graphs

If **Interactive** is enabled, the report graphs include extra interactivity that makes hover-based inspection easier in the browser.

Use interactive graphs when:

- you are analyzing manually
- you want better graph inspection

Use non-interactive graphs when:

- you want the simplest possible output
- you are generating reports for automation or lightweight archival

## Compact Report

When **Compact Report** is enabled, the plugin removes:

- the Performance Advice section
- metric detail sections
- the budget banner

Compact mode is useful when:

- you want a quick overview
- you are generating reports in CI/CD
- you prefer a smaller output

## Recommended Reading Pattern

For a first-time user, this reading order usually works best:

1. Check the top summary cards.
2. Check `FrameTime`, `GameThreadTime`, `RenderThreadTime`, and `GPUTime`.
3. Look for over-budget metrics.
4. Open the relevant breakdown group.
5. Review metric descriptions and optimization guidance.
6. Compare related metrics rather than judging one number in isolation.

## Next Step

Continue with [Settings and Advanced Options](Settings-and-Advanced-Options).
