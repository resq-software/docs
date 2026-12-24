# Function: isString()

> **isString**(`value`): `value is string`

Defined in: [packages/types/src/guards.ts:181](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L181)

Narrow `unknown` to `string`.

**When to use**

Use at any boundary where a value that *ought* to be text has the static type
`unknown` — a header lookup, a `process.env` read, a parsed request body — and
you want the compiler to hold you to the answer afterwards.

**Details**

The `typeof` check and nothing more: a boxed `new String("x")` is an object,
not a `string`, and is correctly rejected.

**Example** (Guarding a header lookup)

```ts doctest
import { isString } from "@resq-systems/types/guards";

const headers: Record<string, unknown> = { "x-request-id": "abc" };
const header: unknown = headers["x-request-id"];
const id = isString(header) ? header.toUpperCase() : "unknown";

id; // => "ABC"
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is string`

`true` when `value` is a primitive string.

## See

[isNonEmptyString](./isNonEmptyString)

## Since

0.2.0
