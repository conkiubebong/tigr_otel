# tigr_otel

OpenTelemetry traces for Tigr: create spans and encode them as OTLP protobuf bytes. A port of [opentelemetry-rust](https://github.com/open-telemetry/opentelemetry-rust). Verified on Windows x64.

Traces only: no metrics, logs or propagation, and nothing is sent over the network.

**The encoded bytes are not yet usable with a collector as intended:** the start time is written under the wrong field number, and end time, status, attributes and events are left out. See [OTLP encoding](otel/docs/export.md#what-the-output-contains).

## Install

```
daomai install tigr_otel
```

## Quick start

```tigr
import otel

def main() -> None:
    t: otel.Tracer = otel.Tracer("my-service")

    root: otel.Span = t.start_span("operation")
    child: otel.Span = t.start_span("db-query", root)
    child.end()
    root.end()

    data: list[int] = otel.encode_traces_otlp(t)
    print(len(data) > 0)    # True

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `otel` | `Tracer`, `Span`, `SpanContext`, status constants, ID and time helpers | [Spans](otel/docs/spans.md) |
| `otel` | `encode_traces_otlp` and the byte helpers | [OTLP encoding](otel/docs/export.md) |

Full index: [otel/docs/README.md](otel/docs/README.md).

## License

Apache-2.0, see [LICENSE-APACHE](otel/LICENSE-APACHE). Upstream attribution: [LICENSE-UPSTREAM](otel/LICENSE-UPSTREAM).
