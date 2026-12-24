# Interface: RequestCall

Defined in: [packages/http/src/request-call.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L44)

**`Internal`**

What a `request()` call sends, read once from its object.

## Properties

### \_tag

> `readonly` **\_tag**: `"Call"`

Defined in: [packages/http/src/request-call.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L45)

***

### body

> `readonly` **body**: [`CallBody`](../../request-body/interfaces/CallBody)

Defined in: [packages/http/src/request-call.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L49)

***

### input

> `readonly` **input**: `string`

Defined in: [packages/http/src/request-call.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L46)

***

### method

> `readonly` **method**: `"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

Defined in: [packages/http/src/request-call.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L47)

***

### params

> `readonly` **params**: \{\[`key`: `string`\]: `string` \| `number` \| `boolean` \| readonly (`string` \| `number` \| `boolean`)[] \| `null` \| `undefined`; \} \| `undefined`

Defined in: [packages/http/src/request-call.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L48)
