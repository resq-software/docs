# Type Alias: IPv4

> **IPv4** = `Brand`\<`string`, `"IPv4"`\>

Defined in: [sanitize.ts:233](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L233)

A dotted-quad string matching [IPv4Schema](../variables/IPv4Schema). No exported type guard
mints this brand; decode [IPv4Schema](../variables/IPv4Schema) directly. The pattern checks
four dot-separated groups of 1–3 digits only — it does **not** bound each
octet to `0–255`, so `999.0.0.1` still matches.
