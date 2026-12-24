# Function: isObject()

> **isObject**(`value`): `value is Record<PropertyKey, unknown>`

Defined in: [packages/types/src/guards.ts:931](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L931)

Narrow `unknown` to an indexable record.

**When to use**

Use as the first step of duck-typing anything that came off the wire, then read
the fields you care about with the leaf guards.

**Details**

Narrows to `Record<PropertyKey, unknown>`, **not** the `object` keyword.
`object` forbids all property access, which makes it useless as the first step
of duck-typing — the moment you write `typeof x === "object"` you want to read
a field, and `object` will not let you. Effect made the same call.

`null` is excluded (`typeof null === "object"` notwithstanding). Arrays,
`Date`s, and class instances all pass: this asks "can I index it", not "is it a
dictionary" — for the latter see [isPlainObject](./isPlainObject). Functions do **not**
pass; see [isObjectLike](./isObjectLike).

**Example** (Duck-typing a response body)

```ts doctest
import { isObject, isString } from "@resq-systems/types/guards";

const body: unknown = JSON.parse('{"token":"abc"}');
const token = isObject(body) && isString(body.token) ? body.token : null;

token; // => "abc"
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Record<PropertyKey, unknown>`

`true` when `value` is a non-null object.

## See

 - [isObjectLike](./isObjectLike)
 - [isPlainObject](./isPlainObject)

## Since

0.2.0
