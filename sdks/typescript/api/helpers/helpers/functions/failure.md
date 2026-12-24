# Function: failure()

> **failure**\<`E`\>(`error`): `Failure`\<`E`\>

Defined in: [packages/helpers/src/helpers.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L174)

Wrap an error in a Failure branch. The returned object is frozen
so consumers cannot mutate `success`/`error` after the fact.

## Type Parameters

### E

`E`

## Parameters

### error

`E`

The error value (any type — typically `Error`, but can be
  a plain string, code, or domain-specific type).

## Returns

`Failure`\<`E`\>

`{ success: false, error }` (frozen).
