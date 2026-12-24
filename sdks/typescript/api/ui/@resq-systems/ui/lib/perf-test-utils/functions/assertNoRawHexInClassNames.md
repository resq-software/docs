# Function: assertNoRawHexInClassNames()

> **assertNoRawHexInClassNames**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:943](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L943)

Throw when a raw hex colour appears inside a `className` prop.
Hex colours bypass the design-token system; use semantic Tailwind
tokens (`bg-primary`, `text-foreground`, `border-destructive`, …)
instead. Chart files are exempt because Recharts' config takes
raw hex.

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

When a raw hex color appears inside a `className` prop in a
  non-chart `file`.
