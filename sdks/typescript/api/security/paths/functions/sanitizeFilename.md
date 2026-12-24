# Function: sanitizeFilename()

> **sanitizeFilename**(`filename`, `fallback?`): `string`

Defined in: [paths.ts:195](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/paths.ts#L195)

Reduce an untrusted string to a single safe path segment.

Strips directory separators, control characters, and Windows-reserved characters;
removes leading dots and whitespace so the result cannot become `.`/`..` or a hidden
file; trims the trailing dots and whitespace Windows silently drops (which is how `evil.php.`
becomes `evil.php` after the fact); and refuses reserved device names.

The output is a *segment*, never a path. Join it onto a base directory yourself and
confirm the result with [resolveContainedPath](./resolveContainedPath) — that remains the containment
control; this is only hygiene.

## Parameters

### filename

`string`

Untrusted filename, typically from a multipart upload.

### fallback?

`string` = `"file"`

Returned when nothing usable survives. Defaults to `"file"`.

## Returns

`string`

A safe single path segment.

## Example

```ts
sanitizeFilename("../../etc/passwd"); // "etcpasswd"
sanitizeFilename("report.pdf.");      // "report.pdf"
sanitizeFilename("CON.txt");          // "file"
```
