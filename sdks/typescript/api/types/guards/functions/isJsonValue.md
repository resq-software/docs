# Function: isJsonValue()

> **isJsonValue**(`value`): `value is JsonValue`

Defined in: [packages/types/src/guards.ts:2370](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L2370)

Narrow `unknown` to a [JsonValue](../../json/type-aliases/JsonValue) — the closed set that survives a
`JSON.parse(JSON.stringify(x))` round-trip.

**When to use**

Use as the one call that proves an arbitrary payload is serializable, before
putting it in a cache, a queue, or a JSON column.

**Details**

Declared as a hoisted `function` rather than a `const` arrow precisely so that
[isJsonArray](./isJsonArray) and [isJsonObject](./isJsonObject), defined above it, can reference it
without a temporal-dead-zone error. (`predicate.ts#lazy` is the general answer
to that problem; here a hoisted declaration is one keyword and zero
indirection.)

**Gotchas**

This recurses to the depth of the value. A cyclic object graph will recurse
until the stack overflows, and a deeply nested attacker-controlled payload is a
denial-of-service vector. If the input is untrusted, bound the depth before
calling this — or bound the payload size at the transport layer.

**Example** (Proving a payload is cacheable)

```ts doctest
import { isJsonValue } from "@resq-systems/types/guards";

const body: unknown = JSON.parse('{"a":[1,null]}');

isJsonValue(body); // => true
isJsonValue({ fn: () => {} }); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is JsonValue`

`true` when `value` is valid JSON all the way down.

## Throws

Indirectly, via stack exhaustion, on a cyclic graph.

## See

 - [isJsonPrimitive](./isJsonPrimitive)
 - [isJsonArray](./isJsonArray)
 - [isJsonObject](./isJsonObject)

## Since

0.2.0
