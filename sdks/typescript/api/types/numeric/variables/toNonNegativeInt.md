# Variable: toNonNegativeInt

> `const` **toNonNegativeInt**: (`n`) =&gt; [`NonNegativeInt`](../type-aliases/NonNegativeInt) = `nonNegativeInt.from`

Defined in: [packages/types/src/numeric.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L118)

Assert `n` is a [NonNegativeInt](../type-aliases/NonNegativeInt) and return it branded.

## Parameters

### n

`number`

## Returns

[`NonNegativeInt`](../type-aliases/NonNegativeInt)

## Throws

If `n` is not an integer greater than or equal to zero.
