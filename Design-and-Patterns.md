# Design and Patterns

## Class diagram

```mermaid
classDiagram
    class Extension { <<interface>> }
    class MyExtension {
        -SessionModel session
        -CompileTracker compileTracker
        -ClassTracker classTracker
        -PackageTracker packageTracker
        -InvocationTracker invocationTracker
        -ActivityListener activityListener
    }

    class SessionModel {
        +SessionData sessionData
        +List~ClassLifecycleEvent~ classLifecycle
        +List~TelemetryEvent~ events
        +Derived derived
    }

    class CompileListener { <<interface>> }
    class ClassListener { <<interface>> }
    class PackageListener { <<interface>> }
    class InvocationFinishedListener { <<interface>> }
    class ExtensionEventListener { <<interface>> }

    class CompileTracker
    class ClassTracker
    class PackageTracker
    class InvocationTracker
    class ActivityListener

    class ReportElement { <<interface>> +render() +getHeight() }
    class TextElement
    class ImageElement
    class TableElement
    class PageElement

    class PDFReport
    class ChartElement
    class ReportDataAggregator
    class JsonExporter

    Extension <|-- MyExtension
    CompileListener <|.. CompileTracker
    ClassListener <|.. ClassTracker
    PackageListener <|.. PackageTracker
    InvocationFinishedListener <|.. InvocationTracker
    ExtensionEventListener <|.. ActivityListener

    ReportElement <|.. TextElement
    ReportElement <|.. ImageElement
    ReportElement <|.. TableElement
    ReportElement <|.. PageElement
    PageElement o-- ReportElement

    MyExtension --> SessionModel
    CompileTracker --> SessionModel
    ClassTracker --> SessionModel
    PackageTracker --> SessionModel
    InvocationTracker --> SessionModel
    ActivityListener --> SessionModel

    PDFReport --> ReportElement
    PDFReport --> ReportDataAggregator
    PDFReport --> ChartElement
    PDFReport --> SessionModel
```

## Design patterns

### 1. Composite — `ReportElement` / `PageElement`

The report is built as a tree of `ReportElement` objects. Leaves are
`TextElement`, `ImageElement` and `TableElement`; the composite is
`PageElement`, which contains a `List<ReportElement>` and renders each child
in turn.

- **Where applied**: `ReportElement.java` (interface),
  `PageElement.java` (composite),
  `TextElement.java`, `ImageElement.java`, `TableElement.java` (leaves)
- **Benefit**: `PDFReport` builds a page by simply calling `addElement(...)`
  without knowing what kind of element it is; adding a new element type
  (e.g. a chart with caption, or a bullet list) requires no change to
  `PageElement` or `PDFReport`. See `PageElement.render()` which iterates
  children and advances the y-coordinate uniformly.

### 2. Observer — BlueJ listener interfaces

Every tracker implements one of BlueJ's listener interfaces
(`CompileListener`, `ClassListener`, `PackageListener`,
`InvocationFinishedListener`, `ExtensionEventListener`) and is registered
with the `BlueJ` context in `MyExtension.startup()`.

- **Where applied**: `MyExtension.startup()` registers each tracker;
  `CompileTracker.compileStarted/compileSucceeded/compileFailed`,
  `ClassTracker.classStateChanged`, and the other callback methods are
  the observer callbacks.
- **Benefit**: The extension does not poll BlueJ. New telemetry sources can
  be added by writing another listener and registering it, without modifying
  any existing tracker.

### 3. Factory Method — `ChartElement`

The four static methods in `ChartElement` (`generateErrorChart`,
`generateActivityChart`, `generateCompileOutcomeChart`,
`generateErrorFrequencyChart`) each return a `byte[]` containing a PNG,
hiding the JFreeChart dataset setup and rendering from the caller.

- **Where applied**: `ChartElement.java`; called from `PDFReport.buildActivityPage()`
  and `PDFReport.buildCompilationPage()`
- **Benefit**: `PDFReport` never touches JFreeChart types directly — swapping
  the chart library later would only change `ChartElement`.

## SOLID principles

| Principle | Applied where |
|-----------|---------------|
| **S**ingle Responsibility | Each tracker owns one event source. `ReportDataAggregator` only aggregates; `PDFReport` only builds layout; `JsonExporter` only serialises. |
| **O**pen/Closed | New `ReportElement` types (e.g. `BulletListElement`) can be added without touching `PageElement` or `PDFReport`. |
| **L**iskov Substitution | Any `ReportElement` implementation can be added to a `PageElement` — the page only calls `render()` and `getHeight()`. |
| **I**nterface Segregation | Trackers implement only the specific BlueJ listener they need (`CompileListener`, `ClassListener`, etc.) — no fat interface with unused methods. |
| **D**ependency Inversion | `PDFReport` depends on the `ReportElement` abstraction, not on `TextElement`/`ImageElement`/`TableElement` directly. `ReportDataAggregator` hides `SessionModel`'s nested shape from the report layer. |

## Data flow

```
BlueJ events
   │
   ▼  (Observer)
Trackers ─────► SessionModel (shared)
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
JsonExporter   ReportDataAggregator  (kept intact)
   │                  │
   ▼                  ▼
Session_Data.json   ReportData ──► PDFReport ──► PageElement tree ──► PDF
                                        │
                                        ▼
                                   ChartElement (JFreeChart PNGs)
```