# Type Alias: NarrowResult\<B, E\>

> **NarrowResult**\<`B`, `E`\> = \{ `ok`: `true`; `value`: `B`; \} \| \{ `error`: `E`; `ok`: `false`; \}

Defined in: [packages/types/src/narrow.ts:395](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L395)

The discriminated result of a non-throwing narrow, returned by [parse](../functions/parse).

**When to use**

Use as the annotation when you pass a [parse](../functions/parse) result across a function
boundary, or when a function of your own wants to hand back the same
ok-or-error shape. Supply the second type argument only when the failure
branch carries something other than a [NarrowError](../classes/NarrowError).

**Details**

Discriminates on the literal `ok` field, so a plain `if (result.ok)` narrows
both branches: the success arm exposes `value`, the failure arm exposes
`error`, and neither exposes the other.

`E` defaults to [NarrowError](../classes/NarrowError), so the one-argument spelling
`NarrowResult<B>` means exactly what it always did and [parse](../functions/parse)'s return
type is unchanged. The parameter exists so that **this package has one
ok-or-error envelope rather than two**: the `./filter` module's `Filter`
returns a failure branch typed as the rejected *input* rather than an error,
and it reuses this type instead of introducing a parallel one.

The field names are part of that contract. The failure slot stays `error`
even when it carries a rejection payload rather than an `Error` — renaming it
to `failure` for the parameterized case would be a second envelope through the
back door, and would break structural interop with what [parse](../functions/parse) returns.
Use `mapFail` from `./filter` to turn a rejection payload into a real
[NarrowError](../classes/NarrowError) when one is wanted.

Defined here rather than reusing `@resq-systems/helpers`' `Result`: this
package is the foundation and must stay zero-dependency — the dependency edge
runs from `helpers` to `types`, never back. (That `Result` is itself already
deprecated and slated for removal, so this consolidates toward one shape
rather than adding another.)

**Example** (Defaulting off the discriminant)

```ts doctest
import { isString } from "@resq-systems/types/guards";
import { type NarrowResult, parse } from "@resq-systems/types/narrow";

const input: unknown = 42;

const result: NarrowResult<string> = parse(input, isString);
const value = result.ok ? result.value : "fallback"; // => "fallback"
```

**Example** (A failure branch that is not an error)

```ts doctest
import type { NarrowResult } from "@resq-systems/types/narrow";

// The failure arm carries the rejected input, which is what `./filter` produces.
const evenOnly = (input: number): NarrowResult<number, number> =>
  input % 2 === 0 ? { ok: true, value: input } : { ok: false, error: input };

const kept = evenOnly(4);
const keptLabel = kept.ok ? `kept ${kept.value}` : `rejected ${kept.error}`; // => "kept 4"

const dropped = evenOnly(7);
const droppedLabel = dropped.ok ? `kept ${dropped.value}` : `rejected ${dropped.error}`; // => "rejected 7"
```

## Type Parameters

### B

`B`

The narrowed success type.

### E

`E` = [`NarrowError`](../classes/NarrowError)

The failure payload type. Defaults to [NarrowError](../classes/NarrowError), so
  `NarrowResult<B>` is unchanged from the single-parameter form.

## See

 - [parse](../functions/parse)
 - [NarrowError](../classes/NarrowError)

## Since

0.2.0
