# Function: verifyCsrfToken()

> **verifyCsrfToken**(`token`, `secret`, `options?`): [`CsrfVerification`](../type-aliases/CsrfVerification)

Defined in: [controls/csrf.ts:234](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L234)

Verify a signed CSRF token.

Checks the signature in constant time, then the expiry. The failure `reason` is for
server-side logging — do not return it to the client, since it distinguishes
"expired" from "forged" for anyone probing the endpoint.

## Parameters

### token

`string`

The token submitted with the request.

### secret

`string`

The same signing secret used at mint time.

### options?

[`CsrfVerifyOptions`](../interfaces/CsrfVerifyOptions) = `{}`

See [CsrfVerifyOptions](../interfaces/CsrfVerifyOptions).

## Returns

[`CsrfVerification`](../type-aliases/CsrfVerification)

`{ valid: true }`, or `{ valid: false, reason }`. Never throws.

## Example

```ts
const result = verifyCsrfToken(req.headers["x-csrf-token"], secret, {
  sessionId: session.id,
});
if (!result.valid) {
  logger.warn("csrf rejected", { reason: result.reason });
  return new Response("Forbidden", { status: 403 });
}
```
