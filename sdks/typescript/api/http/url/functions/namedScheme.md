# Function: namedScheme()

> **namedScheme**(`input`): `string` \| `undefined`

Defined in: [packages/http/src/url.ts:139](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L139)

**`Internal`**

The scheme `input` names, lowercased, read as the URL parser reads it: leading
C0 controls and spaces are skipped (trailing ones cannot hold the `:`) and
every tab or newline is ignored, then a letter followed by letters, digits, `+`, `-` or `.` up to a
`:`. So `users:search` names `users`, while `/users:search`,
`./users:search` and `v1/items:batchGet` name none.

## Parameters

### input

`unknown`

## Returns

`string` \| `undefined`

The scheme without its `:`, or `undefined` when `input` names none
  (a relative reference) or is not a string.
