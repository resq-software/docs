# Type Alias: MockAnswer

> **MockAnswer** = [`MockHandler`](./MockHandler) \| [`MockReply`](../../reply/type-aliases/MockReply) \| `ReadonlyArray`\<[`MockReply`](../../reply/type-aliases/MockReply)\>

Defined in: packages/http/src/testing/handler.ts:149

What a test double answers with: a [MockHandler](./MockHandler); one reply, for
every request; or a list of replies, the first for the first request and so
on. A request past the end of the list is a mistake in the test.
