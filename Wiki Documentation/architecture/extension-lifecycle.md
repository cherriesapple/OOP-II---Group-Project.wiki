

# Extension Lifecycle

## Responsibility and ownership

`MyExtension` is the BlueJ extension entrypoint. It constructs one shared `SessionModel` and passes it to the package, class, invocation, compile, and activity trackers, so all telemetry sources populate the same session state.

During `startup`, the extension registers its trackers with BlueJ compile, class, package, invocation-finished, and extension-event APIs. This registration is the bridge between BlueJ IDE operations and the extension's in-process telemetry model.

## Startup and shutdown

Startup only registers listeners; collection begins as BlueJ invokes those listeners. The activity listener opens an editor tracker when a class event supplies an editable class, while the compile tracker receives compile lifecycle callbacks.

On `terminate`, the extension stops the activity tracker, asks the compile tracker to populate derived compile fields, marks the session complete, records the shutdown time, and prints a termination message. Shutdown therefore consolidates derived state before the session model is consumed or exported.

## Shared session state

The shared `SessionModel` owns the schema version, completion status, timing, compilation counters, class lifecycle, telemetry events, derived compile data, and editor activity buckets. Trackers mutate this model and do not need to coordinate through separate persistent stores.
