# Setup and Installation

## Prerequisites

- **Java 21 JDK** (not JRE). Check with `java -version`.
- **Apache Maven 3.9+**. Check with `mvn -version`.
- **BlueJ 5.x** (Extensions API v3). Check `MyExtension.isCompatible()`
  rejects anything older.
- The BlueJ API jar is committed at `comp3607/lib/bluej.jar` - no
  separate download required.

## Step 1 - Build the extension

From the repository root:

```bash
cd comp3607
mvn clean package
```

This runs the JUnit suite first. If any test fails the build stops and
no JAR is produced, the JAR at `comp3607/target/comp3607-*.jar` only
exists when everything passes.

## Step 2 - Install into BlueJ

Copy the JAR into BlueJ's `extensions` directory:

| Platform | Path |
|----------|------|
| Windows | `C:\Program Files\BlueJ\lib\extensions\` |
| macOS | `/Applications/BlueJ.app/Contents/Resources/Java/extensions/` |
| Linux | `/usr/share/bluej/lib/extensions/` |

Restart BlueJ. Under **Tools -> Preferences -> Extensions** you should see
**Telemetry Extension** listed.

## Step 3 - Use it

1. Open or create any BlueJ project.
2. Edit classes, compile, run - the extension records everything
   silently in the background.
3. Quit BlueJ (use **BlueJ -> Quit**, not the OS window close - BlueJ
   only fires `terminate()` on a clean quit).
4. Open the project folder. Two files appear:

   ```
   <project>/src/files/Session_Data.json
   <project>/src/files/<ProjectName>_<YYYYMMDD_HHMMSS>.pdf
   ```

5. Open the PDF to see the four-page report.

## Step 4 - Verify without launching BlueJ

For marking or regression testing, run the test harness directly:

```bash
cd comp3607
mvn -q compile exec:java -Dexec.mainClass=bluej_extension.App
```

`App.main` builds a sample `SessionModel`, generates a demo PDF in the
current directory, and prints the file path. Useful for verifying the
report layout after a code change without relaunching BlueJ.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Extension does not appear in Preferences | JAR in the wrong folder, or Java version mismatch | Check the folder path above; run `java -version` to confirm Java 21 |
| No PDF appears after quitting | BlueJ was force-killed | Use **BlueJ -> Quit**; also confirm `src/files` exists and is writable |
| PDF generated but charts are blank | Session had zero edits or zero compiles | Expected — empty sessions fall back to "No errors" / zero-point charts |
| `NoClassDefFoundError` for PDFBox / JFreeChart | Maven shade step skipped | `mvn clean package` and use the shaded JAR, not `target/classes` |

## JavaDoc

Generate browsable API documentation from the source:

```bash
cd comp3607
mvn javadoc:javadoc
```

Open `target/site/apidocs/index.html`. Covers every public class, method,
and field in the `bluej_extension` package.