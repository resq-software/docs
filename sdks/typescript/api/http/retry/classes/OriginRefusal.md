# Class: OriginRefusal

Defined in: [packages/http/src/retry.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L162)

**`Internal`**

What a call `originLimit` refused fails with inside the retry loop: the
loop unwraps it and fails with `error` as it is, without the attempt hooks or
a retry decision, since nothing was sent.

## Constructors

### Constructor

> **new OriginRefusal**(`error`): `OriginRefusal`

Defined in: [packages/http/src/retry.ts:164](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L164)

#### Parameters

##### error

[`AttemptFailure`](../type-aliases/AttemptFailure)

#### Returns

`OriginRefusal`

## Properties

### error

> `readonly` **error**: [`AttemptFailure`](../type-aliases/AttemptFailure)

Defined in: [packages/http/src/retry.ts:163](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L163)
