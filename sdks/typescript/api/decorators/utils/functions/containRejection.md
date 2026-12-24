# Function: containRejection()

> **containRejection**(`result`): `void`

Defined in: [\_utils.ts:146](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L146)

Report, rather than leave unhandled, the rejection of a value nobody awaits.
Non-thenables are ignored. Reading `then` may throw; that throw propagates to
the caller (use [runDetached](./runDetached) to contain it as well).

## Parameters

### result

`unknown`

A value that may be a thenable.

## Returns

`void`
