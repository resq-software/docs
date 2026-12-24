# Type Alias: Assertion\<A, B\>

> **Assertion**\<`A`, `B`\> = (`value`) =&gt; `asserts value is B`

Defined in: [packages/types/src/narrow.ts:320](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L320)

The type of an assertion function, and **the antidote to TS2775**.

**When to use**

Use as the annotation on every `const` that holds an assertion — in practice,
on every result of [assertGuard](../functions/assertGuard). Without it the assertion still runs and
still throws, but the call site narrows nothing.

**Details**

TypeScript refuses to apply assertion-signature narrowing at a call site
unless every name in the call target chain was declared with an explicit type
annotation. A `const` holding an assertion therefore narrows *nothing* until
you annotate it — and the error surfaces in consumer code, not here. This is
that annotation.

The un-annotated form is not a silent downgrade; it is error TS2775
(*"Assertions require every name in the call target to be declared with an
explicit type annotation"*) raised on the call itself:

```ts
const broken = assertGuard(isString); // ✗ no annotation
broken(raw); // ✗ TS2775 — and `raw` stays `unknown`
```

**Example** (Annotating the const so narrowing survives)

```ts doctest
import { isString } from "@resq-systems/types/guards";
import { type Assertion, assertGuard } from "@resq-systems/types/narrow";

const assertString: Assertion<unknown, string> = assertGuard(isString);

const raw: unknown = "hello";
assertString(raw);
const shouted = raw.toUpperCase(); // => "HELLO"
```

## Type Parameters

### A

`A`

The input (wide) type.

### B

`B` *extends* `A`

The narrowed type, a subtype of `A`.

## Parameters

### value

`A`

## Returns

`asserts value is B`

## See

 - [assertGuard](../functions/assertGuard)
 - [ensure](../functions/ensure) — needs no annotation, because it returns a value.

## Since

0.2.0
