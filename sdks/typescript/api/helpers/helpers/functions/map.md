# Function: map()

> **map**\<`T`, `U`, `E`\>(`fn`): (`result`) =&gt; `Result`\<`U`, `E`\>

Defined in: [packages/helpers/src/helpers.ts:235](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L235)

Curried `Result` mapper. Apply a function to the value of a `Success`,
pass `Failure` through unchanged.

## Type Parameters

### T

`T`

### U

`U`

### E

`E`

## Parameters

### fn

(`value`) =&gt; `U`

Pure transformation applied only to the success value.

## Returns

A function `Result<T, E> → Result<U, E>`.

(`result`) =&gt; `Result`\<`U`, `E`\>

## Example

```ts
const doubled = map<number, number, string>((n) => n * 2)(success(21));
// → { success: true, value: 42 }

map<number, number, string>((n) => n * 2)(failure("nope"));
// → { success: false, error: "nope" } (unchanged)
```
