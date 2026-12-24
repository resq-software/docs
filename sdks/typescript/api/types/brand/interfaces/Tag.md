# Interface: Tag\<B\>

Defined in: [packages/types/src/brand.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L63)

The phantom tag carrier. Brands compose: intersecting `Tag<"A">` with
`Tag<"B">` yields a carrier for both tags rather than collapsing to `never`,
so [Brand](../type-aliases/Brand)&lt;[Brand](../type-aliases/Brand)&lt;T, "A"&gt;, "B"&gt; is a value that is *both* an `A`
and a `B`.

## Type Parameters

### B

`B` *extends* `PropertyKey`

The brand name(s) held by this carrier.

## Properties

### \[BRAND\]

> `readonly` **\[BRAND\]**: `{ readonly [K in PropertyKey]: true }`

Defined in: [packages/types/src/brand.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L64)
