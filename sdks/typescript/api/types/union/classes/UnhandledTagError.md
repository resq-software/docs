# Class: UnhandledTagError

Defined in: [packages/types/src/union.ts:933](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L933)

Thrown by [matchTag](../functions/matchTag) and [matchTagPartial](../functions/matchTagPartial) when the value's tag has
no handler.

**When to use**

Use at a boundary that consumes data you do not control, to tell "the producer
shipped a variant we do not handle" apart from an ordinary validation failure.
[isUnhandledTagError](../functions/isUnhandledTagError) is the guard for the `catch` binding.

**Details**

In well-typed code this is unreachable — the compiler enforces exhaustiveness —
so reaching it means the call came from untyped JavaScript, or the data's tag
drifted from the type (a deploy-skew or schema-version problem). Either way it
must fail loudly and name the offending tag, rather than dying as an opaque
"handler is not a function".

Extends `NarrowError` from `@resq-systems/types/narrow` so a single `catch`
clause covers everything this package throws.

**Example** (Reporting a variant this consumer predates)

```ts doctest
import { isUnhandledTagError, matchTag } from "@resq-systems/types/union";

type Shape =
	| { kind: "circle"; radius: number }
	| { kind: "square"; side: number };

// A producer shipped a variant this consumer does not know about.
const fromTheWire = { kind: "triangle", base: 1, height: 2 } as unknown as Shape;

let reported = "none";
try {
	matchTag(fromTheWire, "kind", {
		circle: (c) => c.radius,
		square: (q) => q.side,
	});
} catch (error) {
	if (isUnhandledTagError(error)) reported = String(error.tag);
}

reported; // => "triangle"
```

## See

 - [isUnhandledTagError](../functions/isUnhandledTagError)
 - [matchTag](../functions/matchTag)

## Since

0.2.0

## Extends

- [`NarrowError`](../../narrow/classes/NarrowError)

## Constructors

### Constructor

> **new UnhandledTagError**(`tag`, `key`): `UnhandledTagError`

Defined in: [packages/types/src/union.ts:944](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L944)

#### Parameters

##### tag

`PropertyKey`

The unhandled tag value.

##### key

`PropertyKey`

The discriminant key it was read from.

#### Returns

`UnhandledTagError`

#### Overrides

[`NarrowError`](../../narrow/classes/NarrowError).[`constructor`](../../narrow/classes/NarrowError#constructor)

## Properties

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`cause`](../../narrow/classes/NarrowError#cause)

***

### expected

> `readonly` **expected**: `string` \| `undefined`

Defined in: [packages/types/src/narrow.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L158)

A human description of the shape that was expected, when one was given.

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`expected`](../../narrow/classes/NarrowError#expected)

***

### key

> `readonly` **key**: `PropertyKey`

Defined in: [packages/types/src/union.ts:938](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L938)

The discriminant key the tag was read from.

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1075

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`message`](../../narrow/classes/NarrowError#message)

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1074

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`name`](../../narrow/classes/NarrowError#name)

***

### path

> `readonly` **path**: readonly `PropertyKey`[] \| `undefined`

Defined in: [packages/types/src/narrow.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L160)

Property path to the failing member, for nested structural checks.

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`path`](../../narrow/classes/NarrowError#path)

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`stack`](../../narrow/classes/NarrowError#stack)

***

### tag

> `readonly` **tag**: `PropertyKey`

Defined in: [packages/types/src/union.ts:935](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/union.ts#L935)

The tag value that had no handler.

***

### value

> `readonly` **value**: `unknown`

Defined in: [packages/types/src/narrow.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L156)

The value that failed the check. Never interpolated into `message`.

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`value`](../../narrow/classes/NarrowError#value)
