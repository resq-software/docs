# Interface: AttemptEvent

Defined in: [packages/http/src/types.ts:121](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L121)

What [FetcherOptions.onAttempt](./FetcherOptions#onattempt) receives before each attempt is sent.

## Properties

### attempt

> `readonly` **attempt**: `number`

Defined in: [packages/http/src/types.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L123)

The attempt about to start, counting from `1`.

***

### method

> `readonly` **method**: `"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

Defined in: [packages/http/src/types.ts:125](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L125)

The request's method.

***

### url

> `readonly` **url**: `string`

Defined in: [packages/http/src/types.ts:131](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L131)

The request URL, absolute and redacted as [FetcherError.url](../../errors/classes/FetcherError#url) is
(userinfo, and the values of sensitive and `redactedQueryParams` names).
Redirect hops are part of the attempt and are not reported.
