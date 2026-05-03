# Getting Started

This page covers installation, first launch, and the minimum requirements for generating reports.

## Installation

Install the plugin through **Epic Games Launcher**.

After installation:

1. Open Unreal Editor.
2. Open `Edit > Plugins`.
3. Search for `Performance Analyzer`.
4. Enable the plugin if it is not already enabled.
5. Restart the editor when prompted.

<img width="1108" height="212" alt="image" src="https://github.com/user-attachments/assets/733da619-7a9e-4724-a4a2-9e9aa3317fed" />

## Where to Find the Tool

After restart, open:

```text
Tools > PerformanceAnalyzer
```

This opens the main report generation window.

<img width="779" height="864" alt="image" src="https://github.com/user-attachments/assets/2ab0e69a-c8c4-4d42-bc9e-654ea8104fa8" />

## Engine Compatibility

Performance Analyzer is intended for:

- **Unreal Engine 5.0 and newer**

## What You Need Before Generating a Report

To create a report successfully, you need:

- at least one Unreal CSV capture file
- a valid project output folder
- a standard Unreal Engine installation

## First-Time Recommendation

For your very first report, keep things simple:

- use one CSV file
- prefer a packaged build if you want the most realistic numbers
- leave **Metrics to Show** empty
- leave **Advanced** collapsed
- keep **Compact Report** disabled
- choose a local output folder

This gives you the fullest report and makes it easier to understand what the plugin can do before you start filtering or automating.

For the most reliable performance numbers, prefer recording CSV captures from a **packaged build**. Running from the editor is useful for convenience and iteration, but the editor itself adds background workload and can introduce noise into the capture.

## Next Step

Continue with [Recording CSV Captures](Recording-CSV-Captures).
