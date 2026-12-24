# Function: isValidDate()

> **isValidDate**(`value`): `value is Date`

Defined in: [packages/types/src/guards.ts:1570](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1570)

Narrow `unknown` to a `Date` whose time value is a real number.

**When to use**

Use at every parse boundary that produces a `Date` — this is the guard everyone
forgets and the only one worth calling there.

**Details**

`new Date("garbage")` **is** a `Date`. It is a `Date` whose `getTime()` is
`NaN`, whose `toISOString()` throws `RangeError`, and which renders as
"Invalid Date" in the UI three screens later.

The time value is read through `Date.prototype.getTime.call` so an own
`getTime` property cannot lie. A tag-spoofing decoy is already rejected by
[isDate](./isDate), which performs the same slot probe.

**Example** (`toISOString` cannot throw after this)

```ts doctest
import { isValidDate } from "@resq-systems/types/guards";

const stamp = (input: string): string => {
	const at = new Date(input);
	if (!isValidDate(at)) throw new Error(`unparseable timestamp: ${input}`);
	return at.toISOString();
};

stamp("2026-01-01T00:00:00.000Z"); // => "2026-01-01T00:00:00.000Z"
isValidDate(new Date("nope")); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Date`

`true` when `value` is a `Date` with a non-`NaN` time value.

## See

[isDate](./isDate)

## Since

0.2.0
