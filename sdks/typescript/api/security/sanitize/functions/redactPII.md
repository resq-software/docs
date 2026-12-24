# Function: redactPII()

> **redactPII**(`text`, `options?`): `string`

Defined in: [sanitize.ts:882](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L882)

Redacts common PII patterns in a string for safe logging.
Detects and masks SSNs, credit cards, emails, phone numbers, etc.

## Parameters

### text

`string`

The text to redact PII from. Non-string input yields `""`.

### options?

`object` & `object` = `{}`

Configuration options for redaction, plus optional
  `customPatterns` applied after the built-ins. Each `pattern` **must** be a
  global (`/g`) RegExp.

## Returns

`string`

The text with PII patterns replaced with redaction markers, or `""`
  for non-string input. If the built-in options fail schema validation the
  original `text` is returned unredacted rather than throwing.

## Throws

If any `customPatterns` entry uses a non-global RegExp —
  `String.prototype.replaceAll` rejects non-global patterns.

## Example

```typescript
redactPII('Contact john@example.com or call 555-123-4567');
// 'Contact [EMAIL] or call [PHONE]'

redactPII('SSN: 123-45-6789');
// 'SSN: [SSN]'
```
