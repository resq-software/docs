# Function: track()

> **track**\<`E`\>(`event`, ...`args`): `void`

Defined in: [index.ts:961](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L961)

Emit an event through the shared [analytics](../variables/analytics) singleton. Convenience
wrapper over [Analytics.track](../classes/Analytics#track).

## Type Parameters

### E

`E` *extends* `string`

The event name, narrowed to a registered key when one exists.

## Parameters

### event

`E`

The event name.

### args

...[`TrackArgs`](../type-aliases/TrackArgs)\<`E`\>

The event payload, shaped by [TrackArgs](../type-aliases/TrackArgs).

## Returns

`void`
