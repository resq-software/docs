# Function: isDate()

> **isDate**(`value`): `value is Date`

Defined in: [packages/types/src/guards.ts:1519](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1519)

Narrow `unknown` to `Date`, across realms.

**When to use**

Use when a `Date` may have crossed a boundary — `structuredClone`, a worker, a
`vm` context — where `instanceof Date` returns `false` for a real `Date`.

**Details**

The species tag does not care which realm minted the value, but the tag alone
is not enough: `Symbol.toStringTag` can forge it, and defining that symbol is a
normal thing for a date-wrapper class to do so `console.log` prints nicely. So
the tag is confirmed with a `[[DateValue]]` internal-slot probe —
`Date.prototype.getTime.call`, which throws for anything that merely claims the
tag — the same probe [isValidDate](./isValidDate) already used, and the same pattern as
[isMap](./isMap), [isSet](./isSet), and [isRegExp](./isRegExp).

This says nothing about whether the date is *usable* — see [isValidDate](./isValidDate).

**Example** (A `Date` is a `Date` even when it is nonsense)

```ts doctest
import { isDate } from "@resq-systems/types/guards";

isDate(new Date()); // => true
isDate(Date.now()); // => false
isDate(new Date("nope")); // => true
isDate({ [Symbol.toStringTag]: "Date" }); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Date`

`true` when `value` is a genuine `Date` from any realm.

## See

[isValidDate](./isValidDate)

## Since

0.2.0
