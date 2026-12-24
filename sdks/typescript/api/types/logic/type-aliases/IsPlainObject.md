# Type Alias: IsPlainObject\<T\>

> **IsPlainObject**\<`T`\> = [`And`](./And)\<[`Extends`](./Extends)\<`T`, `object`\>, [`Not`](./Not)\<[`Or`](./Or)\<[`Extends`](./Extends)\<`T`, readonly `unknown`[]\>, [`Extends`](./Extends)\<`T`, (...`args`) =&gt; `unknown`\>\>\>\>

Defined in: [packages/types/src/logic.ts:973](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L973)

`true` for an ordinary object type — excluding arrays and functions, which are
both `object` as far as assignability is concerned.

**When to use**

Use as the guard clause every recursive mapped type needs. Without it a
`DeepPartial`-style traversal happily descends into an array's `length` and
`push`, mangling it. This is the type-level counterpart of a runtime
`isPlainObject` guard.

**Gotchas**

"Plain" here means *structurally* an object — arrays and callables are
excluded, but class instances such as `Date` or `Map` are not, because nothing
in a structural type system distinguishes them from an object literal with the
same members. Only the runtime guard can make that call.

**Example** (Guarding a recursive traversal)

```ts doctest
import type { IsPlainObject } from "@resq-systems/types/logic";

const record: IsPlainObject<{ a: 1 }> = true;
const array: IsPlainObject<number[]> = false;
const callable: IsPlainObject<() => void> = false;
// See the caveat: a structural check cannot exclude class instances.
const instance: IsPlainObject<Date> = true;
```

## Type Parameters

### T

`T`

The type to interrogate.

## See

 - [IsTuple](./IsTuple)
 - [IsEmptyObject](./IsEmptyObject)

## Since

0.2.0
