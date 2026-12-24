# Function: isNonNull()

> **isNonNull**\<`T`\>(`value`): `value is Exclude<T, null>`

Defined in: [packages/types/src/guards.ts:702](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L702)

Narrow away `null`, **keeping `undefined`**.

**When to use**

Use when `null` is your "absent" sentinel and `undefined` is a legitimate value
— the mirror image of [isDefined](./isDefined).

**Details**

Migrated verbatim from `@resq-systems/helpers`.

**Example** (Filtering out only the nulls)

```ts doctest
import { isNonNull } from "@resq-systems/types/guards";

const xs: (string | null | undefined)[] = ["a", null, undefined];

xs.filter(isNonNull); // => ["a", undefined]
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

`value is Exclude<T, null>`

`true` when `value` is not `null`.

## See

 - [isDefined](./isDefined)
 - [isNonNullish](./isNonNullish)

## Since

0.2.0
