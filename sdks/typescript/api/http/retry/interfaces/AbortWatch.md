# Interface: AbortWatch

Defined in: packages/http/src/retry.ts:128

**`Internal`**

The caller's `signal` and the failure to end with once it fires.

## Properties

### failure

> `readonly` **failure**: (`state`) =&gt; `Effect`\<`never`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

Defined in: packages/http/src/retry.ts:130

#### Parameters

##### state

[`RunState`](./RunState)

#### Returns

`Effect`\<`never`, [`AttemptFailure`](../type-aliases/AttemptFailure)\>

***

### signal

> `readonly` **signal**: `AbortSignal`

Defined in: packages/http/src/retry.ts:129
