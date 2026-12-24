# Function: isPlainObject()

> **isPlainObject**(`value`): `value is Record<string, unknown>`

Defined in: [packages/types/src/guards.ts:1010](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1010)

Narrow `unknown` to a plain dictionary — an object literal, a `JSON.parse`
result, or an `Object.create(null)` bag.

**When to use**

Use when "is this a bag of data" is the real question — a config merge, a deep
clone, a JSON walk — and a `Date`, a `Map`, or a class instance must take a
different path.

**Details**

Rejects arrays, `Date`, `Map`, `Promise`, class instances, and anything
carrying a custom `Symbol.toStringTag`. The prototype test walks one level so
it stays correct across realms (an iframe's `Object.prototype` is a *different*
object than ours, but it is still a null-rooted object that carries
`hasOwnProperty` and `isPrototypeOf`), and null-prototype dictionaries — the
safe kind, immune to prototype pollution — pass. A custom prototype chain that
merely ends in `null` (for example `Object.create(Object.create(null))`) is
rejected.

**Example** (Dictionaries only)

```ts doctest
import { isPlainObject } from "@resq-systems/types/guards";

isPlainObject({ a: 1 }); // => true
isPlainObject(Object.create(null)); // => true
isPlainObject([]); // => false
isPlainObject(new Date()); // => false
isPlainObject(new (class {})()); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Record<string, unknown>`

`true` when `value` is a plain object.

## See

 - [isObject](./isObject)
 - [isJsonObject](./isJsonObject)

## Since

0.2.0
