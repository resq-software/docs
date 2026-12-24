# Function: validateUserInput()

> **validateUserInput**(`input`, `maxLength?`, `allowHtml?`): `string`

Defined in: [sanitize.ts:569](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L569)

Validates and sanitizes generic user input by trimming, removing HTML tags (unless allowed),
normalizing whitespace, and removing dangerous patterns to prevent XSS and basic injection flaws.

## Parameters

### input

`string`

User input to validate and sanitize.

### maxLength?

`number` = `500`

Maximum allowed input length. Excess will be truncated.

### allowHtml?

`boolean` = `false`

If true, HTML tags are preserved; otherwise, all tags are stripped.

## Returns

`string`

Sanitized input string with length at most `maxLength`.

## Example

```typescript
validateUserInput('<p>Hello!</p>', 50); // "Hello!"
validateUserInput('<script>alert(1)</script>test', 100); // "test"
```
