# Class: ExecutionLimitError

Defined in: [packages/math/src/error.ts:188](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L188)

Thrown when evaluator execution steps exceed the configured limit.

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new ExecutionLimitError**(`limit`): `ExecutionLimitError`

Defined in: [packages/math/src/error.ts:195](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L195)

#### Parameters

##### limit

`number`

The configured maximum number of execution steps.

#### Returns

`ExecutionLimitError`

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

Defined in: [packages/math/src/error.ts:190](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L190)

The configured maximum number of execution steps.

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
