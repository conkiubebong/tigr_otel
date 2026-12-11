# tigr-otel

OpenTelemetry for Tigr: create and export spans/traces, OTLP protobuf wire encoding.

Port of [opentelemetry-rust](https://github.com/open-telemetry/opentelemetry-rust) (Apache-2.0).

**Scope v0.1.0**: traces only — spans, attributes, events, in-memory export, OTLP protobuf encoding.
No metrics, no logs, no baggage propagation.

## Usage

```tigr
import otel

t: otel.Tracer = otel.Tracer("my-service")

root: otel.Span = t.start_span("operation")
root.set_attribute("http.method", "GET")
root.add_event("started processing")

child: otel.Span = t.start_span("db-query", root)
child.set_status(otel.STATUS_OK)
child.end()

root.end()

# Export as OTLP protobuf bytes
proto_bytes: list[int] = otel.encode_traces_otlp(t)
```

## Install

```
daomai install tigr-otel
```

## License

Apache-2.0. See `otel/LICENSE-APACHE`.
Upstream attribution: `otel/LICENSE-UPSTREAM`.
