# Function: getResponse()

Issue an HTTP GET, as [get](../../fetcher/functions/get) does, and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse).

## Example

```ts
const { data, headers, status } = yield* getResponse("/api/users", { schema: UserListSchema });
const etag = headers.etag;
```

## Call Signature

> **getResponse**\<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/response-verbs.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L47)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### url

`string`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

## Call Signature

> **getResponse**\<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/response-verbs.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L56)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### url

`string`

#### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

## Call Signature

> **getResponse**\<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/response-verbs.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response-verbs.ts#L62)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### url

`string`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>
