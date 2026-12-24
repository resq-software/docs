# Function: truncate()

> **truncate**(`str`, `length`): `string`

Defined in: [packages/helpers/src/formatting/string.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/formatting/string.ts#L66)

Truncate a string to at most `length` characters, appending `"..."`
when truncated. The ellipsis is **additive** — the returned string
may be `length + 3` characters long when truncation occurs.

Operates on UTF-16 code units, so emoji and other surrogate-pair
code points may be split. Use `Intl.Segmenter` if you need
grapheme-cluster-safe truncation.

## Parameters

### str

`string`

Input string.

### length

`number`

Maximum number of code units to keep before
  appending the ellipsis.

## Returns

`string`

The original string when it fits, or `str.slice(0, length)
  + "..."`.

## Example

```ts
truncate("hello world", 5); // → "hello..."
truncate("hi", 5);          // → "hi"
```
