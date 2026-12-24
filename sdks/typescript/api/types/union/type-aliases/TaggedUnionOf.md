# Type Alias: TaggedUnionOf\<K, M\>

> **TaggedUnionOf**\<`K`, `M`\> = `{ [T in keyof M]: Simplify<Record<K, T> & M[T]> }`\[keyof `M`\]

Defined in: [packages/types/src/union.ts:522](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L522)

Build a discriminated union from a payload map, keyed on any discriminant you
choose.

**When to use**

Use when you are *declaring* a union rather than consuming one, and you want
the tag literal and the map key to be structurally incapable of drifting apart.

**Details**

The inverse of [TagMapOf](./TagMapOf): you write the interesting part (the
per-variant payloads) once and the tag property is woven in for you.

Reuses `Simplify` from `@resq-systems/types/object` so the result hovers as a
flat object literal rather than as `Record<"type", "a"> & { x: number }`.

**Example** (Declaring a union from its payloads)

```ts doctest
import type { TaggedUnionOf } from "@resq-systems/types/union";

// { type: "click"; x: number; y: number } | { type: "key"; code: string }
type Event = TaggedUnionOf<"type", {
	click: { x: number; y: number };
	key: { code: string };
}>;

const witness: Event = { type: "click", x: 1, y: 2 };

witness.type; // => "click"
```

## Type Parameters

### K

`K` *extends* `string`

The discriminant key to inject.

### M

`M` *extends* `Record`\<`string`, `object`\>

A map from tag value to that variant's payload.

## See

[TagMapOf](./TagMapOf)

## Since

0.2.0
