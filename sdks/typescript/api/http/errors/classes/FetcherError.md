# Class: FetcherError

Defined in: [packages/http/src/errors.ts:620](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L620)

Thrown for every fetcher failure other than a schema rejection: non-2xx
responses, timeouts, deadlines, transport failures, JSON-parse failures, and
requests refused before a send (invalid options or URLs, host lists, request
bodies) or at a redirect hop.

Distinct from [FetcherValidationError](./FetcherValidationError), which is reserved
for schema decode failures on otherwise-valid responses.

Tagged with `_tag = "FetcherError"` for `Effect.catchTag` / `Effect.catchTags`.
Tell the failures apart by [FetcherError.kind](#kind) and, for `rejected` and
`transport` failures, [FetcherError.reason](#reason).

## Extends

- `Error`

## Constructors

### Constructor

> **new FetcherError**(`message`, `url`, `status?`, `responseData?`, `attempt?`, `metadata?`): `FetcherError`

Defined in: [packages/http/src/errors.ts:645](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L645)

#### Parameters

##### message

`string`

##### url

`string`

##### status?

`number`

##### responseData?

`unknown`

##### attempt?

`number`

##### metadata?

[`FetcherErrorMetadata`](../interfaces/FetcherErrorMetadata)

#### Returns

`FetcherError`

#### Overrides

`Error.constructor`

## Properties

### \_tag

> `readonly` **\_tag**: `"FetcherError"`

Defined in: [packages/http/src/errors.ts:621](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L621)

***

### \[toStringTag\]

> `readonly` **\[toStringTag\]**: `"FetcherError"` = `"FetcherError"`

Defined in: [packages/http/src/errors.ts:622](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L622)

***

### ~effect/ErrorReporter/attributes?

> `readonly` `optional` **~effect/ErrorReporter/attributes?**: `ReadonlyRecord`\<`string`, `unknown`\>

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:285

Attach extra key/value metadata to this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/attributes`

***

### ~effect/ErrorReporter/ignore?

> `readonly` `optional` **~effect/ErrorReporter/ignore?**: `boolean`

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:271

Suppress reports for this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/ignore`

***

### ~effect/ErrorReporter/severity?

> `readonly` `optional` **~effect/ErrorReporter/severity?**: `Severity`

Defined in: node\_modules/effect/dist/ErrorReporter.d.ts:278

Override the severity level for this error.

#### Stability

unstable

#### Since

4.0.0

#### Inherited from

`Error.~effect/ErrorReporter/severity`

***

### ~effect/Runtime/errorExitCode?

> `readonly` `optional` **~effect/Runtime/errorExitCode?**: `number`

Defined in: node\_modules/effect/dist/Runtime.d.ts:247

#### Inherited from

`Error.~effect/Runtime/errorExitCode`

***

### ~effect/Runtime/errorReported?

> `readonly` `optional` **~effect/Runtime/errorReported?**: `boolean`

Defined in: node\_modules/effect/dist/Runtime.d.ts:248

#### Inherited from

`Error.~effect/Runtime/errorReported`

***

### abortReason?

> `readonly` `optional` **abortReason?**: `unknown`

Defined in: [packages/http/src/errors.ts:629](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L629)

On an `aborted` failure, the signal's `reason` (by
  default the runtime's `AbortError`), of any type. It is the caller's own
  value, so it is kept as given.

***

### attempt?

> `readonly` `optional` **attempt?**: `number`

Defined in: [packages/http/src/errors.ts:650](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L650)

Attempt number (1-indexed) at which the failure
  occurred. Pre-flight and body-encoding failures report `1`.

***

### bodyExcerpt?

> `readonly` `optional` **bodyExcerpt?**: `string`

Defined in: [packages/http/src/errors.ts:631](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L631)

On a `status` or `parse` failure, the response body as
  text, cleaned of control characters and capped at `maxErrorBodyChars`, for
  JSON and non-JSON bodies alike (a `429` included, whose message leaves the
  body out). A non-2xx body cut at `maxErrorBodyBytes` ends in `...`. Absent
  when the body could not be read and on every other kind, except a deadline
  error, which carries the last failure's. **Upstream content**: it can hold
  personal data or tokens, so log [FetcherError.toSafeJSON](#tosafejson) instead.

***

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

On a deadline error, the last attempt's failure; on a
  request-body serialisation failure, the serialisation error.

#### Inherited from

`Error.cause`

***

### contentType?

> `readonly` `optional` **contentType?**: `string`

Defined in: [packages/http/src/errors.ts:630](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L630)

On a `parse` failure, the response's `Content-Type`
  (cleaned of control characters and capped), when it had one.

***

### deadlineMs?

> `readonly` `optional` **deadlineMs?**: `number`

Defined in: [packages/http/src/errors.ts:628](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L628)

On a `deadline` failure, the `deadline` that elapsed.

***

### headers?

> `readonly` `optional` **headers?**: [`FetcherErrorHeaders`](../type-aliases/FetcherErrorHeaders)

Defined in: [packages/http/src/errors.ts:643](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L643)

On a `status` failure the fetcher builds: the response's headers named in
[STATUS\_ERROR\_HEADERS](../variables/STATUS_ERROR_HEADERS), frozen, and an empty object when it carried
none of them. A `304` answering a conditional request keeps its `etag` and
`last-modified` here. `location` and every URL in `link` are redacted as
[url](#url) is. [toSafeJSON](#tosafejson) leaves them out.

***

### kind

> `readonly` **kind**: [`FetcherErrorKind`](../type-aliases/FetcherErrorKind)

Defined in: [packages/http/src/errors.ts:623](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L623)

What kind of failure this is (see [FetcherErrorKind](../type-aliases/FetcherErrorKind)).

***

### limit?

> `readonly` `optional` **limit?**: `number`

Defined in: [packages/http/src/errors.ts:632](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L632)

On a `too-large` failure, the `maxResponseBytes` the body
  went over.

***

### location?

> `readonly` `optional` **location?**: `string`

Defined in: [packages/http/src/errors.ts:635](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L635)

Under `future.checkedRedirects`, on a `redirect-limit`
  failure: where the redirect the fetcher did not follow pointed, resolved
  against the request's URL and redacted like [url](#url) (userinfo, sensitive
  and `redactedQueryParams` values). With `maxRedirects: 0` it is the redirect
  to handle by hand; a value a redaction replaced cannot be followed. Its
  target passed the checks a hop gets (http(s), the host lists). **The
  server chose it**: a token in its path, or nested inside a parameter's
  value, is not redacted, so treat it as sensitive in logs.

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1075

#### Inherited from

`Error.message`

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1074

#### Inherited from

`Error.name`

***

### reason?

> `readonly` `optional` **reason?**: [`FetcherErrorReason`](../type-aliases/FetcherErrorReason)

Defined in: [packages/http/src/errors.ts:624](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L624)

Why a `rejected` or `transport` failure happened (see
  [FetcherErrorReason](../type-aliases/FetcherErrorReason)); absent for the other kinds.

***

### received?

> `readonly` `optional` **received?**: `number`

Defined in: [packages/http/src/errors.ts:633](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L633)

On a `too-large` failure, the declared `Content-Length`
  when `source` is `content-length` (no byte was read), or the bytes read when
  reading stopped, `stream` (the limit plus at most the chunk that crossed it).

***

### responseData?

> `readonly` `optional` **responseData?**: `unknown`

Defined in: [packages/http/src/errors.ts:649](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L649)

Best-effort capture of the response body
  (parsed when possible, otherwise the raw text). **May contain sensitive
  upstream data**: it is not redacted, so do not log or forward it blindly. For
  non-2xx responses the `message` also embeds the upstream body text, unless
  the call set `future.bodyFreeMessages`.

***

### retryAfterMs?

> `readonly` `optional` **retryAfterMs?**: `number`

Defined in: [packages/http/src/errors.ts:626](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L626)

Parsed `Retry-After` delay in milliseconds on `429`/`503` responses.

***

### source?

> `readonly` `optional` **source?**: [`FetcherErrorSizeSource`](../type-aliases/FetcherErrorSizeSource)

Defined in: [packages/http/src/errors.ts:634](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L634)

On a `too-large` failure, where `received` came from.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.stack`

***

### status?

> `readonly` `optional` **status?**: `number`

Defined in: [packages/http/src/errors.ts:648](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L648)

HTTP status code, when one was received: on a `status`
  failure, on a `parse`, `body-read` or `too-large` failure (the `2xx` whose
  body failed), on a `timeout` whose non-2xx response arrived but whose body stalled, and on
  a `rejected` redirect that was not followed (its `3xx`). A deadline error
  carries the status of the last failed attempt. Absent when no response
  arrived: pre-flight rejections, refused hops, transport failures, and
  timeouts before the headers or of a `2xx` body. Absent on an `aborted`
  failure.

***

### timeoutMs?

> `readonly` `optional` **timeoutMs?**: `number`

Defined in: [packages/http/src/errors.ts:627](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L627)

On a `timeout` failure, the `timeout` that elapsed.

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: [packages/http/src/errors.ts:625](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L625)

Active trace ID or upstream `traceparent` trace ID when available.

***

### url

> `readonly` **url**: `string`

Defined in: [packages/http/src/errors.ts:647](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L647)

The (redacted) request URL: userinfo, sensitive query values and
  sensitive fragment values are replaced with `REDACTED`.

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/@types/node/globals.d.ts:67

The `Error.stackTraceLimit` property specifies the number of stack frames
collected by a stack trace (whether generated by `new Error().stack` or
`Error.captureStackTrace(obj)`).

The default value is `10` but may be set to any valid JavaScript number. Changes
will affect any stack trace captured _after_ the value has been changed.

If set to a non-number value, or set to a negative number, stack traces will
not capture any frames.

#### Inherited from

`Error.stackTraceLimit`

## Methods

### toSafeJSON()

> **toSafeJSON**(): [`FetcherErrorSafeJSON`](../interfaces/FetcherErrorSafeJSON)

Defined in: [packages/http/src/errors.ts:712](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L712)

The failure as a plain object for logging, without any response body text.
`responseData`, `bodyExcerpt`, `cause` (which can be another failure with a
body), `abortReason` (the caller's own value) and `headers` (whose URLs can
carry more than the redacted query names) are left out, and the
message of a `status` or `parse` failure, which quotes the body, is rebuilt
from its status and content type. Every other kind keeps its message: the
fetcher builds those without body text (a `FetcherError` a custom client
constructs keeps whatever message it was given). Under
`future.bodyFreeMessages` the error's own `message` is already this one,
and `JSON.stringify(error)` gives this object.

#### Returns

[`FetcherErrorSafeJSON`](../interfaces/FetcherErrorSafeJSON)

A new object on each call; fields the error does not have are left out.

***

### toString()

> **toString**(): `string`

Defined in: [packages/http/src/errors.ts:738](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L738)

Render a single-line diagnostic including the URL and, when known, the HTTP
status, retry attempt, and trace ID — suited for log lines where a full stack
trace is noise.

#### Returns

`string`

***

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Defined in: node\_modules/@types/node/globals.d.ts:51

Creates a `.stack` property on `targetObject`, which when accessed returns
a string representing the location in the code at which
`Error.captureStackTrace()` was called.

```js
const myObject = {};
Error.captureStackTrace(myObject);
myObject.stack;  // Similar to `new Error().stack`
```

The first line of the trace will be prefixed with
`${myObject.name}: ${myObject.message}`.

The optional `constructorOpt` argument accepts a function. If given, all frames
above `constructorOpt`, including `constructorOpt`, will be omitted from the
generated stack trace.

The `constructorOpt` argument is useful for hiding implementation
details of error generation from the user. For instance:

```js
function a() {
  b();
}

function b() {
  c();
}

function c() {
  // Create an error without stack trace to avoid calculating the stack trace twice.
  const { stackTraceLimit } = Error;
  Error.stackTraceLimit = 0;
  const error = new Error();
  Error.stackTraceLimit = stackTraceLimit;

  // Capture the stack trace above function b
  Error.captureStackTrace(error, b); // Neither function c, nor b is included in the stack trace
  throw error;
}

a();
```

#### Parameters

##### targetObject

`object`

##### constructorOpt?

`Function`

#### Returns

`void`

#### Inherited from

`Error.captureStackTrace`

***

### prepareStackTrace()

> `static` **prepareStackTrace**(`err`, `stackTraces`): `any`

Defined in: node\_modules/@types/node/globals.d.ts:55

#### Parameters

##### err

`Error`

##### stackTraces

`CallSite`[]

#### Returns

`any`

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

`Error.prepareStackTrace`
