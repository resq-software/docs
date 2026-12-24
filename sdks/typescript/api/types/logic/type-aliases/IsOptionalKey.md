# Type Alias: IsOptionalKey\<T, K\>

> **IsOptionalKey**\<`T`, `K`\> = `EmptyShape` *extends* `Pick`\<`T`, `K`\> ? `true` : `false`

Defined in: [packages/types/src/logic.ts:1087](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L1087)

`true` when the property `K` of `T` is declared with a `?` modifier.

**When to use**

Use for the *actual* optional-property test — whether the key may be omitted
entirely — as opposed to [IsUndefinable](./IsUndefinable), which asks whether the value
may be `undefined`.

**Details**

Under this package's `exactOptionalPropertyTypes` the distinction is sharp and
load-bearing: `{ a?: string }` may omit the key entirely, while
`{ a: string | undefined }` requires the key to be present and explicitly set
to `undefined`. Only the first is optional.

**Example** (Optional key versus undefined value)

```ts doctest
import type { IsOptionalKey } from "@resq-systems/types/logic";

interface Config {
	readonly retries?: number;
	readonly timeout: number | undefined;
}

const mayBeOmitted: IsOptionalKey<Config, "retries"> = true;
// Present-but-undefined is required, not optional.
const required: IsOptionalKey<Config, "timeout"> = false;
```

## Type Parameters

### T

`T`

The object type.

### K

`K` *extends* keyof `T`

A key of `T`.

## See

 - [IsUndefinable](./IsUndefinable)
 - [IsReadonlyKey](./IsReadonlyKey)

## Since

0.2.0
