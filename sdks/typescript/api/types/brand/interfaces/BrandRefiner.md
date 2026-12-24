# Interface: BrandRefiner\<T, B\>

Defined in: [packages/types/src/brand.ts:300](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L300)

A smart-constructor bundle for a single brand, built from one runtime
predicate. Returned by [brandRefiner](../functions/brandRefiner).

## Extended by

- [`BrandParser`](../../brand-parse/interfaces/BrandParser)

## Type Parameters

### T

`T`

The carrier type.

### B

`B` *extends* `PropertyKey`

The brand name.

## Properties

### coerce

> `readonly` **coerce**: (`value`) =&gt; [`Brand`](../type-aliases/Brand)\<`T`, `B`\> \| `null`

Defined in: [packages/types/src/brand.ts:315](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L315)

Return the branded value if valid, or `null` — the total, throw-free
counterpart of [from](#from). Compose with `?.` / `??`.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../type-aliases/Brand)\<`T`, `B`\> \| `null`

***

### from

> `readonly` **from**: (`value`) =&gt; [`Brand`](../type-aliases/Brand)\<`T`, `B`\>

Defined in: [packages/types/src/brand.ts:310](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L310)

Assert the value is valid and return it branded, throwing a `TypeError`
otherwise. Use at trust boundaries where an invalid value is a bug.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../type-aliases/Brand)\<`T`, `B`\>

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

***

### unsafe

> `readonly` **unsafe**: (`value`) =&gt; [`Brand`](../type-aliases/Brand)\<`T`, `B`\>

Defined in: [packages/types/src/brand.ts:320](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand.ts#L320)

Brand without checking. Identical to [unsafeBrand](../functions/unsafeBrand) but pinned to this
refiner's `T` and `B`, so it reads as an intentional, named bypass.

#### Parameters

##### value

`T`

#### Returns

[`Brand`](../type-aliases/Brand)\<`T`, `B`\>
