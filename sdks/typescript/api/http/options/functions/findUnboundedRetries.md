# Function: findUnboundedRetries()

> **findUnboundedRetries**(`options`): `string` \| `undefined`

Defined in: packages/http/src/options.ts:436

**`Internal`**

Under `future.boundedDefaults`, refuses `retries: Infinity` without a finite
`deadline` (`deadline: Infinity` is no deadline), which could retry forever.

## Parameters

### options

#### deadline?

`unknown`

#### retries?

`unknown`

## Returns

`string` \| `undefined`

The `invalid-option` message, or `undefined` when the call is
  bounded.
