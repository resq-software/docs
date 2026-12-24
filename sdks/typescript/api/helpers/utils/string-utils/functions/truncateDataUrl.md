# Function: truncateDataUrl()

> **truncateDataUrl**(`url`): `string`

Defined in: [packages/helpers/src/utils/string-utils.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/string-utils.ts#L94)

Collapse a `data:` URL to its media-type prefix + `…`, dropping the (often
huge) base64 payload. Non-data URLs are returned unchanged.

## Parameters

### url

`string`

## Returns

`string`
