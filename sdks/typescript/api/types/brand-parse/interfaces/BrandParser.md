# Interface: BrandParser\<T, B\>

Defined in: [packages/types/src/brand-parse.ts:228](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L228)

A `BrandRefiner` that can also report *why* a value was rejected.

**When to use**

Use as the annotation for anything built by [brandParser](../functions/brandParser), and as the
parameter type when a function wants "a brand smart-constructor that can
explain itself". Where only `is` / `from` / `coerce` are needed, keep
accepting the narrower `BrandRefiner` — every `BrandParser` is one.

**Details**

A **sibling** interface, deliberately not a widening of `BrandRefiner`.
`@resq-systems/types@0.1.0` is published, and an external consumer who hand-
builds `const r: BrandRefiner<string, "X"> = { is, from, coerce, unsafe }`
would stop compiling if `parse` were added to the base. Classified honestly:
technically breaking, practically additive — and the sibling route costs
nothing, so there is no reason to take the risk.

The inherited members keep their meaning exactly: `is` is a type guard, `from`
throws, `coerce` returns `null`, `unsafe` casts. Only `from`'s thrown type
differs from `brandRefiner`'s — see **Gotchas** on [brandParser](../functions/brandParser).

**Example** (Accepting the narrow contract, supplying the wide one)

```ts doctest
import type { Brand, BrandRefiner } from "@resq-systems/types/brand";
import { type BrandParser, brandParser } from "@resq-systems/types/brand-parse";

type Slug = Brand<string, "Slug">;

const Slug: BrandParser<string, "Slug"> = brandParser<string, "Slug">(
  [
    ["lowercase", (s) => s === s.toLowerCase()],
    ["no spaces", (s) => !s.includes(" ")],
  ],
  "Slug",
);

// A `BrandParser` is a `BrandRefiner`, so narrow consumers need no change.
const refiner: BrandRefiner<string, "Slug"> = Slug;
const accepted = refiner.is("hello-world"); // => true

// ...but the parser also says which rules were broken.
const broken = Slug.failures("Hello World"); // => ["lowercase", "no spaces"]
```

## See

 - [brandParser](../functions/brandParser)
 - [BrandError](../classes/BrandError)

## Since

0.2.0

## Extends

- [`BrandRefiner`](../../brand/interfaces/BrandRefiner)\<`T`, `B`\>

## Type Parameters

### T

`T`

The carrier type (e.g. `string`, `number`).

### B

`B` *extends* `PropertyKey`

The brand name (e.g. `"IPv4"`).

## Properties

### coerce

> `readonly` **coerce**: (`value`) =&gt; [`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\> \| `null`

Defined in: [packages/types/src/brand.ts:315](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L315)

Return the branded value if valid, or `null` — the total, throw-free
counterpart of [from](../../brand/interfaces/BrandRefiner#from). Compose with `?.` / `??`.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\> \| `null`

#### Inherited from

[`BrandRefiner`](../../brand/interfaces/BrandRefiner).[`coerce`](../../brand/interfaces/BrandRefiner#coerce)

***

### failures

> `readonly` **failures**: (`value`) =&gt; readonly `string`[]

Defined in: [packages/types/src/brand-parse.ts:238](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L238)

The labels of every constraint this value fails, in declaration order. An
empty array means the value is valid.

#### Parameters

##### value

`T`

#### Returns

readonly `string`[]

***

### from

> `readonly` **from**: (`value`) =&gt; [`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>

Defined in: [packages/types/src/brand.ts:310](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L310)

Assert the value is valid and return it branded, throwing a `TypeError`
otherwise. Use at trust boundaries where an invalid value is a bug.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>

#### Inherited from

[`BrandRefiner`](../../brand/interfaces/BrandRefiner).[`from`](../../brand/interfaces/BrandRefiner#from)

***

### is

> `readonly` **is**: (`value`) =&gt; `value is Brand<T, B>`

Defined in: [packages/types/src/brand.ts:305](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L305)

Type guard: narrows `value` to the branded type when the predicate holds.
Use in `if`/`filter` so downstream code sees the brand.

#### Parameters

##### value

`T`

#### Returns

`value is Brand<T, B>`

#### Inherited from

[`BrandRefiner`](../../brand/interfaces/BrandRefiner).[`is`](../../brand/interfaces/BrandRefiner#is)

***

### parse

> `readonly` **parse**: (`value`) =&gt; [`NarrowResult`](../../narrow/type-aliases/NarrowResult)\<[`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>, [`BrandError`](../classes/BrandError)\>

Defined in: [packages/types/src/brand-parse.ts:233](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L233)

Validate without throwing, returning the branded value or a
[BrandError](../classes/BrandError) listing every constraint that failed.

#### Parameters

##### value

`T`

#### Returns

[`NarrowResult`](../../narrow/type-aliases/NarrowResult)\<[`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>, [`BrandError`](../classes/BrandError)\>

***

### unsafe

> `readonly` **unsafe**: (`value`) =&gt; [`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>

Defined in: [packages/types/src/brand.ts:320](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L320)

Brand without checking. Identical to [unsafeBrand](../../brand/functions/unsafeBrand) but pinned to this
refiner's `T` and `B`, so it reads as an intentional, named bypass.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../../brand/type-aliases/Brand)\<`T`, `B`\>

#### Inherited from

[`BrandRefiner`](../../brand/interfaces/BrandRefiner).[`unsafe`](../../brand/interfaces/BrandRefiner#unsafe)
