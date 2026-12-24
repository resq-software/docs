# Function: collectClassNames()

> **collectClassNames**(`element`): `string`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:542](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L542)

Extracts all className strings from a React element tree (recursively).
Uses an array accumulator to avoid O(n²) string concatenation.

## Parameters

### element

`unknown`

## Returns

`string`
