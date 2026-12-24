# Function: hasKey()

> **hasKey**\<`P`\>(`value`, `key`): `value is Record<P, unknown>`

Defined in: [packages/types/src/guards.ts:1889](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1889)

Narrow `unknown` to an object known to carry `key`.

**When to use**

Use as the gateway out of `unknown` and into safe duck-typing: after this,
`value[key]` is `unknown` — readable, still unproven — rather than a compile
error.

**Details**

Named `hasKey` so it stays visibly distinct from [hasOwn](./hasOwn), the
own-property-only variant. Inherited keys count, because this is an `in` check:
a method on the prototype satisfies it. Use [hasOwn](./hasOwn) when that matters.

**Example** (Reading a message off an unknown cause)

```ts doctest
import { hasKey, isString } from "@resq-systems/types/guards";

const messageOf = (cause: unknown): string =>
	hasKey(cause, "message") && isString(cause.message) ? cause.message : String(cause);

messageOf({ message: "nope" }); // => "nope"
messageOf(42); // => "42"
```

## Type Parameters

### P

`P` *extends* `PropertyKey`

The literal key type, preserved into the narrowed record.

## Parameters

### value

`unknown`

The value to test.

### key

`P`

The key to look for.

## Returns

`value is Record<P, unknown>`

`true` when `value` is an object (or function) exposing `key`.

## See

 - [hasKeys](./hasKeys)
 - [hasOwn](./hasOwn)

## Since

0.2.0
