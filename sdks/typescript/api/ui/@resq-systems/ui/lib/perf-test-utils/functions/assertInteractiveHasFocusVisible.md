# Function: assertInteractiveHasFocusVisible()

> **assertInteractiveHasFocusVisible**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:839](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L839)

Throw when a file declares interactive event handlers
(`onClick`/`onKeyDown`/`onPress`) but does not include any
`focus-visible:*` styling and does not delegate to a primitive
(`Button`, `Pressable`, native `button`/`input`) that brings its
own focus ring.

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

When `source` has interactive handlers but neither a
  `focus-visible:*` class nor a delegated interactive primitive.
