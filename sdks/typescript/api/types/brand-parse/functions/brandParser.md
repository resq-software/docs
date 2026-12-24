# Function: brandParser()

> **brandParser**\<`T`, `B`\>(`constraints`, `brand?`): [`BrandParser`](../interfaces/BrandParser)\<`T`, `B`\>

Defined in: [packages/types/src/brand-parse.ts:350](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L350)

Build a [BrandParser](../interfaces/BrandParser) from a list of labelled constraints. Every
constraint runs on every value; the result names all of them that failed.

**When to use**

Use when a brand is genuinely several independent rules — a shape rule *and* a
range rule, a length rule *and* a character-class rule, a format rule *and* a
checksum — and the caller needs to know which one was violated. Use
`brandRefiner` from `@resq-systems/types/brand` instead when one predicate
really is the whole story; a single-constraint `brandParser` is only a heavier
spelling of it.

**Details**

Constraints are evaluated in declaration order and **never short-circuit** —
that is the entire point of the module, and it applies uniformly to `is`,
`coerce`, `from`, `parse`, and `failures`, so a predicate cannot be observed
running in one member and not another. Keep predicates pure and cheap;
anything expensive belongs behind a cheaper guard.

There is no per-constraint "abort" flag. Effect's `Brand` carries one because
the same machinery decodes large nested structures where continuing is
wasteful; for a brand over a scalar it is dead weight, so it is dropped rather
than modelled.

`constraints` is copied on entry, so mutating the caller's array afterwards
cannot change how an already-built parser behaves. An **empty** list is legal
and vacuously valid — `brandParser([])` accepts everything, which makes it the
identity element when constraint lists are composed by concatenation.

**Gotchas**

`from` throws a [BrandError](../classes/BrandError), **not** the `TypeError` that
`brandRefiner(...).from` throws. That is deliberate — the labels are the
reason this module exists and a bare `TypeError` cannot carry them — but code
migrating from `brandRefiner` and catching `TypeError` specifically must be
updated. `BrandError` is a `NarrowError`, so `isNarrowError` recognizes it.

A predicate that throws propagates out of whichever member invoked it; this
function does not wrap predicate failures. Check the carrier's type with a
guard before the value reaches a parser written for that carrier.

When the carrier itself admits `null`, `coerce` is ambiguous: it answers
`null` both for a rejected value and for an accepted `null`. That is
inherited from `BrandRefiner` and is not fixable here without changing a
published signature — use `is` or `parse` on a nullable carrier.

**Example** (An IPv4 brand that range-checks, and says which half failed)

```ts doctest
import type { Brand } from "@resq-systems/types/brand";
import { brandParser } from "@resq-systems/types/brand-parse";

type IPv4 = Brand<string, "IPv4">;

const IPv4 = brandParser<string, "IPv4">(
  [
    ["dotted quad", (s) => /^\d{1,3}(\.\d{1,3}){3}$/.test(s)],
    ["octet range", (s) => s.split(".").every((o) => /^\d{1,3}$/.test(o) && Number(o) <= 255)],
  ],
  "IPv4",
);

const valid = IPv4.failures("192.168.0.1").length; // => 0
const outOfRange = IPv4.failures("999.0.0.1"); // => ["octet range"]
const notAnAddress = IPv4.failures("nope"); // => ["dotted quad", "octet range"]
```

**Example** (Branching on `parse` instead of catching)

```ts doctest
import { brandParser } from "@resq-systems/types/brand-parse";

const Password = brandParser<string, "Password">(
  [
    ["at least 12 characters", (s) => s.length >= 12],
    ["contains a digit", (s) => /\d/.test(s)],
  ],
  "Password",
);

const good = Password.parse("correcthorse42");
const accepted = good.ok ? good.value : "rejected"; // => "correcthorse42"

const bad = Password.parse("short");
const why = bad.ok ? [] : bad.error.failures; // => ["at least 12 characters", "contains a digit"]
```

## Type Parameters

### T

`T`

The carrier type the constraints are written over.

### B

`B` *extends* `PropertyKey`

The brand name applied when every constraint holds.

## Parameters

### constraints

readonly (readonly \[`string`, (`value`) =&gt; `boolean`\])[]

`[label, predicate]` pairs. The label is what a failure
  reports, so write it as the rule the value broke ("octet range"), not as a
  restatement of the value.

### brand?

`PropertyKey` = `"brand"`

The brand's runtime name, used for `BrandError.brand` and in
  the failure message. Defaults to `"brand"`, matching `brandRefiner`'s
  generic wording. Symbol brands are supported.

## Returns

[`BrandParser`](../interfaces/BrandParser)\<`T`, `B`\>

A `{ is, from, coerce, unsafe, parse, failures }` bundle for
  `Brand<T, B>`.

## See

 - [BrandParser](../interfaces/BrandParser)
 - [BrandError](../classes/BrandError)

## Since

0.2.0
