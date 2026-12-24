# Class: MathError

Defined in: [packages/math/src/error.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L37)

Base class for all math engine errors.

Every error the engine throws is an instance of this class, so `catch (e) { if
(e instanceof MathError) … &#125;` reliably distinguishes engine failures from
unrelated exceptions. Each subclass overrides `name` to its own class name and
fixes a distinct [code](#code); the pair `(name, code)` is stable across
releases and safe to switch on, whereas `message` is human-facing and may change.

## Extends

- `Error`

## Extended by

- [`SortError`](./SortError)
- [`UnboundVariableError`](./UnboundVariableError)
- [`UndefinedOpError`](./UndefinedOpError)
- [`DomainError`](./DomainError)
- [`ParseError`](./ParseError)
- [`StackError`](./StackError)
- [`ExecutionLimitError`](./ExecutionLimitError)
- [`RecursionLimitError`](./RecursionLimitError)

## Constructors

### Constructor

> **new MathError**(`code`, `message`): `MathError`

Defined in: [packages/math/src/error.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L45)

#### Parameters

##### code

`string`

Stable machine-readable error code.

##### message

`string`

Human-readable description.

#### Returns

`MathError`

#### Overrides

`Error.constructor`

## Properties

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

#### Inherited from

`Error.cause`

***

### code

> `readonly` **code**: `string`

Defined in: [packages/math/src/error.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L39)

Stable machine-readable error code (e.g. `"SORT_ERROR"`); constant per subclass.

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

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.stack`
