# Class: SortError

Defined in: [packages/math/src/error.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L60)

Thrown when a value's sort does not match what an operator expects.

## Example

```ts
asNum(bool(true)); // throws SortError("num", "bool")
```

## Extends

- [`MathError`](./MathError)

## Constructors

### Constructor

> **new SortError**(`expected`, `actual`, `context?`): `SortError`

Defined in: [packages/math/src/error.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L71)

#### Parameters

##### expected

`string`

The sort the operator required.

##### actual

`string`

The sort actually supplied.

##### context?

`string`

Optional location hint (e.g. operator name) for the message.

#### Returns

`SortError`

#### Overrides

[`MathError`](./MathError).[`constructor`](./MathError#constructor)

## Properties

### actualSort

> `readonly` **actualSort**: `string`

Defined in: [packages/math/src/error.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L64)

The sort actually supplied.

***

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

### expectedSort

> `readonly` **expectedSort**: `string`

Defined in: [packages/math/src/error.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/error.ts#L62)

The sort the operator required.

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
