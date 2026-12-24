# Type Alias: SafeUrl

> **SafeUrl** = `Brand`\<`string`, `"SafeUrl"`\>

Defined in: [sanitize.ts:143](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L143)

A URL string vouched safe against scheme-based injection. Mint one by
narrowing through the [isValidUrl](../functions/isValidUrl) type guard (backed by
[SafeUrlSchema](../variables/SafeUrlSchema)); the brand guarantees the value is either a
root-relative path or an absolute URL restricted to `http:`/`https:`/
`mailto:`. An authority-opening reference (`//host`, `///host`, `/\host`) is
rejected, since resolving one against a base yields a different host.

It does **not** guarantee the host is reachable or trusted — for that, validate the
resolved origin with `isAllowedOrigin` from `@resq-systems/security/controls`.
