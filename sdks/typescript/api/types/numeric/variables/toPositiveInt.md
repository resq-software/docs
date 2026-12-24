# Variable: toPositiveInt

> `const` **toPositiveInt**: (`n`) =&gt; [`PositiveInt`](../type-aliases/PositiveInt) = `positiveInt.from`

Defined in: [packages/types/src/numeric.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L107)

Assert `n` is a [PositiveInt](../type-aliases/PositiveInt) and return it branded.

## Parameters

### n

`number`

## Returns

[`PositiveInt`](../type-aliases/PositiveInt)

## Throws

If `n` is not an integer strictly greater than zero.
