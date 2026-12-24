# Function: escapeHtmlAttribute()

> **escapeHtmlAttribute**(`input`): `string`

Defined in: [validators.ts:418](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L418)

HTML-entity-escape a value being inserted as an **attribute value**.

Everything [escapeHtmlText](./escapeHtmlText) escapes, plus backtick, equals, and whitespace —
the characters that let a payload break out of an *unquoted* attribute. That case is
precisely what generic "escape for display" helpers get wrong.

The ceiling on the unquoted case is injection of a valueless boolean attribute —
`autofocus`, `disabled`, `formnovalidate` — not script execution: an injected
`onmouseover=…` arrives with its `=` already escaped, so it lands as an attribute
whose *name* is the escaped text, with no handler bound.

Quote your attributes anyway. This makes an unquoted attribute survivable; it does
not make it correct.

## Parameters

### input

`string`

Untrusted string. Non-string or empty input yields `""`.

## Returns

`string`

Output safe to interpolate into a quoted or unquoted attribute value.
