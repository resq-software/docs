# Class: DomainError

Defined in: [packages/math/src/error.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L130)

Thrown when an operation is sort-compatible but mathematically invalid.

Division by zero, square root of a negative, factorial of a non-integer, etc.

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new DomainError**(`operator`, `reason`): `DomainError`

Defined in: [packages/math/src/error.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L140)

#### Parameters

##### operator

`string`

The operator whose domain constraint was violated.

##### reason

`string`

Why the operation is mathematically invalid.

#### Returns

`DomainError`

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

### operator

> `readonly` **operator**: `string`

Defined in: [packages/math/src/error.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L132)

The operator whose domain constraint was violated.

***

### reason

> `readonly` **reason**: `string`

Defined in: [packages/math/src/error.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L134)

Why the operation is mathematically invalid.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`MathError`](./MathError).[`stack`](./MathError#stack)
