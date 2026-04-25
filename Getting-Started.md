# Getting Started

This page covers installation, first launch, and the minimum requirements for generating reports.

## Installation

Install the plugin into:

```text
Engine/Plugins/Marketplace/PerformanceAnalyzer
```

After installing:

1. Open Unreal Editor.
2. Open `Edit > Plugins`.
3. Search for `Performance Analyzer`.
4. Enable the plugin if it is not already enabled.
5. Restart the editor when prompted.

## Where to Find the Tool

After restart, open:

```text
Tools > PerformanceAnalyzer
```

This opens the main report generation window.

> Screenshot placeholder: plugin enabled in the Plugins window

> Screenshot placeholder: `Tools > PerformanceAnalyzer`

## Engine Compatibility

Performance Analyzer is intended for:

- **Unreal Engine 5.0 and newer**

## What You Need Before Generating a Report

To create a report successfully, you need:

- at least one Unreal CSV capture file
- a valid project output folder
- a standard Unreal Engine installation with `CSVToSVG.exe`

You do **not** need to manually browse to `CSVToSVG.exe` in normal use. The plugin automatically resolves it from the engine installation.

## First-Time Recommendation

For your very first report, keep things simple:

- use one CSV file
- leave **Metrics to Show** empty
- leave **Advanced** collapsed
- keep **Compact Report** disabled
- choose a local output folder

This gives you the fullest report and makes it easier to understand what the plugin can do before you start filtering or automating.

## Next Step

Continue with [Recording CSV Captures](Recording-CSV-Captures).
