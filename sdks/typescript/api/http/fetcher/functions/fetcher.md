# Function: fetcher()

Effect-based HTTP client with retry, timeout, schema validation,
and structured error handling.

Resolves a relative path against [FetcherOptions.baseUrl](../../types/interfaces/FetcherOptions#baseurl), or by
default against the runtime-detected base URL (`VITE_SITE_URL`, then
`SITE_URL`, falling back to `http://localhost:5173` server-side; no
prefix in the browser). Appends `params` to the URL's query string
(before any fragment, joined with `&` to an existing query), picks the
body encoding (`json` / `text` / `form`) per `options.bodyType`, and
runs the request through `HttpClient` with exponential-backoff retry on
failure.

On 4xx/5xx, timeout, transport, or body-parse failure: fails with
[FetcherError](../../errors/classes/FetcherError). When `options.schema` is supplied and the
response body decodes against it: returns the typed value;
otherwise: fails with [FetcherValidationError](../../errors/classes/FetcherValidationError).

Prefer the verb-specific helpers ([get](./get), [post](./post),
[put](./put), [patch](./patch), [del](./del), [options](./options),
[head](./head)) — they have nicer overloads and avoid you specifying
the method string by hand. Reach for `fetcher` directly only when
the method is dynamic.

Failure is signalled through the `Effect` error channel (a failed
effect), never a resolved error-shaped value. The returned effect is
a cold description: building it performs no I/O and reads nothing
(no environment, globals or `baseUrl` function), and each `runFork`/
`runPromise` resolves and executes an independent request, so the
same effect value may be run concurrently. Cancel by interrupting the
fiber, or with `options.signal`, which fails the call as `aborted` (see
[FetcherOptions.signal](../../types/interfaces/FetcherOptions#signal)). The `timeout` applies per attempt, so
a retried call can outlive a single `timeout` window. As side
effects, a run performs network I/O, reads the runtime environment
and base-URL globals (or calls `options.baseUrl`), and invokes
`options.onError` — possibly more than once, or exactly once per failed
call under `future.terminalOnError` (see [FetcherOptions.onError](../../types/interfaces/FetcherOptions#onerror)).

## Type Param

**T**

Response shape inferred from `options.schema` when
  provided, otherwise `unknown`.

## Param

**input**

URL or path. Absolute (`http(s)://…`) is used
  verbatim; relative paths are joined to the resolved base URL. Under
  `future.strictUrls` an input naming another scheme (`file:`, `data:`, ...)
  fails pre-flight as `scheme-not-allowed`.

## Param

**method**

HTTP verb. Defaults to `"GET"`.

## Param

**options**

[FetcherOptions](../../types/interfaces/FetcherOptions) (retries, timeout, headers,
  schema, abort signal, …).

## Param

**params**

Optional query parameters. Array values are
  serialised as repeated keys.

## Param

**body**

Optional request body for POST/PUT/PATCH. Encoded
  per `options.bodyType` (default `"json"`). Under `future.strictBody` it is
  also sent with DELETE and OPTIONS, refused with GET and HEAD, and `null` is
  sent rather than dropped (see FutureOptions.strictBody).

## Call Signature

> **fetcher**\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L51)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### input

`string`

#### method

`"GET"` \| `undefined`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`T`\>(`input`, `method?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L61)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### input

`string`

#### method?

`"GET"`

#### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`S`\>(`input`, `method`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L71)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### input

`string`

#### method

`"GET"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L82)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`T`\>(`input`, `method`, `options?`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L93)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:101](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L101)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:113](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L113)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RawBody`](../../types/type-aliases/RawBody)

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:125](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L125)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RawBody`](../../types/type-aliases/RawBody)

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:133](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L133)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`RawBody`](../../types/type-aliases/RawBody)

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L145)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:157](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L157)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L165)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### input

`string`

#### method

`"POST"` \| `"PUT"` \| `"PATCH"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:177](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L177)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### input

`string`

#### method

`"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

#### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **fetcher**\<`T`\>(`input`, `method`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/fetcher.ts:187](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/fetcher.ts#L187)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### input

`string`

#### method

`"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

#### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

#### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
