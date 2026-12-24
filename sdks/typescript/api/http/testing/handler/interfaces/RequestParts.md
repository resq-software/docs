# Interface: RequestParts

Defined in: packages/http/src/testing/handler.ts:71

What a recorded request is made from.

## Properties

### body

> `readonly` **body**: `Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

Defined in: packages/http/src/testing/handler.ts:76

***

### formData

> `readonly` **formData**: `FormData` \| `undefined`

Defined in: packages/http/src/testing/handler.ts:77

***

### headers

> `readonly` **headers**: `Readonly`\<`Record`\<`string`, `string`\>\>

Defined in: packages/http/src/testing/handler.ts:75

***

### index

> `readonly` **index**: `number`

Defined in: packages/http/src/testing/handler.ts:72

***

### method

> `readonly` **method**: `string`

Defined in: packages/http/src/testing/handler.ts:73

***

### url

> `readonly` **url**: `URL`

Defined in: packages/http/src/testing/handler.ts:74
