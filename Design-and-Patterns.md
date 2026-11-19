# Design and Patterns

## Overall architecture

```
┌──────────────────────────────────────────────────────────────┐
│  BlueJ IDE                                                    │
│  (fires CompileEvent, ClassEvent, PackageEvent, etc.)        │
└────────────────────────┬─────────────────────────────────────┘
                         │ Observer callbacks
                         ▼
┌──────────────────────────────────────────────────────────────┐
│  MyExtension  (registers listeners in startup())              │
└────────────────────────┬─────────────────────────────────────┘
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼
  CompileTracker   ClassTracker     PackageTracker
  InvocationTracker ActivityListener
                         │
                         ▼
              ┌──────────────────────┐
              │   SessionModel        │  shared mutable state
              │   + Jackson annotations│
              └──────────┬───────────┘
                         │
       ┌─────────────────┴─────────────────┐
       ▼                                   ▼
  JsonExporter                    ReportDataAggregator
       │                                   │
       ▼                                   ▼
  Session_Data.json                 ReportData
                                           │
                                           ▼
                                      PDFReport
                                           │
                                  ┌────────┴────────┐
                                  ▼                 ▼
                             ChartElement      PageElement tree
                             (JFreeChart)      (Composite)
                                                       │
                                                       ▼
                                                      PDF
```

## Class diagram

```mermaid
classDiagram
    class Extension { <<abstract>> }
    class MyExtension {
        -SessionModel session
        -CompileTracker compileTracker
        -ClassTracker classTracker
        -PackageTracker packageTracker
        -InvocationTracker invocationTracker
        -ActivityListener activityListener
        +startup(BlueJ)
        +terminate()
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
    class ActivityTracker

    class ReportElement { <<interface>> +render() +getHeight() }
    class TextElement
    class ImageElement
    class TableElement
    class PageElement

    class PDFReport
    class ChartElement
    class ReportDataAggregator
    class ReportData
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
    ActivityListener --> ActivityTracker
    ActivityTracker --> SessionModel

    PDFReport --> ReportElement
    PDFReport --> ReportDataAggregator
    PDFReport --> ChartElement
    PDFReport --> SessionModel
    ReportDataAggregator --> ReportData
```

## Design patterns

### 1. Composite — `ReportElement` hierarchy

**Where applied:** `ReportElement.java` (interface), `PageElement.java`
(composite), `TextElement.java`, `ImageElement.java`, `TableElement.java`
(leaves).

**How it works:** `PDFReport.buildActivityPage()` builds a page by
constructing a `PageElement` and calling `addElement(...)` with text,
image, and table objects. The page doesn't know or care what kind of
child it's holding — it just calls `render()` and `getHeight()` on each.

```java
// PDFReport.java — the client treats everything uniformly
PageElement page = new PageElement();
page.addElement(new TextElement("2. User Activity Over Session", 16, true));
page.addElement(new ImageElement(img, chartW, 220));
page.addElement(new TextElement("Summary", 13, true));
```

```java
// PageElement.java — the composite
for (ReportElement element : elements) {
    element.render(stream, currentY);
    currentY -= element.getHeight() + 10;
}
```

**Benefit:** Adding a `BulletListElement` later requires no change to
`PageElement` or `PDFReport`. This is exactly what the Open/Closed
Principle demands, and it's what makes the report layer extensible
without touching the existing layout code.

### 2. Observer — BlueJ listener interfaces

**Where applied:** `MyExtension.startup()` registers five listeners;
each tracker implements exactly one listener interface and reacts to
its callbacks.

```java
// MyExtension.java — registration
bluej.addCompileListener(compileTracker);
bluej.addClassListener(classTracker);
bluej.addPackageListener(packageTracker);
bluej.addInvocationFinishedListener(invocationTracker);
bluej.addExtensionEventListener(activityListener);
```

```java
// CompileTracker.java — the observer callback
@Override
public void compileSucceeded(CompileEvent event) {
    numCompiles++;
    numSuccessfulCompiles++;
    // ...
    addTelEvent("COMPILE", data);
}
```

**Benefit:** BlueJ never needs to know what our extension does with its
events. We don't poll for state; we get pushed events only when things
actually change. Adding a new telemetry source (e.g. a
`DebuggerListener` in a future BlueJ version) means writing one new
class and one new registration line.

### 3. Template Method — `Extension` lifecycle

**Where applied:** `MyExtension extends Extension` (BlueJ's abstract
class). `Extension` defines the lifecycle slots — `startup(BlueJ)`,
`terminate()`, `isCompatible()`, `getVersion()` — and `MyExtension`
fills in the details.

```java
// MyExtension.java — overrides the template hooks
@Override public void startup(BlueJ bluej) { /* register listeners */ }
@Override public void terminate() { /* flush session state */ }
@Override public boolean isCompatible() { return getExtensionsAPIVersionMajor() >= 3; }
```

**Benefit:** BlueJ calls these methods at well-defined moments without
the extension having to hook into lifecycle internals. It also gives us
a natural place to do the "flush on shutdown" step — `terminate()` — so
we know the session model is complete before exporting.

### Bonus — Factory Method in `ChartElement`

`ChartElement.generateActivityChart(SessionModel)`,
`generateCompileOutcomeChart(SessionModel)`, and
`generateErrorFrequencyChart(SessionModel)` are static factory methods
that hide the JFreeChart dataset construction behind a `byte[]` return.

**Benefit:** `PDFReport` never imports a single JFreeChart class. If we
swap to a different charting library later, only `ChartElement` changes.

## SOLID principles

| Principle | Applied where | Code reference |
|-----------|---------------|----------------|
| **Single Responsibility** | Each tracker owns one event source; `ReportDataAggregator` only aggregates; `PDFReport` only lays out pages; `JsonExporter` only serialises. | `CompileTracker.java`, `ReportDataAggregator.java`, `JsonExporter.java` |
| **Open/Closed** | New `ReportElement` types can be added without modifying `PageElement` or `PDFReport`. | `ReportElement.java`, `PageElement.render()` |
| **Liskov Substitution** | Any `ReportElement` implementation slots into any `PageElement` — the page only calls `render()` and `getHeight()`. | `PageElement.addElement(ReportElement)` |
| **Interface Segregation** | Trackers implement only the specific BlueJ listener they need (`CompileListener`, `ClassListener`, etc.), not a fat interface. | All `*Tracker.java` files |
| **Dependency Inversion** | `PDFReport` depends on `ReportElement`, `ReportData`, and `ChartElement` abstractions — never on concrete PDFBox element types. | `PDFReport.buildActivityPage()` |

## Why these choices

The most important architectural decision was **separating the
`SessionModel` from the report layer**. Trackers write to the model;
`ReportDataAggregator` flattens it; `PDFReport` consumes the flat data.
This means:

- The aggregator has no PDFBox dependency, so it can be unit-tested
  independently (which is what most of the coverage on
  [Testing](Testing) comes from)
- A second export format (CSV, HTML) could reuse `ReportData` with no
  changes to the tracker or session layer
- The report can be regenerated from a stored `SessionModel` without
  replaying the session — useful for the test harness

The second key decision was **using the Composite pattern for pages**.
A naive implementation would have `PDFReport` know about every element
type and manually position each one. The composite makes the layout
logic one loop, and adding a new element is a new class, not a new
`PDFReport` method.