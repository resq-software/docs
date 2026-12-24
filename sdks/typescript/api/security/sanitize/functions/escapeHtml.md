# Function: escapeHtml()

> **escapeHtml**(`text`): `string`

Defined in: [sanitize.ts:252](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L252)

Escapes special HTML characters in a string to their corresponding HTML entities,
preventing direct injection of HTML and JavaScript when rendering untrusted content.

## Parameters

### text

`string`

The plain text to escape.

## Returns

`string`

The escaped string safe for HTML rendering.

## Example

```typescript
escapeHtml('<script>alert("xss")</script>');
// "&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;"
```
