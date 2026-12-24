# Function: measureNestingDepth()

> **measureNestingDepth**(`element`, `current?`): `number`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:442](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L442)

Measures max nesting depth of a React element tree.
Deep trees cause long style recalculation (Style Writes) and slow
selector matching.

## Parameters

### element

`unknown`

### current?

`number` = `0`

## Returns

`number`
