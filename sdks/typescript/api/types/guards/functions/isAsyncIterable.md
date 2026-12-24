# Function: isAsyncIterable()

> **isAsyncIterable**(`value`): `value is AsyncIterable<unknown, any, any>`

Defined in: [packages/types/src/guards.ts:1228](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1228)

Narrow `unknown` to `AsyncIterable<unknown>` — the precondition for
`for await…of`.

**When to use**

Use when a value may be a stream rather than a collection, and consuming it the
wrong way is a runtime crash rather than a type error.

**Details**

The streaming counterpart of [isIterable](./isIterable), and the one no mainstream type
library ships. This monorepo moves telemetry over streams, where the difference
between "a stream" and "a promise of an array" matters.

**Example** (Telling a stream from a collection)

```ts doctest
import { isAsyncIterable } from "@resq-systems/types/guards";

async function* frames(): AsyncGenerator<number> {
	yield 1;
}

isAsyncIterable(frames()); // => true
isAsyncIterable([1, 2]); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is AsyncIterable<unknown, any, any>`

`true` when `value` exposes a callable `Symbol.asyncIterator`.

## See

[isIterable](./isIterable)

## Since

0.2.0
