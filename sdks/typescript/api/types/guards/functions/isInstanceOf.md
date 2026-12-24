# Function: isInstanceOf()

> **isInstanceOf**\<`C`\>(`ctor`): [`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`InstanceType`\<`C`\>\>

Defined in: [packages/types/src/guards.ts:2170](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2170)

Build a guard from a constructor — the curried, composable `instanceof`.

**When to use**

Use when the check must be stored, passed to `predicate.ts#anyOf`, or handed
straight to `Array.prototype.filter`, and the values have not crossed a realm
boundary.

**Details**

The constraint is `abstract new` so abstract base classes are accepted, which
is usually the whole point of an `instanceof` check in the first place.

*Cross-realm caveat:* `instanceof` compares prototype chains, so this returns
`false` for a value that crossed a realm boundary — a worker, an iframe, a `vm`
context, `structuredClone`. For the built-ins that actually travel, prefer the
tag-based guards above ([isMap](./isMap), [isSet](./isSet), [isDate](./isDate),
[isRegExp](./isRegExp), [isError](./isError), [isURL](./isURL)).

**Example** (Filtering a mixed array down to errors)

```ts doctest
import { isInstanceOf } from "@resq-systems/types/guards";

const results: unknown[] = [new Error("a"), "b", new TypeError("c")];

results.filter(isInstanceOf(Error)).map((error) => error.message); // => ["a", "c"]
```

## Type Parameters

### C

`C` *extends* new (...`args`) =&gt; `unknown`

The constructor type.

## Parameters

### ctor

`C`

The constructor to test against.

## Returns

[`TypeGuard`](../../predicate/type-aliases/TypeGuard)\<`InstanceType`\<`C`\>\>

A guard narrowing `unknown` to `InstanceType<C>`.

## See

 - [isConstructor](./isConstructor)
 - [isError](./isError)

## Since

0.2.0
