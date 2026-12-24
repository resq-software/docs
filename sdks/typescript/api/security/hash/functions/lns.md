# Function: lns()

> **lns**(`str`): `string`

Defined in: [hash.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/hash.ts#L107)

Reversibly scramble a string by rotating character blocks and shifting digits.

A lightweight, non-cryptographic obfuscation: it reorders characters via a fixed
sequence of block rotations, reverses the result, and maps each digit `d` to
`d < 5 ? d + 5 : d > 5 ? d - 5 : d`. Provides obscurity, not security — do not
use it to protect secrets.

The input is split by code point, so astral characters (emoji, CJK extension
characters) stay intact and the output of a well-formed string is well-formed.
For BMP-only input the result is identical to a per-code-unit split.

Despite "scramble", the transform is **not a true inverse**: the digit map sends
both `0` and `5` to `5`, so any input containing those digits cannot be
recovered unambiguously. Non-digit characters (including whitespace) are only
reordered, never substituted. Deterministic and free of side effects.

## Parameters

### str

`string`

The string to transform.

## Returns

`string`

The transformed string, with the same code points as `str` (digits
  aside) and therefore the same UTF-16 length.
