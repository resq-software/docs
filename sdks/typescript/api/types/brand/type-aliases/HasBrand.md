# Type Alias: HasBrand\<T, B\>

> **HasBrand**\<`T`, `B`\> = \[`T`\] *extends* \[[`Tag`](../interfaces/Tag)\<`B`\>\] ? `true` : `false`

Defined in: [packages/types/src/brand.ts:258](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L258)

`true` when `T` carries the brand `B`, `false` otherwise.

**When to use**

Use it as assertion vocabulary in a `*.test-d.ts` file — "this constructor
really returns something branded `"Email"`" — or as the condition of a
conditional type that must branch on a proof rather than on a shape.

**Details**

Because [Tag](../interfaces/Tag) intersects, a value branded `"A"` *and* `"B"` satisfies
`HasBrand<…, "A">` and `HasBrand<…, "B">` independently. `T` is wrapped in a
tuple so the check does not distribute over a union `T`: a union answers
`true` only when **every** member carries `B`.

**Example** (Asserting a brand survived a composition)

```ts doctest
import type { Brand, HasBrand } from "@resq-systems/types/brand";

type Email = Brand<string, "Email">;
type Verified = Brand<Email, "Verified">;

const keptEmail: HasBrand<Verified, "Email"> = true; // => true
const alsoVerified: HasBrand<Verified, "Verified"> = true; // => true
const notAUserId: HasBrand<Email, "UserId"> = false; // => false
```

## Type Parameters

### T

`T`

The type to inspect.

### B

`B` *extends* `PropertyKey`

The brand key to look for.

## See

 - [BrandsOf](./BrandsOf)
 - [Unbrand](./Unbrand)

## Since

0.2.0
