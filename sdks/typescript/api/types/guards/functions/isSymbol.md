# Function: isSymbol()

> **isSymbol**(`value`): `value is symbol`

Defined in: [packages/types/src/guards.ts:456](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L456)

Narrow `unknown` to `symbol`.

**When to use**

Use when enumerating keys with `Reflect.ownKeys`, or when a serializer must
refuse a symbol rather than silently drop it.

**Details**

Completes `typeof` coverage and supplies the third arm [isPropertyKey](./isPropertyKey)
needs. Registered symbols (`Symbol.for`) and well-known symbols both pass.

**Example** (Well-known symbols pass, their names do not)

```ts doctest
import { isSymbol } from "@resq-systems/types/guards";

isSymbol(Symbol.iterator); // => true
isSymbol("iterator"); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is symbol`

`true` when `value` is a symbol.

## See

[isPropertyKey](./isPropertyKey)

## Since

0.2.0
