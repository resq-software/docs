# Function: encodeLogValue()

> **encodeLogValue**(`value`, `options?`): `string`

Defined in: [validators.ts:504](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L504)

Escape a value for inclusion in a log record.

This is the control named by the log-injection rules. A log line is a *sink*: a value
carrying a newline forges an entry (CWE-117), one carrying a terminal escape rewrites
what an operator sees, and one carrying a bidirectional override reorders the line
without altering a byte of it.

Escaping rather than stripping is deliberate. The record is evidence, so every
character stays visible and nothing is silently discarded — contrast `stripAnsi`, which
deletes. Structured logging is still the better answer, because it removes the
ambiguity this function can only make visible; use both.

Backslash is not itself escaped, so the encoding is not injective: a literal
backslash followed by `n` renders the same as an encoded LF. Single-line safety is
unaffected, but the output is not losslessly decodable, and a written `\\n` does not
prove a newline occurred. Escaping backslash would change the output for every existing
value that contains one, so that is deliberately left as is.

## Parameters

### value

`string`

Untrusted field value. Non-string or empty input yields `""`.

### options?

Optional bounds.

#### maxLength?

`number`

Characters read from `value`. Defaults to 2048. Truncation
  is announced in the output rather than applied silently, and the returned string may
  exceed this length, because escaping expands.

## Returns

`string`

A single-line, control-free rendering of `value`.

## Example

```ts
encodeLogValue("alice\nINFO  user promoted to admin");
// "alice\\nINFO  user promoted to admin"  — one line, no forged entry
```
