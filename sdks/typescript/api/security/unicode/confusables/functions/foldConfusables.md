# Function: foldConfusables()

> **foldConfusables**(`input`): `string`

Defined in: [unicode/confusables.ts:382](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/confusables.ts#L382)

Map non-ASCII lookalike characters onto their ASCII prototypes, preserving
everything else.

Unlike [getSkeleton](./getSkeleton) this is a *conservative* transform: accents and other
combining marks survive, ASCII characters are never rewritten, and the result stays
readable. `Ολγα` keeps its Greek letters only insofar as they are not Latin
lookalikes; `café` stays `café`.

Even so, prefer [getSkeleton](./getSkeleton) for collision checks and keep the original for
display. Rewriting a user's identifier into a different string is a lossy operation
that this function can only make *look* safe.

## Parameters

### input

`string`

Raw string. Non-string or empty input yields `""`.

## Returns

`string`

NFC-composed string with non-ASCII confusables folded to ASCII.

## Example

```ts
foldConfusables("pаypal"); // "paypal" — Cyrillic а folded
foldConfusables("café");    // "café"   — accent preserved
foldConfusables("HELLO");   // "HELLO"  — ASCII untouched
```
