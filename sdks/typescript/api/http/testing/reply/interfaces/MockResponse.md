# Interface: MockResponse

Defined in: packages/http/src/testing/reply.ts:72

A response: what [json](../functions/json), [text](../functions/text), [bytes](../functions/bytes), [empty](../functions/empty) and [redirect](../functions/redirect) make.

## Properties

### body

> `readonly` **body**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: packages/http/src/testing/reply.ts:81

A copy of the body, or `undefined` when it has none (status 204, 205 or
304). An empty body (`text("")`) is a zero-length array.

***

### delayMs

> `readonly` **delayMs**: `number`

Defined in: packages/http/src/testing/reply.ts:82

***

### ending

> `readonly` **ending**: [`MockBodyEnding`](../type-aliases/MockBodyEnding)

Defined in: packages/http/src/testing/reply.ts:83

***

### headers

> `readonly` **headers**: readonly (readonly \[`string`, `string`\])[]

Defined in: packages/http/src/testing/reply.ts:76

The headers in the order given, one pair per value (`set-cookie` included).

***

### kind

> `readonly` **kind**: `"response"`

Defined in: packages/http/src/testing/reply.ts:73

***

### status

> `readonly` **status**: `number`

Defined in: packages/http/src/testing/reply.ts:74
