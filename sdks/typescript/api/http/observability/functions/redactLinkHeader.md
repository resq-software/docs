# Function: redactLinkHeader()

> **redactLinkHeader**(`value`, `patterns`): `string`

Defined in: [packages/http/src/observability.ts:199](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L199)

**`Internal`**

A `Link` header with every URL in it redacted. The header is cut into
`<...>` targets, quoted values (an `anchor` holds a URL; a quoted-pair escape
does not end one) and the text between them, and every word of every piece is
redacted as a URL, so a URL is redacted wherever a malformed header puts it.
A span with no end runs to the end of the header. Redacting text that is not
a URL leaves it as it is.

## Parameters

### value

`string`

### patterns

readonly (`string` \| `RegExp`)[]

## Returns

`string`
