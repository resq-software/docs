# Interface: FetcherErrorSafeJSON

Defined in: packages/http/src/errors.ts:234

What [FetcherError.toSafeJSON](../classes/FetcherError#tosafejson) returns: the failure without any response
body text, safe to log. A field the error does not have is left out.

## Properties

### \_tag

> `readonly` **\_tag**: `"FetcherError"`

Defined in: packages/http/src/errors.ts:235

***

### attempt?

> `readonly` `optional` **attempt?**: `number`

Defined in: packages/http/src/errors.ts:247

***

### contentType?

> `readonly` `optional` **contentType?**: `string`

Defined in: packages/http/src/errors.ts:253

***

### deadlineMs?

> `readonly` `optional` **deadlineMs?**: `number`

Defined in: packages/http/src/errors.ts:252

***

### kind

> `readonly` **kind**: [`FetcherErrorKind`](../type-aliases/FetcherErrorKind)

Defined in: packages/http/src/errors.ts:236

***

### limit?

> `readonly` `optional` **limit?**: `number`

Defined in: packages/http/src/errors.ts:254

***

### location?

> `readonly` `optional` **location?**: `string`

Defined in: packages/http/src/errors.ts:257

***

### message

> `readonly` **message**: `string`

Defined in: packages/http/src/errors.ts:243

A message without body text: `HTTP <status>` for a `status` failure,
`Response is not valid JSON (status <status>[, content-type <type>])` for a
`parse` failure, and the error's own message for every other kind, none of
which carries body text.

***

### reason?

> `readonly` `optional` **reason?**: [`FetcherErrorReason`](../type-aliases/FetcherErrorReason)

Defined in: packages/http/src/errors.ts:250

***

### received?

> `readonly` `optional` **received?**: `number`

Defined in: packages/http/src/errors.ts:255

***

### retryAfterMs?

> `readonly` `optional` **retryAfterMs?**: `number`

Defined in: packages/http/src/errors.ts:249

***

### source?

> `readonly` `optional` **source?**: [`FetcherErrorSizeSource`](../type-aliases/FetcherErrorSizeSource)

Defined in: packages/http/src/errors.ts:256

***

### status?

> `readonly` `optional` **status?**: `number`

Defined in: packages/http/src/errors.ts:246

***

### timeoutMs?

> `readonly` `optional` **timeoutMs?**: `number`

Defined in: packages/http/src/errors.ts:251

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: packages/http/src/errors.ts:248

***

### url

> `readonly` **url**: `string`

Defined in: packages/http/src/errors.ts:245

The redacted request URL.
