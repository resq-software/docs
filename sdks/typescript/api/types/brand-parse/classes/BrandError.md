# Class: BrandError

Defined in: [packages/types/src/brand-parse.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L128)

The failure a [BrandParser](../interfaces/BrandParser) produces: a `NarrowError` that also names
the brand and lists the label of every constraint the value failed.

**When to use**

Use in the `catch` around a [BrandParser](../interfaces/BrandParser)'s `from`, or on the error arm
of its `parse`, when you need to tell the caller *which* rules were violated
rather than only that validation failed — a form that highlights three fields,
an API that returns a machine-readable list of violated rules, a log line that
records the failure shape without recording the payload.

**Details**

Extends `NarrowError` rather than `Error` so that `isNarrowError` recognizes
it, **including across realms**: `NarrowError`'s constructor stamps a
`Symbol.for("@resq-systems/types#NarrowError")` brand on every instance,
subclasses included, and `isNarrowError` checks that registry symbol before it
falls back to `name`. `UnhandledTagError` in `@resq-systems/types/union` sets
exactly this precedent. One `catch` clause therefore still handles everything
this package throws.

`failures` holds constraint **labels**, never the offending value, and neither
does `message`. The value is on the inherited `value` field, where a redacting
logger or a debugger can reach it deliberately. Do not regress this: these
errors are raised at trust boundaries, on PII, in code paths that log.

**Gotchas**

`name` is `"BrandError"`, not `"NarrowError"` — a `catch` block comparing
`error.name === "NarrowError"` will miss it. Use `isNarrowError`, which is
brand-based and sees every descendant.

**Example** (Reading the violated rules off a rejected value)

```ts doctest
import { BrandError, brandParser } from "@resq-systems/types/brand-parse";
import { isNarrowError } from "@resq-systems/types/narrow";

const Even = brandParser<number, "Even">([["even", (n) => n % 2 === 0]], "Even");

let caught: BrandError | undefined;
try {
  Even.from(3);
} catch (error) {
  if (error instanceof BrandError) caught = error;
}

const stillANarrowError = isNarrowError(caught); // => true
const brand = caught?.brand; // => "Even"
const failures = caught?.failures; // => ["even"]
const value = caught?.value; // => 3
const leaksTheValue = caught?.message.includes("3"); // => false
```

## See

 - [BrandParser](../interfaces/BrandParser)
 - [brandParser](../functions/brandParser)

## Since

0.2.0

## Extends

- [`NarrowError`](../../narrow/classes/NarrowError)

## Constructors

### Constructor

> **new BrandError**(`message`, `options`): `BrandError`

Defined in: [packages/types/src/brand-parse.ts:143](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L143)

#### Parameters

##### message

`string`

The human-readable failure description. Must not
  interpolate the offending value.

##### options

The brand, the failed constraint labels, and the
  `NarrowError` context.

###### brand

`PropertyKey`

###### expected?

`string`

###### failures

readonly `string`[]

###### path?

readonly `PropertyKey`[]

###### value?

`unknown`

#### Returns

`BrandError`

#### Overrides

[`NarrowError`](../../narrow/classes/NarrowError).[`constructor`](../../narrow/classes/NarrowError#constructor)

## Properties

### brand

> `readonly` **brand**: `PropertyKey`

Defined in: [packages/types/src/brand-parse.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L130)

The brand the value was being validated against.

***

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

### failures

> `readonly` **failures**: readonly `string`[]

Defined in: [packages/types/src/brand-parse.ts:135](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/brand-parse.ts#L135)

Labels of every constraint the value failed, in the order the constraints
were declared. Never the value itself.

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

### value

> `readonly` **value**: `unknown`

Defined in: [packages/types/src/narrow.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L156)

The value that failed the check. Never interpolated into `message`.

#### Inherited from

[`NarrowError`](../../narrow/classes/NarrowError).[`value`](../../narrow/classes/NarrowError#value)
