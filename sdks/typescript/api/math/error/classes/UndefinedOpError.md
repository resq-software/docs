# Class: UndefinedOpError

Defined in: [packages/math/src/error.ts:106](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L106)

Thrown when no type-class instance exists for an operator+sort combination.

## Example

```ts
// There is no instance for "+:bool:bool", so evaluating a bool addition:
evaluate(compile(add(B(true), B(false)))); // throws UndefinedOpError("+", ["bool", "bool"])
```

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new UndefinedOpError**(`operator`, `sorts`): `UndefinedOpError`

Defined in: [packages/math/src/error.ts:116](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L116)

#### Parameters

##### operator

`string`

The operator symbol with no matching instance.

##### sorts

readonly `string`[]

The operand sorts that had no registered instance.

#### Returns

`UndefinedOpError`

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

Defined in: [packages/math/src/error.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L108)

The operator symbol with no matching instance.

***

### sorts

> `readonly` **sorts**: readonly `string`[]

Defined in: [packages/math/src/error.ts:110](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L110)

The operand sorts that had no registered instance.

***

### stack?

> `optional` **stack?**: `string`

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`MathError`](./MathError).[`stack`](./MathError#stack)
