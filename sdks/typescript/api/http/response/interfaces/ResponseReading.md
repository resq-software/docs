# Interface: ResponseReading

Defined in: [packages/http/src/response.ts:121](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L121)

**`Internal`**

How much of a body to read, from the call's options.

## Properties

### bodyFreeMessages

> `readonly` **bodyFreeMessages**: `boolean`

Defined in: [packages/http/src/response.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L132)

`future.bodyFreeMessages`: a status or parse failure's message names what
happened instead of quoting the body.

***

### maxBodyChars

> `readonly` **maxBodyChars**: `number`

Defined in: [packages/http/src/response.ts:123](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L123)

`maxErrorBodyChars`: cap for upstream text kept on an error.

***

### maxErrorBodyBytes

> `readonly` **maxErrorBodyBytes**: `number`

Defined in: [packages/http/src/response.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L127)

`maxErrorBodyBytes`: a non-2xx body is read up to this many bytes.

***

### maxResponseBytes

> `readonly` **maxResponseBytes**: `number`

Defined in: [packages/http/src/response.ts:125](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L125)

`maxResponseBytes`: a larger `2xx` body fails as `too-large`.

***

### redactedQueryNames

> `readonly` **redactedQueryNames**: readonly (`string` \| `RegExp`)[]

Defined in: [packages/http/src/response.ts:136](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L136)

The call's redacted query names, for the URLs a status failure's headers hold.

***

### responseType

> `readonly` **responseType**: [`ResponseType`](../../types/type-aliases/ResponseType)

Defined in: [packages/http/src/response.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/response.ts#L134)

`responseType`: how a `2xx` body is read; a non-2xx body is read as before.
