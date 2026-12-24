# Function: containsHomoglyphs()

> **containsHomoglyphs**(`input`): [`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Defined in: [validators.ts:264](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L264)

Detect visually confusable characters in a **protected identifier**.

Backed by UTS #39 script analysis rather than a hand-written lookalike table, so it
reports the actual signal — a Latin/Cyrillic mix in `pаypal` — instead of flagging
every non-ASCII character. Single-script values are not confusable with anything, so
`Ольга Иванова` and `東京タワー` pass where the previous implementation rejected both.

Scope this to usernames, domains, org names, and package names. Do **not** run it on
prose or on people's names — see [validatePersonName](./validatePersonName).

## Parameters

### input

`string`

Identifier to scan.

## Returns

[`ThreatFinding`](../../threats/types/interfaces/ThreatFinding)[]

Empty array, or a single finding of type `"homoglyph"`.
