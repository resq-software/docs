# Function: scrubUrls()

> **scrubUrls**(`message`, `replacements`, `names`): `string`

Defined in: [packages/http/src/error-text.ts:80](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/error-text.ts#L80)

**`Internal`**

Replaces each raw request URL in `message` with its redacted form, in order,
then redacts any other absolute URL it embeds. Transport errors format the
request URL into their message, and a custom client may echo it in its own
description. Pass the full URL before the wire URL (the full URL minus its
fragment), so a relative URL is found in either spelling: the absolute-URL
pattern cannot catch a relative one.

## Parameters

### message

`string`

### replacements

readonly (readonly \[`string`, `string`\])[]

### names

readonly (`string` \| `RegExp`)[]

## Returns

`string`
