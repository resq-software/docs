# Function: options()

Issue an HTTP OPTIONS. Used for CORS pre-flight discovery and
server-supported-method probes. Convenience wrapper around
[fetcher](./fetcher).

A body goes in `options.body`, typed and sent as [del](./del) sends one.

## Call Signature

> **options**\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:656](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L656)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### url

`string`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & BodyOptions & \{ readonly responseType: R; readonly schema?: undefined; \}

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **options**\<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:666](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L666)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### url

`string`

#### options?

FetcherOptions\<T\> & BodyOptions

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **options**\<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:672](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L672)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### url

`string`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & BodyOptions & \{ schema: S; \}

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
