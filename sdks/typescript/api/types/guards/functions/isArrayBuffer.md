# Function: isArrayBuffer()

> **isArrayBuffer**(`value`): `value is ArrayBuffer`

Defined in: [packages/types/src/guards.ts:1846](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1846)

Narrow `unknown` to `ArrayBuffer` — the buffer itself, not a view over it.

**When to use**

Use at a binary-protocol boundary, where confusing the buffer with a view over
it is the most common bug there is.

**Details**

An `ArrayBuffer` has no `byteOffset`, cannot be indexed, and yields an empty
result from every `Array.from`. `SharedArrayBuffer` tags itself separately and
is therefore rejected, which is deliberate — the two have different concurrency
semantics and should not be silently interchangeable.

**Example** (Normalizing a chunk to bytes)

```ts doctest
import { isArrayBuffer } from "@resq-systems/types/guards";

const chunk: unknown = new ArrayBuffer(2);
const bytes = isArrayBuffer(chunk) ? new Uint8Array(chunk) : new Uint8Array(0);

bytes.byteLength; // => 2
isArrayBuffer(new Uint8Array(2)); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is ArrayBuffer`

`true` when `value` is a genuine `ArrayBuffer` from any realm.

## See

[isArrayBufferView](./isArrayBufferView)

## Since

0.2.0
