# Variable: or

> `const` **or**: \<`Input`, `PassL`, `FailL`, `PassR`, `FailR`\>(`self`, `that`) =&gt; [`Filter`](../type-aliases/Filter)\<`Input`, `PassL` \| `PassR`, `FailR`\>

Defined in: [packages/types/src/filter.ts:590](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L590)

Try the left filter; if it rejects, try the right one on the same input.

**When to use**

Use it when a value may legitimately arrive in more than one shape and either
is acceptable — a config field that is a string or a number, an id that is
either already branded or still raw.

**Details**

The pass type is the union `PassL | PassR`. The fail type is `FailR`
**alone**: reaching a failure at all means the right filter ran and rejected
too, so its payload is the one that survives and the left payload is
discarded. Short-circuits — the right filter never runs on a value the left
accepted, which is pinned by a test.

Shares a name with `or` in `@resq-systems/types/predicate` on purpose: same
concept, different types, different module, and neither module is
barrel-exported into the same namespace. Renaming either would be the defect.

**Example** (Accepting either of two shapes)

```ts doctest
import { fromPredicate, or } from "@resq-systems/types/filter";
import { isNumber, isString } from "@resq-systems/types/guards";

const stringOrNumber = or(fromPredicate(isString), fromPredicate(isNumber));

const left = stringOrNumber("ada"); // => { ok: true, value: "ada" }
const right = stringOrNumber(42); // => { ok: true, value: 42 }
const neither = stringOrNumber(true); // => { ok: false, error: true }
```

## Type Parameters

### Input

`Input`

What both filters accept.

### PassL

`PassL`

The left filter's accept-branch value.

### FailL

`FailL`

The left filter's reject payload. Discarded.

### PassR

`PassR`

The right filter's accept-branch value.

### FailR

`FailR`

The right filter's reject payload. The surviving one.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `PassL`, `FailL`\>

Tried first.

### that

[`Filter`](../type-aliases/Filter)\<`Input`, `PassR`, `FailR`\>

Tried only when `self` rejects.

## Returns

[`Filter`](../type-aliases/Filter)\<`Input`, `PassL` \| `PassR`, `FailR`\>

A filter accepting either.

## See

[compose](./compose) — sequential rather than alternative.

## Since

0.2.0
