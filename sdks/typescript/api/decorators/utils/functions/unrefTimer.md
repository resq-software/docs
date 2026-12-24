# Function: unrefTimer()

> **unrefTimer**(`handle`): `void`

Defined in: [\_utils.ts:293](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L293)

Let the process exit while `handle` is pending, where the runtime supports it
(Node and Bun timers have `unref`; browser timer ids are numbers and need nothing).

## Parameters

### handle

`unknown`

A value returned by `setTimeout`.

## Returns

`void`
