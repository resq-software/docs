# Interface: TestDoubleOptions

Defined in: packages/http/src/testing/handler.ts:254

What both test doubles accept besides their answer.

## Properties

### maxRequestBodyBytes?

> `readonly` `optional` **maxRequestBodyBytes?**: `number`

Defined in: packages/http/src/testing/handler.ts:260

The largest request body read, in bytes: a positive integer, or
`Infinity`. A larger one is a mistake in the test (a defect from
`mockHttpClient`, a 413 from the loopback server). Defaults to 16 MiB.
