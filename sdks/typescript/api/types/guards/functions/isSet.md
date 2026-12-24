# Function: isSet()

> **isSet**(`value`): `value is Set<unknown>`

Defined in: [packages/types/src/guards.ts:1310](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1310)

Narrow `unknown` to `Set<unknown>`, across realms.

**When to use**

Use exactly where you would use [isMap](./isMap): on a `Set` that may have arrived
from another realm.

**Details**

Same rationale and same cost as [isMap](./isMap): species tag for realm safety,
`size` accessor probe for spoof resistance.

`WeakMap` and `WeakSet` deliberately have no guards here — their keys must be
objects, so they never survive a structured clone or a `postMessage` in the
first place, and [isInstanceOf](./isInstanceOf) covers the rare same-realm case.

**Example** (An allow-list check that survives a realm hop)

```ts doctest
import { isSet } from "@resq-systems/types/guards";

const allowed: unknown = new Set(["https://example.com"]);

isSet(allowed) && allowed.has("https://example.com"); // => true
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Set<unknown>`

`true` when `value` is a genuine `Set` from any realm.

## See

 - [isMap](./isMap)
 - [isInstanceOf](./isInstanceOf)

## Since

0.2.0
