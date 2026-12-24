# Variable: toPositiveNumber

> `const` **toPositiveNumber**: (`n`) =&gt; [`PositiveNumber`](../type-aliases/PositiveNumber) = `positiveNumber.from`

Defined in: [packages/types/src/numeric.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L140)

Assert `n` is a [PositiveNumber](../type-aliases/PositiveNumber) and return it branded.

## Parameters

### n

`number`

## Returns

[`PositiveNumber`](../type-aliases/PositiveNumber)

## Throws

If `n` is not a finite number strictly greater than zero.
