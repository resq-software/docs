# Refinement

Type-level helpers about [Refinement](../../type-aliases/Refinement), merged onto the interface. These
are the extractors the rest of the module is built out of: [structOf](../../variables/structOf),
[tupleOf](../../variables/tupleOf), [allOf](../../variables/allOf), [anyOf](../../variables/anyOf), and [noneOf](../../variables/noneOf) all compute
their result type by mapping one of them over their inputs.

The declaration is `declare` so it emits no JavaScript and can hold nothing but
types.

## Since

0.2.0

## utility types

- [Any](./type-aliases/Any)
- [In](./type-aliases/In)
- [Out](./type-aliases/Out)
- [OutIntersection](./type-aliases/OutIntersection)
- [OutUnion](./type-aliases/OutUnion)
