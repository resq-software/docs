# Type Alias: FlushScheduler

> **FlushScheduler** = (`flush`) =&gt; () =&gt; `void`

Defined in: [coalesce.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/coalesce.ts#L47)

Schedules a flush and returns a function that cancels it. Injected so tests
and non-browser hosts do not depend on `requestAnimationFrame`.

## Parameters

### flush

() =&gt; `void`

## Returns

() =&gt; `void`
