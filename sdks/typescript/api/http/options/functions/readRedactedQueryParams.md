# Function: readRedactedQueryParams()

> **readRedactedQueryParams**(`options`): \{ `names`: readonly (`string` \| `RegExp`)[] \| `undefined`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}

Defined in: [packages/http/src/options.ts:541](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/options.ts#L541)

**`Internal`**

Reads `redactedQueryParams` once, inside a guard, and checks it before any URL
is redacted with it: `undefined` or `null` (none), or an array of names and
`RegExp`s. A getter that throws, anything but an array, an array that cannot
be read and an entry of any other kind are refused, so a mistaken list fails
the call as an invalid option rather than as a defect. The array is read by
index, never through its iterator, and copied, each `RegExp` too (see
[copyRedactedName](./copyRedactedName)): the run redacts with the names it checked.

## Parameters

### options

#### redactedQueryParams?

`unknown`

## Returns

\{ `names`: readonly (`string` \| `RegExp`)[] \| `undefined`; `ok`: `true`; \} \| \{ `message`: `string`; `ok`: `false`; \}
