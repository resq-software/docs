# Interface: CsrfTokenOptions

Defined in: [controls/csrf.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L62)

Options for [createCsrfToken](../functions/createCsrfToken).

## Properties

### sessionId?

> `readonly` `optional` **sessionId?**: `string`

Defined in: [controls/csrf.ts:67](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L67)

Session identifier to bind the token to. Strongly recommended: without it, a
token minted by any user verifies for every other user.

***

### ttlMs?

> `readonly` `optional` **ttlMs?**: `number`

Defined in: [controls/csrf.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L69)

Lifetime in milliseconds. Defaults to two hours.
