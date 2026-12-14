# OTLP encoding

`encode_traces_otlp(tracer)` returns an `ExportTraceServiceRequest` protobuf message as a `list[int]`, one byte (0 to 255) per element. The module does not send or save it.

```tigr
import otel

def main() -> None:
    t: otel.Tracer = otel.Tracer("shop")
    s: otel.Span = t.start_span("checkout")
    s.end()

    data: list[int] = otel.encode_traces_otlp(t)
    print(data[0])          # 10: field 1, length-delimited
    print(len(data) > 0)    # True

main()
```

Encoding does not clear the tracer. Call `t.clear()` if the next batch should not repeat these spans.

## What the output contains

| Data | In the output |
|---|---|
| `service.name` resource attribute | yes |
| trace ID, span ID, parent span ID, name | yes |
| start time | yes, but as field 6 |
| end time | **no** |
| status and status message | **no** |
| attributes and events | **no** |

These are known limitations of the current version:

- **Start time has the wrong field number.** It is written as field 6. In [`trace.proto`](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/trace/v1/trace.proto), field 6 is `kind` and the start time is field 7, so a standard decoder does not see the start time.
- **Changes made after `start_span` are lost.** The encoder reads the tracer's copy of each span, which `Span.end()` and `Span.set_status()` do not update. The encoder has code for end time (written as field 7, where the schema puts it in field 8) and status, but it never runs.
- **Attributes and events are not encoded at all.**

The tests check only that the output is non-empty and starts with the right tag. It has not been tested against a collector.

## Byte helpers

`otel` also exports the helpers used for encoding:

| Function | Does |
|---|---|
| `put_varint(out, v)` | appends `v` (0 or more) to `out` as a base-128 varint |
| `utf8_encode(s)` | the UTF-8 bytes of a string |
| `hex_to_bytes(s)` | decodes hex pairs; a non-hex character counts as 0 and an odd last character is ignored |
| `make_buf(n)` | a zeroed buffer for `n` bytes, packed 8 to an `int` |
| `byte_at(data, i)`, `set_byte(data, i, v)` | read and write byte `i` of a packed buffer |

`encode_traces_otlp` returns a plain byte list, not a packed buffer: do not use `byte_at` on its result.

```tigr
import otel

def main() -> None:
    out: list[int] = []
    otel.put_varint(out, 300)
    print(out)                               # [172, 2]
    print(otel.utf8_encode("A"))             # [65]
    print(otel.hex_to_bytes("0aff"))         # [10, 255]

    buf: list[int] = otel.make_buf(9)
    otel.set_byte(buf, 8, 255)
    print(otel.byte_at(buf, 8))              # 255

main()
```

With `daomai run --strict`, version 0.2.7 rejects a program that calls `make_buf` (error `E0406`). Run without `--strict`, or build it.
