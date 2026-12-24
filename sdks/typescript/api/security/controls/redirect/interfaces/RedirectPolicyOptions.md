# Interface: RedirectPolicyOptions

Defined in: [controls/redirect.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/redirect.ts#L49)

Policy for [resolveRedirectTarget](../functions/resolveRedirectTarget).

## Properties

### allowedHosts?

> `readonly` `optional` **allowedHosts?**: readonly `string`[]

Defined in: [controls/redirect.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/redirect.ts#L55)

Hosts an absolute target may point at, compared case-insensitively against the
parsed host. Omit to refuse every absolute URL — the safer default, and the right
one for a `next=` parameter.

***

### maxLength?

> `readonly` `optional` **maxLength?**: `number`

Defined in: [controls/redirect.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/redirect.ts#L60)

Longest target accepted. Defaults to 2048: comfortably above any real return path,
and below the length at which proxies begin truncating a `Location` value.
