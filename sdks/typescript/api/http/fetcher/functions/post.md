# Function: post()

Issue an HTTP POST with a JSON body (or text/form when overridden
via `options.bodyType`). Convenience wrapper around [fetcher](./fetcher).

## Example

```ts
const created = yield* post<User>("/api/users", { name: "Alice" });
```

## Call Signature

> **post**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:306](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L306)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### url

`string`

#### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:316](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L316)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### url

`string`

#### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

#### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:323](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L323)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### url

`string`

#### body

[`RequestBody`](../../types/type-aliases/RequestBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:334](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L334)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### url

`string`

#### body

[`RawBody`](../../types/type-aliases/RawBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:345](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L345)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### url

`string`

#### body

[`RawBody`](../../types/type-aliases/RawBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:352](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L352)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### url

`string`

#### body

[`RawBody`](../../types/type-aliases/RawBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:363](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L363)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### url

`string`

#### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:374](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L374)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### url

`string`

#### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **post**\<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:381](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L381)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### url

`string`

#### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
