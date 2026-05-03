# Creating Your First Report

This page walks through the fastest path from a recorded CSV capture to your first HTML report.

## Goal

By the end of this guide, you will:

- open the plugin window
- select one CSV file
- generate a report
- open the resulting HTML report

## Step 1: Open the Plugin Window

In Unreal Editor, go to:

```text
Tools > PerformanceAnalyzer
```

This opens the **Create CSV Performance Report** window.

<img width="784" height="788" alt="image" src="https://github.com/user-attachments/assets/95ab3316-79e8-4d2b-af66-8a8fa7a2ce9e" />

## Step 2: Add a CSV File

In the **CSV files** section:

1. Click **Add CSV(s)...**
2. Browse to your project's CSV capture folder
3. Select one `.csv` file

If you select:

- **one file**, the plugin generates a **single report**
- **two or more files**, the plugin generates a **comparison report**

## Step 3: Choose an Output Directory

In **Output directory**, choose where the HTML report should be saved.

Default location:

```text
<Project>/Saved/PerformanceReports
```

You can:

- type a path manually
- click `...` to browse
- click **Open Folder** to open the current output directory in Explorer

## Step 4: Keep the Initial UI Values for Your First Report

For a first run, use these settings:

- **Interactive**: optional
- **Compact Report**: off
- **Show Only Differing Metrics**: off for a single CSV, optional for comparisons
- **Advanced**: leave collapsed

Why:

- keeping the full report gives you the most context
- leaving metric filters empty lets the plugin include all available metrics
- avoiding advanced filters makes the first report easier to understand

## Step 5: Generate the Report

Click the main button at the bottom of the window.

Its label changes automatically depending on the number of CSVs:

- **Select CSV to Generate Report**
- **Generate Single Report**
- **Generate Comparison Report**

While generation is running, the status line updates at the bottom of the window.

## Step 6: Review the Result

On success, the plugin:

- writes a timestamped HTML report to the output directory
- updates the status text with the file path
- opens the report inside an embedded browser window

<img width="1284" height="732" alt="image" src="https://github.com/user-attachments/assets/c28579c7-5da1-425e-929c-b050e1b66458" />

## What the Plugin Generates

For a first-time user, the output to look for is the HTML file itself.

The report is designed to be:

- easy to review in a browser
- shareable with teammates
- suitable for archiving in builds or profiling folders

## Creating a Comparison Report

To compare runs:

1. Add two or more CSV files.
2. Keep the same output directory or choose a new one.
3. Optionally enable **Show Only Differing Metrics**.
4. Click **Generate Comparison Report**.

Comparison reports are especially useful for finding regressions or validating optimizations.

## If Report Generation Fails

Check the following first:

- the CSV file still exists
- the output directory is writable
- the selected file is a real Unreal CSV capture
- the engine installation is valid

See [Troubleshooting](Troubleshooting) for more detail.

## Next Step

Continue with [Understanding the Report](Understanding-the-Report).
