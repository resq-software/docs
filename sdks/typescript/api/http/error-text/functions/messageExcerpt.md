# Function: messageExcerpt()

> **messageExcerpt**(`text`, `max`, `cut?`): `string`

Defined in: [packages/http/src/error-text.ts:65](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/error-text.ts#L65)

Prepares upstream text for an error message: replaces each character that
could break or disguise a log line with a space, then caps the result.

## Parameters

### text

`string`

Untrusted response text.

### max

`number`

Most characters to keep.

### cut?

`boolean` = `false`

Whether `text` is already the start of a longer body: the result
  then ends in `...` even when it fits within `max` (once, never twice).

## Returns

`string`
