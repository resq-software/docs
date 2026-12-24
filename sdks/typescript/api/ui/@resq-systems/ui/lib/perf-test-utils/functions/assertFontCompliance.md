# Function: assertFontCompliance()

> **assertFontCompliance**(`source`, `file`): `void`

Defined in: [packages/ui/src/lib/perf-test-utils.ts:907](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/lib/perf-test-utils.ts#L907)

Enforce typography rules from `STYLE_GUIDE.md`. Walks the
built-in `FONT_RULES` map and, when the file path matches a rule,
verifies the source contains every required class
(`font-mono uppercase` for buttons/badges/labels, `font-display`
for titles).

## Parameters

### source

`string`

### file

`string`

## Returns

`void`

## Throws

Naming the first required class missing from a file that
  matches a FONT\_RULES entry.
