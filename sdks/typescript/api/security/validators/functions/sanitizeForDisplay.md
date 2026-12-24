# ~~Function: sanitizeForDisplay()~~

> **sanitizeForDisplay**(`input`): `string`

Defined in: [validators.ts:442](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L442)

HTML-entity-escape a value for display.

## Parameters

### input

`string`

Untrusted string.

## Returns

`string`

Entity-escaped output.

## Deprecated

Renamed to [escapeHtmlText](./escapeHtmlText), which says what it actually does. The
  old name suggested a general-purpose "make this safe to display" operation, and
  callers reasonably read it as attribute-safe — which entity escaping alone is not,
  for *unquoted* attributes. Behaviour is unchanged; only the name is.
