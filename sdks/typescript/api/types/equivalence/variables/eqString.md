# Variable: eqString

> `const` **eqString**: [`Equivalence`](../type-aliases/Equivalence)\<`string`\> = `strictEquals`

Defined in: [packages/types/src/equivalence.ts:565](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L565)

`===` over strings.

**When to use**

Use it as the default for string comparison, and as the base of any
string-derived relation via [mapInput](./mapInput).

**Details**

Lawful: strings have no `NaN`, so `===` is reflexive, symmetric and transitive
over the whole domain and needs no [make](./make) repair.

Compares code units, not graphemes or locale collation. `"é"` written as one
code point and as `"e"` plus a combining accent are **not** equivalent;
normalize first with `mapInput(eqString, (s: string) => s.normalize("NFC"))`.

**Example** (Exact string equality)

```ts doctest
import { eqString } from "@resq-systems/types/equivalence";

eqString("abc", "abc"); // => true
eqString("abc", "ABC"); // => false
```

## See

[mapInput](./mapInput)

## Since

0.2.0
