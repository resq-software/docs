# Function: assertRenderedNoTransitionAll()

> **assertRenderedNoTransitionAll**(`classes`, `componentName`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:596](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L596)

Render-time variant of [assertNoTransitionAll](./assertNoTransitionAll). Pass the
concatenated `className` string from a rendered tree (collected
via [collectClassNames](./collectClassNames)).

## Parameters

### classes

`string`

### componentName

`string`

## Returns

`void`

## Throws

When `classes` contains the `transition-all` utility.
