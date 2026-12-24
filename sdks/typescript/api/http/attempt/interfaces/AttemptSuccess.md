# Interface: AttemptSuccess\<T\>

Defined in: [packages/http/src/attempt.ts:141](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L141)

**`Internal`**

What a successful attempt resolves to: the decoded body and the response it
came from. Execution turns it into the call's `FetcherResponse`.

## Type Parameters

### T

`T`

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: [packages/http/src/attempt.ts:150](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L150)

This attempt's number, so the call's attempt count.

***

### data

> `readonly` **data**: `T`

Defined in: [packages/http/src/attempt.ts:142](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L142)

***

### finalUrl

> `readonly` **finalUrl**: `string`

Defined in: [packages/http/src/attempt.ts:146](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L146)

The URL the data came from (see responseOrigin), not yet redacted.

***

### headers

> `readonly` **headers**: `Headers`

Defined in: [packages/http/src/attempt.ts:144](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L144)

***

### redirected

> `readonly` **redirected**: `boolean`

Defined in: [packages/http/src/attempt.ts:147](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L147)

***

### status

> `readonly` **status**: `number`

Defined in: [packages/http/src/attempt.ts:143](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L143)

***

### traceId

> `readonly` **traceId**: `string` \| `undefined`

Defined in: [packages/http/src/attempt.ts:148](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/attempt.ts#L148)
