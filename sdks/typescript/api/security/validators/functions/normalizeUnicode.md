# ~~Function: normalizeUnicode()~~

> **normalizeUnicode**(`input`): `string`

Defined in: [validators.ts:1021](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1021)

Fold non-ASCII lookalike characters onto ASCII and compose to NFC.

## Parameters

### input

`string`

Raw string from an untrusted source. Non-string input yields `""`.

## Returns

`string`

NFC-composed string with non-ASCII confusables folded to ASCII.

## Deprecated

Prefer `getSkeleton` and `analyzeIdentifier` from
  `@resq-systems/security/unicode`. Rewriting a user's identifier into a different
  string loses information and only *looks* safe — the durable pattern is to store
  what they typed, index its skeleton, and compare skeletons for collisions.

Now backed by the UTS #39 confusable tables rather than the previous 14-entry map,
so coverage is far wider. Combining marks are preserved (`e` + U+0301 still composes
to `é`) and ASCII characters are never rewritten.
