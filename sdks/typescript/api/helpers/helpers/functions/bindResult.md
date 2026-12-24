# Function: bindResult()

> **bindResult**\<`T`, `U`, `E`\>(`fn`): (`result`) =&gt; `Result`\<`U`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:257](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L257)

Curried `Result` flatMap (also known as `chain` or `bind`). Like
[map](./map) but the transformation itself returns a `Result`, allowing
fallible steps to be sequenced without nesting.

## Type Parameters

### T

`T`

### U

`U`

### E

`E`

## Parameters

### fn

(`value`) =&gt; `Result`\<`U`, `E`\>

Result-returning step applied to the success value.

## Returns

A function `Result<T, E> → Result<U, E>`.

(`result`) =&gt; `Result`\<`U`, `E`\>

## Example

```ts
const validateAge = (n: number): Result<number, string> =>
  n >= 0 && n < 150 ? success(n) : failure("out of range");

bindResult(validateAge)(success(42)); // → success(42)
bindResult(validateAge)(success(-1)); // → failure("out of range")
```
