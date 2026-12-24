# Function: refineAll()

> **refineAll**\<`T`, `B`, `R`\>(`first`, ...`rest`): [`BrandRefiner`](../interfaces/BrandRefiner)\<`T`, `B` \| `R`\[`number`\]\>

Defined in: [packages/types/src/brand.ts:443](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L443)

Combine two or more [BrandRefiner](../interfaces/BrandRefiner)s over the same carrier into a single
refiner that applies **every** brand at once.

**When to use**

Use it when a value must satisfy several independent constraints that are
each worth naming on their own — a slug is `NonEmpty` *and* `Trimmed`, an
upload path is `Relative` *and* `Contained` — and you want one constructor at
the trust boundary without collapsing the individual brands into a single
vague `"Valid"` tag. Each part stays reusable, and the combined value is
accepted anywhere any one of the parts is expected.

**Details**

The result is branded with the union of the input keys, and
`Brand<T, "A" | "B">` is mutually assignable with `Brand<Brand<T, "A">, "B">`
— so the combined value satisfies a `Brand<T, "A">` parameter and a
`Brand<T, "B">` parameter independently.

Composition is over the **public** surface: the combined predicate is
`first.is(value) && rest.every((r) => r.is(value))`. Nothing about
[brandRefiner](./brandRefiner) or the objects it returns changes, so a hand-built
`BrandRefiner` object literal composes just as well as a generated one.

Checks run left to right and short-circuit on the first failure. There is no
accumulation: `.from` reports *that* the value failed, never *which*
constraint failed, and — like [brandRefiner](./brandRefiner) — never interpolates the
offending value, because these run at trust boundaries on data that may be
sensitive. When you need labelled, accumulated failures, reach for a parser
rather than a refiner.

**Gotchas**

The carrier is pinned by the **first** refiner. Passing a later refiner over a
different carrier is a compile error on that argument (`BrandRefiner<number,
…&gt;` is not assignable to `BrandRefiner&lt;string, …&gt;`), which is the intended
failure — there is no meaningful "common base" to fall back to.

**Example** (One constructor, two independent proofs)

```ts doctest
import { type Brand, brandRefiner, refineAll } from "@resq-systems/types/brand";

type NonEmpty = Brand<string, "NonEmpty">;
type Trimmed = Brand<string, "Trimmed">;

const NonEmpty = brandRefiner<string, "NonEmpty">((s) => s.length > 0, "non-empty");
const Trimmed = brandRefiner<string, "Trimmed">((s) => s === s.trim(), "trimmed");

const Slug = refineAll(NonEmpty, Trimmed);

// The combined value satisfies each brand on its own.
const slug: NonEmpty & Trimmed = Slug.from("hello"); // => "hello"
const padded = Slug.is(" hello "); // => false
const empty = Slug.coerce(""); // => null
```

## Type Parameters

### T

`T`

The shared carrier type, pinned by `first`.

### B

`B` *extends* `PropertyKey`

The brand key applied by `first`.

### R

`R` *extends* readonly `PropertyKey`[]

The tuple of brand keys applied by `rest`.

## Parameters

### first

[`BrandRefiner`](../interfaces/BrandRefiner)\<`T`, `B`\>

The first refiner; it fixes the carrier for the whole call.

### rest

...\{ readonly \[I in string \| number \| symbol\]: BrandRefiner\<T, R\[I\]\> \}

Any further refiners over the same carrier.

## Returns

[`BrandRefiner`](../interfaces/BrandRefiner)\<`T`, `B` \| `R`\[`number`\]\>

A refiner for `Brand<T, B | R[number]>` whose checks all hold.

## See

 - [brandRefiner](./brandRefiner)
 - [BrandRefiner](../interfaces/BrandRefiner)
 - [BrandsOf](../type-aliases/BrandsOf)

## Since

0.2.0
