# Function: isNull()

> **isNull**(`value`): `value is null`

Defined in: [packages/types/src/guards.ts:515](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L515)

Narrow `unknown` to `null`.

**When to use**

Use when `null` is a meaningful sentinel distinct from `undefined` — a cleared
field, a SQL `NULL`, a JSON leaf.

**Details**

Implemented as `value === null`, never as a `typeof` check — `typeof null` is
`"object"`, the oldest trap in the language, and a `typeof`-based
implementation of this guard would be flatly wrong.

**Example** (Null is not undefined)

```ts doctest
import { isNull } from "@resq-systems/types/guards";

isNull(null); // => true
isNull(undefined); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is null`

`true` when `value` is exactly `null`.

## See

 - [isUndefined](./isUndefined)
 - [isNullish](./isNullish)

## Since

0.2.0
