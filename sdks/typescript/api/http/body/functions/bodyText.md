# Function: bodyText()

> **bodyText**(`read`): `string`

Defined in: [packages/http/src/body.ts:316](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L316)

A body as text, decoded as Effect's `text` decodes it: UTF-8, a leading
byte-order mark dropped, malformed bytes replaced. When the body was
truncated, a character the cut split is dropped rather than replaced.

## Parameters

### read

[`BodyRead`](../interfaces/BodyRead)

## Returns

`string`
