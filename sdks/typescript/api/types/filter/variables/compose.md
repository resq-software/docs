# Variable: compose

> `const` **compose**: \<`Input`, `Mid`, `FailL`, `Pass`, `FailR`\>(`self`, `that`) =&gt; [`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `FailL` \| `FailR`\>

Defined in: [packages/types/src/filter.ts:661](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/filter.ts#L661)

Sequential case split: the left filter's accepted value becomes the right
filter's input.

**When to use**

Use it to build one filter out of two stages — prove a string, then parse it;
prove an object, then check a field. This is what makes a [Filter](../type-aliases/Filter) more
than a `Refinement`: the intermediate type is free, so the second stage is not
constrained to be a subtype of the first stage's input.

**Details**

Short-circuits: `that` never runs on a value `self` rejected, which matters
because `that` is typed to accept only what `self` proved and may be unsafe on
anything else. The fail type is the union `FailL | FailR`, so a caller can
still tell which stage rejected when the two payload types differ.

Associative — `compose(compose(a, b), c)` and `compose(a, compose(b, c))`
agree on every input — and [fromPredicate](../functions/fromPredicate) of an always-true predicate
is its identity on both sides. Both laws are pinned by tests.

Shares a name with `compose` in `@resq-systems/types/predicate` on purpose:
same concept at different types.

**Example** (Prove a string, then parse it)

```ts doctest
import { compose, fromMaybe, fromPredicate } from "@resq-systems/types/filter";
import { isString } from "@resq-systems/types/guards";

const asInteger = compose(
  fromPredicate(isString),
  fromMaybe((raw: string) => {
    const parsed = Number.parseInt(raw, 10);
    return Number.isNaN(parsed) ? undefined : parsed;
  }),
);

const ok = asInteger("42"); // => { ok: true, value: 42 }
const notNumeric = asInteger("ada"); // => { ok: false, error: "ada" }
const notString = asInteger(42); // => { ok: false, error: 42 }
```

## Type Parameters

### Input

`Input`

What the composed filter accepts.

### Mid

`Mid`

The intermediate type: `self`'s pass and `that`'s input.

### FailL

`FailL`

`self`'s reject payload.

### Pass

`Pass`

`that`'s accept-branch value, and the result's.

### FailR

`FailR`

`that`'s reject payload.

## Parameters

### self

[`Filter`](../type-aliases/Filter)\<`Input`, `Mid`, `FailL`\>

The first stage.

### that

[`Filter`](../type-aliases/Filter)\<`Mid`, `Pass`, `FailR`\>

The second stage, run only on what `self` accepted.

## Returns

[`Filter`](../type-aliases/Filter)\<`Input`, `Pass`, `FailL` \| `FailR`\>

A filter from `Input` straight to `Pass`.

## See

 - [or](./or) — alternative rather than sequential.
 - [mapPass](./mapPass) — when the second stage cannot fail.

## Since

0.2.0
