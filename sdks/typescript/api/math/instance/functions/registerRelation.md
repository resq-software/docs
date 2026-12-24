# Function: registerRelation()

> **registerRelation**(`key`, `impl`): `void`

Defined in: [packages/math/src/instance.ts:432](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/instance.ts#L432)

Register a custom relational operator instance.

Mutates the process-wide relational dispatch table, so every subsequent
[evaluate](../../evaluate) sees the change; registering an existing key (including a
built-in like `"=:num:num"`) overwrites its instance. Not a pure function.

## Parameters

### key

`string`

An `"op:leftSort:rightSort"` string (e.g. `"=:num:num"`).

### impl

`RelImpl`

The implementation to invoke for that operator and sort pair.

## Returns

`void`

## Throws

If the key is malformed or names an unknown operator or sort.
