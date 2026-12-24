# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]-?: EmptyShape extends Pick<T, K> ? K : never }`\[keyof `T`\]

Defined in: [packages/types/src/object.ts:373](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L373)

The union of the keys of `T` that may be omitted — every key declared with a
`?` modifier.

**When to use**

Use it as the complement of [RequiredKeys](./RequiredKeys): to type a defaults object
(`Required<Pick<T, OptionalKeys<T>>>`), to prove a key really is omissible, or
to drive a "which of these did the caller actually pass" mapped type.

**Details**

Identical machinery to [RequiredKeys](./RequiredKeys) with the two branches swapped, so
for any ordinary object type the pair partitions `keyof T` exactly — no key is
reported by both, and none by neither. The one documented exception is a
*string* index signature: `keyof { [k: string]: number }` is `string | number`
(TypeScript admits the numeric alias of the same slot) while the optional half
reports `string` alone, so the two halves cover less than `keyof T`. They are
still disjoint. Do not treat the union of the halves as a drop-in for `keyof T`
on an index-signature type.

**Gotchas**

All of [RequiredKeys](./RequiredKeys)' gotchas apply unchanged — no distribution over a
union, index signatures land here rather than in [RequiredKeys](./RequiredKeys), and
arrays/tuples are out of scope. One more specific to this half: a *required*
key whose value type merely includes `undefined` is **not** optional under
`exactOptionalPropertyTypes`, so `OptionalKeys<{ a: string | undefined }>` is
`never`.

**Example** (Typing a defaults bag)

```ts
interface Config {
	readonly url: string;
	readonly retries?: number;
	readonly backoffMs?: number;
}

type Omissible = OptionalKeys<Config>; // "retries" | "backoffMs"
type Defaults = Required<Pick<Config, OptionalKeys<Config>>>;
```

## Type Parameters

### T

`T`

The object type to partition.

## See

 - [RequiredKeys](./RequiredKeys) — the other half of the partition.
 - [DeepPartial](./DeepPartial)

## Since

0.2.0
