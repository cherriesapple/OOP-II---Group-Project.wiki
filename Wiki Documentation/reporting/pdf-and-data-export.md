---
type: reporting
title: PDF Reports and Data Export


# PDF Reports and Data Export

## Data export

`JsonExporter` creates a `src/files` directory if absent and writes the complete `SessionModel` as pretty JSON to `Session_Data.json`. This export preserves the model's nested session, event, derived, and activity structure.

## Report aggregation

`ReportDataAggregator` converts the nested session model into a flatter `ReportData` object for the PDF package. It rounds session and idle durations, derives active minutes, copies activity buckets and error totals into ordered maps, and flattens class lifecycle events into report timeline rows.

## Page construction

`PDFReport.generateReport` creates a PDF and renders four physical pages: overview, user activity, compilation outcomes and errors, and project timeline. Each page is a `PageElement` composite containing text, image, or table elements.

`ReportElement` defines the rendering and height contract. `PageElement` walks children in insertion order and advances the PDF y-coordinate by each element's height plus fixed spacing, allowing text, chart, and table implementations to share one page renderer.

## Chart rendering

`ChartElement` uses JFreeChart to generate 500 by 300 PNG byte arrays for activity, compile outcomes, and categorized errors. PDF activity and error charts fall back to zero or "No errors" datasets when no measurements exist, while compile outcomes come directly from successful and failed session counters.
