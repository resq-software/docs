# Variable: orderString

> `const` **orderString**: [`Order`](../type-aliases/Order)\<`string`\>

Defined in: [packages/types/src/order.ts:646](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L646)

Lexicographic ordering of strings by UTF-16 code unit, case-sensitive.

**When to use**

Use it for identifiers, keys, enum tags, and anything else where a stable
machine ordering is what you want.

**Details**

Compares with `<`, so it is the same ordering `Array.prototype.sort` uses by
default and the same one `Object.keys` produces for non-integer keys. It is
**not** locale-aware: every uppercase ASCII letter sorts before every
lowercase one, and accented characters sort by code unit. For human-facing
lists use `fromCompare((a, b) => a.localeCompare(b))`.

Prefix-named rather than called `String`, so it never shadows the global and
needs no `export { String_ as String }` dance. Matches `guards.isString`.

**Example** (Machine ordering is case-sensitive)

```ts doctest
import { orderString } from "@resq-systems/types/order";

orderString("a", "b"); // => -1
orderString("B", "a"); // => -1
const sorted = ["b", "A", "a"].sort(orderString); // => ["A", "a", "b"]
```

## See

[fromCompare](./fromCompare)

## Since

0.2.0
