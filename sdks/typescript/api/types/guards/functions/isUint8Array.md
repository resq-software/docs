# Function: isUint8Array()

> **isUint8Array**(`value`): `value is Uint8Array<ArrayBufferLike>`

Defined in: [packages/types/src/guards.ts:1810](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1810)

Narrow `unknown` to `Uint8Array` specifically.

**When to use**

Use on the concrete binary type that matters here: crypto output, telemetry
frames, and anything crossing a socket.

**Details**

`instanceof` cannot distinguish the twelve typed-array kinds across realms and
`ArrayBuffer.isView` does not try; the species tag names the exact constructor,
and the shared `%TypedArray%` `byteLength` accessor confirms the internal slot.

**Example** (Rejecting the wrong element width)

```ts doctest
import { isUint8Array } from "@resq-systems/types/guards";

isUint8Array(new Uint8Array([1, 2])); // => true
isUint8Array(new Uint16Array([1, 2])); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Uint8Array<ArrayBufferLike>`

`true` when `value` is a genuine `Uint8Array` from any realm.

## See

[isTypedArray](./isTypedArray)

## Since

0.2.0
