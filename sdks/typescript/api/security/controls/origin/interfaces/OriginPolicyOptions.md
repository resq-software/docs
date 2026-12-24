# Interface: OriginPolicyOptions

Defined in: [controls/origin.ts:109](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L109)

Options for [isAllowedOrigin](../functions/isAllowedOrigin).

## Properties

### allowSubdomainsOf?

> `readonly` `optional` **allowSubdomainsOf?**: readonly `string`[]

Defined in: [controls/origin.ts:118](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L118)

Parent origins whose **subdomains** are also accepted. Matching is on label
boundaries, so `https://example.com` admits `https://app.example.com` but never
`https://example.com.evil.test` and never `https://notexample.com`.

Off by default. Enabling it makes every subdomain as trusted as the parent —
including any subdomain an attacker manages to take over, which is WSTG-CONF-10.
