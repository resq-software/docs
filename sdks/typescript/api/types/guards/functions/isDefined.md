# Function: isDefined()

> **isDefined**\<`T`\>(`value`): `value is Exclude<T, undefined>`

Defined in: [packages/types/src/guards.ts:670](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L670)

Narrow away `undefined`, **keeping `null`**.

**When to use**

Use when `undefined` means "not supplied" and `null` is a legitimate value you
must not drop — a sparse patch, a partially applied config.

**Details**

Migrated verbatim from `@resq-systems/helpers`, signature included. It is
`Exclude<T, undefined>` and not `NonNullable<T>` because the two differ: this
guard passes `null` through, which is the whole reason it exists alongside
[isNonNullish](./isNonNullish).

**Example** (Filtering out only the undefined)

```ts doctest
import { isDefined } from "@resq-systems/types/guards";

const xs: (number | undefined | null)[] = [1, undefined, null];

xs.filter(isDefined); // => [1, null]
```

## Type Parameters

### T

`T`

The input type.

## Parameters

### value

`T`

The value to test.

## Returns

`value is Exclude<T, undefined>`

`true` when `value` is not `undefined`.

## See

 - [isNonNull](./isNonNull)
 - [isNonNullish](./isNonNullish)

## Since

0.2.0
