# Function: isUndefined()

> **isUndefined**(`value`): `value is undefined`

Defined in: [packages/types/src/guards.ts:483](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L483)

Narrow `unknown` to `undefined`.

**When to use**

Use to distinguish "absent" from "explicitly null" in an API where the two mean
different things, and as the building block `predicate.ts#optionalOf` is
documented against.

**Example** (The two absences are not the same)

```ts doctest
import { isUndefined } from "@resq-systems/types/guards";

isUndefined(undefined); // => true
isUndefined(null); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is undefined`

`true` when `value` is `undefined`.

## See

 - [isNull](./isNull)
 - [isNullish](./isNullish)

## Since

0.2.0
