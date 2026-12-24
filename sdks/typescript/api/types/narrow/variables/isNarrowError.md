# Variable: isNarrowError

> `const` **isNarrowError**: (`value`) =&gt; `value is NarrowError`

Defined in: [packages/types/src/narrow.ts:253](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L253)

Recognize a [NarrowError](../classes/NarrowError) — including one thrown by a *different* copy
of this package or from another realm (an iframe, a `vm` context, a worker),
where `instanceof` returns `false` even though the class is the same code.

**When to use**

Use as the first line of every `catch` block that wraps a call into this
module, so you handle the failures you caused and rethrow the ones you did
not.

**Details**

The fallback is a duck-type on `name` plus a string `message`, which is why
[NarrowError](../classes/NarrowError) assigns its `name` explicitly. Implemented inline rather
than by importing a generic `isError` guard, so this module's only dependency
edge stays `predicate.ts`.

A **subclass** overwrites `name` with its own — `UnhandledTagError` from
`@resq-systems/types/union` does exactly that — so the name check alone would
miss every descendant that crossed a realm. The registry-symbol brand stamped
by the constructor is checked first and covers them all, which is what makes
"one `catch` clause for everything this module throws" true off-realm as well
as on it.

**Gotchas**

[assert](../functions/assert) and [assertExists](../functions/assertExists) (the `@resq-systems/helpers`
compatibility exports) throw a plain `Error`, and `brandRefiner(...).from`
throws a `TypeError`; neither is a `NarrowError` and neither is recognized
here. Use [invariant](../functions/invariant) and [ensureDefined](../functions/ensureDefined) for the structured
variants.

**Example** (Handling ours, rethrowing theirs)

```ts doctest
import { isPlainObject } from "@resq-systems/types/guards";
import { ensure, isNarrowError } from "@resq-systems/types/narrow";

function readBody(body: unknown): string {
  try {
    ensure(body, isPlainObject, "body must be an object");
    return "ok";
  } catch (error) {
    if (isNarrowError(error)) return error.message;
    throw error; // ✓ never swallow errors you did not cause
  }
}

const good = readBody({ id: 1 }); // => "ok"
const bad = readBody("nope"); // => "body must be an object"
```

## Parameters

### value

`unknown`

Any caught value.

## Returns

`value is NarrowError`

`true` when `value` is a `NarrowError` (or a cross-realm twin).

## See

[NarrowError](../classes/NarrowError)

## Since

0.2.0
