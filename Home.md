# Welcome to the OOP-II---Group-Project wiki!
# COMP3607 Telemetry Extension

Collaborators:

| Member | Student ID | Primary role | Contribution |
|--------|-----------|--------------|----------------|
| Zuri Boucaud | 816044045 | Telemetry capture | `CompileTracker`, `ClassTracker`, `PackageTracker`, `InvocationTracker` |
| Shurona Jackson | 816039853 | Editor activity + tests | `ActivityListener`, `ActivityTracker`, JUnit suites, `ConsoleSummary` |
| Malik Blackman | 816045522 | Reporting and integration | `PDFReport`, `ChartElement`, `ReportElement` family, `ReportDataAggregator`, `MyExtension` |

Quick start guide - [Quickstart](quickstart)

A BlueJ extension that records how a student interacts with the IDE while
completing introductory Java coursework and produces two artefacts at the
end of every session: a structured `Session_Data.json` export and a
four-page PDF report.

## What it captures

- **Class lifecycle** — creation, modification, rename, removal
- **Editor activity** — edit signals every 500 ms, idle gaps ≥180 s
- **Compilation events** — success/failure, per-error category, line number
- **Execution events** — normal exit, exception exit, user termination
- **Package lifecycle** — project open/close

## Start here

- **[Introduction](Introduction)** — team, roles, project scope
- **[Setup and Installation](Setup-and-Installation)** — install into BlueJ in three steps
- **[Design and Patterns](Design-and-Patterns)** — class diagram, patterns, SOLID analysis

# Directory

## Telemetry
- [Class and Invocation Telemetry](class-and-invocation-telemetry)
- [Compilation Telemetry](compilation-telemetry)
- [Editor Activity Tracking](editor-activity-tracking)

## Reporting
- [PDF Reports and Data Export](pdf-reports-and-data-export)

## Development
- [Build and Tests](build-and-tests)

## Architecture
- [Session Model](session-model)
- [Extension Lifecycle](extension-lifecycle)


