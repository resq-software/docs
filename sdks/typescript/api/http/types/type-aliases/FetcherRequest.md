# Type Alias: FetcherRequest\<T\>

> **FetcherRequest**\<`T`\> = [`FetcherOptions`](../interfaces/FetcherOptions)\<`T`\> & `object` & (\{ `body?`: `undefined`; `method?`: `"GET"`; \} \| \{ `body?`: `undefined`; `method`: `"HEAD"`; `schema?`: `undefined`; \} \| `object` & [`BodyOptions`](./BodyOptions))

Defined in: [packages/http/src/types.ts:1127](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1127)

What `request()` takes: the URL, the method, the query parameters and the
body, beside every [option](../interfaces/FetcherOptions).

- `url` is resolved as the verbs resolve theirs, and `params` are appended to
  its query string.
- `method` defaults to `"GET"`, and is upper case.
- A `GET` or `HEAD` request takes no body, and a `HEAD` no `schema`. Any other
  method takes one, typed by its `bodyType` (see [BodyOptions](./BodyOptions)), and sends
  it under 4.0's rules: a `DELETE` or `OPTIONS` body is sent too.

## Type Parameters

### T

`T` = `unknown`

## Type Declaration

### params?

> `readonly` `optional` **params?**: [`QueryParams`](./QueryParams)

### url

> `readonly` **url**: `string`
