# Interface: AttemptSuccess\<T\>

Defined in: packages/http/src/attempt.ts:141

**`Internal`**

What a successful attempt resolves to: the decoded body and the response it
came from. Execution turns it into the call's `FetcherResponse`.

## Type Parameters

### T

`T`

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: packages/http/src/attempt.ts:150

This attempt's number, so the call's attempt count.

***

### data

> `readonly` **data**: `T`

Defined in: packages/http/src/attempt.ts:142

***

### finalUrl

> `readonly` **finalUrl**: `string`

Defined in: packages/http/src/attempt.ts:146

The URL the data came from (see responseOrigin), not yet redacted.

***

### headers

> `readonly` **headers**: `Headers`

Defined in: packages/http/src/attempt.ts:144

***

### redirected

> `readonly` **redirected**: `boolean`

Defined in: packages/http/src/attempt.ts:147

***

### status

> `readonly` **status**: `number`

Defined in: packages/http/src/attempt.ts:143

***

### traceId

> `readonly` **traceId**: `string` \| `undefined`

Defined in: packages/http/src/attempt.ts:148
