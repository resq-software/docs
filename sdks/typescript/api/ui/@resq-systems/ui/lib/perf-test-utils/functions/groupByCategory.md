# Function: groupByCategory()

> **groupByCategory**(`violations`): `Record`\<[`PerfViolation`](../interfaces/PerfViolation)\[`"category"`\], [`PerfViolation`](../interfaces/PerfViolation)[]\>

Defined in: [packages/ui/src/lib/perf-test-utils.ts:751](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L751)

Groups violations by category for structured reporting that mirrors the
Storybook Performance panel layout.

## Parameters

### violations

[`PerfViolation`](../interfaces/PerfViolation)[]

## Returns

`Record`\<[`PerfViolation`](../interfaces/PerfViolation)\[`"category"`\], [`PerfViolation`](../interfaces/PerfViolation)[]\>
