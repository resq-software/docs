# Type Alias: LastInUnion\<U\>

> **LastInUnion**\<`U`\> = [`UnionToIntersection`](./UnionToIntersection)\<`U` *extends* `unknown` ? (`x`) =&gt; `void` : `never`\> *extends* (`x`) =&gt; `void` ? `L` : `never`

Defined in: [packages/types/src/collection.ts:112](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L112)

The "last" member of a union, per the compiler's internal ordering.

## Type Parameters

### U

`U`
