# otel module map

| Import | File | Description |
|--------|------|-------------|
| `otel` | `__init__.tg` | Re-exports all public symbols |
| `otel._span` | `_span.tg` | SpanContext, Span, Tracer; status constants; now_ns, new_trace_id, new_span_id |
| `otel._otlp` | `_otlp.tg` | encode_traces_otlp — OTLP protobuf encoding |
| `otel._proto` | `_proto.tg` | Low-level protobuf wire encoding; packed-bytes helpers |

## Public API

### Constants
- `STATUS_UNSET = 0`
- `STATUS_OK = 1`
- `STATUS_ERROR = 2`

### Classes
- `SpanContext(trace_id, span_id)` — 128-bit trace ID + 64-bit span ID (hex strings)
- `Span(name, context, parent_span_id, start_time_ns)` — unit of work
- `Tracer(service_name)` — creates and collects spans

### Functions
- `now_ns() -> int` — current Unix time in nanoseconds
- `new_trace_id() -> str` — 32 hex chars derived from the clock (not random)
- `new_span_id() -> str` — 16 hex chars derived from the clock (not random)
- `encode_traces_otlp(tracer) -> list[int]` — OTLP ExportTraceServiceRequest bytes

### Encoding helpers
- `put_varint(out, v) -> None` — append a base-128 varint
- `hex_to_bytes(s) -> list[int]` — decode hex
- `utf8_encode(s) -> list[int]` — UTF-8 bytes of a string

### Packed-bytes helpers
- `make_buf(n) -> list[int]` — allocate n-byte packed buffer
- `byte_at(data, i) -> int` — read byte at position i
- `set_byte(data, i, v) -> None` — write byte at position i
