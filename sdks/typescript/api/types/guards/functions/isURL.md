# Function: isURL()

> **isURL**(`value`): `value is URL`

Defined in: [packages/types/src/guards.ts:1694](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1694)

Narrow `unknown` to `URL`, across realms.

**When to use**

Use before reading `.protocol`, `.hostname`, or `.origin` off a value that came
from another module, a worker, or a validation layer.

**Details**

`@resq-systems/security` validates URLs and receives them across module and
realm boundaries, where `instanceof URL` is unreliable. The `href` accessor
probe rejects a plain object that merely claims the tag, so `.protocol` and
`.hostname` are safe to read inside the branch.

**Example** (Enforcing a scheme)

```ts doctest
import { isURL } from "@resq-systems/types/guards";

const target: unknown = new URL("https://example.com/path");

isURL(target) ? target.protocol : ""; // => "https:"
isURL({ href: "https://example.com/" }); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is URL`

`true` when `value` is a genuine `URL` from any realm.

## See

[isString](./isString)

## Since

0.2.0
