# Type Alias: Zip\<T, U\>

> **Zip**\<`T`, `U`\> = `T` *extends* readonly \[infer A, `...(infer RestT)`\] ? `U` *extends* readonly \[infer B, `...(infer RestU)`\] ? \[\[`A`, `B`\], `...Zip<RestT, RestU>`\] : \[\] : \[\]

Defined in: [packages/types/src/collection.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L160)

Pair up two tuples element-wise into a tuple of pairs, stopping at the
shorter length — `Zip<[1, 2], ["a", "b"]>` is `[[1, "a"], [2, "b"]]`.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]

### U

`U` *extends* readonly `unknown`[]
