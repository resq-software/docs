# Function: getSkeleton()

> **getSkeleton**(`input`): `string`

Defined in: [unicode/confusables.ts:341](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/confusables.ts#L341)

Generate a UTS #39-style confusable skeleton.

Pipeline: decompose to NFD, drop invisible and combining code points, fold each
remaining code point through the confusable tables, recompose to NFC.

Two strings with equal skeletons are visually confusable. That is *all* an equal
skeleton means — in particular it does not mean the strings are equivalent, and the
skeleton is neither a display nor a storage form. Accents are dropped and the
`I/l/1` and `O/o/0` families collapse across case, so `José`, `Jose`, and `J0sé`
share a skeleton by design.

## Parameters

### input

`string`

Raw string. Non-string or empty input yields `""`.

## Returns

`string`

The comparison key.

## Example

```ts
// Cyrillic а in an otherwise Latin string.
getSkeleton("pаypal") === getSkeleton("paypal"); // true
getSkeleton("paypaI") === getSkeleton("paypal");      // true — I folds to l
```
