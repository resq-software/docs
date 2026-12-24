# Function: sanitizeUrlEffect()

> **sanitizeUrlEffect**(`url`, `allowedProtocols?`): `Exit`\<`string`, `SchemaError`\>

Defined in: [sanitize.ts:290](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L290)

Validates and sanitizes a user-supplied URL using Effect Schema.
Returns an Exit with the sanitized URL or an error.

Pure and total — failure is encoded as a resolved Exit.Exit failure
(an `Exit.fail` carrying a S.SchemaError), never a thrown exception.

## Parameters

### url

`string`

The URL to be validated and sanitized.

### allowedProtocols?

readonly (`"http:"` \| `"https:"` \| `"mailto:"` \| `"tel:"` \| `"ftp:"`)[] = `...`

Allowed URL protocols; a root-relative path (`/foo`) is
  always accepted regardless of this list. An authority-opening reference — `//host`,
  `///host`, or `/\host` — is always **rejected**, because it names a different host
  once resolved and would otherwise bypass this list entirely.

## Returns

`Exit`\<`string`, `SchemaError`\>

An Exit.Exit: success carries the accepted URL string,
  failure carries a S.SchemaError.

## Example

```typescript
const result = sanitizeUrlEffect('https://example.com');
// Exit.succeed('https://example.com')

const invalid = sanitizeUrlEffect('javascript:alert(1)');
// Exit.fail(...)
```
