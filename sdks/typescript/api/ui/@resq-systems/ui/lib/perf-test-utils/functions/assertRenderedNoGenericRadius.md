# Function: assertRenderedNoGenericRadius()

> **assertRenderedNoGenericRadius**(`classes`, `componentName`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:611](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L611)

Render-time variant of [assertNoGenericRadius](./assertNoGenericRadius). Pass the
concatenated `className` string from a rendered tree.

## Parameters

### classes

`string`

### componentName

`string`

## Returns

`void`

## Throws

When `classes` contains a generic radius utility.
