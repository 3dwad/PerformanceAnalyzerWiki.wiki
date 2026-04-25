# Troubleshooting

This page lists the most common issues first-time users run into and how to fix them.

## The Menu Entry Does Not Appear

Check:

1. The plugin is installed under `Engine/Plugins/Marketplace/PerformanceAnalyzer`.
2. The plugin is enabled in `Edit > Plugins`.
3. The editor was restarted after enabling it.

Expected menu location:

```text
Tools > PerformanceAnalyzer
```

## The Plugin Opens, But I Cannot Generate a Report

Most often, one of the following is true:

- no CSV file has been added
- the CSV path is invalid
- the output directory is invalid or not writable

Start with:

1. add a single known-good CSV
2. choose a simple local output folder
3. generate a non-compact single report

## The Report Fails Because CSVToSVG.exe Cannot Be Found

The plugin expects `CSVToSVG.exe` to be present in the Unreal Engine installation.

In normal setups, it is resolved automatically from the engine.

If this fails:

1. verify the engine installation is complete
2. verify the project is running against the engine installation you expect
3. use the commandlet override `-CsvToSvgExe=` only if you deliberately need a custom path

## The Generated Report Looks Empty or Too Small

Possible causes:

- the capture did not contain useful profiler data
- the selected metrics are too restrictive
- **Show Only Differing Metrics** filtered most of the comparison
- thresholds are too high

Try:

1. leave **Metrics to Show** empty
2. disable **Show Only Differing Metrics**
3. generate a single full report first

## The Comparison Report Hides Too Many Metrics

Lower:

- **Min Spread (ms)**
- **Min Spread (MB)**

Or disable:

- **Show Only Differing Metrics**

The current thresholds may be filtering out differences that are real but small.

## Event Markers Do Not Appear

Check:

- the event field is not empty
- the wildcard pattern matches the event names in your capture
- try `*` to verify event rendering first

## The HTML Report Opens, But the Team Cannot Understand It

Recommended onboarding approach:

1. Start with a single CSV.
2. Read the top summary cards first.
3. Check `FrameTime`, `GameThreadTime`, `RenderThreadTime`, and `GPUTime`.
4. Open the relevant breakdown section.
5. Read the built-in metric descriptions and optimization notes.

If you are handing the tool to new users, start them with:

- full reports
- no metric filters
- no comparison filtering

## The Report Is Too Large for Routine CI Use

Use:

- **Compact Report**
- **Show Only Differing Metrics**
- `-Metrics=` to limit the scope

This usually gives a much more practical automated artifact.

## CSV Files Are Missing

Check the default Unreal CSV profiler output folder:

```text
<Project>/Saved/Profiling/CSV
```

Also confirm you actually ran:

```text
csvprofile start
csvprofile stop
```

## Recommended Sanity Check

If anything looks wrong, run this simple validation flow:

1. Record one fresh CSV.
2. Find it under `Saved/Profiling/CSV`.
3. Open `Tools > PerformanceAnalyzer`.
4. Add that one CSV only.
5. Keep the initial UI values unchanged.
6. Generate a full single report.

If that works, the plugin installation and base workflow are correct. Any remaining issues are usually about input consistency, filtering, or automation setup.
