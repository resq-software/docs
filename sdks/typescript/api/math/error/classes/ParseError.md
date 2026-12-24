# Class: ParseError

Defined in: [packages/math/src/error.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L149)

Thrown by the Pratt parser for invalid or unexpected input.

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new ParseError**(`message`, `position`, `found?`): `ParseError`

Defined in: [packages/math/src/error.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L160)

#### Parameters

##### message

`string`

Human-readable description of the parse failure.

##### position

`number`

Zero-based character offset where parsing failed.

##### found?

`string`

The token or character actually encountered.

#### Returns

`ParseError`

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

### found

> `readonly` **found**: `string`

Defined in: [packages/math/src/error.ts:153](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L153)

The token or character actually encountered.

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

### position

> `readonly` **position**: `number`

Defined in: [packages/math/src/error.ts:151](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L151)

Zero-based character offset in the source where parsing failed.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`MathError`](./MathError).[`stack`](./MathError#stack)
