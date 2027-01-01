<p align="center">
  <img src="datalens-hero.gif" width="100%" alt="DataLens Inspector, v0.4.0 Beta / Work in Progress — See the data. Fix what matters. Animated illustration of charts and records.">
</p>

<p align="center">
  <strong>Explore, clean and visualize messy datasets in a single local-first desktop workspace.</strong>
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#see-it-in-action">Demo</a> · <a href="#architecture">Architecture</a> · <a href="#try-the-beta">Try the beta</a> · <a href="#roadmap">Roadmap</a>
</p>

<p align="center"><a href="datalens-hero.png">Static banner</a></p>

> **v0.4.0 Beta · Work in progress.** DataLens is a personal data science and software engineering project under active development. It is an experimental prototype, not production-ready software.

## Features

<p align="center">
  <img src="datalens-features.png" width="100%" alt="Four rounded feature cards: explore and filter, visualize live, find issues, clean confidently. Cards include real screenshots from DataLens.">
</p>

- **Explore** local CSV, TSV, JSON/JSONL and Parquet files in an editable, typed spreadsheet.
- **Filter** using up to 12 AND/OR conditions and review exact matching-record counts.
- **Visualize** with 18 chart modes, live updates, clear chart explanations and linked chart-to-table selections in 13 supported modes (box plot selection requires grouping).
- **Inspect** missing values, duplicates, malformed dates and emails, range issues, whitespace, placeholder text and statistical outlier candidates.
- **Clean** with previewable statistical fills, find-and-replace, type conversions, duplicate removal and other reversible operations.
- **Preserve** the original input by keeping changes in a local working snapshot, with undo/redo and export to CSV or Parquet.

## See it in action

<p align="center">
  <img src="datalens-tour.gif" width="100%" alt="Animated feature tour of five real DataLens captures: live charts, linked chart selection, filters, highlighted issues and non-destructive cleaning previews.">
</p>

*Animated tour assembled from real application captures connected to the Rust/DuckDB engine. All records shown are synthetic development data.*

### Live charts and linked records

<p align="center">
  <img src="live-charts.png" width="100%" alt="DataLens v0.4.0 product category donut chart and editable spreadsheet, with 75,000 fictional retail records.">
</p>

Change a cell and the chart recalculates. Select a supported chart category and the table displays corresponding records, while the wider chart comparison remains visible.

<details>
<summary><strong>More real screenshots</strong></summary>

### Advanced filtering

<img src="advanced-filters.png" width="100%" alt="Advanced filter builder with multiple conditions.">

<img src="filtered-records.png" width="100%" alt="Chart and table after the combined filter, four records matching.">

### Linked chart selection

<img src="chart-selection.png" width="100%" alt="Selected category and its corresponding spreadsheet records.">

### Issue-to-cell navigation

<img src="issue-inspector.png" width="100%" alt="Quality panel with selected issue and highlighted cell in the spreadsheet.">

### Cleaning preview

<img src="cleaning-preview.png" width="100%" alt="Statistical fill preview displaying affected records and before and after values.">

</details>

## Architecture

<p align="center">
  <img src="datalens-architecture.png" width="100%" alt="React and ECharts communicate through typed Tauri commands with the Rust and DuckDB local analytical core. Files are processed in a disk-backed working snapshot and exported to a new file.">
</p>

DataLens combines a **Rust + DuckDB analytical core**, a **Tauri 2** native desktop shell, and a **React / TypeScript + ECharts** interface. Data is processed locally, with query-backed working revisions that preserve the source. The design aims to handle datasets beyond typical in-memory spreadsheet sizes, but real-world large-scale performance still needs further testing.

## Development & validation

| Validation | v0.4.0 |
| --- | --- |
| Rust integration tests | 9 passed |
| Frontend unit tests | 13 passed |
| Live Rust/browser integration | Passed |
| Synthetic 75,000-row / 33-column test dataset | Tested |
| Windows x64 cross-compilation | Successful |
| Native Windows v0.4.0 runtime validation | Pending |

The 75,000-row test confirmed matching chart and spreadsheet counts under combined filters. The result is not a claim of production-scale throughput. Quality findings are candidates for review, not necessarily actual errors.

## Try the beta

The portable Windows x64 development build requires Windows 10/11 and Microsoft Edge WebView2 Runtime. No Python, Rust or Node.js installation is required to run the compiled application.

A public GitHub release has not been published yet. Once available, extract the complete release ZIP, keep the DLLs beside `DataLens.exe`, and run the executable. This is an unsigned development build, not an installer.

<details>
<summary><strong>Current beta limitations</strong></summary>

- One dataset per session, up to 500 columns and 128 edits/transformations.
- No native Excel/XLSX import, saved projects, joins or custom validation rules yet.
- Cleaning and export affect the entire working dataset, not just filtered rows.
- Some charts bound displayed categories/points; quality scans can be costly.
- Very large and heterogeneous real-world datasets have not yet been validated.

</details>

## Roadmap

**Implemented**

- [x] Rust data engine and desktop Inspector
- [x] Editable spreadsheet, profiling, quality inspection
- [x] Non-destructive cleaning and undo/redo
- [x] 18 chart modes, live explanations and linked interactions
- [x] Advanced filters and smart cleaning previews

**Under consideration**

- [ ] Native Excel import/export
- [ ] Reusable pipelines and saved projects
- [ ] Custom validation rules and multi-dataset operations
- [ ] Larger-scale performance and cross-platform tests
- [ ] Improved release packaging

---

<p align="center">
  <strong>DataLens / Inspector</strong><br>
  <em>A personal Rust and data science project · v0.4.0 Beta / WIP</em>
</p>
