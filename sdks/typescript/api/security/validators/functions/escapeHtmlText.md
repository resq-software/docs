# Function: escapeHtmlText()

> **escapeHtmlText**(`input`): `string`

Defined in: [validators.ts:374](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L374)

HTML-entity-escape a value being inserted as **element text**.

Escapes `&`, `<`, `>`, `"`, `'`, and `/`, which covers text nodes and fully quoted
attribute values.

**Output encoding is context-dependent.** HTML text, quoted attributes, unquoted
attributes, URLs, JavaScript string literals, and CSS each have different rules, and
no single function is correct for all of them. This one is correct for text; use
[escapeHtmlAttribute](./escapeHtmlAttribute) for attribute values, `sanitizeUrl` for URLs, and
`sanitizeHtml` (DOMPurify) when the value is meant to *be* markup.

There is deliberately no CSS-context escaper here, and no general JavaScript-string
escaper — hand-rolled versions of those are reliably wrong, and the fix is to stop
interpolating untrusted values into style and script *source*. Embedding untrusted
*data* in a script element is the one tractable case, because `JSON.stringify` fixes
the string boundaries first; [encodeJsonForScript](./encodeJsonForScript) covers that and nothing else.

## Parameters

### input

`string`

Untrusted string. Non-string or empty input yields `""`.

## Returns

`string`

Entity-escaped output safe to interpolate into HTML text.

## Example

```ts
escapeHtmlText('<script>alert("xss")</script>');
// "&lt;script&gt;alert(&quot;xss&quot;)&lt;&#x2F;script&gt;"
```
