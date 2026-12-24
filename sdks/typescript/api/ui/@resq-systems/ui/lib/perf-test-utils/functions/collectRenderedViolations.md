# Function: collectRenderedViolations()

> **collectRenderedViolations**(`element`, `componentName`, `budget?`): [`PerfViolation`](../interfaces/PerfViolation)[]

Defined in: [packages/ui/src/lib/perf-test-utils.ts:630](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L630)

Runs all rendered-output checks against a React element tree and returns
violations mapped to performance panel categories. Pass a partial budget
to override defaults.

## Parameters

### element

`unknown`

### componentName

`string`

### budget?

`Partial`\<[`PerfBudget`](../interfaces/PerfBudget)\> = `{}`

## Returns

[`PerfViolation`](../interfaces/PerfViolation)[]
