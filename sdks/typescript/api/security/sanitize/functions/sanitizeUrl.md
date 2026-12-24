# Function: sanitizeUrl()

> **sanitizeUrl**(`url`, `allowedProtocols?`): `string`

Defined in: [sanitize.ts:340](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L340)

Validates and sanitizes a user-supplied URL, ensuring it conforms to allowed protocols
and is not a vector for injection attacks like `javascript:` or `data:`.

## Parameters

### url

`string`

The URL to be validated and sanitized.

### allowedProtocols?

readonly (`"http:"` \| `"https:"` \| `"mailto:"` \| `"tel:"` \| `"ftp:"`)[] = `...`

Array of allowed URL protocols.

## Returns

`string`

The sanitized URL if valid, or an empty string if unsafe.

## Example

```typescript
sanitizeUrl('https://example.com'); // 'https://example.com'
sanitizeUrl('javascript:alert(1)'); // ''
```
