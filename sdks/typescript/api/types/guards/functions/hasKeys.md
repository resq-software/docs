# Function: hasKeys()

> **hasKeys**\<`P`\>(`value`, ...`keys`): `value is Record<P[number], unknown>`

Defined in: [packages/types/src/guards.ts:1932](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1932)

Narrow `unknown` to an object known to carry **every** listed key.

**When to use**

Use when four fields must all be present before the branch is worth entering,
and chaining `&&` over [hasKey](./hasKey) reads badly.

**Details**

The multi-key form exists because the obvious alternative does not typecheck:
[hasKey](./hasKey) is not curried, so it cannot be fed to a combinator, and
chaining `&&` re-narrows one key at a time. The `const` type parameter is what
preserves the literal keys instead of widening them to `string`.

Calling it with no keys returns `true` for any object and `false` for any
primitive — the object-ness check still runs.

**Example** (All-or-nothing field presence)

```ts doctest
import { hasKeys } from "@resq-systems/types/guards";

const frame: unknown = { lat: 51.5, lon: -0.12, at: 0 };
const plotted = hasKeys(frame, "lat", "lon", "at") ? [frame.lat, frame.lon, frame.at] : [];

plotted; // => [51.5, -0.12, 0]
hasKeys(frame, "lat", "alt"); // => false
```

## Type Parameters

### P

`P` *extends* readonly `PropertyKey`[]

The tuple of literal keys.

## Parameters

### value

`unknown`

The value to test.

### keys

...`P`

The keys that must all be present.

## Returns

`value is Record<P[number], unknown>`

`true` when `value` is an object exposing all of `keys`.

## See

[hasKey](./hasKey)

## Since

0.2.0
