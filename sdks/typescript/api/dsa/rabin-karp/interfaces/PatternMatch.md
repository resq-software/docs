# Interface: PatternMatch

Defined in: [rabin-karp.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L41)

A single pattern occurrence within the searched text.

`line` and `column` are populated together, and only when the matcher's
`includeLineInfo` option is enabled — both are absent otherwise.

## Properties

### column?

> `optional` **column?**: `number`

Defined in: [rabin-karp.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L49)

One-based column within [line](#line); absent when line info is disabled.

***

### index

> **index**: `number`

Defined in: [rabin-karp.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L43)

Zero-based character offset of the match's first character in the text.

***

### line?

> `optional` **line?**: `number`

Defined in: [rabin-karp.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L47)

One-based line number of the match; absent when line info is disabled.

***

### match

> **match**: `string`

Defined in: [rabin-karp.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/rabin-karp.ts#L45)

The matched substring, sliced from the original (case-preserved) text.
