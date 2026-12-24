# Function: isArrayBufferView()

> **isArrayBufferView**(`value`): `value is ArrayBufferView<ArrayBufferLike>`

Defined in: [packages/types/src/guards.ts:1740](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1740)

Narrow `unknown` to `ArrayBufferView` — any typed array **or** a `DataView`.

**When to use**

Use when all you need is "a view over some bytes" and the element type is
irrelevant — measuring `byteLength`, forwarding a chunk, copying into a buffer.

**Details**

`ArrayBuffer.isView` is the only correct implementation, and it is cross-realm
safe by construction because it consults the internal slot rather than the
prototype chain.

Named for what it tests. The obvious name — `isTypedArray` — is already taken
in this ecosystem by `node:util.types.isTypedArray` and lodash's
`isTypedArray`, both of which return `false` for a `DataView`; a guard by that
name that returned `true` would silently route `DataView`s down the typed-array
path in any code that swapped one for the other, and the compiler could not
catch it because `ArrayBufferView` is genuinely what a `DataView` is. See
[isTypedArray](./isTypedArray) for the exact check.

**Example** (Both halves of the family pass)

```ts doctest
import { isArrayBufferView } from "@resq-systems/types/guards";

isArrayBufferView(new Uint8Array(1)); // => true
isArrayBufferView(new DataView(new ArrayBuffer(8))); // => true
isArrayBufferView(new ArrayBuffer(8)); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is ArrayBufferView<ArrayBufferLike>`

`true` when `value` is a view over an `ArrayBuffer`.

## See

 - [isTypedArray](./isTypedArray)
 - [isArrayBuffer](./isArrayBuffer)

## Since

0.2.0
