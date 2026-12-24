# Function: isNonEmptyString()

> **isNonEmptyString**(`value`): `value is NonEmptyString`

Defined in: [packages/types/src/guards.ts:814](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L814)

Narrow `unknown` to a [NonEmptyString](../type-aliases/NonEmptyString).

**When to use**

Use to mint the proof a [NonEmptyString](../type-aliases/NonEmptyString) parameter demands, and at any
boundary where an empty string is a rejection rather than a value.

**Details**

Length-based, not truthiness-based: `"0"` and `"false"` are perfectly good
non-empty strings and pass. Whitespace also passes — `" "` has length; use
[isBlankString](./isBlankString) when whitespace should count as empty.

**Example** (Length, not truthiness)

```ts doctest
import { isNonEmptyString } from "@resq-systems/types/guards";

isNonEmptyString("0"); // => true
isNonEmptyString(" "); // => true
isNonEmptyString(""); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is NonEmptyString`

`true` when `value` is a string of length ≥ 1.

## See

 - [NonEmptyString](../type-aliases/NonEmptyString)
 - [isBlankString](./isBlankString)

## Since

0.2.0
