# Function: asBodyFree()

> **asBodyFree**\<`E`\>(`error`): `E`

Defined in: [packages/http/src/errors.ts:367](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L367)

**`Internal`**

Makes `error` serialise as its `toSafeJSON()`, as every error does in 4.0,
for a call made with `future.bodyFreeMessages`. The `toJSON` it adds is an own
property that is not enumerable, so it is no field of the error: `Object.keys`
and spreads leave it out. Called on an error the fetcher has just built,
before anything else can see it. Calling it again changes nothing.

## Type Parameters

### E

`E` *extends* [`FetcherError`](../classes/FetcherError) \| [`FetcherValidationError`](../classes/FetcherValidationError)

## Parameters

### error

`E`

## Returns

`E`

`error`, for chaining.
