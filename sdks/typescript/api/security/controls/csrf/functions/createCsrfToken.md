# Function: createCsrfToken()

> **createCsrfToken**(`secret`, `options?`): `string`

Defined in: [controls/csrf.ts:145](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/csrf.ts#L145)

Mint a signed CSRF token.

Send it to the client in a readable cookie *and* require it back in a header or form
field. A cross-origin page can cause the cookie to be sent but cannot read it, so it
cannot populate the second copy.

## Parameters

### secret

`string`

Server-side signing secret. Must be non-empty; use at least 32 bytes
  of entropy from a secret manager, and never a value shipped to the client.

### options?

[`CsrfTokenOptions`](../interfaces/CsrfTokenOptions) = `{}`

See [CsrfTokenOptions](../interfaces/CsrfTokenOptions).

## Returns

`string`

An opaque token safe to place in a cookie, header, or hidden form field.

## Throws

If `secret` is empty, if `sessionId` is present but is not a
  well-formed string, or if `ttlMs` is not a positive integer. Each of the three is
  a programming error that would otherwise weaken the token silently — a non-string
  `sessionId` binds every session to the same signature, and a fractional `ttlMs`
  injects the field separator into the expiry.

## Example

```ts
const token = createCsrfToken(process.env.CSRF_SECRET!, { sessionId: session.id });
res.setHeader("Set-Cookie", `csrf=${token}; Path=/; SameSite=Lax`);
```
