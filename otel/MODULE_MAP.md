# otel module map

| Import | File | Description |
|--------|------|-------------|
| `otel` | `__init__.tg` | Re-exports all public symbols |
| `otel._span` | `_span.tg` | Attribute, Event, SpanContext, Span, Tracer; now_ns, new_trace_id, new_span_id |
| `otel._otlp` | `_otlp.tg` | encode_traces_otlp — OTLP protobuf encoding |
| `otel._proto` | `_proto.tg` | Low-level protobuf wire encoding; packed-bytes helpers |

## Public API

### Constants
- `STATUS_UNSET = 0`
- `STATUS_OK = 1`
- `STATUS_ERROR = 2`

### Classes
- `Attribute(key, value)` — string key-value pair
- `Event(name, timestamp_ns, attributes)` — timestamped span event
- `SpanContext(trace_id, span_id)` — 128-bit trace ID + 64-bit span ID (hex strings)
- `Span(name, context, parent_span_id, start_time_ns)` — unit of work
- `Tracer(service_name)` — creates and collects spans

### Functions
- `now_ns() -> int` — current Unix time in nanoseconds
- `new_trace_id() -> str` — 32 random hex chars
- `new_span_id() -> str` — 16 random hex chars
- `encode_traces_otlp(tracer) -> list[int]` — OTLP ExportTraceServiceRequest bytes

### Packed-bytes helpers
- `make_buf(n) -> list[int]` — allocate n-byte packed buffer
- `byte_at(data, i) -> int` — read byte at position i
- `set_byte(data, i, v) -> None` — write byte at position i
