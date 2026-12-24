# Function: request()

Issue a request described by one options object: `url`, `method` (default
`"GET"`), `params` and `body`, beside every [option](../../types/interfaces/FetcherOptions). It
runs the verbs' path, so it resolves and fails as the verb for its method
does, with the same checks, retries, redirects and hooks.

Its body follows 4.0's rules whatever `future.strictBody` says, as a new entry
point can: only `undefined` means "no body" (`null` is sent as the JSON
document `null`), a `GET` or `HEAD` body fails before anything is sent
(`body-not-allowed`), a `DELETE` or `OPTIONS` body is sent, and `"json"` and
`"text"` refuse a body they would not send as written (`body-type-mismatch`).

The object is read when the effect runs, each field once per run, so the same
effect can run again. Anything but an object, a `url` that is not a string, a
`method` the package does not send (methods are upper case) or `params` that
are not an object fail as `rejected`, before the options are checked.

## Examples

```ts
const user = yield* request<User>({
  method: "PATCH",
  url: "/api/users/7",
  body: { name: "Alice" },
  retries: 2,
});
```

**A DELETE with a body**

```ts
yield* request({ method: "DELETE", url: "/api/sessions", body: { ids: [1, 2] } });
```

## Call Signature

> **request**\<`R`, `_Mode`\>(`init`): `Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/request.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L40)

### Type Parameters

#### R

`R` *extends* keyof [`ResponseDataByType`](../../types/interfaces/ResponseDataByType)

#### _Mode

`_Mode` *extends* `"from-options"`

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>\> & `object`

### Returns

`Effect`\<[`ResponseData`](../../types/type-aliases/ResponseData)\<`R`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **request**\<`T`\>(`init`): `Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/request.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L47)

### Type Parameters

#### T

`T` = `unknown`

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`T`\>

### Returns

`Effect`\<`T`, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

## Call Signature

> **request**\<`S`\>(`init`): `Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>

Defined in: [packages/http/src/request.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request.ts#L51)

### Type Parameters

#### S

`S` *extends* [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`Type`\<`S`\>\>

### Parameters

#### init

[`FetcherRequest`](../../types/type-aliases/FetcherRequest)\<`Type`\<`S`\>\> & `object`

### Returns

`Effect`\<`Type`\<`S`\>, [`FetcherError`](../../errors/classes/FetcherError) \| [`FetcherValidationError`](../../errors/classes/FetcherValidationError), `HttpClient`\>
