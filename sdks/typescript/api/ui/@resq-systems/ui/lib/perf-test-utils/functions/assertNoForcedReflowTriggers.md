# Function: assertNoForcedReflowTriggers()

> **assertNoForcedReflowTriggers**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:218](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L218)

Throw when `source` reads a layout-triggering DOM property
(`offsetWidth`, `getBoundingClientRect`, `getComputedStyle`, …).
These cause synchronous layout when called after a style write,
destroying frame budget. Batch reads before writes or replace
with `ResizeObserver` / `IntersectionObserver`.

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

When `source` reads a layout-triggering DOM property.
