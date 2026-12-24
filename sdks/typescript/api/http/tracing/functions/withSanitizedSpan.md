# Function: withSanitizedSpan()

> **withSanitizedSpan**(`name`, `options`): \<`A`, `E`, `R`\>(`eff`) =&gt; `Effect`\<`A`, `E`, `Exclude`\<`R`, `ParentSpan`\>\>

Defined in: [packages/http/src/tracing.ts:197](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/tracing.ts#L197)

**`Internal`**

Runs `eff` in a span named `name` whose exit holds nothing from the response,
while the returned effect still succeeds or fails with the real outcome.

The span ends with no value on success, so a decoded body never reaches a
tracer. Any failure other than an interruption, defects included, ends it with
a body-free SpanFailure. An interruption is recorded as one. The real
outcome is held in a closure for this run only and replayed after the span.

## Parameters

### name

`string`

### options

`SpanOptionsNoTrace`

## Returns

\<`A`, `E`, `R`\>(`eff`) =&gt; `Effect`\<`A`, `E`, `Exclude`\<`R`, `ParentSpan`\>\>
