# Function: normalizeOrigin()

> **normalizeOrigin**(`origin`): `string`

Defined in: [controls/origin.ts:71](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L71)

Reduce an origin string to its canonical serialized form.

Lowercases the scheme and host, drops a redundant default port, and refuses anything
carrying a path, query, fragment, or userinfo — none of which belongs in an origin,
and each of which is a way to smuggle a different host past a careless comparison.

## Parameters

### origin

`string`

Raw `Origin` header value.

## Returns

`string`

The canonical origin (`https://example.com`, `https://example.com:8443`), or
  `null` when the value is not a well-formed, comparable origin. The literal `"null"`
  origin always yields `null`.

## Example

```ts
normalizeOrigin("HTTPS://Example.COM:443"); // "https://example.com"
normalizeOrigin("https://example.com/path"); // null — origins carry no path
normalizeOrigin("null");                     // null
```
