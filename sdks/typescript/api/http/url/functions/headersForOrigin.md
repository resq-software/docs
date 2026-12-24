# Function: headersForOrigin()

> **headersForOrigin**(`entries`, `origin`): `Readonly`\<`Record`\<`string`, `string`\>\> \| `undefined`

Defined in: packages/http/src/url.ts:444

Collects the headers scoped to `origin`. Entries whose keys normalise to the
same origin are merged in declaration order.

## Parameters

### entries

[`CompiledOriginHeaders`](../type-aliases/CompiledOriginHeaders)

### origin

`string`

## Returns

`Readonly`\<`Record`\<`string`, `string`\>\> \| `undefined`

The headers to attach, or `undefined` when no entry matches.
