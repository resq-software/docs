# Function: isAllowedOrigin()

> **isAllowedOrigin**(`origin`, `allowlist`, `options?`): `boolean`

Defined in: [controls/origin.ts:153](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L153)

Decide whether an origin is allowed.

Both sides are normalized, then matched **exactly**. There is no prefix, suffix, or
substring path through this function, and no wildcard: the allowlist is a list of
origins, not a list of patterns.

## Parameters

### origin

`string`

The request's `Origin` header value.

### allowlist

readonly `string`[]

Origins to accept. Entries that fail normalization are skipped
  rather than silently widening the policy.

### options?

[`OriginPolicyOptions`](../interfaces/OriginPolicyOptions) = `{}`

See [OriginPolicyOptions](../interfaces/OriginPolicyOptions).

## Returns

`boolean`

`true` only when the origin is well-formed and present in the allowlist.

## Example

```ts
const ALLOWED = ["https://app.example.com", "https://admin.example.com"];

if (isAllowedOrigin(req.headers.origin ?? "", ALLOWED)) {
  // Echo the *normalized allowlisted* value, never the raw request header.
  res.setHeader("Access-Control-Allow-Origin", normalizeOrigin(req.headers.origin)!);
  res.setHeader("Vary", "Origin");
}
```
