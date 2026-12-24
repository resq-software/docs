# Function: putResponse()

Issue an HTTP PUT, as [put](../../fetcher/functions/put) does, and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse).

## Call Signature

> **putResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:177](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L177)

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

> **putResponse**\<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:187](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L187)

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

> **putResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:194](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L194)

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

> **putResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:201](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L201)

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

> **putResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:212](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L212)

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

> **putResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:219](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L219)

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

> **putResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:226](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L226)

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

> **putResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:237](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L237)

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

> **putResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:244](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L244)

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
