# Type Alias: PartialHandlers\<U, K, R\>

> **PartialHandlers**\<`U`, `K`, `R`\> = `Partial`\<[`ExhaustiveHandlers`](./ExhaustiveHandlers)\<`U`, `K`, `R`\>\>

Defined in: [packages/types/src/union.ts:438](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L438)

[ExhaustiveHandlers](./ExhaustiveHandlers) with every arm optional.

**When to use**

Use for genuinely open unions — a wire protocol you do not own, a plugin
registry, a schema whose producer deploys ahead of you. For a union you own,
reach for [ExhaustiveHandlers](./ExhaustiveHandlers) instead and let the compiler keep you
honest.

**Details**

Keeping this a separate named type is exactly what lets [matchTag](../functions/matchTag) stay
strict instead of growing a `default` escape hatch — [matchTagPartial](../functions/matchTagPartial) is
the one entry point that accepts this shape, and it demands a fallback in
exchange. Each arm still receives its own narrowed member; only the arm's
*presence* is optional.

**Example** (Handling the variants you know about)

```ts doctest
import type { PartialHandlers } from "@resq-systems/types/union";

type WireEvent =
	| { type: "click"; x: number; y: number }
	| { type: "key"; code: string };

// Every arm optional — `matchTagPartial` routes the rest to a fallback.
const handlers: PartialHandlers<WireEvent, "type", string> = {
	key: (event) => event.code, // event is the key member, not WireEvent
};

handlers.key?.({ type: "key", code: "Escape" }); // => "Escape"
```

## Type Parameters

### U

`U`

The discriminated union.

### K

`K` *extends* `PropertyKey`

The discriminant key.

### R

`R`

The common return type of every arm.

## See

 - [ExhaustiveHandlers](./ExhaustiveHandlers)
 - [matchTagPartial](../functions/matchTagPartial)

## Since

0.2.0
