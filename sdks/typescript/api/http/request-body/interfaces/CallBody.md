# Interface: CallBody

Defined in: [packages/http/src/request-body.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-body.ts#L47)

**`Internal`**

A call's body, and whether it is sent under 4.0's rules whatever
`future.strictBody` says: a body `request()` takes, or `options.body` on
`del()` and `options()`, is (see [encodeRequest](../functions/encodeRequest)).

## Properties

### strict

> `readonly` **strict**: `boolean`

Defined in: [packages/http/src/request-body.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-body.ts#L49)

***

### value

> `readonly` **value**: [`EncodableBody`](../type-aliases/EncodableBody) \| `undefined`

Defined in: [packages/http/src/request-body.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-body.ts#L48)
