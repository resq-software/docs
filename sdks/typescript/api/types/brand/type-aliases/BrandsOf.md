# Type Alias: BrandsOf\<T\>

> **BrandsOf**\<`T`\> = `T` *extends* [`Tag`](../interfaces/Tag)\<infer B\> ? `B` : `never`

Defined in: [packages/types/src/brand.ts:142](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L142)

The union of brand keys carried by `T`, or `never` when `T` is unbranded.

**When to use**

Use it when a type must *name* the brands it is looking at rather than assume
them — writing a `*.test-d.ts` assertion that a smart constructor really
applied the brand you meant, or deriving a lookup keyed by brand name. It is
also the substrate for [Unbrand](./Unbrand) and [HasBrand](./HasBrand).

**Details**

[Tag](../interfaces/Tag) intersects rather than collapses, and inference distributes across
the intersected carriers, so a doubly branded type yields a *union* of keys:
`BrandsOf<Brand<Brand<string, "A">, "B">>` is `"A" | "B"`. An unbranded type
has no [Tag](../interfaces/Tag) to match, so the conditional falls through to `never` —
which is also how `[BrandsOf<T>] extends [never]` becomes a usable
"is this branded at all?" probe.

**Example** (Reading the brand set off a nominal type)

```ts doctest
import type { Brand, BrandsOf } from "@resq-systems/types/brand";

type Email = Brand<string, "Email">;
type Verified = Brand<Email, "Verified">;

const single: BrandsOf<Email> = "Email"; // => "Email"
const nested: BrandsOf<Verified>[] = ["Email", "Verified"]; // => ["Email", "Verified"]

// An unbranded type has no tag to match, so `BrandsOf<string>` is `never`
// and the only inhabitant of `never[]` is the empty array.
const unbranded: BrandsOf<string>[] = [];
const count = unbranded.length; // => 0
```

## Type Parameters

### T

`T`

The type to inspect. It need not be branded.

## See

 - [Unbrand](./Unbrand)
 - [HasBrand](./HasBrand)
 - [Tag](../interfaces/Tag)

## Since

0.2.0
