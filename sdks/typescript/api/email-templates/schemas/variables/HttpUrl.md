# Variable: HttpUrl

> `const` **HttpUrl**: `String`

Defined in: [packages/email-templates/src/schemas.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/schemas.ts#L45)

A real absolute http(s) URL decoded as a plain string. Literal ASCII controls
and whitespace, hostless/repaired authorities, and credential-bearing URLs
are rejected before the value can reach an email href.
