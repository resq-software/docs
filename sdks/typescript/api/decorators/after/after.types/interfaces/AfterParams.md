# Interface: AfterParams\<D\>

Defined in: [after/after.types.ts:100](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L100)

Parameters passed to the after hook function.

## Example

```typescript
const params: AfterParams<number> = {
  args: ['input', 42],
  response: 100
};
```

## Type Parameters

### D

`D` = `unknown`

The return type of the decorated method.

## Properties

### args

> **args**: `unknown`[]

Defined in: [after/after.types.ts:102](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L102)

The exact positional arguments the decorated method was called with.

***

### response

> **response**: `D`

Defined in: [after/after.types.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L108)

The method's **resolved** return value (`Awaited<D>`) — for an async method
the fulfilled value, not the pending promise. The hook only runs on success,
so this is never a rejection.
