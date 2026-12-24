# Function: dataOf()

> **dataOf**\<`T`\>(`response`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/run-fetch.ts:392](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/run-fetch.ts#L392)

**`Internal`**

The data of a call's response: what `fetcher()` and the plain verbs resolve to.

## Type Parameters

### T

`T`

## Parameters

### response

[`ResponseEffect`](../type-aliases/ResponseEffect)\<`T`\>

## Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
