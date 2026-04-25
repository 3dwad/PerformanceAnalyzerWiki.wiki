# Commandlet and CI

Performance Analyzer includes a commandlet so reports can be generated without using the editor UI.

This is useful for:

- automated reporting
- build verification
- nightly performance comparisons
- regression tracking
- attaching HTML reports to build artifacts

## Commandlet Name

Run the commandlet with:

```text
-run=PerformanceReport
```

## Basic Commandlet Example

```text
UnrealEditor-Cmd.exe "D:\Projects\MyGame\MyGame.uproject" -run=PerformanceReport -Csv="D:\Captures\Run01.csv" -Output="D:\Reports\Performance"
```

This generates a single HTML report from one CSV.

## Comparison Report Example

```text
UnrealEditor-Cmd.exe "D:\Projects\MyGame\MyGame.uproject" -run=PerformanceReport -Csv="D:\Captures\Baseline.csv;D:\Captures\Candidate.csv" -Output="D:\Reports\Performance" -CompareDifferent
```

This generates a comparison report and filters the result toward metrics that differ meaningfully.

## Supported Commandlet Arguments

### `-Csv=`

Required for normal use.

Accepts one or more CSV paths.

Separators supported:

- semicolon `;`
- comma `,`

Examples:

```text
-Csv="D:\Captures\Run01.csv"
-Csv="D:\Captures\A.csv;D:\Captures\B.csv"
-Csv="D:\Captures\A.csv,D:\Captures\B.csv"
```

### `-Output=`

Optional.

Sets the output directory for the generated report.

If omitted, the plugin uses:

```text
<Project>/Saved/PerformanceReports
```

### `-ExtraArgs=`

Optional.

Forwards additional arguments directly to `CSVToSVG.exe`.

Example:

```text
-ExtraArgs="-smooth -showAverages -theme dark -interactive -colourOffset 2"
```

### `-ShowEvents=`

Optional.

Controls event markers in generated graphs.

Examples:

```text
-ShowEvents="*"
-ShowEvents="Load*"
```

### `-Metrics=`

Optional.

Restricts the report to a specific metric list.

Examples:

```text
-Metrics="FrameTime,GPUTime,GameThreadTime"
-Metrics="GPU/*,Exclusive/GameThread/*"
```

### `-Threads=`

Optional.

Controls worker thread count passed to `CSVToSVG.exe`.

Example:

```text
-Threads=4
```

### `-NoColorThreshold=`

Optional.

Comparison threshold for timing metrics.

Example:

```text
-NoColorThreshold=0.2
```

### `-NoColorThresholdMB=`

Optional.

Comparison threshold for memory metrics.

Example:

```text
-NoColorThresholdMB=10
```

### `-CellSaturation=`

Optional.

Controls intensity of summary-table colors.

Example:

```text
-CellSaturation=0.8
```

### `-CompareDifferent`

Optional flag.

When set, comparison reports include only metrics whose spread exceeds the configured thresholds.

### `-Compact`

Optional flag.

Generates a smaller report without:

- Performance Advice
- metric detail sections
- budget banner

### `-CsvToSvgExe=`

Optional.

Overrides the path to `CSVToSVG.exe`.

In normal product usage, this should not be needed because Unreal Engine already ships `CSVToSVG.exe` and the plugin resolves it automatically.

## Exit Codes

The commandlet returns:

- `0` on success
- `1` on failure

This makes it suitable for CI/CD pipelines.

## Recommended CI/CD Flow

The exact implementation depends on your studio pipeline, but the general pattern is:

1. Run a repeatable automated gameplay or benchmark scenario.
2. Produce one or more Unreal CSV captures.
3. Store or collect the CSV files on the build agent.
4. Run the Performance Analyzer commandlet.
5. Publish the generated HTML report as a build artifact.
6. Optionally compare the current build against a baseline CSV.

## Practical CI Example

Typical usage pattern:

1. Nightly build runs a benchmark map.
2. The benchmark writes `Baseline.csv` or `Build_1234.csv`.
3. The pipeline runs `-run=PerformanceReport`.
4. The generated HTML file is uploaded with the build.
5. Engineers open the HTML artifact in a browser and review regressions.

## Recommendations for Automation

- Keep benchmark scenarios deterministic.
- Compare equivalent maps and quality settings.
- Use **Compact** mode if the report is primarily an artifact.
- Use **CompareDifferent** to reduce noise.
- Restrict `-Metrics=` if your pipeline only tracks a known subset.

## Common Automation Mistakes

- Feeding non-CSV files into the commandlet
- Comparing captures from mismatched scenarios
- Using captures from different scalability levels without documenting it
- Archiving CSVs but forgetting to archive the generated HTML

## Related Pages

- [Recording CSV Captures](Recording-CSV-Captures)
- [Settings and Advanced Options](Settings-and-Advanced-Options)
- [Troubleshooting](Troubleshooting)
