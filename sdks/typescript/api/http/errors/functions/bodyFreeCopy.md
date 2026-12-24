# Function: bodyFreeCopy()

> **bodyFreeCopy**(`error`): [`FetcherError`](../classes/FetcherError)

Defined in: [packages/http/src/errors.ts:393](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L393)

**`Internal`**

A copy of `error`, a `FetcherError` the fetcher did not build (one a custom
client raised, from a nested call made without the flag, say), as a call made
with `future.bodyFreeMessages` would have built it: its message is the one
`toSafeJSON()` reports, a `FetcherError` in its `cause` chain is copied the same
way (a chain that loops back is cut there), and it serialises as its
`toSafeJSON()`. Every other field is kept, `responseData` and `bodyExcerpt`
included; a `cause` that is not a `FetcherError` is kept as it is.

`error` itself is never touched, so a frozen error, or one its owner still
holds, stays as it was.

## Parameters

### error

[`FetcherError`](../classes/FetcherError)

## Returns

[`FetcherError`](../classes/FetcherError)
