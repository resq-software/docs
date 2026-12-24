# Interface: BodyLimit

Defined in: [packages/http/src/body.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L39)

How much of a body to read, and what to do past that.

## Properties

### maxBytes

> `readonly` **maxBytes**: `number`

Defined in: [packages/http/src/body.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L41)

Most bytes to read. `Infinity` reads the whole body.

***

### overflow

> `readonly` **overflow**: `"fail"` \| `"truncate"`

Defined in: [packages/http/src/body.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L47)

- `fail`: stop and fail with [BodyTooLarge](../classes/BodyTooLarge). A `Content-Length` above
  the limit fails before a byte is read.
- `truncate`: stop and keep the first `maxBytes` bytes.

***

### owned?

> `readonly` `optional` **owned?**: `boolean`

Defined in: [packages/http/src/body.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L54)

Whether the bytes must be a buffer of their own. A body read in one chunk is
otherwise that chunk, which the stream may share (a teed body's branches
get the same chunks) or view inside a larger buffer (a Node `Buffer` from
its pool, whose `slice()` is itself a view).
