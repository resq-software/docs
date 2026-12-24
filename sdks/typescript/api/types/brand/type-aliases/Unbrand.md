# Type Alias: Unbrand\<T\>

> **Unbrand**\<`T`\> = \[[`BrandsOf`](./BrandsOf)\<`StripIntersection`\<`T`\>\>\] *extends* \[`never`\] ? `StripIntersection`\<`T`\> : `StripUnionForm`\<`T`\>

Defined in: [packages/types/src/brand.ts:217](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L217)

The carrier underneath a brand: `Unbrand<Brand<string, "Email">>` is `string`.
A type with no brand is returned unchanged.

**When to use**

Use it wherever code today writes `value as string` purely because there was
no way to *name* a brand's carrier — a sanitizer that must hand its result to
a raw-string sink, a serializer that has to widen before writing JSON, or a
generic helper whose return type is "the same thing, minus the proof". Naming
the carrier turns an unchecked cast into a derivation that stays correct when
the brand's carrier changes.

**Details**

Brands are spelled two different ways that mean the same thing —
`Brand<Brand<T, "A">, "B">` (nested, intersected tags) and
`Brand<T, "A" | "B">` (a single tag over a union of keys) — and they are
mutually assignable. Each spelling needs a different subtraction, so this type
probes with the intersected form first and falls back to the union form when
a residual brand survives.

**Gotchas**

The two-branch fallback is **load-bearing**. `StripIntersection` alone is
wrong on the union-key spelling and `StripUnionForm` alone is wrong on the
nested spelling, and both failures are silent — you get a still-branded type
back instead of a compile error. All six cases are pinned by
`Expect<Equal<...>>` in `brand.test-d.ts`; do not "simplify" this without
re-running them.

**Example** (Widening back to the carrier without a cast)

```ts doctest
import { type Brand, brandRefiner, type Unbrand } from "@resq-systems/types/brand";

type Email = Brand<string, "Email">;
const Email = brandRefiner<string, "Email">((s) => s.includes("@"), "email");

// `Unbrand<Email>` is `string`, so no cast is needed at the widening boundary.
const raw: Unbrand<Email> = Email.from("a@b.com");
const shouted = raw.toUpperCase(); // => "A@B.COM"
```

## Type Parameters

### T

`T`

The branded type to unwrap. It need not be branded.

## See

 - [BrandsOf](./BrandsOf)
 - [Brand](./Brand)

## Since

0.2.0
