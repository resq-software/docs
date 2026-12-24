# Function: del()

Issue an HTTP DELETE. Named `del` because `delete` is a reserved
keyword. Convenience wrapper around [fetcher](./fetcher).

A body goes in `options.body`, typed by `options.bodyType` (see
[BodyOptions](../../types/type-aliases/BodyOptions)), and is sent under 4.0's rules whatever
`future.strictBody` says: only `undefined` means "no body", and `null` is sent
as the JSON document `null`.

## Example

```ts
yield* del("/api/sessions", { body: { ids: [1, 2] } });
```

## Call Signature

> **del**\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:608](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L608)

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

> **del**\<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:618](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L618)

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

> **del**\<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:624](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L624)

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
