# Function: stripAnsi()

> **stripAnsi**(`text`): `string`

Defined in: [sanitize.ts:739](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L739)

Strips ANSI escape sequences from a string.

Removes CSI sequences (colour, cursor movement, screen and line erasure, mode
switches), OSC sequences (window title and similar), two-character escapes, and
any bare ESC left over. This is the control named by `LOG-ANSI-ESCAPE-001`: a
terminal-backed log sink treats these as commands, so an attacker who lands them
in a log can scroll earlier entries away or overwrite them (CWE-117).

Removal is destructive by design — the sequence goes, and any text it carried
goes with it. Where the record matters more than the rendering, escape the
characters instead of deleting them.

## Parameters

### text

`string`

The text potentially containing ANSI codes.

## Returns

`string`

The text with ANSI codes removed.

## Example

```typescript
stripAnsi('\x1b[31mRed text\x1b[0m'); // 'Red text'
```
