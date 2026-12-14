# tigr-otel documentation

- [Spans](spans.md): tracers, parent and child spans, attributes, events, status, IDs.
- [OTLP encoding](export.md): turning a tracer into protobuf bytes, what those bytes contain, byte helpers.

Everything is imported from `otel`. The module has no dependencies on other Tigr modules.

## Scope

Traces only. There are no metrics, logs, baggage or context propagation, and no exporter that sends data: you get bytes and decide what to do with them.

## Platforms

Verified on Windows x64. Other targets have not been verified.

## Where the code is

The [module map](../MODULE_MAP.md) lists each file and its public names.
