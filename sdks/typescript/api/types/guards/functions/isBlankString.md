# Function: isBlankString()

> **isBlankString**(`value`): `value is string`

Defined in: [packages/types/src/guards.ts:848](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L848)

Test whether a value is a string that is empty or contains only whitespace.

**When to use**

Use when whitespace should count as absent: a form field, a CSV cell, a
pasted identifier.

**Details**

Unbranded on purpose. "Blank" is a *rejection reason*, not a contract anyone
downstream requires — no function ever asks for a blank string, it only ever
refuses one — so there is nothing worth carrying in the type beyond `string`.

**Example** (Whitespace counts as blank)

```ts doctest
import { isBlankString } from "@resq-systems/types/guards";

isBlankString(""); // => true
isBlankString("\n\t  "); // => true
isBlankString("x"); // => false
isBlankString(null); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is string`

`true` when `value` is a string whose trimmed length is zero.

## See

[isNonEmptyString](./isNonEmptyString)

## Since

0.2.0
