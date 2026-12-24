# Function: hasTag()

> **hasTag**\<`K`\>(`value`, `key`): `value is Record<K, PropertyKey>`

Defined in: [packages/types/src/union.ts:579](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L579)

Check whether a value is an object carrying a usable tag at `key`.

**When to use**

Use as the entry point from `unknown` into tagged-union land — typically on
freshly parsed JSON, a `catch` binding, or a message from another process.
After this returns, the value is safe to hand to [matchTag](./matchTag) or to a guard
minted by [byTag](./byTag).

**Details**

Rejects `null`, primitives, and objects whose tag slot holds an object, an
array, `undefined`, or a boolean — a "tag" that cannot key a record is not a
tag, and treating it as one is how you end up looking up `handlers[undefined]`.

The proof is the open `Record<K, PropertyKey>`, which is why the tag guards
narrow through [MemberByTagOr](../type-aliases/MemberByTagOr) rather than [MemberByTag](../type-aliases/MemberByTag): an open
record has no literal members for `Extract` to find.

The value under test is the **first** parameter, so this is never dualized —
see the module overview for the `Array.prototype` failure mode that rules it
out.

**Example** (Entering from `unknown`)

```ts doctest
import { hasTag } from "@resq-systems/types/union";

const raw: unknown = JSON.parse(`{"kind":"circle","radius":2}`);

// Inside the guard, `raw` is Record<"kind", PropertyKey>.
const tag = hasTag(raw, "kind") ? String(raw.kind) : "untagged";
tag; // => "circle"

hasTag({ kind: {} }, "kind"); // => false
hasTag(null, "kind"); // => false
```

## Type Parameters

### K

`K` *extends* `PropertyKey`

The discriminant key, inferred from `key`.

## Parameters

### value

`unknown`

Any value, typically freshly parsed JSON.

### key

`K`

The discriminant property to look for.

## Returns

`value is Record<K, PropertyKey>`

`true` when `value` carries a `PropertyKey` at `key`.

## See

 - [isTagged](./isTagged)
 - [isTaggedWith](./isTaggedWith)
 - [MemberByTagOr](../type-aliases/MemberByTagOr)

## Since

0.2.0
