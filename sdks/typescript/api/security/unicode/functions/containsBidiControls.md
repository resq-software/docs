# Function: containsBidiControls()

> **containsBidiControls**(`input`): `boolean`

Defined in: [unicode/index.ts:286](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L286)

Detect bidirectional override characters.

Unlike the confusable checks, this is safe to run on **any** field. A bidi control
makes rendered text differ from its logical order — the "Trojan Source" technique
(CVE-2021-42574) — and no legitimate stored value needs one.

## Parameters

### input

`string`

String to test.

## Returns

`boolean`

`true` when a bidi embedding, override, or isolate control is present.
