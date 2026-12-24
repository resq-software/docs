# Function: isFunction()

> **isFunction**(`value`): `value is (args: unknown[]) => unknown`

Defined in: [packages/types/src/guards.ts:1350](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1350)

Narrow `unknown` to a callable.

**When to use**

Use before invoking an optional callback, a plugin hook, or anything pulled out
of a config object.

**Details**

Migrated verbatim from `@resq-systems/helpers`, including the parameter list.
`(...args: unknown[]) => unknown` is deliberately **not** tightened to
`(...args: never[]) => unknown`: with `never[]` parameters, every existing
`if (isFunction(x)) x(a, b)` stops compiling. It remains far better than
`value is Function`, which is callable with anything and returns `any`.

**Example** (Arbitrary arguments still allowed)

```ts doctest
import { isFunction } from "@resq-systems/types/guards";

const handler: unknown = (a: number, b: number) => a + b;
const result = isFunction(handler) ? handler(2, 3) : undefined;

result; // => 5
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is (args: unknown[]) => unknown`

`true` when `value` is callable.

## See

[isConstructor](./isConstructor)

## Since

0.2.0
