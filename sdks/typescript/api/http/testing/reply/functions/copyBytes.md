# Function: copyBytes()

> **copyBytes**(`view`): `Uint8Array`\<`ArrayBuffer`\>

Defined in: packages/http/src/testing/reply.ts:150

**`Internal`**

A copy of `view` in a fresh buffer of its own size. `slice()` is not enough:
on a Node `Buffer` it returns a view of the same memory, often Node's shared
pool, so a caller could change what was recorded or see unrelated bytes
through `.buffer`.

## Parameters

### view

`Uint8Array`

## Returns

`Uint8Array`\<`ArrayBuffer`\>
