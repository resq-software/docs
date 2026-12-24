# Class: RecursionLimitError

Defined in: [packages/math/src/error.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L203)

Thrown when recursion depth exceeds the configured limit during parsing or evaluation.

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new RecursionLimitError**(`limit`): `RecursionLimitError`

Defined in: [packages/math/src/error.ts:210](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L210)

#### Parameters

##### limit

`number`

The configured maximum recursion depth.

#### Returns

`RecursionLimitError`

#### Overrides

[`MathError`](./MathError).[`constructor`](./MathError#constructor)

## Properties

### cause?

> `optional` **cause?**: `unknown`

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

#### Inherited from

[`MathError`](./MathError).[`cause`](./MathError#cause)

***

### code

> `readonly` **code**: `string`

Defined in: [packages/math/src/error.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L39)

Stable machine-readable error code (e.g. `"SORT_ERROR"`); constant per subclass.

#### Inherited from

[`MathError`](./MathError).[`code`](./MathError#code)

***

### limit

> `readonly` **limit**: `number`

Defined in: [packages/math/src/error.ts:205](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L205)

The configured maximum recursion depth.

***

### message

> **message**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1075

#### Inherited from

[`MathError`](./MathError).[`message`](./MathError#message)

***

### name

> **name**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1074

#### Inherited from

[`MathError`](./MathError).[`name`](./MathError#name)

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`MathError`](./MathError).[`stack`](./MathError#stack)
