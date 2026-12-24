# Function: assertNonNullish()

> **assertNonNullish**\<`A`\>(`value`, `message?`): asserts value is Exclude\<A, null \| undefined\>

Defined in: [packages/types/src/narrow.ts:954](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L954)

Assert that a value is neither `null` nor `undefined` — the `!` operator with
an actual runtime check and a message you wrote.

**When to use**

Use when both absent forms are failures: a DOM query that must have matched, a
required environment variable, a foreign key that must have resolved.

**Details**

Uses `Exclude<A, null | undefined>` rather than `NonNullable<A>` to stay
consistent with `isNonNullish`; the two differ when `A` is `unknown`.

**Example** (Asserting a lookup succeeded)

```ts doctest
import { assertNonNullish } from "@resq-systems/types/narrow";

const lookup = new Map<string, string>([["#root", "<main>"]]);
const element = lookup.get("#root");

assertNonNullish(element, "#root is missing from the document");
const markup = element.concat("</main>"); // => "<main></main>"
```

## Type Parameters

### A

`A`

The input type.

## Parameters

### value

`A`

The value to check.

### message?

`string`

Optional message for the thrown error.

## Returns

asserts value is Exclude\<A, null \| undefined\>

## Throws

When `value` is `null` or `undefined`.

## See

 - [assertDefined](./assertDefined) — when `null` is a legitimate value.
 - [ensureDefined](./ensureDefined) — the value-returning form.

## Since

0.2.0
