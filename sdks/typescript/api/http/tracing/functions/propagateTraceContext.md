# Function: propagateTraceContext()

> **propagateTraceContext**(`override`, `callerDisabledWhen`): (`request`) =&gt; `Effect`\<`HttpClientRequest`\>

Defined in: [packages/http/src/tracing.ts:124](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/tracing.ts#L124)

**`Internal`**

Writes `traceparent` and `b3` onto `request` from the current span (the
package's call span), the write Effect's client span would have made, for a
call whose client span is off. It runs in the client's send step, where the
references are what Effect reads, and is gated as Effect gates its own write,
in the same order: nothing is written when the tracer is disabled,
`Tracer.DisablePropagation` is set, the caller's `TracerDisabledWhen` skips
the request, `TracerPropagationEnabled` is `false` or the current span is a
no-op. Like Effect's write, it replaces any `traceparent` or `b3` already set.

When `TracerDisabledWhen` is no longer the attempt's own override, a client
replaced it inside its own send step: Effect then decides (it makes its span
and writes the headers, or skips the request), so nothing is written here.

## Parameters

### override

`DisabledWhen`

The attempt's override, from [skippingEveryRequest](./skippingEveryRequest).

### callerDisabledWhen

`DisabledWhen`

The caller's predicate the override replaced.

## Returns

(`request`) =&gt; `Effect`\<`HttpClientRequest`\>
