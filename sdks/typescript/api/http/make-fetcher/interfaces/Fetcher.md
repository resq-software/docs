# Interface: Fetcher

Defined in: [packages/http/src/make-fetcher.ts:52](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L52)

The verbs of a [makeFetcher](../functions/makeFetcher) client. Each takes what the package's verb
of the same name takes and resolves to what it resolves to, with the client's
defaults merged into its options.

## Properties

### del

> `readonly` **del**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L58)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & BodyOptions & \{ readonly responseType: R; readonly schema?: undefined; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

FetcherOptions\<T\> & BodyOptions

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & BodyOptions & \{ schema: S; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### delResponse

> `readonly` **delResponse**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L65)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & BodyOptions & \{ readonly responseType: R; readonly schema?: undefined; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

FetcherOptions\<T\> & BodyOptions

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & BodyOptions & \{ schema: S; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### fetcher

> `readonly` **fetcher**: \{\<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`input`, `method?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`input`, `method`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`input`, `method`, `options?`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`input`, `method`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:53](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L53)

#### Call Signature

> \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### input

`string`

###### method

`"GET"` \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`input`, `method?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### input

`string`

###### method?

`"GET"`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`input`, `method`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### input

`string`

###### method

`"GET"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`input`, `method`, `options?`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RawBody`](../../types/type-aliases/RawBody)

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RawBody`](../../types/type-aliases/RawBody)

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`RawBody`](../../types/type-aliases/RawBody)

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`input`, `method`, `options`, `params?`, `body?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### input

`string`

###### method

`"POST"` \| `"PUT"` \| `"PATCH"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

###### body?

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`input`, `method`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### input

`string`

###### method

`"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`input`, `method`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### input

`string`

###### method

`"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### get

> `readonly` **get**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L54)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### getResponse

> `readonly` **getResponse**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:61](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L61)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### head

> `readonly` **head**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L60)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### headResponse

> `readonly` **headResponse**: (`url`, `options`, `params?`) =&gt; [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

Defined in: [packages/http/src/make-fetcher.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L67)

Issue an HTTP HEAD and resolve to the [FetcherResponse](../../types/interfaces/FetcherResponse) with no data: its
`status`, `headers` (`Content-Length`, `ETag`, ...), URLs and attempts. A
non-2xx status fails with a FetcherError, as [head](#head) does. A `HEAD`
has no body, so it takes no `schema`.

#### Parameters

##### url

`string`

##### options?

`Omit`\<[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`unknown`\>, `"schema"`\> = `{}`

##### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

#### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

#### Example

```ts
const { headers } = yield* headResponse("/files/report.pdf");
const size = Number(headers["content-length"]);
```

***

### options

> `readonly` **options**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:59](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L59)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & BodyOptions & \{ readonly responseType: R; readonly schema?: undefined; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

FetcherOptions\<T\> & BodyOptions

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & BodyOptions & \{ schema: S; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### optionsResponse

> `readonly` **optionsResponse**: \{\<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L66)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & BodyOptions & \{ readonly responseType: R; readonly schema?: undefined; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### options?

FetcherOptions\<T\> & BodyOptions

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & BodyOptions & \{ schema: S; \}

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### patch

> `readonly` **patch**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L57)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### patchResponse

> `readonly` **patchResponse**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L64)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### post

> `readonly` **post**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L55)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### postResponse

> `readonly` **postResponse**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L62)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### put

> `readonly` **put**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L56)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### putResponse

> `readonly` **putResponse**: \{\<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L63)

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody) \| `undefined`

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body?`, `options?`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body?

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options?

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\>

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RequestBody`](../../types/type-aliases/RequestBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`RawBody`](../../types/type-aliases/RawBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

#### Call Signature

> \<`R`, `_Mode`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`T`\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`url`, `body`, `options`, `params?`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### url

`string`

###### body

[`UrlEncodedBody`](../../types/type-aliases/UrlEncodedBody)

###### options

[`FetcherOptions`](../../types/interfaces/FetcherOptions)\<`Type`\<`S`\>\> & `object`

###### params?

\{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \}

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

***

### request

> `readonly` **request**: \{\<`R`, `_Mode`\>(`init`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`T`\>(`init`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \<`S`\>(`init`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>; \}

Defined in: [packages/http/src/make-fetcher.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L68)

#### Call Signature

> \<`R`, `_Mode`\>(`init`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

##### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`T`\>(`init`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`T`\>

##### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

#### Call Signature

> \<`S`\>(`init`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`Type`\<`S`\>\> & `object`

##### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

***

### requestResponse

> `readonly` **requestResponse**: \{(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>; \<`R`, `_Mode`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>; \<`T`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>; \<`S`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>; \}

Defined in: [packages/http/src/make-fetcher.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/make-fetcher.ts#L69)

#### Call Signature

> (`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`unknown`\> & `object`

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`void`\>

#### Call Signature

> \<`R`, `_Mode`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

##### Type Parameters

###### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

###### _Mode

`_Mode` *extends* `"from-options"`

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\>

#### Call Signature

> \<`T`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

##### Type Parameters

###### T

`T` = `unknown`

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`T`\>

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`T`\>

#### Call Signature

> \<`S`\>(`init`): [`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>

##### Type Parameters

###### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

##### Parameters

###### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`Type`\<`S`\>\> & `object`

##### Returns

[`ResponseEffect`](../../run-fetch/type-aliases/ResponseEffect)\<`Type`\<`S`\>\>
