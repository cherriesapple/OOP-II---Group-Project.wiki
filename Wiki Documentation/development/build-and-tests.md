---
type: development
title: Build and Tests
description: Describes Maven configuration, Java and BlueJ dependencies, test coverage, packaging, and verification commands.


# Build and Tests

## Build setup

The Maven module is under `comp3607` and targets Java 21. It combines PDFBox, JFreeChart, iText layout, Jackson, BlueJ APIs, JavaFX controls, JUnit Jupiter, and Mockito; BlueJ is resolved from `lib/bluej.jar` because it is a system-scoped dependency.

Maven Compiler Plugin and Surefire run compilation and JUnit tests. Maven JAR Plugin uses `manifest.txt` for packaging metadata, whose main class identifies `bluej_extension.MyExtension`.

## Test coverage

The suite covers activity polling and idle buckets, compile success and failure state, class lifecycle events, package tracking, and invocation tracking. Tests use Mockito for BlueJ event and editor interfaces and JUnit assertions for session-model effects.

## Verification

Run `mvn test` from `comp3607` to execute the unit suite. Run `mvn package` to compile, test, and produce the configured JAR. The tests require Maven dependencies and the repository-local BlueJ jar to resolve.
