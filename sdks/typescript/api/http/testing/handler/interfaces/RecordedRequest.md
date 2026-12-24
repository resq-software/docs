# Interface: RecordedRequest

Defined in: packages/http/src/testing/handler.ts:36

A request as a test double received it, frozen.

## Properties

### body

> `readonly` **body**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: packages/http/src/testing/handler.ts:52

A copy of the body's bytes, or `undefined` when it has none (or is form data).

***

### formData

> `readonly` **formData**: `FormData` \| `undefined`

Defined in: packages/http/src/testing/handler.ts:60

A copy of the form data a `FormData` body held, taken when the request
was recorded and copied again on each read; only `mockHttpClient` sees
one.

***

### headers

> `readonly` **headers**: `Readonly`\<`Record`\<`string`, `string`\>\>

Defined in: packages/http/src/testing/handler.ts:50

The headers, names in lower case, in a record with no prototype.

***

### index

> `readonly` **index**: `number`

Defined in: packages/http/src/testing/handler.ts:42

Its place in the order requests were recorded, from 0: once each body
was read in full, so a request with a slow body can come after one sent
later. A list of replies is used in this order. `reset()` starts it over.

***

### method

> `readonly` **method**: `string`

Defined in: packages/http/src/testing/handler.ts:44

The method, upper case as sent.

***

### path

> `readonly` **path**: `string`

Defined in: packages/http/src/testing/handler.ts:48

The URL's path, without its query.

***

### text

> `readonly` **text**: `string` \| `undefined`

Defined in: packages/http/src/testing/handler.ts:54

The body decoded as UTF-8, or `undefined` when it has none.

***

### url

> `readonly` **url**: `string`

Defined in: packages/http/src/testing/handler.ts:46

The URL as sent, query included and fragment removed.

## Methods

### json()

> **json**(): `unknown`

Defined in: packages/http/src/testing/handler.ts:67

The body parsed as JSON.

#### Returns

`unknown`

#### Throws

A `TypeError` when there is no body, and a `SyntaxError` when it
  is not JSON.
