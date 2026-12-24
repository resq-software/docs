# Type Alias: ResponseEffect\<T\>

> **ResponseEffect**\<`T`\> = `Effect.Effect`\<[`FetcherResponse`](../../types/interfaces/FetcherResponse)\<`T`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient.HttpClient`\>

Defined in: [packages/http/src/run-fetch.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/run-fetch.ts#L60)

What every call resolves to before a plain verb maps it to its data.

## Type Parameters

### T

`T`
