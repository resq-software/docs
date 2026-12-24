# Function: requestResponse()

Issue a request as [request](../../request/functions/request) does, and resolve to the
[FetcherResponse](../../types/interfaces/FetcherResponse): its `data`, `status`, `headers`, URLs, `attempts` and
duration. A `HEAD` call resolves with no data (`undefined`), as
`headResponse()` does; `request()` resolves it to `null`, as `head()` does.

## Example

```ts
const { data, headers } = yield* requestResponse<Page>({ url: "/api/items", params: { page: 2 } });
```

## Call Signature

> **requestResponse**(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

Defined in: [packages/http/src/request.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L97)

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`unknown`\> & `object`

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

## Call Signature

> **requestResponse**\<`R`, `_Mode`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

Defined in: [packages/http/src/request.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L101)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

## Call Signature

> **requestResponse**\<`T`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

Defined in: [packages/http/src/request.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L108)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`T`\>

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

## Call Signature

> **requestResponse**\<`S`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

Defined in: [packages/http/src/request.ts:110](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L110)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`Type`\<`S`\>\> & `object`

### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>
