# Interface: AbortWatch

Defined in: [packages/http/src/retry.ts:128](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L128)

**`Internal`**

The caller's `signal` and the failure to end with once it fires.

## Properties

### failure

> `readonly` **failure**: (`state`) =&gt; `Effect`\<`never`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

Defined in: [packages/http/src/retry.ts:130](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L130)

#### Parameters

##### state

[`RunState`](./RunState)

#### Returns

`Effect`\<`never`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

***

### signal

> `readonly` **signal**: `AbortSignal`

Defined in: [packages/http/src/retry.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L129)
