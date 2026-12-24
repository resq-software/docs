# Interface: Claim

Defined in: [memoize-async/expiry-ledger.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L140)

A write's claim on its key, taken after the method resolves and before the `set`.

## Properties

### token

> `readonly` **token**: `symbol`

Defined in: [memoize-async/expiry-ledger.ts:141](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L141)

***

### wait

> `readonly` **wait**: `Promise`\<`void`\> \| `undefined`

Defined in: [memoize-async/expiry-ledger.ts:143](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L143)

Settles once the previous eviction's `delete` has, or after `orderWaitMs`.
