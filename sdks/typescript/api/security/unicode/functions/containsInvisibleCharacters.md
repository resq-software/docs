# Function: containsInvisibleCharacters()

> **containsInvisibleCharacters**(`input`): `boolean`

Defined in: [unicode/index.ts:301](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/unicode/index.ts#L301)

Detect zero-width and other invisible formatting characters.

Note that U+200C/U+200D (ZWNJ/ZWJ) are required for correct rendering of Persian,
Hindi, and several other scripts, and appear in ordinary emoji sequences. Treat a
hit as a reason to compare skeletons, not as grounds for rejection.

## Parameters

### input

`string`

String to test.

## Returns

`boolean`

`true` when an invisible formatting character is present.
