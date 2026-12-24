# Function: isRegExp()

> **isRegExp**(`value`): `value is RegExp`

Defined in: [packages/types/src/guards.ts:1614](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1614)

Narrow `unknown` to `RegExp`, across realms.

**When to use**

Use before handing a caller-supplied pattern to anything that will read
`.source`, `.flags`, or run a complexity analysis over it.

**Details**

`@resq-systems/security` accepts caller-supplied patterns and ships a
regex-safety suite; knowing that the thing you are about to hand a complexity
analyzer is genuinely a `RegExp` — and not an object with a `source` string on
it — is the first step of that analysis. The `source` accessor probe backs up
the species tag, so a cross-realm `RegExp` passes and a look-alike does not.

**Example** (Only a real pattern has a real `source`)

```ts doctest
import { isRegExp } from "@resq-systems/types/guards";

const pattern: unknown = /^a+$/u;

isRegExp(pattern) ? pattern.source : ""; // => "^a+$"
isRegExp({ source: "^a+$" }); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is RegExp`

`true` when `value` is a genuine `RegExp` from any realm.

## See

[isString](./isString)

## Since

0.2.0
