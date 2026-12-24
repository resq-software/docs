# Function: validateSafeEmail()

> **validateSafeEmail**(`input`): `boolean`

Defined in: [validators.ts:1145](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1145)

Validate an email address.

Two checks: an RFC-shaped format match (length-bounded first, so the pattern never
sees an unbounded string), and UTS #39 identifier analysis of the **domain**, where
a mixed-script host is the IDN homograph attack — `аpple.com` with a Cyrillic `а`
resolves somewhere else entirely.

The local part is not confusable-checked: it is not a routable identifier, and
flagging it would reject legitimate internationalized mailboxes.

## Parameters

### input

`string`

Candidate address.

## Returns

`boolean`

`true` when the format is valid and the domain is not a script mix.
