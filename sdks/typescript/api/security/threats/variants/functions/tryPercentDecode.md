# Function: tryPercentDecode()

> **tryPercentDecode**(`input`): `string`

Defined in: [threats/variants.ts:147](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/threats/variants.ts#L147)

Percent-decode a string, tolerating malformed sequences.

`decodeURIComponent` throws `URIError` on an invalid escape (`%zz`, a lone `%`, a
truncated surrogate pair). That failure is itself telemetry — well-formed clients
do not emit it — so the caller gets `null` and the `raw` variant stays scannable
instead of the whole scan aborting.

## Parameters

### input

`string`

Possibly percent-encoded string.

## Returns

`string`

The decoded string, or `null` when the input contains no `%` or is not
  validly encoded.
