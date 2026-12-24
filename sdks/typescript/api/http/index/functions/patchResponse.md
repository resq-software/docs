# Function: patchResponse()

Issue an HTTP PATCH, as [patch](../../fetcher/functions/patch) does, and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse).

## Call Signature

> **patchResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:263](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L263)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

## Call Signature

> **patchResponse**\<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:273](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L273)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

## Call Signature

> **patchResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:280](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L280)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

## Call Signature

> **patchResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:287](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L287)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

## Call Signature

> **patchResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:298](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L298)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

## Call Signature

> **patchResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:305](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L305)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

## Call Signature

> **patchResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:312](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L312)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

## Call Signature

> **patchResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:323](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L323)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

## Call Signature

> **patchResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:330](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L330)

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

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>
