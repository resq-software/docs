# Function: readPolicyOptions()

> **readPolicyOptions**\<`Field`\>(`policy`, `options`, `fields`): (`name`) =&gt; `unknown`

Defined in: [packages/http/src/policy-options.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/policy-options.ts#L75)

Checks a policy constructor's options and returns a reader for its fields.

## Type Parameters

### Field

`Field` *extends* `string`

## Parameters

### policy

`string`

The constructor's name, which starts every message.

### options

`unknown`

What the caller passed.

### fields

readonly `Field`[]

The fields the constructor knows.

## Returns

A reader that gives a field's value as it is (`undefined` when
  unset), for the caller to check.

(`name`) =&gt; `unknown`

## Throws

A `TypeError` when `options` is not an object (or one whose keys
  cannot be read) or names a field not in `fields`; the reader throws one
  naming the field when its value cannot be read. Each keeps what was thrown
  as its `cause`.
