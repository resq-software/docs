# Type Alias: NumberRange\<Low, High\>

> **NumberRange**\<`Low`, `High`\> = `Exclude`\<[`Enumerate`](./Enumerate)\<`High`\>, [`Enumerate`](./Enumerate)\<`Low`\>\> \| `High`

Defined in: [packages/types/src/collection.ts:194](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L194)

The union of integer literals in the **inclusive** range `[Low, High]` —
`NumberRange<2, 5>` is `2 | 3 | 4 | 5`. Turns a bounded numeric domain (an RGB
channel `0..255`, an HTTP status `100..599`, a percentage `0..100`) into an
exact literal type the compiler checks at call sites.

The bounds are materialized as tuples, so keep `High` below ~1000 (the
TypeScript instantiation-depth limit); past that, reach for a branded numeric
instead.

## Type Parameters

### Low

`Low` *extends* `number`

### High

`High` *extends* `number`
