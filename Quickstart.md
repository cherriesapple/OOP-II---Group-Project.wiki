


## Repository purpose

This project is a Java BlueJ extension named `Telemetry Extension`. It registers listeners for BlueJ compile, class, package, invocation, and editor events, stores collected values in a shared session model, exports JSON, and generates a four-page PDF report.

The Maven module is `comp3607`. It requires Java 21 and depends on the repository-local `comp3607/lib/bluej.jar` BlueJ API.

## Build and test

From `comp3607`, run:

- `mvn test` to compile and execute JUnit tests.
- `mvn package` to test and package the extension JAR.

The suite uses JUnit Jupiter and Mockito to test activity, compile, class, package, and invocation tracking.

## Documentation map

- Start with [Extension Lifecycle](extension-lifecycle) to follow startup, listener registration, and shutdown.
- Read [Session Data Model](session-data-model) before changing the exported JSON or report data contract.
- Use [Compilation Telemetry](compilation-telemetry), [Editor Activity Tracking](editor-activity-tracking), and [Class and Invocation Telemetry](class-and-invocation-telemetry) for event capture behavior.
- Use [PDF Reports and Data Export](pdf-reports-and-data-export) for output generation.
- Use [Build and Tests](build-and-tests) for Maven and verification details.
