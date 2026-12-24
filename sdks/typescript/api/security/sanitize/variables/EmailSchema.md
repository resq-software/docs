# Variable: EmailSchema

> `const` **EmailSchema**: `String`

Defined in: [sanitize.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L168)

Schema for email address validation.

Accepts a 2+ character alphabetic TLD or a Punycode/IDN `xn--…` TLD (e.g.
`.xn--p1ai` for `.рф`) so internationalized domains are not rejected. Kept in
sync with `@resq-systems/email-templates`'s `EmailAddress` brand.
