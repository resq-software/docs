# Type Alias: MockHandler

> **MockHandler** = (`request`) =&gt; [`MockReply`](../../reply/type-aliases/MockReply) \| `Response` \| `PromiseLike`\<[`MockReply`](../../reply/type-aliases/MockReply) \| `Response`\> \| `Effect.Effect`\<[`MockReply`](../../reply/type-aliases/MockReply) \| `Response`\>

Defined in: packages/http/src/testing/handler.ts:140

Answers one request. It may return the reply itself, a web `Response`, a
promise of either, or an `Effect` that succeeds with either. A plain reply
or an `Effect` keeps `mockHttpClient` under `TestClock`; a promise, or a
`Response` (whose body is read through one), resumes outside it.

## Parameters

### request

[`RecordedRequest`](../interfaces/RecordedRequest)

## Returns

[`MockReply`](../../reply/type-aliases/MockReply) \| `Response` \| `PromiseLike`\<[`MockReply`](../../reply/type-aliases/MockReply) \| `Response`\> \| `Effect.Effect`\<[`MockReply`](../../reply/type-aliases/MockReply) \| `Response`\>
