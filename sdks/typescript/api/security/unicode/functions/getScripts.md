# Function: getScripts()

> **getScripts**(`input`): readonly [`UnicodeScript`](../type-aliases/UnicodeScript)[]

Defined in: [unicode/index.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L128)

Identify the scripts present in a string.

Script-neutral characters are ignored, so `alice-99` reports `["Latin"]` rather
than mixing in a phantom numeric script.

## Parameters

### input

`string`

String to analyze.

## Returns

readonly [`UnicodeScript`](../type-aliases/UnicodeScript)[]

Scripts present, in SCRIPT\_PATTERNS order. Includes `"Other"` when
  characters remain that match no known detector; `[]` for an entirely
  script-neutral string.

## Example

```ts
getScripts("paypal");    // ["Latin"]
getScripts("pаypal");    // ["Latin", "Cyrillic"]  ← the spoof
getScripts("東京タワー"); // ["Han", "Katakana"]     ← ordinary Japanese
```
