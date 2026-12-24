# Class: NarrowError

Defined in: [packages/types/src/narrow.ts:154](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L154)

The error every thrower in this module raises, carrying the offending value,
the expected shape, and (for nested structural checks) the property path at
which the check failed.

**When to use**

Use in a `catch` block when you need to tell a failed narrow apart from every
other thrown error, and when you want the offending value and the expected
shape as structured fields rather than scraped back out of a message string.

**Details**

Deliberately **not** named `AssertionError`: both `node:assert` and vitest
export a class by that name, and a `catch` block testing
`err instanceof AssertionError` against the wrong import would silently match
— or silently fail to match — with no compile error. The name is also assigned
explicitly to `this.name` so it survives minification and so
[isNarrowError](../variables/isNarrowError) can recognize instances that crossed a realm boundary.

The `message` is yours to choose; the built-in defaults never interpolate the
offending value, because these errors are routinely logged at trust
boundaries where the value is exactly the thing you must not print. The value
is always available on `.value` for a debugger or a redacting logger.

**Gotchas**

[assert](../functions/assert) and [assertExists](../functions/assertExists) — the `@resq-systems/helpers`
compatibility exports — throw a plain `Error`, never this class, because a
subclass would change `err.name` and break existing checks in migrating code.

**Example** (Reading the structured fields off a caught failure)

```ts doctest
import { isNonEmptyString } from "@resq-systems/types/guards";
import { type NarrowError, ensure, isNarrowError } from "@resq-systems/types/narrow";

const input: unknown = "";
let caught: NarrowError | undefined;

try {
  ensure(input, isNonEmptyString, "display name must not be blank", "NonEmptyString");
} catch (error) {
  if (isNarrowError(error)) caught = error;
}

const message = caught?.message; // => "display name must not be blank"
const expected = caught?.expected; // => "NonEmptyString"
const value = caught?.value; // => ""
```

## See

 - [isNarrowError](../variables/isNarrowError)
 - [ensure](../functions/ensure)
 - [parse](../functions/parse)

## Since

0.2.0

## Extends

- `Error`

## Extended by

- [`BrandError`](../../brand-parse/classes/BrandError)
- [`UnhandledTagError`](../../union/classes/UnhandledTagError)

## Constructors

### Constructor

> **new NarrowError**(`message`, `options?`): `NarrowError`

Defined in: [packages/types/src/narrow.ts:166](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L166)

#### Parameters

##### message

`string`

The human-readable failure description.

##### options?

Structured context attached to the error.

###### expected?

`string`

###### path?

readonly `PropertyKey`[]

###### value?

`unknown`

#### Returns

`NarrowError`

#### Overrides

`Error.constructor`

## Properties

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

#### Inherited from

`Error.cause`

***

### expected

> `readonly` **expected**: `string` \| `undefined`

Defined in: [packages/types/src/narrow.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L158)

A human description of the shape that was expected, when one was given.

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1075

#### Inherited from

`Error.message`

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1074

#### Inherited from

`Error.name`

***

### path

> `readonly` **path**: readonly `PropertyKey`[] \| `undefined`

Defined in: [packages/types/src/narrow.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L160)

Property path to the failing member, for nested structural checks.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.stack`

***

### value

> `readonly` **value**: `unknown`

Defined in: [packages/types/src/narrow.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L156)

The value that failed the check. Never interpolated into `message`.
