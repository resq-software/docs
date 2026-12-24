# Interface: AfterConfig\<T, D\>

Defined in: [after/after.types.ts:74](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L74)

Configuration options for the `@after` decorator.

[func](#func) is a two-way choice resolved at call time: an inline
[AfterFunc](../type-aliases/AfterFunc) is invoked directly, whereas a `keyof T` string names a
method looked up on the instance (`this`) each call — if that name does not
resolve to a callable, the wrapped call rejects. When `func` is a method name,
the class must actually be the receiver, since the lookup is against `this`.

## Example

```typescript
// Using a function reference
const config1: AfterConfig<MyClass, string> = {
  func: ({ args, response }) => console.log(response),
  wait: false
};

// Using a method name
const config2: AfterConfig<MyClass, string> = {
  func: 'logResult', // Calls this.logResult()
  wait: true
};
```

## Type Parameters

### T

`T` = `unknown`

The class owning the decorated method; constrains the `keyof T`
  method names accepted by [func](#func).

### D

`D` = `unknown`

The decorated method's resolved return type, forwarded to the
  hook as [AfterParams.response](./AfterParams#response).

## Properties

### func

> **func**: [`AfterFunc`](../type-aliases/AfterFunc)\<`D`\> \| keyof `T`

Defined in: [after/after.types.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L76)

The after function to execute, or the name of a method on the instance.

***

### wait?

> `optional` **wait?**: `boolean`

Defined in: [after/after.types.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/after/after.types.ts#L85)

When `true`, the wrapper awaits the hook (and any promise it returns) before
resolving to the method's value; when `false` or absent (the default), the
hook is fired without awaiting and its failure cannot change the method's
outcome: a synchronous throw or an async rejection is reported to
`console.error` (never re-raised, so it cannot crash the process) and the
method still resolves with its value.
