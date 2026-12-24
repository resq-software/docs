# Function: invLerp()

> **invLerp**(`a`, `b`, `t`): `number`

Defined in: [packages/math/src/utils.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/utils.ts#L57)

Inverse of [lerp](./lerp): map a value in `[a, b]` back to its `[0, 1]` factor.

Returns `0` for a degenerate range (`a === b`) rather than dividing by zero.

## Parameters

### a

`number`

Range start.

### b

`number`

Range end.

### t

`number`

The value to locate within `[a, b]`.

## Returns

`number`

The interpolation factor, or `0` when the range has zero width.

## Example

```ts
invLerp(0, 10, 5); // → 0.5
```

## See

[lerp](./lerp)
