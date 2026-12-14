# Spans

A `Tracer` is created with a service name. `start_span(name)` returns a new `Span`; passing a second span as `parent` makes a child that shares the parent's trace ID and records the parent's span ID.

```tigr
import otel

def main() -> None:
    t: otel.Tracer = otel.Tracer("shop")

    root: otel.Span = t.start_span("GET /cart")
    root.set_attribute("http.method", "GET")
    root.add_event("cache miss")

    child: otel.Span = t.start_span("db-query", root)
    child.set_status(otel.STATUS_ERROR, "timeout")
    child.end()
    root.end()

    print(child.context.trace_id == root.context.trace_id)    # True
    print(child.parent_span_id == root.context.span_id)       # True

    i: int = 0
    while i < root.attr_count():
        print(root.attr_key(i) + "=" + root.attr_val(i))      # http.method=GET
        i += 1
    print(root.event_name(0))                                 # cache miss
    print(child.status_message)                               # timeout

    for name in t.spans():
        print(name)                                           # GET /cart, then db-query

    t.clear()
    print(len(t.spans()))                                     # 0

main()
```

## Span

| Member | Meaning |
|---|---|
| `name` | span name |
| `context.trace_id`, `context.span_id` | 32 and 16 hex characters |
| `parent_span_id` | parent's span ID, `""` for a root span |
| `start_time_ns`, `end_time_ns` | Unix time in nanoseconds; end is 0 until `end()` |
| `status`, `status_message` | `STATUS_UNSET` (0), `STATUS_OK` (1) or `STATUS_ERROR` (2) |
| `set_attribute(key, value)` | adds a string attribute; a repeated key is added again, not replaced |
| `add_event(name, timestamp_ns=0)` | records an event; 0 means now |
| `set_status(status, message="")` | sets status and message |
| `end(end_time_ns=0)` | records the end time; 0 means now |
| `attr_count()`, `attr_key(i)`, `attr_val(i)` | reads attributes |
| `event_count()`, `event_name(i)`, `event_ts(i)` | reads events |

## Tracer

| Member | Meaning |
|---|---|
| `Tracer(service_name)` | a new, empty tracer |
| `start_span(name, parent=None)` | creates and records a span |
| `spans()` | the **names** of the recorded spans, as `list[str]` |
| `clear()` | forgets all recorded spans |

The tracer records a span's name, IDs and start time when the span starts. Later calls on the `Span` change only that object, not the tracer, so keep the `Span` if you need to read them. This also affects [OTLP encoding](export.md#what-the-output-contains).

## IDs and time

`new_trace_id()`, `new_span_id()` and `now_ns()` are also public. The IDs are built from the wall clock and the monotonic clock. They are **not random**: they can be guessed, and uniqueness across processes or machines is not guaranteed.
