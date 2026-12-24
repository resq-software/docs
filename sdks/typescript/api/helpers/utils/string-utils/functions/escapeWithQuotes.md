# Function: escapeWithQuotes()

> **escapeWithQuotes**(`text`, `char?`): `string`

Defined in: [packages/helpers/src/utils/string-utils.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/string-utils.ts#L41)

Quote and escape `text` with the given quote character (`'`, `"`, or `` ` ``).

NOTE: this is not safe for building CSS/DOM selectors.

## Parameters

### text

`string`

### char?

`string` = `"'"`

## Returns

`string`

## Throws

If `char` is not one of `'`, `"`, `` ` ``.
