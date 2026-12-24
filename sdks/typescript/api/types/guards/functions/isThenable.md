# Function: isThenable()

> **isThenable**(`value`): `value is PromiseLike<unknown>`

Defined in: [packages/types/src/guards.ts:1476](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1476)

Narrow `unknown` to `PromiseLike<unknown>` — the same runtime check as
[isPromise](./isPromise), with the type it should have had.

**When to use**

Use for awaitability tests, which is what nearly every [isPromise](./isPromise) call
site actually is.

**Details**

`await` requires a `PromiseLike`, not a `Promise`. This one composes with
`compat.ts#Awaitable`, and it does not promise the `.catch` / `.finally` that a
bare thenable may not have. It delegates to [isPromise](./isPromise) so the two can
never drift apart.

**Example** (Branching on awaitability)

```ts doctest
import { isThenable } from "@resq-systems/types/guards";

const kindOf = (x: unknown): unknown => (isThenable(x) ? "awaitable" : x);

kindOf(Promise.resolve(1)); // => "awaitable"
kindOf(7); // => 7
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is PromiseLike<unknown>`

`true` when `value` is a thenable.

## See

[isPromise](./isPromise)

## Since

0.2.0
