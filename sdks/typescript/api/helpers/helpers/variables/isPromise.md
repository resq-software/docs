# Variable: isPromise

> `const` **isPromise**: (`value`) =&gt; `value is Promise<unknown>`

Defined in: packages/types/lib/guards.d.ts:1237

Narrow `unknown` to `Promise<unknown>` by duck-typing.

**When to use**

Use when a value may be sync or async and you must decide whether to `await`
it. Prefer isThenable in new code — the type is more honest.

**Details**

Migrated verbatim from `@resq-systems/helpers`, and **deliberately not**
`instanceof Promise`. A promise from another realm, a `Promise` subclass, a
Bluebird instance, and a callable thenable all fail `instanceof` and all behave
correctly under `await`. The check is "object or function, with a callable
`then`" — the same shape the specification's thenable-job uses.

**Example** (Thenables count, plain objects do not)

```ts doctest
import { isPromise } from "@resq-systems/types/guards";

isPromise(Promise.resolve(1)); // => true
isPromise({ then: () => {} }); // => true
isPromise({}); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Promise<unknown>`

`true` when `value` is a thenable.

## See

isThenable

## Since

0.2.0
