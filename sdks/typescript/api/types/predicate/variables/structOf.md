# Variable: structOf

> `const` **structOf**: \<`R`\>(`fields`) =&gt; [`TypeGuard`](../type-aliases/TypeGuard)\<[`Simplify`](../../object/type-aliases/Simplify)\<`{ [K in keyof R]: Out<R[K]> }`\>\>

Defined in: [packages/types/src/predicate.ts:1946](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L1946)

Build an object guard from a map of per-field guards.

**When to use**

Use it for composite validation with zero dependencies — it is the answer to "do
I need a schema library for this?" for shapes that are merely shapes.

**Details**

The result type is flattened through `Simplify`, so hover output reads
`{ id: string; age: number }` instead of a mapped-type expression. The field
guards must be [TypeGuard](../type-aliases/TypeGuard)s — guards whose domain is genuinely `unknown` —
because that is what they are handed. A `Refinement<string, …>` such as a brand
guard is rejected at compile time; wrap it with [compose](./compose):
`compose(isString, UserId.is)`.

**Gotchas**

Three behaviors worth knowing. Extra properties are ignored — this is a
structural check, not an exact one. Under `exactOptionalPropertyTypes`, a field
built with [optionalOf](./optionalOf) produces a **required key whose value may be
`undefined`**, not an optional key; a missing property still passes at runtime,
because reading it yields `undefined`. And fields are read with an ordinary
property access, so a value **inherited** from the prototype chain satisfies a
field — deliberate, so a class instance whose field is a prototype getter passes,
but it does mean a polluted `Object.prototype` can satisfy a required field on a
`JSON.parse` payload that does not carry it.

**Example** (Validating a user payload)

```ts doctest
import { arrayOf, optionalOf, structOf } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

const isUser = structOf({
  id: isString,
  tags: arrayOf(isString),
  meta: optionalOf(isNumber),
});

isUser({ id: "a", tags: ["x"] }); // => true
isUser({ id: "a", tags: ["x"], meta: "no" }); // => false
```

## Type Parameters

### R

`R` *extends* `Record`\<`string`, [`TypeGuard`](../type-aliases/TypeGuard)\<`unknown`\>\>

The record of field guards.

## Parameters

### fields

`R`

Map from property name to the guard for that property.

## Returns

[`TypeGuard`](../type-aliases/TypeGuard)\<[`Simplify`](../../object/type-aliases/Simplify)\<`{ [K in keyof R]: Out<R[K]> }`\>\>

A guard proving an object with those fields.

## See

 - [tupleOf](./tupleOf)
 - [recordOf](./recordOf)
 - [optionalOf](./optionalOf)

## Since

0.2.0
