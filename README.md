<p align="center">
  <img src="docs/assets/banner.png" alt="DataLens Inspector — Inspect, clean and understand your data. Rust desktop application, v0.4.0 Beta / Work in Progress." width="100%">
</p>

# DataLens / Inspector

**A local-first desktop application for exploring, cleaning and visualizing messy datasets.**

DataLens is a personal data science and software engineering project. It brings a spreadsheet-style editor, data profiling, quality inspection, a reversible cleaning pipeline and interactive charts into a single desktop workspace. The idea is to make it easier to go from an unfamiliar, messy dataset to data you can actually understand and work with — without writing a script for every small change.

**Status: v0.4.0 Beta · Work in progress**  
This is an early development preview, not a finished or production-ready application. Features, performance and the interface may change. A portable Windows x64 development build has been cross-compiled; v0.4.0 still needs native Windows runtime testing.

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Development roadmap](#development-roadmap)

---

## Overview

<p align="center">
  <img src="docs/assets/live-charts.png" alt="DataLens v0.4.0 real chart and spreadsheet interface with 75,000 fictional retail records: a donut chart of product category counts on the left and editable records on the right." width="100%">
</p>

*Live visualization and an editable spreadsheet, side by side, using the fictional 75,000-row retail test dataset.*

DataLens is designed around a simple workflow:

1. **Explore** a dataset through a familiar grid.
2. **Profile** its schema, values, missingness and distributions.
3. **Inspect** potential data-quality problems and jump to the affected records.
4. **Clean** using previewable, reversible changes.
5. **Visualize** the working data and see committed edits reflected in charts.
6. **Export** a new file, keeping the original input untouched.

## Features

### Data exploration and linked visualizations

- Import CSV, TSV, JSON/JSONL and Parquet files.
- Edit typed values in a spreadsheet-style grid, with pagination, sorting and search.
- Combine up to 12 structured filter rules using AND or OR.
- Choose from **18 chart modes**, with chart-specific explanations, axes, field mappings, insights and tooltips.
- Keep charts and records visible together, with stacked or side-by-side layouts.
- Click a supported plotted category to narrow the records in the spreadsheet; edit a value to refresh the visualization.

<p align="center">
  <img src="docs/assets/chart-selection.png" alt="Chart-to-table selection showing an Electronics category bar with seven matching spreadsheet records." width="100%">
</p>

*The chart retains its comparison context when a plotted category filters the table. Direct selection is supported in 13 chart modes (grouped box plots only).*

<details>
<summary><strong>View supported chart types</strong></summary>

| Comparisons &amp; trends | Distribution &amp; relationships | Composition &amp; other |
| --- | --- | --- |
| Column | Histogram | Pie |
| Horizontal bar | Box plot | Donut |
| Stacked bar | Scatter | Treemap |
| Line | Bubble | Funnel |
| Area | Correlation matrix | Waterfall |
| Stacked area | Heatmap | Radar |

</details>

<details>
<summary><strong>Advanced filtering screenshot</strong></summary>

<img src="docs/assets/advanced-filters.png" alt="Advanced filter builder with rules for category and minimum revenue.">

<img src="docs/assets/filtered-records.png" alt="Filtered chart and grid showing four matching rows and total revenue of 1,150.">

</details>

### Data profiling and quality inspection

The Inspector identifies **candidates for review**, rather than treating every unusual value as an error.

| Quality check | What it looks for |
| --- | --- |
| Missing values | SQL NULL cells |
| Duplicate records | Excess exact duplicate rows |
| Whitespace | Leading or trailing spaces |
| Placeholder text | Known missing-value markers |
| Date and email syntax | Potentially malformed values |
| Range violations | Suspect values based on supported field patterns |
| Outliers | Approximate IQR-based candidates |

Click an affected column to navigate directly to its first matching cell. DataLens scrolls to the appropriate row and column and briefly animates an amber highlight. Previous and next controls let you inspect other matches, even across pages. After the first quality scan, issue counts can automatically refresh when edits are committed.

<p align="center">
  <img src="docs/assets/issue-inspector.png" alt="DataLens Pipeline with the issue inspector, quality counts, exact cell highlight and navigation controls on the 75,000-row test dataset." width="100%">
</p>

*Review the affected records before choosing a fix. Issue counts may overlap, and optional blanks or outliers are not necessarily errors.*

### Non-destructive cleaning pipeline

DataLens preserves the input file and works on a local, disk-backed snapshot.

- **Fill missing values:** manual replacements, mean, median or most frequent value.
- **Replace values:** exact matching or literal, case-sensitive substring replacement in text.
- **Normalize text:** trim whitespace, standardize case and convert recognized placeholders to NULL.
- **Convert types:** text, integer, number, date or boolean; review the count of unconvertible values before applying.
- **Manage records and columns:** remove duplicate rows, discard rows with missing values, rename or remove columns.
- **Preview, apply, undo and redo:** inspect the number of affected rows and up to eight before/after examples before committing a fix.

<p align="center">
  <img src="docs/assets/cleaning-preview.png" alt="DataLens smart cleaning preview for a missing region value, showing the before and after values and the explicit Apply fix action." width="100%">
</p>

*Cleaning never silently changes the original input. Current operations affect the full working dataset; table filters are not a cleaning scope.*

## Architecture

<p align="center">
  <img src="docs/assets/architecture.png" alt="Architecture diagram: React and ECharts interface communicates through Tauri 2 typed commands with the Rust and DuckDB analytical engine. Local files are imported to a disk-backed snapshot, changed non-destructively, and exported as a new file." width="100%">
</p>

| Layer | Technology | Purpose |
| --- | --- | --- |
| Analytical engine | **Rust + DuckDB** | File ingestion, typed transformations, quality checks, aggregate queries and query-backed revisions |
| Desktop application | **Tauri 2** | Native application shell, file dialogs and background commands |
| Interface | **React + TypeScript** | Spreadsheet editor, filtering, pipeline and Inspector views |
| Charts | **Apache ECharts** | Interactive visualization and chart-to-table selection |

The dataset is processed locally. DuckDB's analytical execution model and disk-backed working snapshots are intended to keep the application useful beyond the size of a typical in-memory spreadsheet. The configured memory budget is not a strict process-wide RAM cap, and performance depends on data shape, storage, types and query complexity.

## Getting started

### Try the Windows beta

When a portable ZIP is attached to a GitHub release:

1. Download the **Windows x64** ZIP from the repository's Releases tab.
2. Extract the complete ZIP into a folder, keeping the DLLs beside `DataLens.exe`.
3. Run `DataLens.exe`. Select **Try sample data** or open a supported file.

The portable build requires Windows 10/11 x64 and Microsoft Edge WebView2 Runtime. No Python, Node.js or Rust installation is required to use the compiled app. It is an unsigned development build, not an installer. If Windows reports a launch or security error, review the build and report the issue rather than disabling security protections.

> A public GitHub release has not been created yet. The instructions above apply when the ZIP is published.

### Build from source

For developers, the project uses the Rust 2024 edition, Node.js/npm, and the platform-specific native prerequisites for Tauri 2 (including the Windows C++ build tools and WebView2 Runtime on Windows).

From the repository root, once those prerequisites are available:

```bash
npm ci
npm run tauri dev
```

To build a desktop bundle:

```bash
npm run tauri build
```

The desktop build uses bundled DuckDB by default. First-time native compilation can be substantial. The native Windows v0.4.0 executable has been cross-compiled, but a clean developer build on each supported operating system has not yet been verified.

Development-specific details, tests, workspace-local tooling and the historical implementation notes are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

### Try the test datasets

| Dataset | Contents |
| --- | --- |
| `DataLens-Quick-Test-26.csv` | 26 rows and 12 columns with deliberately introduced errors for checking edits, filters, chart updates and cleaning |
| `DataLens-Dirty-Retail-75000.csv` | 75,000 rows and 33 columns of fictional retail records with missing values, duplicates, inconsistent categories and other injected problems |

These are synthetic development fixtures designed to resemble real-world dirty data. They do not contain actual customer records.

## Development and validation

| Current verification | Result |
| --- | --- |
| Rust integration suite | 9 tests passed |
| Frontend unit suite | 13 tests passed |
| Browser integration with real Rust/DuckDB engine | Filters, chart clicks, cleaning previews, automatic issue refresh and undo/redo passed |
| 75,000-row test | Combined filters and chart/grid counts agreed (2,610 matching rows) |
| Windows x64 cross-compilation | Successful |
| Native Windows v0.4.0 runtime | Pending user testing |

These are development-test results, not a production-readiness claim. The screenshots on this page are from the real application connected to the local Rust engine, captured with synthetic data in its browser development harness. The decorative banner is an illustration, not an application screenshot.

<details>
<summary><strong>Current beta limitations</strong></summary>

- One dataset per session; 500 columns maximum; 128 edits or transformations per active session.
- No native XLSX import, joins, arbitrary SQL console, saved project format or custom validation-rule builder.
- CSV and Parquet export of the full working dataset, not the filtered rows only.
- Automatic quality refresh performs a full scan and can be disabled for large datasets.
- Plotted points and categories may be bounded; pie and donut shares refer to displayed categories.
- Deep pagination, exact counts, quality scans and complex queries may be slow. Hundreds of GB of real-world data have not been validated.
- No production installer, signed release or cross-platform runtime certification yet.

</details>

## Development roadmap

**Implemented in v0.4 beta**

- [x] Local Rust analytical engine and desktop interface
- [x] Spreadsheet editing and non-destructive pipeline
- [x] Data profiling and automatic quality refresh
- [x] Issue-to-cell navigation with highlighting
- [x] Eighteen chart modes with explanations
- [x] Advanced filters and bidirectional chart/table interaction
- [x] Statistical fills, replacement, type conversion and reversible changes

**Planned / under consideration**

- [ ] More data cleaning rules and validation controls
- [ ] Native Excel import and export
- [ ] Saved projects and reusable cleaning pipelines
- [ ] Multi-dataset operations, joins and richer aggregations
- [ ] Larger benchmark datasets and memory/performance testing
- [ ] More complete Windows packaging and cross-platform testing

The roadmap is subject to change as the project evolves.

## About

DataLens is a personal project exploring the intersection of **data science, analytical databases, Rust and desktop software engineering**. The objective is an approachable tool for inspecting and preparing imperfect data while preserving visibility into transformations and their consequences.

**Work in progress. Feedback, issue reports and testing suggestions are welcome once the repository is public.**

---

<p align="center"><strong>DataLens / Inspector</strong> · v0.4.0 Beta · Built with Rust</p>
