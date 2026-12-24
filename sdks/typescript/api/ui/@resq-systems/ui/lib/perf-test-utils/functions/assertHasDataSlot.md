# Function: assertHasDataSlot()

> **assertHasDataSlot**(`element`, `componentName`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:580](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L580)

Throw when the rendered React element is missing a `data-slot`
attribute. The design system uses `data-slot` as the stable hook
for Performance API Element Timing instrumentation; without it,
field RUM can't time the component.

## Parameters

### element

`unknown`

### componentName

`string`

## Returns

`void`

## Throws

When `element` is not a React-like element or its root has
  no `data-slot` prop.
