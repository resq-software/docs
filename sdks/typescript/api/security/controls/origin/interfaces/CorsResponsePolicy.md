# Interface: CorsResponsePolicy

Defined in: [controls/origin.ts:193](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L193)

A CORS response configuration, checked for the credentialed-wildcard mistake.

## Properties

### allowCredentials

> `readonly` **allowCredentials**: `boolean`

Defined in: [controls/origin.ts:197](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L197)

Whether `Access-Control-Allow-Credentials: true` will be sent.

***

### allowOrigin

> `readonly` **allowOrigin**: `string`

Defined in: [controls/origin.ts:195](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L195)

Value destined for `Access-Control-Allow-Origin`.
