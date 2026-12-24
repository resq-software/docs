# Function: hasBlockingViolations()

> **hasBlockingViolations**(`violations`): `boolean`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:743](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L743)

Returns true if any violation in the list is severity: "error".
Use as the gate for CI pass/fail.

## Parameters

### violations

[`PerfViolation`](../interfaces/PerfViolation)[]

## Returns

`boolean`
