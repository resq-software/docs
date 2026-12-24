# Interface: CsrfVerifyOptions

Defined in: [controls/csrf.ts:193](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L193)

Options for [verifyCsrfToken](../functions/verifyCsrfToken).

## Properties

### sessionId?

> `readonly` `optional` **sessionId?**: `string`

Defined in: [controls/csrf.ts:195](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L195)

Session the token must be bound to. Must match the value used at mint time.
