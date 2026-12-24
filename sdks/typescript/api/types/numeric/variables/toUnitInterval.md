# Variable: toUnitInterval

> `const` **toUnitInterval**: (`n`) =&gt; [`UnitInterval`](../type-aliases/UnitInterval) = `unitInterval.from`

Defined in: [packages/types/src/numeric.ts:151](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/numeric.ts#L151)

Assert `n` is a [UnitInterval](../type-aliases/UnitInterval) and return it branded.

## Parameters

### n

`number`

## Returns

[`UnitInterval`](../type-aliases/UnitInterval)

## Throws

If `n` is not a finite number within the closed range `[0, 1]`.
