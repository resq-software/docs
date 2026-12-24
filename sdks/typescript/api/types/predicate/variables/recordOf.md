# Variable: recordOf

> `const` **recordOf**: \<`B`\>(`guard`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<`Record`\<`string`, `B`\>\>

Defined in: [packages/types/src/predicate.ts:1877](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1877)

Lift a guard over values into a guard over string-keyed records of them.

**When to use**

Use it for open-ended maps — HTTP headers, a bag of feature flags, any
`Record<string, T>` whose keys are not known ahead of time. Pairs with
[arrayOf](./arrayOf) for JSON-shaped data.

**Details**

Arrays and functions are rejected — a `Record<string, B>` claim should not be
satisfied by a `B[]`, even though one technically has string keys. Objects with a
`null` prototype pass, because `JSON.parse` output and `Object.create(null)` maps
are exactly the data this exists for. Under `noUncheckedIndexedAccess`, consumers
correctly see `B | undefined` at index sites on the result.

Enumeration runs over `Object.getOwnPropertyNames`, **not** `Object.values`, so a
non-enumerable own property is checked like any other. That distinction is the
difference between a guard and a lie: `Record<string, B>` promises `B` at every
string key, and `Object.defineProperty(o, "x", { value: evil })` installs a key
that `Object.values` cannot see but `o.x` still returns.

**Gotchas**

Two limits worth stating. **Inherited** properties are out of scope — a guard
cannot repair a polluted `Object.prototype`, and `Record` does not model the
prototype chain either; compose with `isPlainObject` from
`@resq-systems/types/guards` when the prototype matters. And a **getter** is read
exactly once, here, so a property that answers differently on the next read
escapes the proof, as it does for every runtime validator. Symbol-keyed
properties are deliberately ignored: the `string` index signature makes no claim
about them.

**Example** (A header map, and a hidden key that must not slip through)

```ts doctest
import { recordOf } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

const isHeaders = recordOf(isString);

isHeaders({ "content-type": "application/json" }); // => true

const smuggled = {};
Object.defineProperty(smuggled, "x", { value: 1, enumerable: false });

isHeaders(smuggled); // => false
```

## Type Parameters

### B

`B`

The value type.

## Parameters

### guard

[`TypeGuard`](../type-aliases/TypeGuard)\<`B`\>

The per-value guard.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<`Record`\<`string`, `B`\>\>

A guard proving `Record<string, B>`.

## See

 - [arrayOf](./arrayOf)
 - [structOf](./structOf)

## Since

0.2.0
