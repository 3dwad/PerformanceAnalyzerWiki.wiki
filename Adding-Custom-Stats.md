# Adding Custom Stats

Performance Analyzer can display any metric that Unreal writes into a CSV capture. To make your own gameplay code visible in the report, add CSV Profiler instrumentation around the code, build the project, run the same gameplay scenario again, and generate a new report from the new CSV.

Official Unreal reference:

- [CSV Profiler | Unreal Engine Documentation](https://dev.epicgames.com/documentation/unreal-engine/csv-profiler?application_version=4.27)

## Use Cases

Add a custom stat when you want to:

- measure one gameplay system instead of relying only on broad engine totals
- compare a baseline report with a changed implementation
- isolate expensive work inside `Tick`, ability systems, AI, spawning, UI, replication, or async tasks
- expose counters such as active enemies, queued requests, processed items, or spawned objects
- add event markers that explain why a spike happened

## Include the CSV Profiler Header

```cpp
#include "ProfilingDebugging/CsvProfiler.h"
```

## Define a Category

A category becomes the prefix of the metric name. Category `MyGameplay` and stat `EnemyManagerTick` appear in the report as:

```text
MyGameplay/EnemyManagerTick
```

Define the category in exactly one `.cpp` file:

```cpp
#include "ProfilingDebugging/CsvProfiler.h"

CSV_DEFINE_CATEGORY(MyGameplay, true);
```

Use `true` while adding a new stat, so the category is enabled by default for CSV captures.

If the category is used from several files, declare it in a shared header and define it in one `.cpp` file:

```cpp
// MyGameplayCsvStats.h
#pragma once

#include "ProfilingDebugging/CsvProfiler.h"

CSV_DECLARE_CATEGORY_EXTERN(MyGameplay);
```

```cpp
// MyGameplayCsvStats.cpp
#include "MyGameplayCsvStats.h"

CSV_DEFINE_CATEGORY(MyGameplay, true);
```

If the category must be exported across modules, use the module variants:

```cpp
CSV_DECLARE_CATEGORY_MODULE_EXTERN(MYGAME_API, MyGameplay);
CSV_DEFINE_CATEGORY_MODULE(MYGAME_API, MyGameplay, true);
```

## Time Gameplay Code

Use `CSV_SCOPED_TIMING_STAT` to measure how long a block of code takes in milliseconds.

```cpp
void AEnemyManager::Tick(float DeltaSeconds)
{
    CSV_SCOPED_TIMING_STAT(MyGameplay, EnemyManagerTick);

    UpdateSpawning(DeltaSeconds);
    UpdateEnemyAwareness(DeltaSeconds);
    UpdateEnemyLOD(DeltaSeconds);
}
```

Split large parent work into child scopes when you need to see where the time goes:

```cpp
void AEnemyManager::Tick(float DeltaSeconds)
{
    CSV_SCOPED_TIMING_STAT(MyGameplay, EnemyManagerTick);

    {
        CSV_SCOPED_TIMING_STAT(MyGameplay, EnemySpawning);
        UpdateSpawning(DeltaSeconds);
    }

    {
        CSV_SCOPED_TIMING_STAT(MyGameplay, EnemyAwareness);
        UpdateEnemyAwareness(DeltaSeconds);
    }
}
```

Expected report metrics:

```text
MyGameplay/EnemyManagerTick
MyGameplay/EnemySpawning
MyGameplay/EnemyAwareness
```

## Add Numeric Counters

Use `CSV_CUSTOM_STAT` when the value is a count, size, queue length, or other numeric measurement.

```cpp
CSV_CUSTOM_STAT(MyGameplay, ActiveEnemies, ActiveEnemies.Num(), ECsvCustomStatOp::Set);
CSV_CUSTOM_STAT(MyGameplay, SpawnedEnemiesThisFrame, SpawnedThisFrame, ECsvCustomStatOp::Accumulate);
```

Common operations:

| Operation | Use for |
| --- | --- |
| `ECsvCustomStatOp::Set` | Current frame value, such as active actors or queue depth. |
| `ECsvCustomStatOp::Accumulate` | Values that should be added together during the frame, such as processed items or spawned objects. |
| `ECsvCustomStatOp::Min` | Lowest value reported during the frame. |
| `ECsvCustomStatOp::Max` | Highest value reported during the frame. |

## Add Event Markers

Use `CSV_EVENT` for annotations that explain a spike or gameplay phase. Events are not timing stats.

```cpp
CSV_EVENT(MyGameplay, TEXT("Wave %d started"), WaveIndex);
```

Good event markers are rare and meaningful:

- match start, round start, or wave start
- boss phase change
- streaming or procedural generation phase
- gameplay mode transition that can explain a frame spike

## Naming Rules

Use stable names that are easy to compare between reports:

- use one category per gameplay system or feature area, such as `Combat`, `AI`, `Inventory`, `Quest`, or `MyGameplay`
- use stat names for operations, such as `EnemyAwareness`, `AbilityActivation`, or `InventorySort`
- keep category and stat names valid C++ identifiers because the CSV macros use identifiers
- avoid frame numbers, actor names, player IDs, or other high-cardinality values in stat names
- avoid timing scopes inside very small inner loops; prefer the outer operation that a user can optimize

## Make the Stat Easy to Find

If auto discovery is enabled, Performance Analyzer can show unknown CSV columns as individual metrics. For important gameplay stats, add a group so they are always shown together.

Edit:

```text
Plugins/PerformanceAnalyzer/Config/MetricGroups.json
```

Example group:

```json
{
  "Title": "My Gameplay",
  "Stats": [
    "MyGameplay/*"
  ],
  "Stacked": true,
  "HideStatPrefix": "MyGameplay/"
}
```

Use `Stacked: true` for related timing scopes where the combined shape matters. Leave it out for unrelated counters that should be read independently.

## Add a Description

To give the metric the same kind of explanation as built-in metrics, add a description file and include it in the catalog.

Create:

```text
Plugins/PerformanceAnalyzer/Config/MetricDescriptions/MyGameplay.json
```

Example:

```json
{
  "MyGameplay/EnemyManagerTick": {
    "What": "Time spent updating the custom enemy manager gameplay system. This includes spawning decisions, awareness updates, and enemy LOD work instrumented by the game team.",
    "Affects": [
      "Game thread frame time",
      "Responsiveness during combat-heavy scenes",
      "CPU cost that scales with active enemy count"
    ],
    "Optimize": [
      "Compare the baseline report with a changed-run report after reducing active enemy updates, lowering update frequency, or batching work.",
      "Split expensive child operations into their own CSV scopes, then check which child metric explains most of the parent cost.",
      "Check whether the metric scales with ActiveEnemies or another custom counter; if it does, optimize per-enemy work before tuning unrelated systems."
    ]
  }
}
```

Then include it from:

```text
Plugins/PerformanceAnalyzer/Config/MetricDescriptions.json
```

Example:

```json
{
  "Includes": [
    "MetricDescriptions/Core.json",
    "MetricDescriptions/GameThread.json",
    "MetricDescriptions/MyGameplay.json"
  ]
}
```

Keep the existing includes and add your file as another entry.

## Add a Budget

For important timing stats, add a budget so the report can highlight expensive frames.

Edit:

```text
Plugins/PerformanceAnalyzer/Config/MetricBudgets.json
```

Example:

```json
{
  "MyGameplay/EnemyManagerTick": 0.30
}
```

Timing stat budgets are in milliseconds. Counter budgets should use the same unit as the custom counter value.

## Validation Checklist

After adding the stat:

1. Build the game module that contains the instrumentation.
2. Run the same gameplay scenario used for your baseline capture.
3. Generate a new Performance Analyzer report from the new CSV.
4. Search the report for the expected metric name, such as `MyGameplay/EnemyManagerTick`.
5. If the metric is missing, confirm that the instrumented code path ran and that the category was defined with `true`.
6. If the metric exists but is hard to find, add a group in `MetricGroups.json`.
7. If the metric is visible but not actionable, split the parent scope into a few child scopes or add a related counter.

## Full Example

```cpp
// EnemyManager.cpp
#include "EnemyManager.h"
#include "ProfilingDebugging/CsvProfiler.h"

CSV_DEFINE_CATEGORY(MyGameplay, true);

void AEnemyManager::Tick(float DeltaSeconds)
{
    CSV_SCOPED_TIMING_STAT(MyGameplay, EnemyManagerTick);
    CSV_CUSTOM_STAT(MyGameplay, ActiveEnemies, ActiveEnemies.Num(), ECsvCustomStatOp::Set);

    {
        CSV_SCOPED_TIMING_STAT(MyGameplay, EnemySpawning);
        UpdateSpawning(DeltaSeconds);
    }

    {
        CSV_SCOPED_TIMING_STAT(MyGameplay, EnemyAwareness);
        UpdateEnemyAwareness(DeltaSeconds);
    }

    if (bStartedNewWave)
    {
        CSV_EVENT(MyGameplay, TEXT("Wave %d started"), CurrentWaveIndex);
    }
}
```

Expected report metrics:

```text
MyGameplay/EnemyManagerTick
MyGameplay/EnemySpawning
MyGameplay/EnemyAwareness
MyGameplay/ActiveEnemies
```
