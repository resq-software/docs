# Interface: AttemptPlan\<T\>

Defined in: packages/http/src/attempt.ts:73

**`Internal`**

Everything an attempt needs, fixed for the whole call.

## Type Parameters

### T

`T`

## Properties

### bodyFreeMessages

> `readonly` **bodyFreeMessages**: `boolean`

Defined in: packages/http/src/attempt.ts:114

`future.bodyFreeMessages`: status and parse messages quote no body, and
every failure of the attempt serialises as its `toSafeJSON()`.

***

### checkedRedirects

> `readonly` **checkedRedirects**: `boolean`

Defined in: packages/http/src/attempt.ts:119

`future.checkedRedirects`: every hop the fetcher follows is checked, and a
`redirect-limit` failure carries the redacted `location`.

***

### client

> `readonly` **client**: `HttpClient`

Defined in: packages/http/src/attempt.ts:75

The HttpClient from the context.

***

### clientSpan

> `readonly` **clientSpan**: `boolean`

Defined in: packages/http/src/attempt.ts:102

Whether Effect's own client span is made. With `false` the attempt runs
with `TracerDisabledWhen` set to skip every request, and the package writes
the trace headers from its own span.

***

### idempotencyKey

> `readonly` **idempotencyKey**: `string` \| `undefined`

Defined in: packages/http/src/attempt.ts:81

The call's `Idempotency-Key`, sent on each request to the first request's origin.

***

### keyWitness

> `readonly` **keyWitness**: [`KeyWitness`](../../idempotency/interfaces/KeyWitness)

Defined in: packages/http/src/attempt.ts:109

Where, under [strictRetry](#strictretry), the attempt records whether it sent its key.

***

### maxErrorBodyBytes

> `readonly` **maxErrorBodyBytes**: `number`

Defined in: packages/http/src/attempt.ts:91

Most bytes of a non-2xx body to read for the error; the rest is cancelled.

***

### maxErrorBodyChars

> `readonly` **maxErrorBodyChars**: `number`

Defined in: packages/http/src/attempt.ts:87

***

### maxRedirects

> `readonly` **maxRedirects**: `number`

Defined in: packages/http/src/attempt.ts:85

***

### maxResponseBytes

> `readonly` **maxResponseBytes**: `number`

Defined in: packages/http/src/attempt.ts:89

Most bytes of a `2xx` body to read; past it the call fails as `too-large`.

***

### onError

> `readonly` **onError**: ((`error`) =&gt; `void`) \| `undefined`

Defined in: packages/http/src/attempt.ts:120

***

### options

> `readonly` **options**: [`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

Defined in: packages/http/src/attempt.ts:83

The call's options, for the per-hop host and origin-header checks.

***

### originEntries

> `readonly` **originEntries**: [`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders)

Defined in: packages/http/src/attempt.ts:79

***

### redactedHeaderNames

> `readonly` **redactedHeaderNames**: readonly (`string` \| `RegExp`)[]

Defined in: packages/http/src/attempt.ts:126

***

### redactedQueryNames

> `readonly` **redactedQueryNames**: readonly (`string` \| `RegExp`)[]

Defined in: packages/http/src/attempt.ts:125

***

### redirectMode

> `readonly` **redirectMode**: [`RedirectMode`](../../redirect/type-aliases/RedirectMode)

Defined in: packages/http/src/attempt.ts:84

***

### request

> `readonly` **request**: `HttpClientRequest`

Defined in: packages/http/src/attempt.ts:77

The request to send, body and caller headers attached.

***

### responseType

> `readonly` **responseType**: [`ResponseType`](../../types/type-aliases/ResponseType)

Defined in: packages/http/src/attempt.ts:93

How a `2xx` body is read: `responseType`, read once in pre-flight.

***

### safeUrl

> `readonly` **safeUrl**: `string`

Defined in: packages/http/src/attempt.ts:122

The redacted request URL every error reports.

***

### schema

> `readonly` **schema**: [`SyncSchema`](../../types/type-aliases/SyncSchema)\<`T`\> \| `undefined`

Defined in: packages/http/src/attempt.ts:94

***

### scrub

> `readonly` **scrub**: (`message`) =&gt; `string`

Defined in: packages/http/src/attempt.ts:124

Redacts the request URL wherever a transport message quotes it.

#### Parameters

##### message

`string`

#### Returns

`string`

***

### strictRetry

> `readonly` **strictRetry**: `boolean`

Defined in: packages/http/src/attempt.ts:107

`future.strictRetry`: a failure of the client itself is reported as
`rejected`, and `Retry-After` is read on every status 4.0's rule retries.

***

### target

> `readonly` **target**: [`RequestTarget`](../../url/interfaces/RequestTarget)

Defined in: packages/http/src/attempt.ts:78

***

### timeout

> `readonly` **timeout**: `number`

Defined in: packages/http/src/attempt.ts:86

***

### validationErrors

> `readonly` **validationErrors**: [`ValidationMode`](../../options/type-aliases/ValidationMode)

Defined in: packages/http/src/attempt.ts:96

How the schema reports a rejected body: the first issue, or all of them.
