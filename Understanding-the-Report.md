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
- command-line metadata
- a budget banner
- FPS Chart and Hitches tables
- a **Performance Advice** section (Major Contributors)
- grouped graphs and summary tables sorted by weight
- per-metric descriptions
- optional event markers

The summary cards at the top show:

- **Avg FPS** — average frame rate with avg frame time in ms
- **Capture duration** — total recording time and frame count
- **Over budget** — percentage of frames that exceeded the frame budget (falls back to hitch count if no budget is configured)
- **Likely bottleneck** — the dominant pillar (GPU / Game Thread / Render Thread) with its average ms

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

## Budget Banner

The budget banner appears near the top of a full single report and answers several questions at a glance.

**Status line** — green checkmark (within budget) or amber warning (over budget).

**Frame time summary** — average frame time, FPS, configured budget, and how many ms over budget on average.

**Frames over budget** — percentage of frames that exceeded the budget and total seconds above budget.

**Thread overview** — average ms for Game Thread, Render Thread, RHI Thread, and GPU. This is the fastest way to identify the likely bottleneck without scrolling.

**Likely bottleneck** — the dominant pipeline stage identified automatically.

**Wait diagnostics** — if a thread is spending significant time blocked (waiting for GPU sync, Render Thread, physics, etc.), the banner describes the blocking event and its duration.

The budget banner also drives cell colorization in summary tables and the prioritization of advice in the Major Contributors section.

Budgets are defined per metric in `Config/MetricBudgets.json`. Common budgeted metrics:

- `FrameTime`
- `GameThreadTime`
- `RenderThreadTime`
- `RHIThreadTime`
- `GPUTime`
- `RHI/DrawCalls`

## Bottleneck Zone Visualization

Single reports overlay colored zone bars on the **Main Metrics** graph to show which pipeline stage was the bottleneck at each point in the capture:

- **Orange** — GPU-bound (GPU dominates the frame)
- **Red** — Game Thread-bound (GT CPU work is the long pole)
- **Green** — Render Thread-bound

Zones are only visible when the CSV contains pipeline stats (`GameThreadTime`, `RenderThreadTime`, `GPUTime`). The smoothing window for zone detection is configurable via **Bottleneck Smooth Frames** in Advanced settings (or `-BottleneckSmoothFrames=` in the commandlet).

A long solid orange zone means the session was consistently GPU-bound. Alternating zones indicate the bottleneck shifts, which often points to CPU-GPU sync issues or variable scene complexity.

## GPU Stats Warning

If the CSV does not contain GPU timing stats, a warning banner appears at the top of the report. The breakdown graphs will be missing GPU sections and bottleneck zone colors will not reflect GPU load.

To capture GPU stats, enable them before recording:

```text
r.GPUCsvStatsEnabled 1
```

or start with `-csvGpuStats` on the command line.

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

The plugin organizes metrics into logical groups. The default set (from `Config/MetricGroups.json`) includes:

**Core timing**
- Main Metrics
- Gamethread Breakdown
- Gamethread Physics
- Renderthread Breakdown

**GPU**
- GPU Breakdown
- Lumen GPU
- Shadow Rendering
- Nanite GPU
- Nanite Streaming
- Post-Processing GPU
- Scene / GPU Scene

**Systems**
- Niagara Breakdown
- Ticks Queued / Ticks Breakdown
- Actor Counts
- Animation Budget
- Dynamic Resolution

**Memory and misc**
- Physical Memory
- RHI Drawcalls
- Log Counts
- Android Memory, Thermals, CPU, GPU (platform-specific)

Groups are sorted by their total timing contribution — the heaviest breakdown appears first, directly below the Major Contributors section. Auto-discovered single-stat metrics always appear below curated groups.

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

1. Check the top summary cards — **Avg FPS**, **Over budget**, and **Likely bottleneck**.
2. Read the budget banner — it already shows thread averages, the dominant bottleneck, and wait diagnostics without any scrolling.
3. Look at the Main Metrics graph and the bottleneck zone colors to understand how the bottleneck behaves over time.
4. Open the **Major Contributors** section for the primary bottleneck domain.
5. Scroll to the first breakdown graph (sorted heaviest-first) for the affected subsystem.
6. Review metric descriptions and optimization guidance.
7. Compare related metrics rather than judging one number in isolation.

## Next Step

Continue with [Settings and Advanced Options](Settings-and-Advanced-Options).
