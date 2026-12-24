# Function: isJsonObject()

> **isJsonObject**(`value`): `value is JsonObject`

Defined in: [packages/types/src/guards.ts:2313](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2313)

Narrow `unknown` to a [JsonObject](../../json/interfaces/JsonObject) — a plain object whose every value is
valid JSON.

**When to use**

Use at a persistence or transport boundary, when an object must be provably
serializable and a hidden function member is a bug rather than a nuisance.

**Details**

Requires a *plain* object (see [isPlainObject](./isPlainObject)), because that is the only
thing `JSON.parse` ever produces. `undefined` members are tolerated: the
`JsonObject` index signature admits them to model keys that `JSON.stringify`
drops entirely rather than serializing.

Members are enumerated with `Object.getOwnPropertyNames` rather than
`Object.values`, so a non-enumerable own property is tested too. `JSON.stringify`
would skip such a key, which is precisely why checking it matters: the guard's
promise is about what `value[k]` hands a consumer holding a `JsonObject`, not
about what serialization happens to drop. A hidden function member makes a false
`JsonObject`, and this reports it. Symbol keys are ignored — the `string` index
signature makes no claim about them — and inherited properties are out of scope,
though [isPlainObject](./isPlainObject) already rejects anything with a custom prototype.

**Example** (A non-enumerable member is still inspected)

```ts doctest
import { isJsonObject } from "@resq-systems/types/guards";

isJsonObject({ a: 1, b: undefined }); // => true
isJsonObject(new Date()); // => false

const hidden = { a: 1 };
Object.defineProperty(hidden, "b", { value: () => {}, enumerable: false });

isJsonObject(hidden); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is JsonObject`

`true` when `value` is a plain object of JSON values.

## See

 - [isJsonValue](./isJsonValue)
 - [isPlainObject](./isPlainObject)

## Since

0.2.0
