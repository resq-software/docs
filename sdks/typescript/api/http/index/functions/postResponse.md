# Function: postResponse()

Issue an HTTP POST, as [post](../../fetcher/functions/post) does, and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse).

## Example

```ts
const { data, status } = yield* postResponse<User>("/api/users", { name: "Alice" });
// status: 201
```

## Call Signature

> **postResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L85)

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

> **postResponse**\<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L95)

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

> **postResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:102](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L102)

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

> **postResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L109)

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

> **postResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L120)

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

> **postResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L127)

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

> **postResponse**\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L134)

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

> **postResponse**\<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L145)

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

> **postResponse**\<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:152](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L152)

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
