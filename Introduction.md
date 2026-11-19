# Introduction

## Team

| Member | Student ID | Primary role | Code ownership |
|--------|-----------|--------------|----------------|
| Zuri Boucaud | 816044045 | Telemetry capture | `CompileTracker`, `ClassTracker`, `PackageTracker`, `InvocationTracker` |
| Shurona Jackson | 816039853 | Editor activity + tests | `ActivityListener`, `ActivityTracker`, JUnit suites, `ConsoleSummary` |
| Malik Blackman | 816045522 | Reporting and integration | `PDFReport`, `ChartElement`, `ReportElement` family, `ReportDataAggregator`, `MyExtension` |

All three members contributed to design discussions, code review, and the
demo video. Individual contributions in detail are recorded in the peer
review forms submitted on myeLearning.

## Project scope

The extension listens to BlueJ's extension API and writes two files at the
end of each session:

1. `src/files/Session_Data.json`, a structured, time-stamped record of
   everything that happened
2. `src/files/<project>_<timestamp>.pdf` , a four-page human-readable report

Both files are placed relative to the BlueJ project folder so a marker can
find them alongside the student's source.

### In scope

- **Project/class lifecycle** , creation, rename, deletion, and state
  changes are logged with timestamps. Project settings changes are
  deliberately ignored (they don't reflect coding behaviour).
- **Editor activity** , text-length and caret changes are polled every
  500 ms and used to derive typing bursts. Gaps of 180 s or more count as
  idle time and are excluded from active minutes. Mouse movement is ignored
  — it adds noise without adding signal.
- **Compilation** , every compile attempt is logged with its success or
  failure, the interval since the previous compile, and per-error records
  containing category, message, and line number.
- **Execution** — each program run is classified as normal exit, exception
  exit, user-terminated, or unknown.
- **Package lifecycle** , project open and close events are recorded.

### Out of scope

- Mouse, scroll, and window-resize events
- Project settings changes
- Multi-user or networked sessions
- Real-time dashboards (reporting is file-based at session end)

## Purpose

The intent is to give a marker, or the student themselves, evidence of
how a submission was produced, not just the final code. Two students with
identical submissions can have very different learning journeys: one
compiled successfully on the first try, another iterated through eleven
failed compiles. The report makes that visible.

The JSON is the machine-readable source; the PDF is the summary view. Both
are generated from the same `SessionModel`, so they always agree.