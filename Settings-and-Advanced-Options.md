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

### Target FPS

Sets the frame-rate budget target.

Used for:

- the **MVP** (Missed Frame Percentage) column in the FPS Chart table
- the over-budget banner threshold

Default: `60`. Common values: `30`, `60`, `90`, `120`.

### Bottleneck Smooth Frames

Controls the smoothing window for the bottleneck zone visualization on the Main Metrics graph.

- Smaller values react faster to momentary spikes
- Larger values produce broader, calmer zones that reflect sustained trends

Default: `20`.

### Cell Saturation

Controls the intensity of heat-map colors in summary tables.

- `0` — grayscale (no color)
- `0.8` — default
- `1.0` — full saturation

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

Controls the headline metrics shown in the FPS Chart table at the top of the report.

#### Format

A JSON array of exact stat names (no wildcards):

```json
[
    "FrameTime",
    "GameThreadTime",
    "RenderThreadTime",
    "RHIThreadTime",
    "GPUTime",
    "RHI/DrawCalls",
    "DynamicResolutionPercentage",
    "MemoryFreeMB",
    "PhysicalUsedMB",
    "Basic/TicksQueued"
]
```

Stats not present in the current CSV are silently skipped — no error.

To add your own KPI metric, append its exact CSV column name to the array:

```json
[
    "FrameTime",
    "GameThreadTime",
    "MyGame/CriticalSystemMs"
]
```

Good candidates for this list:

- core frame timing metrics (always include `FrameTime`)
- draw calls and memory when those are primary concerns
- project-specific KPI metrics that the whole team should always check

### `MetricGroups.json`

Controls how metrics are grouped into report sections and graph blocks.

The file is a JSON array. Each element defines one breakdown section.

#### Field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `Title` | string | yes | Section heading shown in the report |
| `Stats` | string array | yes | Stat name patterns to include — supports `*` wildcards |
| `Ignore` | string array | no | Patterns to exclude from the Stats match |
| `Stacked` | bool | no | Render as a stacked area graph (default: false) |
| `MainStat` | string | no | Reference stat drawn as a solid line over the stack |
| `HideStatPrefix` | string | no | Strip this prefix from legend labels to reduce noise |
| `NoSmooth` | bool | no | Disable graph smoothing for this group (default: false) |
| `GenerateNoSmoothVariant` | bool | no | Add a collapsible raw (unsmoothed) variant below the graph |
| `MaxHierarchyDepth` | int | no | Trim stat hierarchy to this depth |
| `Threshold` | number | no | Skip stats whose average is below this value (ms) |

#### Example — adding a custom subsystem breakdown

Suppose your game records `MySystem/Task1`, `MySystem/Task2`, and `MySystem/Total` in CSV.
Add a new entry anywhere in the array:

```json
{
    "Title": "My System Breakdown",
    "Stats": [
        "MySystem/*",
        "MySystem/Total"
    ],
    "Stacked": true,
    "MainStat": "MySystem/Total",
    "HideStatPrefix": "MySystem/",
    "GenerateNoSmoothVariant": true
}
```

The section will appear in the report sorted by its timing contribution — no position in the file matters for visual order.

#### Example — focused group with explicit stats and noise filter

```json
{
    "Title": "Chaos Physics Detail",
    "Stats": [
        "Exclusive/GameThread/Physics",
        "Exclusive/GameThread/Vehicle*",
        "ChaosPhysics/*"
    ],
    "Ignore": [
        "ChaosPhysics/AABBTree*"
    ],
    "Stacked": true,
    "HideStatPrefix": "Exclusive/GameThread/",
    "Threshold": 0.1
}
```

`Ignore` removes noisy low-level stats from the match even if they fit the `Stats` pattern. `Threshold` skips stats whose average stays below 0.1 ms.

### `MetricBudgets.json`

Defines performance budgets for key metrics.

These budgets are used for:

- budget-aware cell highlighting in summary tables (green = within budget, red = over)
- the over-budget banner in single reports
- prioritizing advice in the Major Contributors section

#### Format

A flat JSON object. Keys are exact stat names. Values are the budget in the stat's native unit — milliseconds for timing stats, count for draw calls, MB for memory.

```json
{
    "FrameTime":        16.7,
    "GameThreadTime":   16.7,
    "RenderThreadTime": 16.7,
    "RHIThreadTime":    16.7,
    "GPUTime":          16.7,
    "RHI/DrawCalls":    3000
}
```

#### How to add a budget for your own metric

Open `Config/MetricBudgets.json` and add one line:

```json
{
    "FrameTime":            16.7,
    "GameThreadTime":       16.7,
    "MySystem/Total":       2.0
}
```

The stat name must match the CSV column name exactly (case-insensitive).

The budget value for timing metrics is in **milliseconds**. For a 60 FPS target use `16.7`; for 30 FPS use `33.3`; for 120 FPS use `8.3`.

#### Changing targets for a different platform or quality level

The simplest approach is to keep one `MetricBudgets.json` per platform tier and swap it in before generating reports. Values are plain numbers, so a find-and-replace across the file works for bulk adjustments.

### `MetricDescriptions.json`

Defines the built-in explanations shown for metrics inside the HTML report.

The root `Config/MetricDescriptions.json` is just an include list. The actual entries live in category files under `Config/MetricDescriptions/`:

```text
Config/MetricDescriptions/Core.json
Config/MetricDescriptions/GameThread.json
Config/MetricDescriptions/RenderThread.json
Config/MetricDescriptions/GPU.json
Config/MetricDescriptions/RenderingResources.json
Config/MetricDescriptions/Memory.json
Config/MetricDescriptions/Physics.json
Config/MetricDescriptions/IO.json
Config/MetricDescriptions/Misc.json
Config/MetricDescriptions/Android.json
```

#### Format

Each category file is a JSON object. Keys are exact stat names. Each value is an object with three optional fields — all are arrays of strings:

| Field | Description |
|---|---|
| `What` | One sentence describing what the metric measures |
| `Affects` | Bullet list of systems or settings that drive this metric up or down |
| `Optimize` | Bullet list of concrete actions to reduce the metric |

All three fields are optional — you can include any subset.

#### Example entry

```json
{
    "MySystem/Total": {
        "What": "Total game-thread time spent in MySystem per frame (ms).",
        "Affects": [
            "Number of active MySystem entities",
            "MySystem.MaxBudgetMs CVar — caps processing per frame"
        ],
        "Optimize": [
            "Reduce active entity count via pooling or LOD deactivation",
            "Lower MySystem.MaxBudgetMs and spread work across frames",
            "Profile MySystem/Task* sub-stats to find the heaviest operation"
        ]
    }
}
```

#### How to add a description for your own metric

1. Open the most relevant category file (or create a new one, e.g. `Config/MetricDescriptions/MyProject.json`).
2. Add your entry using the format above.
3. If you created a new file, add it to `Config/MetricDescriptions.json`:

```json
{
    "Includes": [
        "MetricDescriptions/Core.json",
        "MetricDescriptions/GameThread.json",
        "MetricDescriptions/MyProject.json"
    ]
}
```

The stat name key must match the CSV column name exactly (case-insensitive).

This is especially valuable if designers or producers read the reports — every metric can carry its own plain-English explanation without the reader needing to look elsewhere.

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

## Further Reading

- [Unreal Engine CSV Profiler](https://dev.epicgames.com/documentation/unreal-engine/csv-profiler?application_version=4.27) — full reference for CSV profiler commands and categories
- [CSVToSVG Tool](https://dev.epicgames.com/documentation/unreal-engine/csvtosvg-tool?application_version=4.27) — all flags available via the **ExtraArgs** field and `-ExtraArgs=` commandlet argument
