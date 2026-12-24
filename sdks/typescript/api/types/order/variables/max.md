# Variable: max

> `const` **max**: \<`A`\>(`self`) =&gt; (`that`) =&gt; (`value`) =&gt; `A`

Defined in: [packages/types/src/order.ts:1334](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1334)

Select the higher of two values.

**When to use**

Use it to floor a value from below — `max(orderNumber)(0)` is "never
negative" — and to fold a collection to its largest member.

**Details**

Sign-based (`>= 0`), and it carries the same tie-breaking contract as
[min](./min): **on a tie it returns the value under test**, the argument in the
final position. Pinned by a test for the same reason.

**Example** (Flooring from below)

```ts doctest
import { max, orderNumber } from "@resq-systems/types/order";

const atLeast0 = max(orderNumber)(0);

atLeast0(4); // => 4
atLeast0(-7); // => 0
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order deciding which is higher.

## Returns

A function taking the other value, then the value under test.

(`that`) =&gt; (`value`) =&gt; `A`

## See

 - [min](./min)
 - [clamp](./clamp)

## Since

0.2.0
